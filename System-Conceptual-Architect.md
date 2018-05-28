
[![Annotation Platform Conceptual Architect - Block Diagram](https://github.com/KietNhiTran/AnnotationPlatform/blob/master/Documentation/images/Annotation_System.jpg)](https://github.com/KietNhiTran/AnnotationPlatform/blob/master/Documentation/images/Annotation_System.jpg)

The system consists of front end components and serveral busines logic services (or components) which are in reality implemented as micro-services in cloud deployment model (Microsoft Asuze). Except the front end component, these services have it own functionality and storage.

In general, these services are independent and they communicates with each other mainly via a message queue (**communication queue**). Except the front end components, they communicate with backend business logic service via routed HTTPs REST call.

Below is high level description for each services. It is presented based on the flow of the data. First described component is where the data is collected ==> then data is preprocessed ==> stored ==> then annotation workflow assignment is generated ==> data is annotated by worker ==> finally, annotated data is validated by development team ==> then consumsed by data science researcher.

### Hoover
This is a data collector service which scans video / audio data from **Evidence.com** periodically. The schedule is configurable. 

The collected data is stored as binary (blob) format in **Microsoft Asure blob storage**. Each video is stored as an **asset** and download-able **blob content** file. Once the asset is stored, new preprocessing item is put in communication queue for preprocessing. 

### Preprocessing
This service preprocesses the collected data (currently from **Hoover**). The process gets triggerred by new arrived asset raised in **preprocessing queue** queue (ActiveMQ). 

Preprocessing activites include:
* Extract frame for annotating from video.
* Automatically roughtly classifying extracted frame into activities (**Hit**) of a correspondent type (**HitType**)
* Automatically reducing duplicated, similar video frame to minimize required annotating effort.
* For each recognized "activity" (**Hit**), required annotation **assignment**(s) are generated.

### Annotation service
This is the backend service of annotation UI (**Cyclops**). It provides :
* Annotation **Assignment** loading and assigning to log-in **worker**.
* **Annotation** result storing and **maturity** checking firing.
* annotation **assignment** extending (adding more) in case the annotation for certains asset is not matured. The maturity of annotation of an asset is checking by **Maturity** service. This extending process is triggerred when it is requested by **Maturity** checking service via **"maturity queue"**.

### Maturity service
The service is mainly:
* checking the maturity (or completion) of annotation for an asset based on **certain logic**. The service is triggerred by **Annotation Service** via **"maturity queue"** whenever a new annotation result is stored. 
* storing matured **annotation** when maturity check returns "mature" status.
* triggering annotation assignment extending to annotation service via HTTP REST call whenever maturity checking returns "not-matured" for an asset.

### Cyclops
This is a front-ui of annotation platform. It's functionality is (but not restricted to):
* UI for worker to annotate the **asset**.
* Access point to annotation **assigment** for login worker and annotation mainipulting service. 

All the authentication is using "cloud platform" built-in user adminstration and authentication service.

### Atlas
This is a internal application for auditing the annotation result from the **worker**(s).

Next: [Understanding the dynamic aspect of the system and how it behaves](https://github.com/KietNhiTran/AnnotationPlatform/wiki/System-dynamic-behaviors)
