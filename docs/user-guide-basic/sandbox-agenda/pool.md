## Pool Overview

This page lists all sandbox pools that are accessible in the CyberRangeCZ Platform portal and their available resources. In the following table, each row represents one pool:

![pool-overview](/img/user-guide-basic/sandbox-agenda/pool/pool-overview.png){: .shadow .center .radius-image }

Instructors can click on the title of each pool to see a more [detailed view](#pool-detail) of the given pool. The last column of this table contains actions :material-pencil:{: .blue .icon} &nbsp; :material-youtube-subscription:{: .blue .icon} &nbsp; :bootstrap-exposure-plus-1:{: .blue .icon} &nbsp; :material-delete:{: .red .icon} &nbsp; :material-key:{: .blue .icon} &nbsp; :material-lock:{: .blue .icon}/:material-lock-open-outline:{: .blue .icon} that can be executed on the given pool:


??? pencil "Edit"
    Click the button to edit pool information.

    !!! info
        Information like pool size, comment or pool notifications can be edited through pool edit window. The pool size cannot be smaller than the number of sandboxes currently allocated in the pool.

??? allocate-all "Allocate"
    Click the button to start allocating sandboxes.

    !!! info
        More about allocation in the [pool detail](#pool-detail) section.

??? plus-one "Allocate one"
    Click the button to start allocating one new sandbox.

    !!! info
        More about allocation in the [pool detail](#pool-detail).

??? trash-can "Delete"
    Click the button, and the following confirmation window will be opened:

    ![delete-pool](/img/user-guide-basic/sandbox-agenda/pool/delete-pool.png){: .shadow .center .radius-panel }

    After confirming, the given pool will be deleted from the CyberRangeCZ Platform portal.

    !!! warning
        Pools that are **locked** or **not empty** cannot be deleted.

??? lock "Lock"
    Click the button to change the state of the given pool from **unlocked** to **locked**. The lock symbolizes that pool is in use with some training instance.

??? unlock "Unlock"
    Click the button to change the state of the given pool from **locked** to **unlocked**. Unlock symbolizes that pool is not in use with any training instance.

 To create a new pool, click on the ![create-button](/img/buttons/create-button.png){: .inline-button } button. The instructor will be redirected to the page [Create Pool](#create-pool).

Resources Overview panel describes [statistics of OpenStack project utilization](#usage-statistics-of-cloud-project).

### Usage Statistics of Cloud Project

* **Instances**: Created VMs in the OpenStack project,
* **VCPUs**: Virtual CPUs currently in use by all instances,
* **RAM**: The amount of the main memory currently in use by all instances.
* **Ports**: The amount of the ports currently in use by all instances.
* **Networks**: The amount of networks currently in use by all the instances.

![usage-statistics](/img/user-guide-basic/sandbox-agenda/pool/usage-stats.png){: .shadow .center .radius-image }

## Create Pool
This page contains a short form that needs to be filled out before creating a new pool. The field **Sandbox Pool Size** specifies the maximal number of sandboxes that can be created inside the pool. It must be a whole number from 1 to 500. The instructor must also select one of the available [sandbox definitions](./sandbox-definition.md) created by the instructor. Sandbox definitions define the topology of sandboxes and user configuration of virtual machines created in a sandbox. Instructor is also able to add a comment to a pool for description purposes. Additionally, the instructor can check the notifications checkbox to receive e-mails on pool build progression. After filling out all the fields, confirm the creation of a new pool by clicking on the ![create-button](/img/buttons/create-button.png){: .inline-button } button.

The sandboxes built in the pool are always created from the same definition and the same revision. When the pool is created, it is tied to the current revision of the definition. If the definition revision has changed, e.g., new commit has been added to the specific branch, and you want to build sandboxes from a new revision, you need to make a new pool.

!!! note
    Definitions stored on GitHub can behave differently, depending on the configuration of the platform. See [revisions and caching](../../user-guide-advanced/sandboxes/sandbox-definition.md#revisions-and-caching).

![create-pool](/img/user-guide-basic/sandbox-agenda/pool/create-pool.png){: .shadow .center .radius-image }

## Pool Detail
When the instructor clicks the title of a given pool in **Pool Overview** they will be redirected to the **Pool Detail** page, which contains panel addressing [sandbox instances](#sandbox-instances).

![pool-detail](/img/user-guide-basic/sandbox-agenda/pool/pool-detail.png){: .shadow .center .radius-image }

In the top right corner, there are control buttons:

 * ![allocate-button](/img/buttons/allocate-button.png){: .inline-button } **Allocate sandboxes**: If there is one last unallocated sandbox, it automatically run its allocation. Otherwise, it opens up a dialog window for selecting a specific number of sandboxes in the pool for allocation.
    <br/>In the following window, you get to specify the amount of sandboxes you wish to allocate.

  ![allocation-dialog](/img/user-guide-basic/sandbox-agenda/pool/allocation-dialog.png){: .shadow .center .radius-panel style="max-width: 400px;"}
  After choosing the desired amount either by typing in the field or setting the value with the slider, confirm your choice by clicking **Allocate**.



 * ![delete-dropdown-button](/img/buttons/delete-dropdown-button.png){: .inline-button } drops down following choices for deleting sandboxes:

    * ![delete-all-button](/img/buttons/delete-all-button.png) **Delete All** - force delete all sandbox instances.
    * ![delete-failed-button](/img/buttons/delete-failed-button.png) **Delete Failed** - delete sandboxes with failed stage.
    * ![delete-unlocked-button](/img/buttons/delete-unlocked-button.png) **Delete Unlocked** - delete all unlocked sandbox instances. Sandboxes that trainees allocated for themselves in a training are left alone.

    These deletions skip the sandboxes that cannot be deleted yet, because their allocation is still queued or in its first stage. A warning lists the skipped sandboxes. Cancel their allocation, or delete them once the allocation has moved on.

 * **Cancel all allocations**: Opens a confirmation window, and after confirming, removes every queued allocation of the pool and stops every running build, on all pages of the table. The stopped sandboxes are then deleted. Sandboxes that are already built stay. A notification summarizes how many allocations were cancelled, whose stop is not confirmed yet, which finished in the meantime, and which failed.

### Sandbox Instances

The instructor can see all the allocated sandboxes in the **Sandbox Instances** table. The last column of this table contains actions :material-delete:{: .red .icon} &nbsp; :bootstrap-topology:{: .blue .icon} &nbsp; :material-key:{: .blue .icon} &nbsp; :material-lock:{: .blue .icon}/:material-lock-open-outline:{: .blue .icon} that can be executed on the given sandbox:

??? trash-can "Delete"
    Click the button to delete the given sandbox instance. After clicking, a new cleanup request for a given sandbox instance will be created.

    !!! info
        Only unlocked sandboxes can be deleted.

    While the sandbox is being allocated, the **Cancel build** action :material-cancel:{: .red .icon} replaces the delete action. It stops the allocation of the sandbox, and the sandbox is then deleted. Other allocations of the pool continue. The first stage cannot be stopped, so the action is disabled while it runs.

??? topology "Display topology"
    Click the button to redirect to the page with the virtual network topology of the given sandbox.

    ![sandbox-topology](/img/user-guide-basic/sandbox-agenda/sandbox-definition/sandbox-definition-topology.png){: .shadow .center .radius-image style="max-height: 400px;"}

??? key "Get SSH Config"
    Click the button to display a pop-up window to download the ZIP archive. The archive contains configuration with the **User** SSH access to a respective sandbox. More about SSH access can be found [here](../../user-guide-advanced/sandboxes/sandbox-access.md).

??? key "Copy VPN Command"
    Click the button to copy the command that connects to the sandbox over the NetBird VPN to the clipboard. The action is available when the portal offers VPN access, and a warning is shown when the sandbox has no VPN access. More about VPN access can be found [here](../../user-guide-advanced/sandboxes/sandbox-access.md#vpn-access).

??? lock "Lock"
    Click the button to change the state of the sandbox instance from **unlocked** to **locked**. Lock symbolizes that the sandbox instance is connected to a training run.

??? unlock "Unlock"
    Click the button to change the state of the sandbox instance from **locked** to **unlocked**. Unlock symbolizes that the sandbox instance can be connected to a training run.

Allocation itself consists of **three** stages (allocation of a sandbox in the cloud, sandbox networking, sandbox provisioning). Each stage can be in one of the following states:

* **In Queue** :material-pause-circle-outline:{: .in-queue-stage-color .icon}: Stage is waiting to start.
* **Running** :material-circle-slice-7:{: .running-stage-color .icon}: Stage in progress.
* **Finished** :material-check-circle-outline:{: .green .icon}:  Stage was successfully executed.
* **Failed** :material-close-circle-outline:{: .red .icon}: An error occurred during the stage execution.

!!! info "Retry stage"
    If one of the stages fails, you can restart it by clicking on the retry icon :bootstrap-cached-circle:{ .icon } which appears next to the stages once the allocation has ended. Any of the three stages can be restarted: the failed stage runs again on the existing sandbox, followed by every stage after it.

If a deletion (cleanup) of a sandbox fails, the platform starts it again automatically, by default up to three times, one minute apart. Deleting the sandbox again by hand restarts the count.

Stage details of the sandbox are available by clicking on **sandbox name**. This page contains log outputs of each stage during the allocation process. This allows you to watch live logs and debug potential issues during the allocation process. 

If scrolled to the bottom of the log output, new log lines will be automatically shown as they arrive. Once the stage finished, the next stage will be automatically focused. A stage without any output shows why, for example **Stage not started** or **Stage skipped** when an earlier stage failed.

* To **navigate between stages,** either **click the stage icon** at the top, **click into the contents** of the neighboring stage on either side of screen, or press the **Left** and **Right** arrow keys.
* To see **metadata of a stage**, expand the detail by clicking on the stage name
* The log output is **highlighted** according to its type (Ansible or Terraform).
* **Toolbar** under the stage name allows you to:
    * **Fullscreen** the log output
    * Toggle **line wrap** of log lines
    * **Copy** log content to clipboard
    * **Download** the log as a file
    * **Search** the log
    * Scroll to **top/end** of log output
    * **Prettify JSON** in the log, when it contains JSON
    * Open the **Appearance settings**: the colour preset (theme), font family, font size, font weight, and the highlighting level, from no highlighting to full. The settings are kept in the browser and apply to every log view. **Reset to defaults** restores them.

Each toolbar button shows its keyboard shortcut in its tooltip.

| Action | Shortcut | Shortcut on macOS |
|--------|----------|-------------------|
| Fullscreen | `Alt+Shift+F` | `⌥⇧F` |
| Line wrap | `Alt+Shift+W` | `⌥⇧W` |
| Copy to clipboard | `Alt+Shift+C` | `⌥⇧C` |
| Download log | `Alt+Shift+D` | `⌥⇧D` |
| Search log | `Ctrl+F` | `⌘F` |
| Scroll to top | `Ctrl+Home` | `⌘↑` |
| Scroll to end | `Ctrl+End` | `⌘↓` |
| Prettify JSON | `Alt+Shift+P` | `⌥⇧P` |
| Appearance settings | `Alt+Shift+S` | `⌥⇧S` |

![allocation-request-stages](/img/user-guide-basic/sandbox-agenda/pool/allocation-request-stages.png){: .shadow .center .radius-image}
