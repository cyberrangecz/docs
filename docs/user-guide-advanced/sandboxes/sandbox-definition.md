The Sandbox Definition is a directory structure stored as a Git repository managed by CyberRangeCZ Platform instructors to define a sandbox topology and provisioning of sandbox nodes.

The simplest directory structure of Sandbox Definition:

```
sandbox-definition/
├── topology.yml
├── variables.yml
└── provisioning/
    └── playbook.yml
└── preconfig/
```

* **topology.yml**: a [Topology Definition](topology-definition.md) of a topology that will be deployed in the cloud. Once deployed it is called [Topology Instance](topology-instance.md).

* **variables.yml (optional)**: a configuration file containing all necessary and optional information for the generation of [APG Variables](apg-variables.md) that can be used to create variant answers for the sandboxes in the pool. It's necessary for APG trainings.

* **provisioning**: a directory structure of a [Sandbox Provisioning](sandbox-provisioning.md) which is intended for [Topology Instance](topology-instance.md) customization. Once provisioned it is called a Sandbox.

* **containers.yml (optional)**: a configuration of [Docker containers](sandbox_dockers.md) that run on the hosts of the sandbox.

## Revisions and Caching

A pool is tied to the revision of its definition when the pool is created. For definitions stored on GitLab, the revision is resolved to a commit, so every sandbox of the pool is built from the same commit.

For definitions stored on GitHub, the behaviour depends on `topology_cache_mode` in the sandbox-service configuration. The topology of a GitHub definition is cached per branch for the time set by `redis.topology_cache_timeout` in the sandbox-service configuration (30 days by default).

* **AGGRESSIVE** (default): The branch is not resolved to a commit. Changes of `topology.yml` pushed to the branch are not seen until the cached topology expires, while the provisioning of a new sandbox uses the latest commit of the branch.
* **FRESH_IMPORT**: Like AGGRESSIVE, but creating a sandbox definition reads `topology.yml` again and refreshes the cache, so pools created afterwards use the new topology. To pick up a pushed change, delete the definition and create it again.
* **FRESH**: The branch is resolved to its latest commit, like on GitLab, so pushes are picked up by new pools.

To be sure that the sandboxes of a pool use exactly the same content, use a tag or a commit as the revision of the definition.
