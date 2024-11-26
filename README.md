# Sonador Examples
[Sonador](https://sonador.oak-tree.tech) is an open-source cloud platform for medical imaging visualization and research. It helps researchers and developers solve clinical and scientific challenges by providing tools to create real-time, secure, and scalable solutions.

<img alt="Sonador is an open source platform for medical data and research. It provides a medical imaging database, integration with artificial intelligence, image and 3D visualization, and integrations to enable data exchange" src="https://code.oak-tree.tech/oak-tree/medical-imaging/imaging-development-env/-/wikis/uploads/img/sonador.capabilities.svg" width="100%" />

This respository contains tutorials and reference documents (in the form of [JupyterLab](https://www.oak-tree.tech/blog/first-steps-jupyter) notebooks) which describe how Sonador's client libaries work and provides examples of how to work with data stored in Orthanc.


## Notebooks
* Getting started
  - [Working with Imaging Meta and Pixel Data](https://code.oak-tree.tech/oak-tree/medical-imaging/sonador-examples/-/blob/master/sonador-client01.image-io.ipynb?ref_type=heads). Demonstrates how to get started with Sonador, how to load credentials and retrieve server references, and work with resources stored within Orthanc.
  - [DICOM-SR: Encoding Structured Data](https://code.oak-tree.tech/oak-tree/medical-imaging/sonador-examples/-/blob/master/sonador-client02.dicom-sr.ipynb?ref_type=heads). Provides background information about structured reporting (SR) documents and how to work with then from within Sonador.
  - [Building AI Applications with Sonador](https://code.oak-tree.tech/oak-tree/medical-imaging/sonador-examples/-/blob/master/sonador-client03.ai-lung.ipynb?ref_type=heads). Shows how data from Sonador/Orthanc can be transformed into formats which can be consumed by AI tools such as [`lungmask`](https://pypi.org/project/lungmask).
  - [Working with DICOM-SEG in Sonador](https://code.oak-tree.tech/oak-tree/medical-imaging/sonador-examples/-/blob/master/sonador-client04.api.dicom-seg.ipynb?ref_type=heads). Shows how to take output from external tools such as [`lungmask`](https://pypi.org/project/lungmask), encode to DICOM-SEG using the `highdicom` library, and upload to Sonador/Orthanc.

## Technical Reference
The `technical-reference` folder of the repository includes documentation for the Sonador project describing advanced use-cases.