====================================
Running LLM's using Genie on the NPU
====================================

This guide runs a small chat model, Qwen2.5-0.5B-Instruct, on the NPU of the
Axon Mini (QCS6490) using Qualcomm Genie.

.. contents:: Contents
   :depth: 2
   :local:


The basics
==========

The NPU cannot run a model straight from its original PyTorch files. The model
is first converted and compiled for a specific chip. This guide downloads a
package that is already compiled for QCS6490, so there is nothing to convert.

Tools and files
---------------

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Name
     - What it is
   * - QAIRT
     - Qualcomm AI Runtime SDK. Provides the libraries that drive the NPU.
   * - Genie
     - The part of QAIRT that runs LLMs: tokenizing, generating and decoding.
   * - ``genie-t2t-run``
     - Command-line tool for Genie. "t2t" means text to text.
   * - ``*.serialized.bin``
     - The compiled model (weights and graph), ready for the NPU.
   * - ``tokenizer.json``
     - Converts text to tokens and tokens back to text.
   * - ``qwen2.5-0.5b-instruct-htp.json``
     - Genie configuration: which files to load and how to run them.

Step 1: Set up the runtime
==========================

Use **one** of these options.

Option A: QAIRT 2.42 (installed earlier)
----------------------------------------

If you followed :doc:`qairt-sdk-installation`, set the variables in your
current shell and add the tools to ``PATH``:

.. code-block:: bash

   SDK=$HOME/npu-work/qairt/2.42.0.251225
   ARCH=aarch64-oe-linux-gcc11.2
   export LD_LIBRARY_PATH=$SDK/lib/$ARCH
   export ADSP_LIBRARY_PATH="$SDK/lib/hexagon-v68/unsigned;/usr/lib/rfsa/adsp"
   export PATH=$SDK/bin/$ARCH:$PATH

Option B: Install script
------------------------

.. code-block:: bash

   wget -qO- https://cdn.edgeimpulse.com/qc-ai-docs/device-setup/install_ai_runtime_sdk.sh | bash
   source ~/.bash_profile

The script installs a second copy of the SDK under ``~/qairt/<version>/``. It
picks the version from the ``libqnn1`` apt package, so it needs the Qualcomm
QNN and SNPE apt packages to be installed already.

.. warning::

   The script also creates links in ``/usr/lib`` and ``/usr/include``. Do not
   mix its libraries with the ones from option A. Use a new shell if you switch.


Step 2: Download the model
==========================

.. code-block:: bash

   wget -O qnn229_qcs6490_cl4096.zip https://cdn.edgeimpulse.com/qc-ai-docs/models/qwen2.5_0.5b_instruct_aplux_qnn229_qcs6490_cl4096.zip

   mkdir -p ~/genie-models/
   unzip -d ~/genie-models/qwen2.5-0.5b-instruct/ qnn229_qcs6490_cl4096.zip
   rm qnn229_qcs6490_cl4096.zip


Step 3: Run the model
=====================

Run from inside the model folder, because the configuration file refers to the
other files by relative path.

.. code-block:: bash

   cd ~/genie-models/qwen2.5-0.5b-instruct/

   genie-t2t-run -c ./qwen2.5-0.5b-instruct-htp.json -p '<|im_start|>system
   You are Qwen, created by Alibaba Cloud. You are a helpful assistant that responds in English.<|im_end|>
   <|im_start|>user
   What is the capital of the India?<|im_end|>
   <|im_start|>assistant
   '

* ``-c`` is the Genie configuration file.
* ``-p`` is the prompt.

Expected output (the version number depends on your SDK)::

   [BEGIN]:
   The capital of the India is New Delhi.[END]


The prompt format
-----------------

``genie-t2t-run`` sends your text to the model as it is, so you write Qwen's chat
template yourself:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Marker
     - Meaning
   * - ``<|im_start|>system``
     - Instructions about how the model should behave
   * - ``<|im_start|>user``
     - Your question
   * - ``<|im_start|>assistant``
     - Where the model starts writing its reply
   * - ``<|im_end|>``
     - End of a message

To ask something else, change only the line under ``user``.


If it does not run
==================

* ``genie-t2t-run: command not found``: ``PATH`` is not set (step 1).
* FastRPC or skel errors such as ``0x80000600`` or ``0x80000406``: see the
  checks in :doc:`qairt-sdk-installation`.


Reference
=========

* `Genie guide (qc-ai-test) <https://qc-ai-test.gitbook.io/qc-ai-test-docs/running-building-ai-models/genie#running-qwen2.5-0.5b-instruct>`_
