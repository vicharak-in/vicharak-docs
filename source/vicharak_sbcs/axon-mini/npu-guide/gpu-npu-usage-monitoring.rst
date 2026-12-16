==================================
GPU and NPU Usage Monitoring
==================================

This guide watches live GPU and NPU load on the Axon Mini (QCS6490). Use
**nvtop** for the Adreno GPU, and **libqcperf** for the Hexagon Tensor Processor
(NPU).

.. contents:: Contents
   :depth: 2
   :local:


The basics
==========

CPU load is visible in tools such as ``top``. GPU and NPU load are not. On
QCS6490 that matters because graphics, display, and AI inference run on
separate hardware: **Adreno 643** for the GPU, and the **Hexagon HTP** for the
NPU.

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Tool
     - Why it fits Axon Mini
   * - ``nvtop``
     - An ``htop``-style monitor that already supports Qualcomm Adreno through
       the Linux ``msm`` DRM driver. Debian ships it, so it is the simplest way
       to see live Adreno 643 utilization on this board.
   * - ``libqcperf``
     - Qualcomm's open-source library that reads Hexagon NPU counters over
       FastRPC. It is the practical live telemetry path on Debian: Qualcomm
       Profiler needs NDA access, and SysmonApp is an offline capture, not a
       live view.

``nvtop`` does **not** show Hexagon NPU usage. Use ``libqcperf`` for that.


GPU: nvtop
==========

Install the package from Debian:

.. code-block:: bash

   sudo apt update
   sudo apt install -y nvtop

Start the monitor:

.. code-block:: bash

   nvtop

The interface shows GPU utilization and the processes using Adreno. Press
``q`` to quit.

.. note::

   Per-process GPU usage needs a Linux kernel of 6.0 or newer, which this
   board's 7.1 kernel provides.

For a one-shot reading without the interactive screen:

.. code-block:: bash

   nvtop --snapshot


NPU: libqcperf
==============

``libqcperf`` talks to the compute DSP (cDSP) over FastRPC. The example
program ``npu_monitor`` prints Q6, HVX, HMX, and Q6 clock once per second.

Idle values are near zero and the Q6 clock stays low. Under HTP/NPU load,
Q6 utilization and the Q6 clock rise.


Step 1: Install dependencies
----------------------------

.. code-block:: bash

   sudo apt update
   sudo apt install -y git cmake build-essential wget
   sudo apt install -y libfastrpc-dev fastrpc-support
   sudo apt install -y hexagon-dsp-binaries

Debian does not package the DSP headers used by this build. Extract the
headers from the Ubuntu Qualcomm package instead:

