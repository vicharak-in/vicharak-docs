NPU Guide
=========

The Axon Mini's QCS6490 includes a **Neural Processing Unit (NPU)**, which
Qualcomm calls the **Hexagon Tensor Processor (HTP)**. It is hardware built for
the math inside neural networks, so AI models can run on it instead of loading
the CPU. Qualcomm rates the chip's AI performance at up to 12 TOPS (trillion
operations per second).
 
.. image:: /_static/images/qcs6490-axon-mini/hexagon-npu.jpg
   :alt: Hexagon NPU highlighted in a Qualcomm chip diagram
   :align: center
   :width: 70%
 
Start with the SDK setup, then try any of the demos.

.. toctree::
   :maxdepth: 1

   qairt-sdk-installation
   run-llm-using-genie
   run-litert-models
   qai-appbuilder
   gpu-npu-usage-monitoring
