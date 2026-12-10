===================================
Running ViT on the NPU with LiteRT
===================================

This guide classifies an image with a Vision Transformer (ViT) on the Axon Mini
(QCS6490), first on the CPU and then on the NPU.

.. contents:: Contents
   :depth: 2
   :local:


The basics
==========

**Image classification** takes a picture and returns the most likely labels for
it. **ViT** is a model that does this with a transformer: it cuts the image into
small patches and processes them much like an LLM processes words.

**Quantization** stores a model's numbers as small integers instead of floating
point. The model used here is ``w8a8``: 8-bit weights and 8-bit activations.

Tools and files
---------------

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Name
     - What it is
   * - LiteRT
     - Google's on-device runtime, formerly TensorFlow Lite.
   * - ``ai-edge-litert``
     - The Python package for LiteRT.
   * - ``.tflite``
     - The model file format that LiteRT runs.
   * - Delegate
     - A plug-in that lets LiteRT hand work to other hardware.
   * - ``libQnnTFLiteDelegate.so``
     - Qualcomm's delegate from QAIRT. With ``backend_type: htp`` it uses the
       NPU.

Operations that the delegate cannot place on the NPU run on the CPU instead.


Before you start
================

Install QAIRT and run the NPU checks in :doc:`qairt-sdk-installation`.


Step 1: Create the Python environment
=====================================

.. code-block:: bash

   mkdir -p ~/npu-work/litert-demo
   cd ~/npu-work/litert-demo

   python3 -m venv lite-venv
   source lite-venv/bin/activate
   pip3 install ai-edge-litert==2.4.1 numpy==2.4.4 pillow==13.0.0

These versions are for Python 3.13.

Step 2: Create the environment script
=====================================

Save this as ``~/npu-work/env.sh``:

.. code-block:: bash

   source $HOME/npu-work/litert-demo/lite-venv/bin/activate

   SDK=$HOME/npu-work/qairt/2.42.0.251225
   ARCH=aarch64-oe-linux-gcc11.2
   export LD_LIBRARY_PATH=$SDK/lib/$ARCH
   export ADSP_LIBRARY_PATH="$SDK/lib/hexagon-v68/unsigned;/usr/lib/rfsa/adsp"

Load it in every new terminal. Use ``source`` so that the settings stay in your
current shell:

.. code-block:: bash

   source ~/npu-work/env.sh


Step 3: Create the inference script
===================================

Save this as ``~/npu-work/litert-demo/inference_vit.py``. On the first run it
downloads the model, the labels and a test image.

.. code-block:: python

   import numpy as np, os, time, sys, urllib.request
   from ai_edge_litert.interpreter import Interpreter, load_delegate
   from PIL import Image

   use_npu = len(sys.argv) >= 2 and sys.argv[1] == '--use-npu'

   def download_file_if_not_exists(path, url):
       if not os.path.exists(path):
           os.makedirs(os.path.dirname(path), exist_ok=True)
           print(f"Downloading {path} from {url}...")
           urllib.request.urlretrieve(url, path)
       return path

   BASE = 'https://cdn.edgeimpulse.com/qc-ai-docs'
   MODEL_PATH = download_file_if_not_exists('models/vit-vit-w8a8.tflite', f'{BASE}/models/vit-vit-w8a8.tflite')
   LABELS_PATH = download_file_if_not_exists('models/vit-vit-labels.txt', f'{BASE}/models/vit-vit-labels.txt')
   IMAGE_PATH = download_file_if_not_exists('images/boa-constrictor.jpg', f'{BASE}/examples/boa-constrictor.jpg')

   with open(LABELS_PATH, 'r') as f:
       labels = [line for line in f.read().splitlines() if line.strip()]

   # Use the HTP (NPU) backend of the QNN delegate when --use-npu is passed
   experimental_delegates = []
   if use_npu:
       experimental_delegates = [load_delegate("libQnnTFLiteDelegate.so", options={"backend_type": "htp"})]

   interpreter = Interpreter(model_path=MODEL_PATH, experimental_delegates=experimental_delegates)
   interpreter.allocate_tensors()

   input_details = interpreter.get_input_details()
   output_details = interpreter.get_output_details()

   def load_image(path, input_shape):
       # Expected input shape: [1, height, width, channels]
       _, height, width, channels = input_shape

       img = Image.open(path).convert("RGB").resize((width, height))
       # This model expects values scaled to 0..1. Other models may differ.
       img_np = np.expand_dims(np.array(img, dtype=np.float32) / 255, axis=0)

       dtype = input_details[0]['dtype']
       scale, zero_point = input_details[0]['quantization']

       if dtype == np.float32:
           return img_np
       if dtype in (np.uint8, np.int8):
           info = np.iinfo(dtype)
           q = np.round(img_np / scale + zero_point)
           return np.clip(q, info.min, info.max).astype(dtype)
       raise Exception('Unexpected dtype: ' + str(dtype))

   input_data = load_image(IMAGE_PATH, input_details[0]['shape'])
   interpreter.set_tensor(input_details[0]['index'], input_data)

   # One warm-up run, then time 10 runs
   interpreter.invoke()
   start = time.perf_counter()
   for _ in range(10):
       interpreter.invoke()
   end = time.perf_counter()

   q_output = interpreter.get_tensor(output_details[0]['index'])
   scale, zero_point = output_details[0]['quantization']
   f_output = (q_output.astype(np.float32) - zero_point) * scale

   # The model has no Softmax layer at the end, so apply it here
   def softmax(x):
       e_x = np.exp(x - np.max(x))
       return e_x / np.sum(e_x)

   scores = softmax(f_output[0])
   print("\nTop-5 predictions:")
   for i in scores.argsort()[-5:][::-1]:
       print(f"Class {labels[i]}: score={scores[i]}")

   print(f'\nInference took (on average): {((end - start) * 1000) / 10:.4g}ms. per image')


Step 4: Run it
==============

.. code-block:: bash

   source ~/npu-work/env.sh
   cd ~/npu-work/litert-demo

   python3 inference_vit.py              # CPU
   python3 inference_vit.py --use-npu    # NPU


Results
=======

* On the Axon Mini, the NPU run ranked **boa constrictor** first (score 0.397) and averaged about **120.8 ms** per image.
* For comparison, the reference guide reports about 391 ms on CPU (score 0.479) and 133 ms on NPU (score 0.397).


Notes
=====

* On QCS6490, use ``uint8`` or ``int8`` quantized models for the NPU.
* With ``--use-npu`` you may see many ``SocModel doesn't support FP16`` messages.
  The run still completes: the affected operations stay on the CPU, so the model
  is only partly accelerated.
* ``libQnnTFLiteDelegate.so`` is found through ``LD_LIBRARY_PATH``. If it fails
  to load, source ``env.sh`` again.


Reference
=========

* `LiteRT guide (qc-ai-test) <https://qc-ai-test.gitbook.io/qc-ai-test-docs/running-building-ai-models/lite-rt>`_