.. code-block:: bash

   cd /tmp
   wget -O qcom-dspservices-headers-dev_1.0-1_arm64.deb \
     https://ppa.launchpadcontent.net/ubuntu-qcom-iot/qcom-ppa/ubuntu/pool/main/q/qcom-dspservices-headers/qcom-dspservices-headers-dev_1.0-1_arm64.deb
   rm -rf /tmp/dspheaders
   mkdir -p /tmp/dspheaders
   dpkg-deb -x qcom-dspservices-headers-dev_1.0-1_arm64.deb /tmp/dspheaders
   sudo cp -a /tmp/dspheaders/usr/include/* /usr/local/include/


Step 2: Check FastRPC
---------------------

.. code-block:: bash

   ls /dev/fastrpc-cdsp
   ldconfig -p | grep -E 'fastrpc|cdsprpc'
   sudo usermod -aG fastrpc $USER

**Expected:** ``/dev/fastrpc-cdsp`` exists, and ``libfastrpc.so`` or
``libcdsprpc.so`` is listed.

Log out and log back in so the ``fastrpc`` group takes effect.


Step 3: Build libqcperf
-----------------------

The NPU backend is off by default. Enable it with ``-DBACKENDS="NPU"``:

.. code-block:: bash

   mkdir -p ~/libqcperf-build
   cd ~/libqcperf-build
   git clone https://github.com/qualcomm/libqcperf.git

   cmake -S libqcperf/qcperf -B build \
     -DCMAKE_BUILD_TYPE=Release \
     -DProjectVersion="0.1.0.0" \
     -DBACKENDS="NPU"
   cmake --build build --parallel

The build writes ``build/libQcPerfQcomDsp.so`` and the static archives that
the example links against.


Step 4: Create the monitor program
----------------------------------

.. code-block:: bash

   mkdir -p ~/libqcperf-build/example

Save this as ``~/libqcperf-build/example/npu_monitor.c``. The program follows
the Qualcomm
`NPU monitoring tutorial <https://dragonwingdocs.qualcomm.com/tutorials/npu-monitoring#write-a-c-integration>`_.

.. code-block:: c

   /* npu_monitor.c — minimal libqcperf NPU integration example */
   #define _POSIX_C_SOURCE 200809L

   #include <signal.h>
   #include <stdio.h>
   #include <stdlib.h>
   #include <unistd.h>

   #include "qcperf.h"
   #include "qcperf_common.h"

   /* ── Shared state ─────────────────────────────────────────────────────────── */

   static volatile sig_atomic_t g_running = 1;

   /* Deep copy of backend info so the callback can resolve metric names. */
   static struct QcPerfBackendInfo *g_info = NULL;

   /* ── Signal handler ───────────────────────────────────────────────────────── */

   static void on_signal(int sig) {
       (void)sig;
       g_running = 0;
   }

   /* ── Data callback ────────────────────────────────────────────────────────── */

   /*
    * Called by the libqcperf background thread once per streaming interval
    * (1000 ms in this example).  data->metric_response holds all samples
    * collected during that window; we print only the most recent value for
    * each metric_id.
    */
   static enum QcPerfReturnCode on_data(struct QcPerfData *data) {
       uint32_t idx = 0;
       uint64_t written = 0;

       if (NULL == data) {
           return QC_PERF_RETURN_CODE_FAILED;
       }

       printf("--- NPU snapshot ---\n");

       for (idx = data->metric_response_len; idx > 0; idx--) {
           uint16_t mid = data->metric_response[idx - 1].metric_id;
           uint64_t bit = (mid < 64) ? ((uint64_t)1 << mid) : 0;

           if (0 == bit || 0 != (written & bit)) {
               continue;   /* skip: out of range or already printed */
           }
           written |= bit;

           /* Resolve the metric name from the deep-copied backend info. */
           const char *name = NULL;
           if (NULL != g_info && NULL != g_info->capabilities_list) {
               uint8_t cap = data->capabilityId;
               if (cap < g_info->capabilities_list_length) {
                   struct QcPerfCapabilityInfo *ci = &g_info->capabilities_list[cap];
                   for (uint8_t m = 0; m < ci->metric_ids_list_len; m++) {
                       if (ci->metric_ids_list[m].metric_id == mid) {
                           name = ci->metric_ids_list[m].metric_name;
                           break;
                       }
                   }
               }
           }

           if (NULL == name) {
               printf("  metric_%u: ", (unsigned)mid);
           } else {
               printf("  %-20s ", name);
           }

           struct QcPerfGenericType *v = &data->metric_response[idx - 1].metric_value;
           switch (v->data_type) {
           case QC_PERF_DATA_TYPE_DOUBLE:  printf("%.2f\n",  v->double_value);                    break;
           case QC_PERF_DATA_TYPE_UINT64:  printf("%llu\n",  (unsigned long long)v->uint64_value); break;
           case QC_PERF_DATA_TYPE_INT64:   printf("%lld\n",  (long long)v->int64_value);           break;
           case QC_PERF_DATA_TYPE_BOOL:    printf("%s\n",    v->bool_value ? "true" : "false");    break;
           default:                        printf("(unknown type)\n");                              break;
           }
       }

       return QC_PERF_RETURN_CODE_SUCCESS;
   }

   /* ── Message callback ─────────────────────────────────────────────────────── */

   static enum QcPerfReturnCode on_message(struct QcPerfMessage *msg) {
       if (NULL == msg || NULL == msg->message) {
           return QC_PERF_RETURN_CODE_FAILED;
       }
       if (msg->message_level != QC_PERF_MESSAGE_LEVEL_DEBUG) {
           fprintf(stderr, "[backend] %s\n", msg->message);
       }
       return QC_PERF_RETURN_CODE_SUCCESS;
   }

   /* ── main ─────────────────────────────────────────────────────────────────── */

   int main(void) {
       enum QcPerfReturnCode rc = QC_PERF_RETURN_CODE_FAILED;
       struct QcPerfBackendInfo *info = NULL;
       struct QcPerfRequest *req = NULL;
       int exit_code = 0;

       /* Install signal handlers for clean shutdown. */
       struct sigaction sa = {0};
       sa.sa_handler = on_signal;
       sigemptyset(&sa.sa_mask);
       sigaction(SIGTERM, &sa, NULL);
       sigaction(SIGINT,  &sa, NULL);

       /* Step 1: Initialise the library. */
       rc = qcperf_init();
       if (QC_PERF_RETURN_CODE_SUCCESS != rc) {
           fprintf(stderr, "qcperf_init failed (%d)\n", (int)rc);
           return 1;
       }

       /* Step 2: Connect to the NPU backend, registering the message callback. */
       rc = qcperf_connect_backend(QC_PERF_BACKEND_DSP_NPU, &on_message);
       if (QC_PERF_RETURN_CODE_SUCCESS != rc) {
           fprintf(stderr, "qcperf_connect_backend failed (%d)\n", (int)rc);
           exit_code = 1;
           goto deinit;
       }

       /* Step 3: Query capabilities and deep-copy for use in the callback. */
       info = (struct QcPerfBackendInfo *)calloc(1, sizeof(struct QcPerfBackendInfo));
       if (NULL == info) {
           fprintf(stderr, "calloc failed\n");
           exit_code = 1;
           goto disconnect;
       }

       rc = qcperf_get_capabilities_info(QC_PERF_BACKEND_DSP_NPU, info);
       if (QC_PERF_RETURN_CODE_SUCCESS != rc) {
           fprintf(stderr, "qcperf_get_capabilities_info failed (%d)\n", (int)rc);
           exit_code = 1;
           goto disconnect;
       }

       /*
        * Deep-copy into g_info so the data callback (called from a background
        * thread) can safely look up metric names without touching the stack-local
        * `info` pointer.
        */
       g_info = (struct QcPerfBackendInfo *)calloc(1, sizeof(struct QcPerfBackendInfo));
       if (NULL != g_info) {
           g_info->backend_id = info->backend_id;
           g_info->capabilities_list_length = info->capabilities_list_length;
           g_info->capabilities_list = (struct QcPerfCapabilityInfo *)calloc(
               info->capabilities_list_length, sizeof(struct QcPerfCapabilityInfo));
           if (NULL != g_info->capabilities_list) {
               for (uint8_t c = 0; c < info->capabilities_list_length; c++) {
                   g_info->capabilities_list[c] = info->capabilities_list[c];
                   uint8_t mlen = info->capabilities_list[c].metric_ids_list_len;
                   g_info->capabilities_list[c].metric_ids_list =
                       (struct QcPerfMetricInfo *)calloc(mlen, sizeof(struct QcPerfMetricInfo));
                   if (NULL != g_info->capabilities_list[c].metric_ids_list) {
                       for (uint8_t m = 0; m < mlen; m++) {
                           g_info->capabilities_list[c].metric_ids_list[m] =
                               info->capabilities_list[c].metric_ids_list[m];
                       }
                   }
               }
           }
       }

       /* Step 4: Register the data callback. */
       rc = qcperf_set_data_callback(QC_PERF_BACKEND_DSP_NPU, &on_data);
       if (QC_PERF_RETURN_CODE_SUCCESS != rc) {
           fprintf(stderr, "qcperf_set_data_callback failed (%d)\n", (int)rc);
           exit_code = 1;
           goto disconnect;
       }

       /* Step 5: Build the request and start monitoring. */
       req = (struct QcPerfRequest *)calloc(1, sizeof(struct QcPerfRequest));
       if (NULL == req) {
           fprintf(stderr, "calloc failed\n");
           exit_code = 1;
           goto disconnect;
       }

       req->capability_id  = info->capabilities_list[0].capability_id;
       req->sampling_rate  = 100;   /* poll CDSP every 100 ms */
       req->streaming_rate = 1000;  /* deliver callback every 1000 ms */

       rc = qcperf_start(QC_PERF_BACKEND_DSP_NPU, req);
       if (QC_PERF_RETURN_CODE_SUCCESS != rc) {
           fprintf(stderr, "qcperf_start failed (%d)\n", (int)rc);
           exit_code = 1;
           goto disconnect;
       }

       fprintf(stderr, "Streaming NPU metrics — press Ctrl-C to stop\n");

       /* Step 6: Run until signalled. */
       while (0 != g_running) {
           sleep(1);
       }

       /* Step 7: Stop monitoring. */
       qcperf_stop(QC_PERF_BACKEND_DSP_NPU, req);
       free(req);
       req = NULL;

   disconnect:
       /* Step 8: Disconnect the backend. */
       free(req);
       req = NULL;
       qcperf_disconnect_backend(QC_PERF_BACKEND_DSP_NPU);

   deinit:
       /* Step 9: Deinitialise the library. */
       qcperf_deinit();

       /* Free caller-owned memory. */
       if (NULL != info) {
           free(info);
       }
       if (NULL != g_info) {
           if (NULL != g_info->capabilities_list) {
               for (uint8_t c = 0; c < g_info->capabilities_list_length; c++) {
                   free(g_info->capabilities_list[c].metric_ids_list);
               }
               free(g_info->capabilities_list);
           }
           free(g_info);
       }

       return exit_code;
   }


