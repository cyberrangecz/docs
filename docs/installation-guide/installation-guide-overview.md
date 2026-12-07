# Overview

!!! note
    If you want to deploy CyberRangeCZ Platform as a proof of concept to verify its usability for your project or create Training definitions for CyberRangeCZ Platform, consider using [CRCZP lite](https://github.com/cyberrangecz/devops-crczp-lite) deployment tool for easy zero-configuration deployment. CRCZP lite installs devops-tf-deployment v3.0.0, which deploys release v2026.12.

This guide contains the steps that are needed to prepare the CyberRangeCZ Platform for cyber exercises and the creation of emulated virtual environments.

Before the deployment, check the [OpenStack Requirements](openstack-requirements.md) section, which describes the requirements for the OpenStack cloud platform to be supported by CyberRangeCZ Platform.

If you meet the OpenStack Requirements follow with setting up the [Deployment Environment](https://github.com/cyberrangecz/devops-tf-deployment?tab=readme-ov-file#preparing-the-deployment-environment).

The deployment process is divided into 2 major sections:

* [Deployment of OpenStack base resources](https://github.com/cyberrangecz/devops-tf-deployment/blob/master/BASE.md) contains steps that will help you to create all the necessary objects within the OpenStack cloud platform for the CyberRangeCZ Platform to run. It deploys these resources:
    * **Kubernetes Cluster node**: The server running Kubernetes Controller & Worker services hosting the Head services.
    * **Proxy Jump**: The server used only for SSH access to all sandboxes.
    * **Base Network**: The network where both servers and all sandboxes are connected.
    * **Security Groups**: The firewall rules for all CyberRangeCZ Platform instances.
    * **CyberRangeCZ Platform Images**: The OpenStack images necessary for CyberRangeCZ Platform to work.
    * Optionally **Flavors**:  The OpenStack flavors necessary for CyberRangeCZ Platform to work. Only for OpenStack deployments with administrator credentials.

    ![Diagram of base infrastructure](/img/installation-guide/base-infrastructure.svg){: .center style="height: 500px;"}

* [Deployment of Helm application](https://github.com/cyberrangecz/devops-tf-deployment/blob/master/HELM.md) contains steps that will help you create configuration files and deploy CyberRangeCZ Platform with Helm to the Kubernetes Cluster node in the OpenStack cloud platform.

## Upgrading to v2026.12

Release v2026.12 is the Helm chart `crczp-head` 6.0.0, deployed by [devops-tf-deployment v3.0.0](https://github.com/cyberrangecz/devops-tf-deployment/tree/v3.0.0). This section describes the upgrade from v2026.08 (Helm chart 3.x to 5.x). The operator details are in the [Upgrade section of HELM.md](https://github.com/cyberrangecz/devops-tf-deployment/blob/v3.0.0/HELM.md#upgrade), which this section links to instead of repeating.

### Component Versions

| Component                       | Version | Note                                                                                  |
|---------------------------------|---------|---------------------------------------------------------------------------------------|
| crczp-head (Helm chart)         | 6.0.0   | `appVersion` v2026.12                                                                 |
| frontend                        | v3.12.1 |                                                                                       |
| training-service                | v3.3.0  | irreversible database migrations, see the upgrade steps                               |
| user-and-group-service          | v2.1.1  |                                                                                       |
| answers-storage-service         | v2.0.1  |                                                                                       |
| guacamole-service               | v2.1.1  |                                                                                       |
| mitre-technique-service         | v2.1.1  | works without the MITRE TAXII server and Redis, from the data bundled in the image   |
| sandbox-service                 | v4.5.0  | image `ghcr.io/cyberrangecz/backend-sandbox-platform/sandbox-service`                 |
| crczp-ansible-runner            | 1.3.0   |                                                                                       |
| ansible-stage-one               | v2.3.0  |                                                                                       |
| Keycloak                        | 26.8.0  | official Keycloak operator Helm chart                                                 |
| Hostzero Keycloak operator      | 0.13.1  | manages the realm, clients, and users                                                 |
| tf-module-helm                  | v3.1.0  | `head_version` default `6.0.0`, rejects head charts older than 5.0.0                  |
| tf-module-netbird               | v2.2.1  | deployed only when `netbird_domain` is set                                            |
| tf-module-monitoring            | v1.3.0  |                                                                                       |
| tf-module-openstack-base        | v1.3.0  |                                                                                       |
| devops-tf-deployment            | v3.0.0  | pins the modules above                                                                |

### Upgrade Steps

The steps assume a deployment made with devops-tf-deployment. Do them in this order, and upgrade all services together, because the frontend and the training-service API changed in step.

1. **Back up the PostgreSQL databases.** The migrations of training-service v3 delete data (the per-level attachments, which are not copied to the new attachment store; beta testing groups; MITRE technique keys in an invalid format) and change archived training runs to finished. They cannot be rolled back, so a `helm rollback` to an older head chart does not work afterwards.
2. **Prepare for sandbox-service 4.0.0** if the deployment runs an older sandbox-service (head chart 3.x): rename the `unmanaged_hosts` groups in topology definitions and update custom values, as described in [Upgrading to sandbox-service 4.0.0](#upgrading-to-sandbox-service-400).
3. **Switch to devops-tf-deployment v3.0.0** and keep your `deployment.tfvars`. If you set `head_version` there, set it to `6.0.0`, or remove it to use the default.
4. **Apply the base resources** in `tf-openstack-base` (tf-module-openstack-base v1.3.0, OpenStack only). Set `hypervisor_cidr` only if you want [network forwarding](openstack-requirements.md#network-forwarding).
5. **Redeploy Keycloak.** Keycloak 26 is not upgraded in place. Skip this step if the deployment already runs Keycloak 26 (tf-module-helm v3.0.0 or newer). Otherwise, before you apply the Helm module, uninstall the `head` release, drop the `keycloak` database, and point the Hostzero CRDs to the new release namespace, as described in [Helm module v3.0.0 (Keycloak 26.8)](https://github.com/cyberrangecz/devops-tf-deployment/blob/v3.0.0/HELM.md#helm-module-v300-keycloak-268). The users listed in `users` in `deployment.tfvars` and the generated users are created again. Users, identity providers, and other settings that were added to Keycloak by hand are lost: export them first.
6. **Check the database extensions.** The training-service and user-and-group-service migrations run `CREATE EXTENSION` for `unaccent` and `pg_trgm`, so the database role of each service must be allowed to create them. The roles that the Helm chart creates own their databases, which is enough for the bundled PostgreSQL 17. Check this if you use your own PostgreSQL server.
7. **Apply the Helm deployment** in `tf-head-services` (`tofu apply -var-file tfvars/deployment.tfvars`). Afterwards, delete the empty `keycloak-operator` namespace and the `keycloak-initial-admin` Secret in the `crczp` namespace, which still holds the previous admin credentials.

Also check the following.

* **VPN access**: the portal offers VPN access to sandboxes only when it is turned on. tf-module-helm turns it on when `netbird_domain` is set. Otherwise it stays off, unless you set `frontend.sandboxAccess.vpn` in your values file.
* **NetBird network range**: tf-module-netbird v2.2.1 pins the NetBird network range to `100.64.0.0/16`, which re-addresses every peer once. It also removes NetBird's Default All-to-All policy, which let peers of different sandboxes reach each other.
* **SMTP**: `smtp_config` in `deployment.tfvars` now reaches the sandbox-service configuration. Before, it had no effect, so check its values if you set it.
* **CVE-2026-114938 stopgap**: the Helm chart sets `JAVA_TOOL_OPTIONS` to `-XX:-UseBASE64Intrinsics` in the `environments` of training-service, user-and-group-service, answers-storage-service, and guacamole-service, and `LS_JAVA_OPTS` to the same flag for Logstash, which ignores `JAVA_TOOL_OPTIONS`. The Keycloak instance of the head chart and the OpenSearch values of tf-module-helm set the flag too. If your values file sets one of these variables, your value replaces the chart's, so include the flag in it.
* **Hand-written sandbox-service configuration**: deployments made with the Helm chart can skip this. sandbox-service v4.5.0 validates its configuration file strictly: unknown keys are rejected, and a value must have the type of its option (for example, a boolean is not accepted as a number). Compare your file with [config.yml-template](https://github.com/cyberrangecz/backend-sandbox-platform/blob/v4.5.0/sandbox-service/config.yml-template). New options are `trainee_sandbox_cleanup`, `lost_job_observer`, `cleanup_retry_limit`, and `cleanup_retry_delay`. A delay above 0 needs the RQ worker of the `default` queue started with `--with-scheduler`.
* **Training and sandbox-service versions**: training-service v3.1.2 and newer sends the training access token to sandbox-service in a header, so it needs sandbox-service 4.3.2 or newer. Keep the versions of the release together when you pin images with `image_tags`.
* **AWS deployments**: the sandbox-service image includes the OpenStack provider for OpenTofu, but not the AWS provider. On AWS, sandbox-service downloads it from `registry.opentofu.org`, so it needs outbound HTTPS access there.

### Optional Features

The following features are off by default or can be tuned with Helm values. Set the values in `values.yaml` (`values-aws.yaml` on AWS) of devops-tf-deployment.

#### NetBird VPN

Setting `netbird_domain` in `deployment.tfvars` deploys NetBird and turns on the VPN access to sandboxes: the sandbox-service gets the NetBird configuration, and the portal offers VPN access (Helm value `frontend.sandboxAccess.vpn`). Leaving it empty disables NetBird. The domain must resolve publicly to the Traefik load balancer and be reachable on 443/TCP, 80/TCP (for Let's Encrypt), and 3478/UDP (for STUN). See [HELM.md](https://github.com/cyberrangecz/devops-tf-deployment/blob/v3.0.0/HELM.md) for the certificate options. The networks that a sandbox exposes over the VPN are set by [`vpn`](../user-guide-advanced/sandboxes/topology-definition.md#vpn) in its topology definition.

#### Trainee Sandbox Allocation

`global.traineeSandboxAllocation` (default: `false`) lets trainees allocate their own sandbox. A trainee entering a training instance that is neither managed nor local then gets a sandbox of their own in the pool of the instance, instead of one the organizer allocated. A trainee holds one active sandbox at a time and can remove it from the run overview.

* The value turns the feature on in both the frontend and training-service.
* The upgrade marks every existing training instance as managed, so it keeps using the sandboxes its organizer allocates. An instance cannot change between managed and not managed once it has started.
* Trainee sandboxes are removed by the `expiredTraineeSandboxDeletion` job below.

#### Sandbox Maintenance Jobs

The Helm chart runs three sandbox-service commands as Kubernetes CronJobs with the image and configuration of the service. Each has the Helm values `sandbox.<value>.suspend`, `schedule`, `startingDeadlineSeconds`, `successfulJobsHistoryLimit`, `failedJobsHistoryLimit`, `activeDeadlineSeconds`, and `resources`.

| Helm value (`sandbox.`)         | CronJob                                           | Default                       | What it does                                                                                                                                                                                                       |
|---------------------------------|---------------------------------------------------|-------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `expiredTraineeSandboxDeletion` | `sandbox-service-delete-expired-trainee-sandboxes` | runs every hour               | Removes the sandboxes that trainees allocated for themselves once they are older than `maxAgeHours` (default: `24`).                                                                                               |
| `stalledSandboxRecovery`        | `sandbox-service-recover-stalled-sandboxes`       | suspended (every minute)      | Finds sandbox builds and cleanups whose job was lost, for example after a Redis restart or a crashed worker. It fails the stage and queues the cleanup of the allocation. `graceSeconds` (default: `60`) is how long a dead stage job may wait. |
| `orphanedCloudResourceDeletion` | `sandbox-service-delete-orphaned-cloud-resources` | suspended (every 15 minutes)  | Removes the stacks of the deployment's stack name prefix that no allocation unit owns: cloud resources, OpenTofu workspaces, NetBird objects, and jump host homes.                                                  |

* **When to turn the suspended jobs on**: set `suspend: false` for `stalledSandboxRecovery` to get sandboxes that stopped moving into a failed state and cleaned up without manual action. Set it for `orphanedCloudResourceDeletion` to remove leftovers of failed cleanups. To see first what it would remove, run `kubectl -n crczp exec deploy/sandbox-service -- python3 manage.py remove_leftover_stacks --dry-run`.
* **Stack name prefix**: the cleanup identifies the stacks of a deployment by `sandbox.stackNamePrefix` (at most 8 characters). If several deployments share one cloud project, the prefix of one deployment must not be a prefix of another deployment's prefix. For example, `default` and `default0` cannot share a project.
* **Cleanup retries**: independently of the jobs, a failed sandbox cleanup starts again up to 3 times, 60 seconds apart, before it stays failed. Starting a cleanup by hand resets the count.

#### Network Forwarding

`sandbox.networkForwardingEnabled` (default: `false`) allows the [`network_forwarding`](../user-guide-advanced/sandboxes/topology-definition.md#network_forwarding) of topology definitions. Prepare the cloud first: see [Network Forwarding](openstack-requirements.md#network-forwarding) for OpenStack and the [AWS restrictions](../user-guide-advanced/sandboxes/topology-definition.md#aws) of the topology definition.

#### Image Tags

`image_tags` in `deployment.tfvars` (tf-module-helm v3.1.0) overrides the image tag of single head subcharts, for example `{ training = "v3.3.0" }`. The keys are `answers-storage`, `frontend`, `guacamole-service`, `mitre`, `sandbox`, `training`, and `user-and-group`. A tag can be pinned to a build as `<tag>@sha256:<digest>`. Subcharts left out keep the tag of the head chart.

## Upgrading to sandbox-service 4.0.0

sandbox-service 4.0.0 changes the configuration and extends the topology definition. Deployments with an older sandbox-service, such as v2026.08 deployments with the Helm chart 3.x, take these changes on the way to v2026.12. devops-tf-deployment v3.0.0 already includes the module releases listed below. The items about custom values, topology definitions, and hand-written configurations still need your action.

* **OpenStack options moved under `application_configuration.openstack`**: `auth_url`, `application_credential_id`, `application_credential_secret`, and `console_type` replace the flat `os_auth_url`, `os_application_credential_id`, `os_application_credential_secret`, and `os_console_type` keys. The service refuses to start when an old key is present, and the error names the new key.
* **`network_forwarding_enabled`**: new boolean option in `application_configuration` (default: `false`) that allows network forwarding. In the Helm chart it is the value `sandbox.networkForwardingEnabled`; deployments made with devops-tf-deployment set it in `values.yaml` (`values-aws.yaml` on AWS).
* **Reserved Ansible group**: `unmanaged_hosts` is a reserved group name, so a [group](../user-guide-advanced/sandboxes/topology-definition.md#groups) of that name in a topology definition is rejected. Rename such a group in the definition **before** you upgrade: once the definition is read again, its existing pools and sandboxes stop working, not only new imports.
* **AWS volumes**: the [`volumes`](../user-guide-advanced/sandboxes/topology-definition.md#volumes) of a host were ignored on AWS before. They are honoured now: `volumes[0].size` resizes the root device, and the other volumes become billed EBS volumes. Check the sizes in existing definitions before you upgrade.
* **Helm values renamed**: the Helm chart 4.0.0 reads the OpenStack settings from `sandbox.openstack`. In your custom values, replace `sandbox.osAuthUrl`, `sandbox.osApplicationCredentialId`, `sandbox.osApplicationCredentialSecret`, and `sandbox.osConsoleType` with `sandbox.openstack.authUrl`, `sandbox.openstack.applicationCredentialId`, `sandbox.openstack.applicationCredentialSecret`, and `sandbox.openstack.consoleType`. The chart refuses to render when an old value is set.
* **tf-module-helm variables renamed**: in tf-module-helm v2.0.0, the variables `os_auth_url`, `application_credential_id`, and `application_credential_secret` are replaced by the single `openstack_config` variable (`authUrl`, `applicationCredentialId`, `applicationCredentialSecret`, and `consoleType`). Deployments made with devops-tf-deployment pass it on their own; set `os_console_type` there to change the console type.
* **`head_version`**: tf-module-helm v2.0.0 needed `head_version` `4.0.0` or newer, because the module and the chart work only together. tf-module-helm v3.1.0 needs `5.0.0` or newer; for v2026.12 use `6.0.0`.
* **Main interface of multi-homed nodes**: `user_network_ip` now follows the node's first [`net_mappings`](../user-guide-advanced/sandboxes/topology-definition.md#net_mappings) entry (for a router, its first `router_mappings` entry) instead of its last network in `networks:` order. Playbooks that read `user_network_ip` of other nodes, for example to write `/etc/hosts` aliases, get the new address, routers included. On Ubuntu and Debian 12+ hosts, the default route follows it too. Only nodes connected to more than one network are affected, and only in sandboxes allocated, or whose stages run, after the upgrade. A sandbox whose allocation is in progress during the upgrade, or whose failed user stage is restarted afterwards, can end up with the new `user_network_ip` but the old routes. The user SSH config of a multi-homed node now points to the main address first; this applies to existing sandboxes at once. To keep the old behaviour, move the mapping of that network to the top of the node's `net_mappings` (`router_mappings`), which also changes the order of its network interfaces. The console address and the AWS default route already used the first mapping.
* **Keycloak operator**: [tf-module-helm v1.9.0](https://github.com/cyberrangecz/tf-module-helm/tree/v1.9.0) replaced the legacy Keycloak operator with the Hostzero Keycloak operator. On the way to v2026.12, this is part of the Keycloak redeployment in the [upgrade steps](#upgrade-steps).
* **Minimum component versions**: the following versions or newer are needed for the new topology definition features. Release v2026.12 contains these versions or newer ones, see [Component Versions](#component-versions).

| Component                | Minimum | Needed for                                                                      |
|--------------------------|---------|---------------------------------------------------------------------------------|
| sandbox-service          | 4.0.0   |                                                                                 |
| devops-helm (chart)      | 4.0.0   | configuration with the `openstack` section                                      |
| tf-module-helm           | v2.0.0  | configuration with the `openstack` section                                      |
| tf-module-openstack-base | v1.3.0  | `sandbox-mirror-sg` and `base-router-public` for network forwarding             |
| ansible-stage-one        | v2.3.0  | `managed: false` hosts (any release newer than v2.2.1)                          |
| backend-ansible-runner   | v1.2.0  | `base_box.mgmt_password` (image with `sshpass`)                                 |

To use network forwarding, apply tf-module-openstack-base v1.3.0 with `hypervisor_cidr` first, then the Helm module, and turn on `sandbox.networkForwardingEnabled` last.
