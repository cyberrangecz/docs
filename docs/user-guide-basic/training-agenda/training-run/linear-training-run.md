## Training Runs Overview
The page consists of a panel providing [access to training](#1-access-training) and a list of [training runs](#2-training-runs). Trainees who allocate their own sandboxes also see the panel [Your Sandboxes](#3-trainee-sandboxes).

![TR-overview](/img/user-guide-basic/training-agenda/training-run/TR-overview.png){: .shadow .center .radius-image }

### 1. Access Training
Enter the access token prefix and the 4-digit PIN provided by the instructor of the training instance into the two fields shown in the above figure. By clicking on the ![Access button](/img/buttons/access-button.png){: .inline-button } button, the system checks if there is an active training instance with a corresponding access token. What happens next depends on the training instance:

* In a [managed](../training-instance.md#managed-and-unmanaged-instances) training instance, the system checks if the pool of the training instance has a free sandbox. If it does, the trainee will access the training run (particular training) with an assigned unique sandbox.
* In an unmanaged training instance, the trainee gets a sandbox of their own, see [Trainee Sandboxes](#3-trainee-sandboxes).

!!! note
    If a trainee has already accessed a training run in a particular training instance and hasn't finished it yet, the training run will be resumed.
    If a trainee has finished the training run, entering the access token again opens the results of that training run. To enable another run of the same training, the instructor can delete the old run on the [Training Instance Detail](../training-instance.md#training-instance-detail) page.

### 2. Training Runs
It lists all training runs of the logged-in trainee. Each table row represents a training run of a particular training instance. The training run can be unfinished or finished. An unfinished run can be resumed using the :material-launch:{: .blue .icon} button or entering the access token in the Access Training panel.
A trainee can view the results of the finished training run by clicking the :material-poll-box:{: .blue .icon} button.

The ![MITRE attack techniques button](/img/buttons/mitre-attack-techniques-button.png){: .inline-button } button above the table opens the [MITRE ATT&CK matrix](../training-definition/mitre-attack-matrix.md), which can also show only the training the trainee has played.

### 3. Trainee Sandboxes
Where the platform allows it, trainees of an unmanaged training instance allocate their own sandboxes. When a trainee enters the access token of such a training instance, the platform starts building a sandbox for them. The trainee enters the training run once the sandbox is ready. Until then, a window explains what to do:

* **Sandbox not ready**: the sandbox is still being built. Once it is ready, enter the access token again or resume the training run in the table.
* **Sandbox failed**: the sandbox failed. Remove it in the **Your Sandboxes** panel, then enter the access token again to get a new one.
* **Sandbox being removed**: wait until the sandbox is gone, then enter the access token again to get a new one.
* **Sandbox limit reached**: a trainee can have only one sandbox at a time. The window names the training whose sandbox blocks a new one. Finish that training run or remove its sandbox, then enter the access token again.
* **Sandbox missing**: the training run has no sandbox any more. Enter the access token again to get a new one.
* **New sandbox being prepared**: the previous sandbox of the training run is gone and a new one is being built. Once it is ready, enter the access token again or resume the training run in the table.

While a trainee has a sandbox of their own, the **Your Sandboxes** panel is shown next to the Access Training panel. It shows the training the sandbox belongs to and its state, for example **Waiting to be built**, **Being built** with the current stage, **Ready**, **Building failed**, **Being removed**, or **Removal failed**. The panel refreshes itself while a sandbox is being built or removed. To remove a sandbox, click :material-delete:{: .red .icon} and confirm with **Remove**. Everything the trainee did in the sandbox is lost.

Finishing a training run removes its sandbox. Depending on the platform configuration, trainee sandboxes are also removed automatically after a time limit (24 hours by default).

## Training Run

In the training run, trainees will go through predesigned levels. There is a bar listing all of the levels in order at the top of the training run page. Visited levels are highlighted in blue :material-checkbox-blank-circle:{: .blue .icon}, the currently selected level is highlighted in gold :material-checkbox-blank-circle:{: .gold .icon}, and non-visited are in grey :material-checkbox-blank-circle:{: .grey .icon}. If backward mode is enabled by an instructor, a trainee can move between visited levels by clicking the level in the bar. In the current version, there are four types of levels available ([Assessment](#1-assessment-level), [Info](#2-info-level), [Access](#3-access-level), and [Training](#4-training-level)).

![level-bar](/img/user-guide-basic/training-agenda/training-run/TR-level-bar.png){: .center .radius-image .shadow }

### 1. Assessment Level
At the assessment level, a trainee must answer the different types of questions. Assessment can be a questionnaire or test. If it is a test, the trainee should try his best to get the best score because questions are scored. Some of the questions can be required and must be answered to proceed to the next level.

There are three types of questions:

* **Free Form Question (FFQ)**: Trainees are asked to provide the text answer to the predefined field.
* **Multiple Choice Questions (MCQ)**: Trainees are asked to select only correct answers from the choices offered as a list.
* **Extended matching item (EMI)**: Trainees are asked to pair rows and columns.

![TR-assessment](/img/user-guide-basic/training-agenda/training-run/TR-assessment.png){: .center .radius-image .shadow }

### 2. Info Level
The info level provides important information to trainees in text form.

!!! tip
    The text of a level can contain training materials attached by the designer of the training, such as images, audio and video recordings, or other files. Images, recordings and text files are shown directly in the level, and every material can be downloaded.

![TR-info](/img/user-guide-basic/training-agenda/training-run/TR-info.png){: .center .radius-image .shadow }

### 3. Access Level
The access level provides information to trainees on how to access cloud or local sandbox.

![TR-access](/img/user-guide-basic/training-agenda/training-run/TR-access.png){: .center .radius-image .shadow }

### 4. Training Level
The trainee must complete the assignment specified on the page's left side at the training level. On the right side, the sandbox topology supplemented by legend is displayed. The layout of the topology can be changed with the controls panel (see the following figure):

![TR-training](/img/user-guide-basic/training-agenda/training-run/TR-training.png){: .center .radius-image .shadow }


#### Hints

If a trainee is stuck on the training level, they can **reveal hints** by clicking the ![Hints button](/img/buttons/hint-button.png){: .inline-button } button. Hints are revealed one by one, and each revealed hint will **cost** the trainee some **points** that could be awarded at the given level. The amount of lost points is specified by the [training definition](/user-guide-basic/training-agenda/training-definition/linear-training-definition/#i-training-level) for each hint. The trainee can reveal as many hints as they want, but the more hints they reveal, the fewer points they can get for completing the level.

#### Solution
If hints are not enough, the trainee can **reveal the solution** by clicking the ![Solution button](/img/buttons/solution-button.png){: .inline-button } button. Solution reveal will cost the trainee all of the points that could be awarded at the given level. Similarly to hints, the solution is specified by the [training definition](/user-guide-basic/training-agenda/training-definition/linear-training-definition/#i-training-level) for each training level.

#### Submit
When the trainee finds out the answer for the current training level, they can proceed to the next level by typing the answer to the input field and submitting it by clicking the ![Submit button](/img/buttons/submit-button.png){: .inline-button } button in the control panel.

#### Topology

The right side of the training level page contains the topology of the sandbox assigned to the training run. Inside the topology panel is a representation of the sandbox network topology. Each node in the topology represents a machine in the sandbox, and edges represent network connections between machines.

The topology is interactive. The panel can be resized and collapsed. The nodes can be rearranged by dragging and the viewport can be dragged and zoomed in and out.

There are 4 types of nodes in the topology:

* **Internet**: Is the root node of the topology, and it represents the internet connection to the sandbox
* **Router**: Represents a router machine in the sandbox - **can be connected to**.
* **Network**: Represents a network of the router in the sandbox
* **Host**: Represents a host machine in the sandbox - **can be connected to**.

The nodes form a hierarchy, where the internet is the root node, routers are the children of the internet, networks are the children of routers, and hosts are the children of networks.

Right-click on the selected network node (host or router), the following menu will be opened:

![TR-host-options](/img/user-guide-basic/training-agenda/training-run/TR-host-options.png){: .center .radius-image .shadow style="max-height: 150px;"}

* **Open Console**: Connect to the particular network node's Command Line Interface (CLI) using the Apache Guacamole. When you connect to the Guacamole, you will see the following console in a new tab inside the topology panel.

    ![TR-guacamole-cli](/img/user-guide-basic/training-agenda/training-run/TR-guacamole-cli.png){: .center .radius-image .shadow style="padding: 1rem; background-color: black;"}

* **Open GUI**: Connect to the particular network node's Graphical User Interface (GUI) using the Apache Guacamole. This option might not be visible if the VM does not have GUI configured.

    ![TR-guacamole-gui](/img/user-guide-basic/training-agenda/training-run/TR-guacamole-gui.png){: .center .radius-image .shadow }

* **Open ... in new Window**: Opens either CLI or GUI console in a new browser tab.

!!! warning
    All the above options of connecting to the corresponding VM require correct login credentials. Upon entering invalid credentials, the Guacamole connection will be closed immediately.

!!! tip 
    **Double-click** a node to instantly **open CLI**.

The options for connecting through Apache Guacamole are available only if the platform offers browser-based access to the sandbox.

When the console needs extra steps for the keyboard or clipboard, an info icon :material-information-outline:{: .grey .icon} is shown in the console. Hover over it to see the notes:

* On a Mac, the **Cmd** key arrives in the console as **Ctrl**, the modifier the remote system uses for shortcuts. In a terminal session, **Cmd**+**C** therefore interrupts the running command; copy with **Cmd**+**Shift**+**C**. In a graphical session, the right **Cmd** key arrives as the **Windows** key.
* In a graphical session where the browser does not synchronize the clipboard automatically, paste text in two steps. Copy the text outside the console, press **Ctrl**+**V** (**Cmd**+**V** on a Mac) to pass it to the session, and then paste it with the shortcut of the remote shell, usually **Ctrl**+**Shift**+**V** (**Cmd**+**Shift**+**V** on a Mac).

#### SSH and VPN Access
In addition to connecting to the sandbox using Guacamole, it is also possible to connect to the sandbox machines from your own computer. The card in the corner of the topology panel offers the access methods enabled on the platform:

* **SSH Config**: Downloads the ZIP archive with the configuration of a user SSH access to the respective sandbox. More about SSH access can be found in [Sandbox SSH Access](../../../user-guide-advanced/sandboxes/sandbox-access.md#user-access).
* **VPN connection**: Opens a panel showing how to connect to the sandbox over VPN. The panel shows the command to **connect to the sandbox** and the command to **disconnect from the NetBird network**, each with a copy button, and a command to deregister your computer. The NetBird client must be installed on your computer; the panel links to its installation guide. If the sandbox has no VPN access configured, the panel says so.

## Training Run Results

When the trainee finishes a training run, they will see the visualization of their and the other players' behavior in training. The visualization is described in detail in [Visualizations for Linear Training](../visualizations/visualizations-for-linear.md#for-trainees).
