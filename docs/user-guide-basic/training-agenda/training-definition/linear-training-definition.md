## Linear Training Definition Overview
This page lists all definitions available to the instructor (the instructors can see only the ones they create or the ones they are co-authors of). In the top right corner are located buttons ![Create button](/img/buttons/create-button.png){: .inline-button } and ![Upload button](/img/buttons/upload-button.png){: .inline-button } that are used to [add a new definition](#add-a-new-definition) into the CyberRangeCZ Platform portal. In the following table, each row represents one training definition. The last column of this table contains actions :material-pencil:{: .blue .icon} &nbsp; :material-delete:{: .red .icon} &nbsp; :material-file-multiple:{: .blue .icon} &nbsp; :material-cloud-download:{: .blue .icon} &nbsp; :material-eye:{: .blue .icon} &nbsp; :material-lock:{: .red .icon}/:material-lock-open-outline:{: .red .icon} that can be executed on a given training definition. Click on the training definition name to redirect to the [detail page](#linear-training-definition-detail).

![TD-overview](/img/user-guide-basic/training-agenda/training-definition/TD-overview.png){: .center .radius-image .shadow }

!!! info
    Users with the role `ROLE_TRAINING_ADMINISTRATOR` can see all the training definitions.

??? pencil "Edit"

    Click the button, and the training definition editor page will be opened:

    ![TD-edit-panel](/img/user-guide-basic/training-agenda/training-definition/TD-edit-panel.png){: .center .radius-image .shadow }

    Here the instructor can use given panels to edit a training definition in the same fashion as [creating a new definition](#1-create-a-new-definition). Changes to the definition and its levels need to be saved with the ![Save button](/img/buttons/save-button.png){: .inline-button } button.

    !!! info
        The instructor can only change a training definition that is **Unreleased** and not used by any training instance. **Released** and **Archived** definitions, and definitions used by a training instance, cannot be changed. The editor then shows the reason, for example *Editing is disabled: 1 training instance uses this definition.*

??? trash-can "Delete"

    Click the button, and the following confirmation window will be opened:

    ![TD-delete-panel](/img/user-guide-basic/training-agenda/training-definition/TD-delete-panel.png){: .center .radius-image .shadow style="max-height: 150px;" }

    After confirming, the given training definition will be deleted from the CyberRangeCZ Platform portal.

    !!! info
        Training definitions used in any **training instance** cannot be deleted.

??? clone "Clone"

    Click the button, and the following window will be opened:

    ![TD-clone-panel](/img/user-guide-basic/training-agenda/training-definition/TD-clone-panel.png){: .center .radius-image .shadow style="max-height: 200px;" }

    Here the instructor can change the name of the new training definition that will be added to the CyberRangeCZ Platform portal. The contents of this new definition will be identical to the original training definition.

??? download "Download"

    Click the button to export the respective training definition into a file that can be downloaded into the local machine. A definition with [training materials](#content-editor-and-training-materials) is exported as a ZIP archive containing the definition and its materials; any other definition is exported as a file in JSON format. This file can be used to [upload](#2-upload-definitions-from-files) a given definition back into the CyberRangeCZ Platform portal.

??? preview "Preview"

    Click the button to show how the training definition will look from the trainee's perspective. Solution and hints are automatically revealed in the preview of the training definition, but they remain hidden during the training run and can be revealed by clicking the respective button. Stepper can be used to navigate between levels.

    ![TD-preview](/img/user-guide-basic/training-agenda/training-definition/TD-preview.png){: .center .radius-image .shadow }

    !!! info
        Sandbox topologies in the preview are mocked and not connected to any real sandbox, so they cannot be used to access any virtual network.

??? lock "Release"

    Click the button to change the definition state to **Released**.
    Released definitions cannot change their content, but their state can be changed to either **Unreleased** or **Archived**.

??? unlock "Unrelease"

    Click the button to change the definition state to **Unreleased**.
    Unreleased definitions allow the instructor to edit the content inside them and change its state to **Released**.

??? archive "Archive"

    Click the button to change the definition state from **Released** to **Archived**.
    Archived definitions cannot change their **Archived** state and can no longer be modified.

## Add a New Definition
There are three approaches on how to create a new training definition.

1. [Create a new definition](#1-create-a-new-definition) from scratch.
2. [Upload definitions](#2-upload-definitions-from-files) from JSON or ZIP files.
3. The last approach is to clone an already existing definition. More about it is written in the previous [subsection](#linear-training-definition-overview)).

### 1. Create a New Definition
To create a new training definition, click on the top right button ![Create button](/img/buttons/create-button.png){: .inline-button }. It will open the training definition editor page.

#### Create Linear Training Definition Panel
In the first panel of the training definition editor, the instructor can edit fields that describe the new definition. When the instructor is done, they can click on ![Save button](/img/buttons/save-button.png){: .inline-button } button that will create a new definition and redirect them to the edit page for training definition. It will allow the instructor to edit **designers** and **levels** of the definition.

![TD-create-panel](/img/user-guide-basic/training-agenda/training-definition/TD-create-panel.png){: .center .radius-image .shadow }

#### Levels Panel
This panel is part of the [Create Linear Training Definition Panel](#create-linear-training-definition-panel), where the instructor can add, delete, and edit training levels of the training definition.

![TD-edit-levels](/img/user-guide-basic/training-agenda/training-definition/TD-edit-levels.png){: .center .radius-image .shadow style="height: 200px !important;"}

To add a new level, the instructor can click ![Add button](/img/buttons/add-button.png){: .inline-button } that will roll down a menu in which the instructor can choose a type of the new level:

![TD-levels](/img/user-guide-basic/training-agenda/training-definition/TD-levels.png){: .center .radius-image .shadow style="max-height: 200px;"}

Adding, deleting, moving, and editing levels changes nothing until the instructor clicks the ![Save button](/img/buttons/save-button.png){: .inline-button } button at the top of [Create Linear Training Definition Panel](#create-linear-training-definition-panel). The button saves the definition together with all its levels.

!!! tip
    To change the order of levels, use the drag-and-drop mechanism. Select a level in the level bar by "grabbing" it and dragging it to a different position.

#### Content Editor and Training Materials
The texts of levels, such as the content of a level or the solution of a training level, are written in Markdown. The editor has two modes:

* **Raw** shows the Markdown source.
* **Preview** shows the text as a trainee will read it. Click a block of text to edit its source in place.

The toolbar of the editor helps with formatting, and the **Expand editor** button opens the editor in a larger window.

Levels can contain training materials, such as images, audio and video recordings, text files, or any other files. Open the **Training materials** panel in the toolbar of the editor to manage the materials of the definition:

* Click **Browse files** to add files, or drag files from your computer onto the editor.
* Drag a material from the panel into the text to insert it at that position.
* Filter the materials by file name or file suffix.
* Remove a material with :material-delete:{: .grey .icon}.

Inserted materials are shown as cards: images, audio and video recordings, and text files can be viewed directly in the level, and other files are shown as a card with the file name. Trainees see the materials in the levels of the training run and can download them.

The **Training materials** button shows how many materials the definition has and how much of its storage they use. The materials of one definition can take up to 200 MB by default. Materials are saved together with the definition by the ![Save button](/img/buttons/save-button.png){: .inline-button } button.

##### I. Training Level
At the training level, a trainee can access a virtual network inside the sandbox to find a solution to the assignment. The instructor can fill this form to specify details of the new level. The correct answer is entered into one field: **Correct Answer - Static** holds the answer itself, and when **Variant Answers** is checked, the field changes to **Correct Answer - Variable Name**. Training definition is considered [APG](../../../user-guide-advanced/trainings/trainings-overview.md#automatic-generation-problem-apg-in-linear-training-definition) if ***Variant Answers*** is checked, and ***Correct Answer - Variable Name*** is filled. **Variant Answers** also require a specific sandbox definition that defines specified **variable name**. If variable names do not match between training definition and sandbox definition, you will get notified during training instance creation.

The form also contains the options **Solution reveal grants 0 points** and **Commands required**. The latter marks a level that must be completed with commands; cheating detection warns about such levels solved without them.

![TD-TL-panel](/img/user-guide-basic/training-agenda/training-definition/TD-TL-panel.png){: .center .radius-image .shadow }

Under the training level editing form, there is an additional **Hints** panel that the instructor can use to create, delete and edit hints associated with a given training level.

![TD-hint-panel](/img/user-guide-basic/training-agenda/training-definition/TD-hint-panel.png){: .center .shadow .radius-image }

A new hint can be added with the ![Add button](/img/buttons/add-button.png){: .inline-button } button and edited with the following form. The **Hint Penalty** must be a whole number from 0 up to the points of the level that are not yet taken by the other hints. To change the order of hints, use the drag-and-drop mechanism.

![TD-hint-edit](/img/user-guide-basic/training-agenda/training-definition/TD-hint-edit.png){: .center  .shadow }

Under the hints panel, there is a **MITRE ATT&CK Techniques** panel that the instructor can use to add techniques associated with a given training level. Type into the field and pick a technique from the suggestions; only suggested techniques can be added, and techniques already on the level are greyed out.

![TD-mitre-techniques-assign](/img/user-guide-basic/training-agenda/training-definition/TD-mitre-techniques-assign.png){: .center .radius-image .shadow }

Under the MITRE ATT&CK techniques panel is an **Expected Commands** panel that the instructor can use to add commands which should be used to solve a given training level. This functionality will be further enhanced as a part of a future release related to cheating detection.

![TD-expected-commands](/img/user-guide-basic/training-agenda/training-definition/TD-expected-commands.png){: .center .radius-image .shadow }

##### II. Assessment Level
At the _assessment level_, the trainees answer a list of questions. Content of this level can be edited with the following form.

![TD-AL-panel](/img/user-guide-basic/training-agenda/training-definition/TD-AL-panel.png){: .center .radius-image .shadow }

Under the assessment level editing form, there is an additional **Questions** panel to create, delete and, edit questions associated with the given assessment level:

![TD-questions-panel](/img/user-guide-basic/training-agenda/training-definition/TD-questions-panel.png){: .center .radius-image .shadow }

The instructor can choose to create a test or questionnaire, so the creation of the question may differ based on the type of assessment. A new question can be added with the ![Add button](/img/buttons/add-button.png){: .inline-button } button that will roll down the menu where the instructor can choose a type of the new question:

![TD-question](/img/user-guide-basic/training-agenda/training-definition/TD-question.png){: .center .radius-image .shadow }

Each type has its specific editing form.

![TD-FF-question](/img/user-guide-basic/training-agenda/training-definition/TD-FF-question.png){: .center .radius-image .shadow }

![TD-MC-question](/img/user-guide-basic/training-agenda/training-definition/TD-MC-question.png){: .center .radius-image .shadow }

![TD-EMI-question](/img/user-guide-basic/training-agenda/training-definition/TD-EMI-question.png){: .center .radius-image .shadow }

##### III. Info Level
In the _info level_, the trainees read the content of the information written by the instructor in the following form. Besides the title and the content, the instructor sets the estimated duration of the level in minutes.

![TD-IL-panel](/img/user-guide-basic/training-agenda/training-definition/TD-IL-panel.png){: .center .radius-image .shadow }

##### IV. Access Level
In the _access level_, a trainee is provided with information on accessing the cloud or local sandbox. Either cloud or local content is displayed during a training run based on the selected environment in a training instance. In local content, special placeholder variables can be used. The specific variables are listed in the level description below. To use it, they need to be placed in curly brackets inside the text. The variables are then replaced by actual values when the content is displayed to a trainee. A trainee must submit a passkey to proceed to the next level. Passkey can be provided to trainees by an instructor or can be mentioned in the training level content. The instructor also sets the estimated duration of the level in minutes.

![TD-ACL-panel](/img/user-guide-basic/training-agenda/training-definition/TD-ACL-panel.png){: .center .radius-image .shadow }

#### Designers Panel
In the second panel of the training definition editor, the instructor can add and remove designers from the definition.

![TD-edit-designers](/img/user-guide-basic/training-agenda/training-definition/TD-edit-designers.png){: .center .radius-image .shadow }


### 2. Upload Definitions From Files
To upload training definitions, click in the **Linear Training Definition Overview** on the top right ![Upload button](/img/buttons/upload-button.png){: .inline-button } button. It will open the following window:

![TD-upload-panel](/img/user-guide-basic/training-agenda/training-definition/TD-upload-panel.png){: .center .radius-image .shadow  style="height: 300px;"}

Select or drop one or more files with training definitions that have been downloaded from the platform: JSON files, or ZIP archives of definitions with training materials. For each file, the window shows a preview card with the title of the definition, the number of levels of each type, the estimated duration and, for a ZIP archive, the number and size of the attachments. A file that cannot be imported is marked with the reason, for example an adaptive training definition (a definition with phases), as adaptive training is no longer supported. The **Confirm** button is enabled only when every selected file can be imported. The files are then uploaded one after another; a failed file is reported by its name and does not stop the others.

This use case is useful when the instructor wants to re-use the training definition stored in the past. Try downloading and uploading an [example training definition](https://github.com/cyberrangecz/library-demo-training/blob/master/training.json) prepared by our team.

## Linear Training Definition Detail
This page provides detail of the selected training definition in two panels. The first panel displays elementary information regarding the number of levels, when it was last edited, its estimated duration, and its current state. On the other hand, the second panel describes definition levels in detail. Detail for a particular level may vary based on its type and can be opened by clicking the expand button  :material-chevron-down:{: .grey .icon } (on the opposite side to the level name). The detail page provides an option to expand or collapse these details for all levels at once.

![Linear-definition-detail](/img/user-guide-basic/training-agenda/training-definition/TD-detail.png){: .center .radius-image .shadow }

Info level detail contains only content of the level. However, Assessment level detail sums all necessary information about the level together with its questions and correct answers.

![Assessment-level-detail](/img/user-guide-basic/training-agenda/training-definition/TD-detail-assessment-level.png){: .center .radius-image .shadow }

Training level detail sums all necessary information about the level together with its content, solution, and possible hints.

![Training-level-detail](/img/user-guide-basic/training-agenda/training-definition/TD-detail-training-level.png){: .center .radius-image .shadow }