Step 5: Build the example
-------------------------

.. code-block:: bash

   cd ~/libqcperf-build
   gcc -std=c11 \
     -I libqcperf/qcperf/core/inc \
     -I libqcperf/qcperf/backends/inc \
     -I build/include \
     example/npu_monitor.c \
     build/libqcperfCore.a \
     build/libQcPerfDspNpuBackend.a \
     build/libQcPerfQCv.a \
     build/libQcPerfQMutex.a \
     build/libQcPerfQSleep.a \
     build/libQcPerfQThread.a \
     build/libQcPerfQTime.a \
     build/libQcPerfqlist.a \
     -L build -lQcPerfQcomDsp \
     -lcdsprpc \
     -lpthread \
     -o example/npu_monitor

On Axon Mini Debian, if the link fails on ``-lcdsprpc``, use ``-lfastrpc``
instead.


Step 6: Run it
--------------

.. code-block:: bash

   cd ~/libqcperf-build
   export LD_LIBRARY_PATH=~/libqcperf-build/build
   ./example/npu_monitor

Leave this running, then start an NPU demo such as
:doc:`run-litert-models` or :doc:`run-llm-using-genie` in another terminal.
Press ``Ctrl-C`` to stop.

Idle output looks like this: Q6 utilization near ``0``, clock low. Under
HTP/NPU load, Q6 utilization and Q6 clock rise.

