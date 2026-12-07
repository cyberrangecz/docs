## Training Instance Overview
The page lists all training instances available to the instructor (ones that the given instructor created or is co-author of). The page for the training instances looks as follows:

![TI-overview](/img/user-guide-basic/training-agenda/training-instance/TI-overview.png){: .shadow .center .radius-image }

On the page, the instructor can do the following actions:

* Click ![Create button](/img/buttons/create-button.png){: .inline-button } to redirect to the page [Create/Edit Training Instance](#1-createedit-training-instance).
* Click on the name of the training instance to redirect to the [Summary of Training Instance](#summary-of-training-instance) page.
* Hover over the Start/End time to see the exact time.
* Click on the name of the training definition to redirect to the [Detail of Linear Training Definition](training-definition/linear-training-definition.md#linear-training-definition-detail) page. The name is a link only for users who also have the designer role.
* Click the pool's name (if training instance has disabled local environment and has assigned pool) to redirect to the page with pool detail. The **Pool Size** column shows the size of the pool and how many of its sandboxes are free.
* Click the access token to copy it into your clipboard. The token cannot be copied if no pool is assigned or the assigned pool has been removed (:material-alert-circle:{: .red .icon}). For a [managed](#managed-and-unmanaged-instances) instance, the token also cannot be copied while the pool has no free sandbox (:material-alert:{: .warning .icon}). This does not apply to an unmanaged instance, because its trainees allocate their own sandboxes.
* The last column of the table contains actions :material-pencil:{: .blue .icon} &nbsp; :material-delete:{: .red .icon} &nbsp; :material-cloud-download:{: .blue .icon} &nbsp; :material-format-list-numbered:{: .blue .icon} &nbsp; :material-key:{: .blue .icon} &nbsp; :bootstrap-run-circle:{: .blue .icon} &nbsp; :bootstrap-pin:{: .blue .icon} &nbsp; :bootstrap-assessment:{: .blue .icon}.

    ??? pencil "Edit"
    
        Click the button, and the page [Create/Edit Training Instance](#1-createedit-training-instance) will be opened.
    
    ??? trash-can "Delete"
    
        Click the button and confirm the deletion in the **Delete Training Instance** window. If the training instance cannot be deleted as it is, because a pool is still assigned to it, or it has not finished yet and has training runs, the **Force Delete Training Instance** window will be opened:

        ![TI-delete-confirmation](/img/user-guide-basic/training-agenda/training-instance/TI-delete-confirmation.png){: .shadow .center .radius-panel }

        Either click the **Cancel** button and solve the problems that do not allow the deletion of the training instance, or click the **Force delete** button, which deletes the training instance anyway. Force deletion unlocks the pool and purges its command history.

    ??? download "Get Data"
    
        Click the button to export the training instance results as files in JSON format that can be downloaded into the local machine in the ZIP archive. These files can be used to evaluate the progress of the trainees externally. The ZIP archive contains:

        * base information about the sandbox definition, 
        * description of the training definition with all levels,
        * description of the training instance,
        * folder `training_runs` with base information about all training runs,
        * folder `training_events` with the recorded events of individual training runs,
        * folder `logs` with the user actions of individual training runs.

    ??? download "Export Score"

        Click the button to download a CSV file with the score of each trainee. The action is available once the training instance has started.

    ??? key "Get SSH Configs"
    
        Click the button to download the ZIP archive with management SSH configuration for the sandboxes of the assigned pool. The action is available only when the pool exists. More about SSH access can be found in [Sandbox SSH Access](../../user-guide-advanced/sandboxes/sandbox-access.md).
    
    ??? run-circle "Training Runs"
    
        Click the button to redirect to the [detail page](#training-instance-detail) for training instance.
    
    ??? pin "Display Token"
    
        Click the button to redirect to the page where the access token is displayed and is easily copyable.
   
    ??? assessment "Show Analysis"
    
        Click the button to open the [analysis](#analysis-of-training-instance) of the progress and results of the training instance. The action is available once the training instance has started.

## Training Instance Detail
Lists the training runs of the training instance. Runs are either in the running or finished state (trainee completed all levels). The table shows the trainee, the start and end time, the run state, the duration, the sandbox ID, and the trainee's email. There are also columns indicating if there are any events and commands logged from the training run indicated by the icon (:material-check-circle-outline:{: .green .icon}) or if there are no events or commands logged yet (:material-alert:{: .warning .icon}).

In a [managed](#managed-and-unmanaged-instances) instance, each training run gets a sandbox from the pool when the trainee enters the access token. In an unmanaged instance, the run gets the trainee's own sandbox once it is built.

To delete a training run together with its sandbox, click :material-delete:{: .red .icon} and confirm the deletion. The training run is deleted at once, and its sandbox is removed in the background. After that, the trainee can enter the access token again and start a new training run. In a managed instance, the sandbox is removed from the pool, so the new run needs another free sandbox in the pool; allocate one if needed. A sandbox that another training run still uses is kept.

![ATI-detail](/img/user-guide-basic/training-agenda/training-instance/ATI-detail.png){: .shadow .center .radius-image }

## Create/Edit Training Instance 
This page consists of two panels allowing an instructor to [create/edit training instance](#1-createedit-training-instance), including [selecting the pool](#assign-pool), and [edit organizers](#2-edit-organizers).

During the creation of the training instance, the second panel is hidden. To make it accessible, the instructor must fill the required fields in the first panel and save the training instance by clicking the ![Save button](/img/buttons/save-button.png){: .inline-button } button. That creates the new training instance. The instructor will be redirected to the [Edit Training Instance](#1-createedit-training-instance) page and will be able to edit co-instructors of the instance in the panel **Organizers**.

![TI-edit](/img/user-guide-basic/training-agenda/training-instance/TI-edit.png){: .shadow .center .radius-image }

### 1. Create/Edit Training Instance 
An instructor can use this panel to edit basic information about the training instance:

* **Title** identifies a training instance, among others, but doesn't have to be unique.
* **Start Time** and **End Time** define the time frame when trainees can access the training runs of the training instance. The start time is set to the current time by default and cannot be more than 30 seconds in the past. The end time must be after the start time.
* **Access Token Prefix** is the first part of the access token that trainees use to access the training. A generated 4-digit PIN is added to the prefix. Whenever you change the prefix, a new PIN is generated.
* **Training Definition** is the Linear Training Definition used in the training instance. It is chosen when the training instance is created and cannot be changed afterwards. The instructor can only choose from:
    * Released training definitions and definitions created by the instructor if they also have the instructor role. 
    * All definitions (released/unreleased), if they also have the administrator role. 
* **Pool** is the pool with sandboxes for the training instance, see [Assign Pool](#assign-pool).

The panel also contains the following toggles:

* **Show Stepper Bar** shows trainees their progress through the levels during the training run.
* **Backward Mode** allows trainees to move between already passed levels during the training run. It requires **Show Stepper Bar**.
* **Managed** decides who allocates the sandboxes of the trainees, see [Managed and Unmanaged Instances](#managed-and-unmanaged-instances). The toggle is shown only when the platform allows trainees to allocate their own sandboxes.

Once the training instance has started, only the **Title** and the **End Time** can be changed. The end time cannot be changed after it has passed.

!!! info
    Trainees can enter the access token from the start time until the end time. For a short time after the end time (2 minutes), the access token is still accepted so that trainees who finished their training run can reach their results, but no training run can be started or resumed in an ended training instance.

#### Assign Pool

Instructors use the **Pool** field to assign a pool with sandboxes to the training instance. Sandbox instances created in the pool are assigned to training runs and their topologies are displayed as part of the training levels. The instructor chooses from the list of [pools](../sandbox-agenda/pool.md) created by the sandbox instructor. It is necessary to select the pool properly. Only unlocked pools are offered, as a locked pool cannot be assigned to the training instance.

![TI-assign-pool](/img/user-guide-basic/training-agenda/training-instance/TI-assign-pool.png){: .shadow .center .radius-image style="max-height: 120px;"}

The pool is selected when the training instance is created and cannot be changed on the edit page. The platform refuses any change of the pool once the training instance has started.

#### Managed and Unmanaged Instances

When the platform allows trainees to allocate their own sandboxes, the instructor decides with the **Managed** toggle how trainees of the instance get their sandboxes. New training instances are managed by default. The toggle can be changed until the training instance starts.

* **Managed**: The instructor allocates the sandboxes in the assigned pool in advance. Each trainee gets one of the free sandboxes when entering the access token, so the pool must contain enough allocated sandboxes for all trainees.
* **Not managed**: Each trainee allocates a sandbox of their own in the assigned pool when entering the access token. The trainee works in the training run once the sandbox is built. See [Trainee Sandboxes](training-run/linear-training-run.md#3-trainee-sandboxes).

Where the platform does not allow trainees to allocate their own sandboxes, the toggle is not shown, and all training instances work as managed ones.

??? deprecated "Local Environment" 
    Local environment has been deprecated and is no longer maintained. If you need to use local environment, you can override the configuration and force the local environment to be available. This can be done via `"enableLocalMode": true` option in the frontend configuration file. Local environments do not have assigned pools. Instead the participants are expected to set up the sandbox on their own. In this mode, the training run serves only for flag verification and assessment.

### 2. Edit Organizers 
Allows the instructor to add other instructors to participate in managing training instances. Those instructors have the same rights against the training instance as the author, e.g., co-instructors, can edit training instances or see trainees' progress and training results.


## Summary of Training Instance
Provides a summary of the entire run of the training instance and allows the instructors to see the state of training runs.

![TI-summary](/img/user-guide-basic/training-agenda/training-instance/TI-summary.png){: .shadow .center .radius-image }

The first panel displays basic information about training instance, as shown in the above figure. Allows copying access token and provides a link to the detail of the assigned pool and training definition. Click on the ![Show results button](/img/buttons/show-results-button.png){: .inline-button } button to redirect to the [Analysis of Training Instance](#analysis-of-training-instance) page to see the progress and results of the trainees visualized on various graphs and in tables. The next button ![Cheating detection button](/img/buttons/cheating-detection-button.png){: .inline-button } redirects to the page [Cheating Detection Overview](../training-agenda/cheating-detection.md) where you can execute cheating detection methods on the training instance. The last button ![Export score button](/img/buttons/export-score-button.png){: .inline-button } downloads a CSV file with the score of each trainee. The buttons are available once the training instance has started.

The second panel displays basic information about training runs. These runs are either in the running or finished state. Clicking the expand button :material-chevron-down:{: .grey .icon } (next to the trainee's name) expands the row with additional information about the training run that displays correct answers for every training level and variable name if the training instance was created from [APG training definition](../../user-guide-advanced/trainings/trainings-overview.md#automatic-generation-problem-apg-in-linear-training-definition).

![TI-summary-trainee-detail](/img/user-guide-basic/training-agenda/training-instance/TI-summary-trainee-detail.png){: .shadow .center .radius-image }

## Analysis of Training Instance 
To see how the instance progresses and, after the training session, a summary of its trainees' results, a dedicated analysis page is available. Open it with the **Show Analysis** action on the [Training Instance Overview](#training-instance-overview) page or the **Show Results** button on the [Summary of Training Instance](#summary-of-training-instance) page. The visualizations are described in [Visualizations for Linear Training](visualizations/visualizations-for-linear.md#progress-of-training-instance) (progress) and [Visualizations for Linear Training](visualizations/visualizations-for-linear.md#results-of-training-instance) (results).
