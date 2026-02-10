# Sonador Technical Reference
This folder provides documentation, use-cases, and design documentation for the Sonador project. The notebooks describe internal functionality, how Sonador implements the DICOM/FHIR standards, and architectural patterns used within the platform. It is an essential systems engineering resource for users who are seeking to understand how Sonador's internals work and how they can be extended.

Subfolders:

* `dcm`: provides details about DICOM encoding, [`highdicom`](https://github.com/ImagingDataCommons/highdicom) integration and interoperability with OHIF, and how [Sonador/IO](https://sonador.oak-tree.tech/io) data models integrate with [`pydicom`](https://pydicom.github.io/) `DataSets`
* `internal`: describes how the [Sonador IO Client](https://code.oak-tree.tech/oak-tree/medical-imaging/sonador-client) is implemented inside of the [Orthanc Sonador Cloud Plugin](https://code.oak-tree.tech/oak-tree/medical-imaging/orthanc-sonador).
* `acl`: specifies how user authentication, authorization, and access control are implemented within the Sonador platform