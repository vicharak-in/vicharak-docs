=====================================
Running Samples with QAI AppBuilder
=====================================

This guide builds QAI AppBuilder against QAIRT 2.42 and runs two vision models
on the NPU of the Axon Mini (QCS6490): GoogLeNet and YOLOv8.

.. contents:: Contents
   :depth: 2
   :local:


The basics
==========

**QAI AppBuilder** is Qualcomm's open-source wrapper around the QAIRT runtime.
It lets you load a compiled model and run it from a few lines of Python (or
C++). Its repository also has ready-made sample applications.

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Name
     - What it is
   * - ``qai_appbuilder``
     - The Python package built in this guide.
   * - AI Hub
     - Qualcomm's model library. The samples download their models from it.
   * - GoogLeNet
     - Image classification: *what* is in the picture.
   * - YOLOv8
     - Object detection: *what* is in the picture and *where*.

We build from source so that the package uses the same QAIRT version (2.42) as
the rest of this guide.


Before you start
================

Install QAIRT and run the NPU checks in :doc:`qairt-sdk-installation`. Use a new
terminal, so that settings from other demos are not carried over.


Step 1: Get the source
======================

.. code-block:: bash

   cd ~/npu-work
   git clone https://github.com/qualcomm/qai-appbuilder.git
   cd qai-appbuilder
   git submodule update --init


Step 2: Create the Python environment
=====================================

.. code-block:: bash

   sudo apt update
   sudo apt install -y python3-venv python3-dev cmake build-essential

   python3 -m venv ~/npu-work/qai-venv
   source ~/npu-work/qai-venv/bin/activate

   pip3 install wheel==0.45.1 setuptools==80.9.0 pybind11==2.13.6 build==1.4.0


Step 3: Build and install the package
=====================================

.. code-block:: bash

   export QNN_SDK_ROOT=$HOME/npu-work/qairt/2.42.0.251225
   export QAI_TOOLCHAINS=aarch64-oe-linux-gcc11.2

   python3 -m build -w
   pip3 install dist/qai_appbuilder-*.whl

The build takes a few minutes and creates a file such as
``dist/qai_appbuilder-2.42.0-cp313-cp313-linux_aarch64.whl``. The version comes
from the SDK folder name, and ``cp313`` means Python 3.13.

The package includes the QNN libraries it needs, including the v68 DSP
libraries for this chip.

Check the installation:

.. code-block:: bash

   python3 -c "import qai_appbuilder; print(qai_appbuilder.__file__)"


Step 4: Install the sample dependencies
=======================================

.. code-block:: bash

   pip3 install torch torchvision --index-url https://download.pytorch.org/whl/cpu
   pip3 install numpy pillow opencv-python requests tqdm qai-hub

The first command installs the CPU build of PyTorch. The samples use it only to
prepare inputs and process outputs; the model itself runs on the NPU.


Step 5: Run the samples
=======================

In every new terminal, set this up first:

.. code-block:: bash

   export ADSP_LIBRARY_PATH=$(python3 -c "import os, qai_appbuilder; print(os.path.join(os.path.dirname(qai_appbuilder.__file__), 'libs'))")
   cd ~/npu-work/qai-appbuilder/samples

``ADSP_LIBRARY_PATH`` tells the DSP to use the libraries inside the package.

List the samples:

.. code-block:: bash

   python3 run_inference.py --list

.. important::

   Always pass ``--chipset 6490``. The list shows samples for several platforms,
   and not all of them have a model for QCS6490.

GoogLeNet (classification)
--------------------------

.. code-block:: bash

   python3 models/computer_vision/image_classification/googlenet/python/googlenet.py --chipset 6490

It downloads the model and a picture of a dog, then prints the top five labels.

Other models for QCS6490
------------------------

From the list above, these also have a QCS6490 model: ``inception_v3``,
``quicksrnetmedium``, ``real_esrgan_general_x4v3`` and ``real_esrgan_x4plus``.
They have not been tested on this board.


Reference
=========

* `QAI AppBuilder repository <https://github.com/qualcomm/qai-appbuilder>`_
* `Build instructions (BUILD.md) <https://github.com/qualcomm/qai-appbuilder/blob/main/BUILD.md>`_
