## Images Overview

Provides a list of available images that can be installed on virtual machines. The page is available to sandbox designers, organizers and administrators; trainees cannot list the images. Each row contains the following values of image parameters:

* **Name**: The unique name of the image.
* **Default User**: User used to login to the virtual machine via GUI or connect via SSH.
* **Updated At**: Last time image was updated.
* **GUI Access**: Signals if graphical user interface is installed for the image.
* **Size (GB)**: The size of the image, in gigabytes.

Click a row or its extend button :material-chevron-down:{: .icon .grey} to show **detailed information** about the image. The attributes are laid out in as many columns as fit the width of the page:

* **OS Distro**: Common name of operating system distribution.
* **OS Type**: Linux or windows.
* **Disk Format**: The format of the underlying disk image specifies how the disk stores information.
* **Container Format**: Indicates whether the image also contains metadata about the virtual machine (bare = no metadata).
* **Min Disk**: Minimum amount of disk memory to boot image, in gigabytes.
* **Min RAM**: Minimum amount of main memory to boot image, in megabytes.
* **Visibility**: Public, private, community, shared.
* **Created At**: Time of the creation.
* **Tags**: Used to filter images.
* **Version**: Specifies the version of the image.

Checkbox **Only custom images** allows filtering of images that have the custom property `owner_specified.openstack.custom` set to `true`.

Checkbox **Only GUI access** allows filtering of images that have graphical user interface installed for the image.

The field **Filter by name** filters the images by their name.

![overview-images](/img/user-guide-basic/sandbox-agenda/images/overview-images.png){: .shadow .center .radius-image }
