CyberRangeCZ Platform has been designed as a web application that uses the microservice architecture style. The concept of microservices consists in the separation of individual logical units into separate parts, which provide certain specific functionality. The architecture of the CyberRangeCZ Platform is displayed in the picture below.


![Microservices architecture](/img/installation-guide/microservices.svg){: .center style="max-height: 800px;"}

## Kubernetes Cluster node
Kubernetes Cluster node is running all essential services.

### User And Group Service
Provides functionality to manage users, groups, roles in the CyberRangeCZ Platform and allows registration of other microservices with specific roles. An administrator manages those entities. Administrators can manipulate users (add/remove them to/from created groups) and groups (create or remove them, assign/unassign roles to/from groups) and register new external microservices.

### Training Service
It is used to create, manage, and perform **linear** cybersecurity trainings in the form of multi-level trainings featuring the sandboxes. Sandboxes are created by [Sandbox Service](#sandbox-service) via cloud service, and they are accessible using Guacamole console or using SSH. Besides that, all events during the training (training started, solution taken, entered commands in the command line of VMs, etc.) are recorded and stored in the OpenSearch database. These data are then used to visualize the progress of one particular trainee or all trainees.

### Answers Storage
Stores unique answers for each sandbox under the specific identifier. Answers are generated during the allocation of the sandbox, and then they are requested by [Training Service](#training-service) when evaluating a submitted answer of the trainee for a particular level.

### Sandbox Service
Provides functionality to manage the lifecycle of sandboxes in the CyberRangeCZ Platform. It includes managing sandbox definitions, creating sandboxes, their removal, configuration, networking inside of sandboxes, or user configuration of machines. Description of sandbox topology can be found in section [Sandboxes](../user-guide-advanced/sandboxes/topology-definition.md). Besides the service itself, it runs workers for the OpenStack, Ansible, and default job queues, and the [maintenance jobs](installation-guide-overview.md#sandbox-maintenance-jobs) as Kubernetes CronJobs. Ansible stages run in containers of the `crczp-ansible-runner` image.

### Guacamole Service
Provides authenticated connections to the [Apache Guacamole](../user-guide-advanced/sandboxes/sandbox-access.md#apache-guacamole) daemon (guacd), which gives web-based remote access to the machines of sandboxes.

### OIDC Provider
Service is realized by Keycloak 26 with OpenID Connect (see [Setting up OIDC Provider](setting-up-oidc-provider.md)), which is used to authenticate the users logged into the CyberRangeCZ Platform and obtain basic profile information about the end-user in an interoperable and REST-like manner. It provides a secure authentication mechanism for microservices and the protection of their APIs.

### Mitre Technique Service
Provides a visualization of [MITRE ATT&CK matrix](https://attack.mitre.org/), extended by additional information about which training definitions focus on specific tactics. Two versions of this matrix can be requested. The first version has all training definitions, and the second version has definitions that a particular player has played. The matrix data come from the MITRE TAXII server and are cached in Redis. Without them, the service uses the data bundled in its image.

### Angular Frontend
User-friendly graphical user interface implemented using the Angular framework. Provides access to individual microservices and their selected functionalities via a web browser.

## Third-Party Components

The following third-party components run in the Kubernetes cluster next to the platform services.

* **PostgreSQL**: the databases of the platform services and Keycloak, managed by the CloudNativePG operator.
* **Redis**: the cache and the job queues of Sandbox Service, and the cache of Mitre Technique Service.
* **OpenSearch**: stores the training events and the commands from sandboxes.
* **Logstash and syslog-ng**: receive the logs from sandboxes and the training events and send them to OpenSearch.
* **Guacamole daemon (guacd)**: the remote desktop gateway used by [Guacamole Service](#guacamole-service).
* **Keycloak operators**: the official Keycloak operator runs Keycloak, and the Hostzero Keycloak operator manages its realm, clients, and users.
* **NetBird** (optional): the VPN access to sandboxes, deployed when it is configured (see [NetBird VPN](installation-guide-overview.md#netbird-vpn)).

### Cloud Service
External service serves as a provider of compute, storage, and networking resources. Currently, the CyberRangeCZ Platform supports the OpenStack and AWS cloud services.

!!! note
    The part of the CyberRangeCZ Platform which is responsible for catching, processing, and storing events from training microservice or commands from VMs of sandboxes is not displayed in the picture. Architecture of this part of the platform is described in section [Logging](../extras/logging/architecture.md).