.. code-block:: text

   Streaming NPU metrics — press Ctrl-C to stop
   --- NPU snapshot ---
     Q6 Utilization      42.50
     Q6 Clock            614400.00
     HVX Utilization     12.30
     HMX Utilization     8.70


Reading the metrics
===================

.. list-table::
   :header-rows: 1
   :widths: 25 15 60

   * - Metric
     - Unit
     - Meaning
   * - Q6 Utilization
     - %
     - Scalar Hexagon core load. High values mean the DSP is busy, including
       dispatch overhead for vector and matrix work.
   * - Q6 Clock
     - kHz
     - Current cDSP clock. Compare utilization together with this clock:
       80% at a low clock is not the same as 80% at a high clock.
   * - HVX Utilization
     - %
     - Hexagon Vector eXtensions. Used for SIMD work such as convolutions
       and element-wise ops.
   * - HMX Utilization
     - %
     - Hexagon Matrix eXtensions. Used for quantized matrix multiply on the
       NPU.

If inference is running and every NPU metric stays near zero, the model is
likely running on the CPU. Check the backend flags in the demo you started.


Notes
=====

* FastRPC setup for QAIRT demos is also covered in
  :doc:`qairt-sdk-installation`.
* If ``npu_monitor`` cannot load ``libQcPerfQcomDsp.so``, set
  ``LD_LIBRARY_PATH`` to ``~/libqcperf-build/build`` again.
* If ``qcperf_connect_backend`` fails, confirm ``/dev/fastrpc-cdsp`` exists
  and that your user is in the ``fastrpc`` group.


Reference
=========

* `nvtop <https://github.com/Syllo/nvtop>`_
* `libqcperf <https://github.com/qualcomm/libqcperf>`_
* `Qualcomm: Real-Time NPU Monitoring with libqcperf <https://dragonwingdocs.qualcomm.com/tutorials/npu-monitoring>`_
