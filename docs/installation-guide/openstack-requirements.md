# OpenStack Requirements
CyberRangeCZ Platform requires several OpenStack resources and components, that can be installed or configured only by the OpenStack administrator.

## OpenStack Version

CyberRangeCZ Platform is deployed and tested with OpenStack 2025.1 (Epoxy), the release the [CRCZP lite deployment](https://github.com/cyberrangecz/devops-crczp-lite) installs by default. OpenStack 2025.2 (Flamingo) has been reported to work as well.

Older releases, from Train to Yoga, were tested in the past. Newer releases are likely to work too.

## OpenStack Services
CyberRangeCZ Platform requires the following OpenStack services:

* Neutron with user-defined internal networks and floating IPs (provider networks are not supported)
* Keystone with Application Credentials

For every instance of CyberRangeCZ Platform you also need two floating IP addreses from Open Stack public pool to access the platform.

Floating IP addreses need to be unrestricted on any firewalls.

For OpenStack deployment, it is recommended to use open source project [Kolla Ansible](https://github.com/openstack/kolla-ansible), which supports all CyberRangeCZ Platform requirements.

## API Versions

sandbox-service v4.5.0 (release v2026.12) uses the following APIs and tools.

* **Compute API microversion 2.10**: every request to Nova is pinned to microversion 2.10, so Nova must support it. The console types available at this microversion are `novnc`, `xvpvnc`, `spice-html5`, `rdp-html5`, `serial`, and `webmks`.
* **OpenTofu and the OpenStack provider**: sandbox stacks are created with OpenTofu 1.13 and the OpenStack provider `terraform-provider-openstack/openstack` 3.5 (version constraint `~> 3.5`). The provider is included in the sandbox-service image, so sandbox-service does not download it at run time.

## Sharing an OpenStack Project

Every deployment of CyberRangeCZ Platform names its stacks with its stack name prefix (Helm value `sandbox.stackNamePrefix`, at most 8 characters). The cleanup of a sandbox removes the cloud resources by the names of its stack, so deployments that share one OpenStack project need different prefixes, and the prefix of one deployment must not be a prefix of another deployment's prefix. For example, `default` and `default0` cannot share a project. See [Sandbox Maintenance Jobs](installation-guide-overview.md#sandbox-maintenance-jobs) for the cleanup of leftover stacks.

Network forwarding cannot be used by more than one deployment in a project, see [Network Forwarding](#network-forwarding).

## Network Forwarding

*(Since sandbox-service 4.0.0)*

Network forwarding (port mirroring) of a [topology definition](../user-guide-advanced/sandboxes/topology-definition.md#network_forwarding) is optional and turned off by default. Prepare the following before you set `network_forwarding_enabled` to `true` in the `application_configuration` of the sandbox-service configuration (Helm value `sandbox.networkForwardingEnabled`). Otherwise, a definition with `network_forwarding` is rejected.

* **Neutron TaaS**: the Neutron Tap-as-a-Service extension with the OVN driver. The platform mirrors the traffic with `tap_mirror` resources of type GRE.
* **Base resources**: deploy the `tf-module-openstack-base` module v1.3.0 or newer (see [Deployment of OpenStack base resources](https://github.com/cyberrangecz/devops-tf-deployment/blob/master/BASE.md)) with its `hypervisor_cidr` variable set to the narrowest CIDR covering the addresses from which the compute nodes send the mirrored GRE traffic. The following resources are used.
    * The security group `sandbox-mirror-sg`, which is new in v1.3.0. The module creates it only when `hypervisor_cidr` is set. It allows only GRE ingress from `hypervisor_cidr` and DHCP requests (UDP to port 67), which the ports on the destination network need for their addresses. The DHCP rule allows any destination address, because the DHCP server address depends on the sandbox subnet, so anything on the destination network can send UDP to port 67 of any address through the forwarding router. Every port of a topology on the destination network uses it.
    * The router `base-router-public`, which is the existing router of the platform and is not changed by v1.3.0. The platform takes the external network of the per-sandbox forwarding router from it.

    !!! warning
        Deploy the base resources before you turn network forwarding on. A missing `sandbox-mirror-sg` is not detected at import. Every sandbox build with forwarding fails until the group exists.
* **Quotas**: every sandbox with network forwarding needs additionally 1 router, 2 external IP addresses (the gateway of the router and the floating IP of the destination), and 1 port.
* **One deployment per project**: the tunnel IDs of the mirrors are derived from the sandbox ID and are unique in a project. Two CyberRangeCZ Platform deployments that share one OpenStack project cannot both use network forwarding.
