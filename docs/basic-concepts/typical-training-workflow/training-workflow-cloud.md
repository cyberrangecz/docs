## Sandboxes Creation
1. A sandbox definition is created by instructors according to this [format](../../user-guide-advanced/sandboxes/sandbox-definition.md) and stored as a Git repository.
2. In the CyberRangeCZ Platform Portal, a record about the sandbox definition is created via the [Sandbox Definition Overview](../../user-guide-basic/sandbox-agenda/sandbox-definition.md) page by entering the URI to the respective Git repository from the previous step.
3. From the sandbox definition created in the CyberRangeCZ Platform Portal, a pool with a specified size can be created by following these [steps](../../user-guide-basic/sandbox-agenda/pool.md#create-pool).
4. Sandboxes in the cloud are allocated by clicking the allocation button of the respective pool. Two actions are automatically performed:
    1. The respective sandbox definition is downloaded from the Git repository, parsed, and processed.
    2. Sandboxes are created in the cloud according to the sandbox definition.
5. Sandboxes can be used in two ways:
    1. An instructor can access VMs inside sandboxes using SSH or GUI and perform any actions. See [Sandbox SSH Acccess](../../user-guide-advanced/sandboxes/sandbox-access.md#sandbox-access).
    2. Sandboxes are used as part of the trainings. See the [Training Creation](#training-creation) workflow. For an [unmanaged training instance](../../user-guide-basic/training-agenda/training-instance.md#managed-and-unmanaged-instances), trainees allocate sandboxes in the pool themselves.


![Sandboxes workflow diagram](/img/basic-concepts/workflow-sanboxes-cloud.svg){: .center style="max-width: 420px;" }

## Training Creation

### Before Training
1. Training definition can be created via the [Create Linear Training Definition](../../user-guide-basic/training-agenda/training-definition/linear-training-definition.md#add-a-new-definition) page independently on the sandbox definition.
2. Training instance can be created via the [Create/Edit Training Instance](../../user-guide-basic/training-agenda/training-instance.md#createedit-training-instance) page specifically for the selected available training definition. Option [local environment](../terminology.md#training) must be disabled.
3. An unlocked pool of sandboxes **created for the training** is assigned to the training instance in the field [Pool](../../user-guide-basic/training-agenda/training-instance.md#assign-pool) when creating the training instance. A training instance is [managed](../../user-guide-basic/training-agenda/training-instance.md#managed-and-unmanaged-instances) by default: the instructor allocates sandboxes in the pool for all trainees in advance. Where the platform allows it, the instructor can create an unmanaged training instance instead, whose trainees allocate their own sandboxes.
4. Each training instance has a partially generated access token which the instructor hand over to trainees so they can access [training runs](../../user-guide-basic/training-agenda/training-run/linear-training-run.md#training-run).


### During Training
5. Trainees [access Training Run](../../user-guide-basic/training-agenda/training-run/linear-training-run.md#1-access-training) using the obtained access token. Trainees can resume their accessed training runs if the training instance is still active.
6. Each training run has a specific sandbox. In a managed training instance, the training run gets one of the sandboxes allocated in the pool. In an unmanaged training instance, the trainee's own sandbox is built when they enter the access token, and the trainee starts the training run once it is ready. Trainees can access VMs in the sandbox using [Terminal Remote Access](../../user-guide-advanced/sandboxes/sandbox-access.md#terminal-remote-access) (SSH) or [Web-based Access](../../user-guide-advanced/sandboxes/sandbox-access.md#web-based-access) (Apache Guacamole, Spice).
7. An organizer of training instance can watch the real-time progress of trainees and can see their [linear training run results](../../user-guide-basic/training-agenda/visualizations/visualizations-for-linear.md#progress-of-training-instance) during the training.

### After Training
8. When the training instance is finished, the [results](../../user-guide-basic/training-agenda/visualizations/visualizations-for-linear.md#results-of-training-instance) are available and ready for further evaluation.
9. To free resources in the cloud, the respective training instance is deleted using the delete button on [Training Instances Overview](../../user-guide-basic/training-agenda/training-instance.md#training-instance-overview) page. While a pool is assigned, the instance can only be deleted with **Force delete**, which also unlocks its pool. The pool is then deleted using the delete button on [Pool Overview](../../user-guide-basic/sandbox-agenda/pool.md#pool-overview) page. Sandboxes that trainees allocated themselves are removed when they finish their training runs.

![Trainings workflow diagram](/img/basic-concepts/workflow-trainings-cloud.svg){: .center style="max-width: 420px;" }



