===============
QAIRT SDK Setup
===============

.. contents:: Contents
   :depth: 2
   :local:


1. What is QAIRT
================

QAIRT (Qualcomm AI Runtime) is Qualcomm's SDK for porting and running AI models
on the CPU, GPU and NPU of its SoCs. It bundles three products:

.. list-table::
   :header-rows: 1
   :widths: 15 55 30

   * - Component
     - Purpose
     - Used here for
   * - QNN
     - Qualcomm AI Engine Direct: low-level runtime, backends and tools
     - ``qnn-net-run``
   * - SNPE
     - Qualcomm Neural Processing SDK
     - Not used so far
   * - Genie
     - Runtime for generative models (LLMs), built on QNN
     - ``genie-t2t-run``

1.1 SDK layout
--------------

All paths are relative to ``qairt/2.42.0.251225/``.

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Path
     - Contents
   * - ``bin/<arch>/``
     - Command-line tools for one platform
   * - ``bin/envsetup.sh``
     - Environment script for a Linux **host**
   * - ``lib/<arch>/``
     - Runtime and backend libraries for the application processor
   * - ``lib/hexagon-v68/unsigned/``
     - DSP-side libraries, including ``libQnnHtpV68Skel.so``
   * - ``include/``
     - C/C++ headers
   * - ``examples/``
     - Sample applications
   * - ``docs/QNN``, ``docs/SNPE``, ``docs/Genie``
     - Offline documentation

Common ``<arch>`` values are ``x86_64-linux-clang`` (host) and
``aarch64-oe-linux-gcc11.2`` (the one used on this board).


2. Where to install
===================

The full SDK is **not** required on the board.

.. list-table::
   :header-rows: 1
   :widths: 25 40 35

   * - Task
     - Needs
     - Where
   * - Convert, quantize, prepare models
     - Python tooling and ML frameworks
     - x86_64 host (Ubuntu 22.04 or 24.04)
   * - Run prepared models
     - Target binaries, target libraries, v68 DSP libraries
     - Board

**Recommended:** download and keep the full SDK on the host, then copy only the
runtime parts to the board.

.. note::

   The setup documented here was done with the full SDK **on the board**. The
   copy-only-runtime method in section 3.2 has not yet been tested on it.


3. Download and install
=======================

Catalog page:
`Qualcomm AI Runtime Community 2.42.0.251225 <https://softwarecenter.qualcomm.com/catalog/item/Qualcomm_AI_Runtime_Community?osArch=Any&osType=All&version=2.42.0.251225>`_

Newer releases exist. Keep 2.42.0.251225 so that results in this guide can be
reproduced, and never mix libraries from different versions.

3.1 Download (host or board)
----------------------------

.. code-block:: bash

   mkdir -p $HOME/npu-work && cd $HOME/npu-work
   VER=2.42.0.251225
   wget https://softwarecenter.qualcomm.com/api/download/software/sdks/Qualcomm_AI_Runtime_Community/All/$VER/v$VER.zip
   unzip v$VER.zip        # creates qairt/2.42.0.251225/

3.2 Copy the runtime from host to board
---------------------------------------

Run on the host. Replace ``user@board`` with your login.

.. code-block:: bash

   cd $HOME/npu-work
   rsync -aR \
     qairt/2.42.0.251225/bin/aarch64-oe-linux-gcc11.2 \
     qairt/2.42.0.251225/lib/aarch64-oe-linux-gcc11.2 \
     qairt/2.42.0.251225/lib/hexagon-v68 \
     user@board:npu-work/

This keeps the same directory layout, so the variables below work unchanged.


4. Environment variables (on the board)
=======================================

4.1 bash
--------

.. code-block:: bash

   SDK=$HOME/npu-work/qairt/2.42.0.251225
   ARCH=aarch64-oe-linux-gcc11.2
   export LD_LIBRARY_PATH=$SDK/lib/$ARCH
   export ADSP_LIBRARY_PATH="$SDK/lib/hexagon-v68/unsigned;/usr/lib/rfsa/adsp"
   sudo cp "$SDK/lib/hexagon-v68/unsigned/libQnnHtpV68Skel.so" /usr/lib/rfsa/adsp/

4.2 What each one does
----------------------

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Variable
     - Meaning
   * - ``SDK``
     - Shortcut to the SDK root. Local to this guide.
   * - ``ARCH``
     - Selects the target build of binaries and libraries.
   * - ``LD_LIBRARY_PATH``
     - Where the Linux loader finds the CPU-side QNN and Genie libraries.
   * - ``ADSP_LIBRARY_PATH``
     - Where the **DSP** side finds its libraries (the skel).

On an x86_64 host, use ``source $SDK/bin/envsetup.sh`` instead. It sets
``QAIRT_SDK_ROOT``, ``PATH``, ``LD_LIBRARY_PATH`` and ``PYTHONPATH`` for the
current terminal.


5. Check FastRPC and the DSP
============================

FastRPC is how a Linux process calls code on the compute DSP (cDSP), which hosts
the NPU. Check these in order, from the kernel upwards.

5.1 cDSP is running
-------------------

.. code-block:: bash

   for r in /sys/class/remoteproc/remoteproc*; do
     echo "$r: $(cat $r/name) $(cat $r/state) $(cat $r/firmware)"
   done

**Expected:** the cDSP entry shows ``running``.

5.2 Device nodes exist
----------------------

.. code-block:: bash

   ls -l /dev/fastrpc-*

**Expected:** ``/dev/fastrpc-cdsp`` is present and your user can open it.

5.3 DSP files are in place
--------------------------

DSP firmware on this board comes from the ``firmware-qcom-dsp`` package
(qcm6490). ``/usr/lib/rfsa/adsp/cdsp`` is linked to the RB3gen2 cdsp folder.

.. code-block:: bash

   ls -l /usr/lib/rfsa/adsp/ /usr/lib/rfsa/adsp/cdsp
   find -L /usr/lib/rfsa -name 'fastrpc_shell*'
   ls $SDK/lib/hexagon-v68/unsigned/libQnnHtpV68Skel.so

References
==========

* `Qualcomm: QNN Linux setup <https://docs.qualcomm.com/bundle/publicresource/topics/80-63442-10/linux_setup.html>`_
