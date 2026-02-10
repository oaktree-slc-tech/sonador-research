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

#### Notebook Media
Notebooks and pages within the repository should reference datasets and images via URL. This allows for notebook text to be displayed in web previews (embedded images cannot be parsed by the preview system utilized by GitLab and GitHub) and for the notebook content to be scraped by search engines and chatbots.

**IMPORTANT**: images from the [Sonador open source project](https://sonador.oak-tree.tech), [Sonador AI](https://eu.sonador.ai), or [Oak-Tree Technologies)[https://www.oak-tree.tech] should be referenced via their [Acorn](https://www.oak-tree.tech) API endpoint. These URLs will have the form: `https://www.oak-tree.tech/content/api/images/{ image-uid }/large`. _The image UID will be a integer value._ Examples:

* Sonador Worklist Brower: `https://www.oak-tree.tech/content/api/images/1174/large`
* Airflow UI: `https://www.oak-tree.tech/api/images/1163/large`


## Notebook Configuration
The Jupyter notebooks in this repository serve as both tutorials and technical references for interacting with Sonador's core components. They demonstrate how to connect to the platform, retrieve imaging data, and integrate Sonador's capabilities with external tools such as AI models, structured reporting, and DICOM segmentation workflows.

To maintain consistency across examples, the notebooks follow a structured approach for handling connection parameters, authentication credentials, and software dependencies. This ensures that users can easily configure their environment and reproduce the demonstrated workflows.

#### Credentials
Sonador provides [end-to-end security](https://code.oak-tree.tech/oak-tree/medical-imaging/imaging-development-env/-/wikis/security.index) for managing medical data. This includes the ability to [manage users and groups](https://www.oak-tree.tech/blog/sonador-security-auth), [credentials](https://code.oak-tree.tech/oak-tree/medical-imaging/imaging-development-env/-/wikis/dev.credential-management), and [resources](https://code.oak-tree.tech/oak-tree/medical-imaging/imaging-development-env/-/wikis/security.authorization). The notebooks in this repository use "configuration" or "environment" files to manage their credentials. These are `yaml` documents which include URLs, authorization tokens, and other settings required to interface with Sonador's systems.

A [sample configuration file](https://code.oak-tree.tech/oak-tree/medical-imaging/sonador-examples/-/blob/master/resources/sonador-dev.yaml?ref_type=heads) can be found in the `resources` of this repository, which contains a configuration compatible with the [Sonador Development Environment](https://code.oak-tree.tech/oak-tree/medical-imaging/imaging-development-env). Most notebooks in this repository contain a section which loads, validates, and displays the connection parameters which will be used by the code in the notebook.

Configuration parameters commonly used by Sonador example notebooks:

* Sonador
  - `SONADOR_URL` (str): full connection URL for the Sonador instance (including scheme and port) to be used by the notebook.
  - `SONADOR_APITOKEN` (str): API token to be used by the Sonador connection.
  - `SONADOR_IMAGESERVER` (str): imaging server (Orthanc instance) which will be used throughout the notebook. _Most notebooks in this repository interact with only a single image server._
  - `SONADOR_INTERNALDNS` (bool): toggles whether Sonador's "public" or "private" networking configuration should be used for configuration. _Sonador is designed to run within Kubernetes and similar cluster computing systems where there may be an "external" and "internal" networking configuration. This setting determines which URL structure and ports are used when building API URLs and is used as part of Sonador's internal service discovery mechanisms._
* Object Storage
  - `OBJECTS_ENDPOINT`: connection URL for the object storage
  - `OBJECTS_ACCESSID`: access ID of the object storage
  - `OBJECTS_SECRET`: secret key for the object storage
* [Airflow](https://airflow.apache.org/)
  - `AIRFLOW_URL`: connection URL for the Airflow instance
  - `SONADOR_SERVICE_CLIENT_ID`: Sonador data service ID used by Airflow for verifying user identity
* [MLFlow](https://mlflow.org/)
  - `MLFLOW_TRACKING_SERVER`: connection for MLFlow server
  - `MLFLOW_EXPERIMENT_ID`: MLflow experiment used to persist models

#### Dependencies
The notebooks in this repository demonstrate many of the advanced features of the platform and are an important reference that combine documentation with implementation. For that reason, there are differences in the libraries and versions used by the various notebooks.

Because of this, there is not a global `requirements.txt` describing the dependencies of the environment. Rather, at the top of every notebook there is a "Environment and Dependencies" section which describes what libraries and components are required to execute the code within the notebook along with links to where pre-built packages can be downloaded. There will also be a `!pip install` magic cell which can be used to retrieve and download packages to JupyterLab user package repository.

Example `!pip install` magic:

```text
# Install package versions requred for the notebook. Should only be run if the 
# the dependencies are not already present.
!pip install --extra-index-url https://code.oak-tree.tech/api/v4/projects/335/packages/pypi/simple \
    "sonador>=0.4.0b5" "sonador3d>=0.3.0a1" "sonadoretl" "sonador-jupyter" "pyvista>=0.44.2"
```


## Technical Reference Folder
The `technical-reference` folder of the repository includes documentation for the Sonador project describing advanced use-cases. The notebooks it includes describe the internal functionality of Sonador and its integrations, the architectural patterns used within the platform, and the implementation details of how Sonador implement's DICOM. It is an essential systems engineering resource for users who are seeking to understand how Sonador's internals work and how they can be extended.
