**About Docker we have 2 dockers:**

There are two versions of Docker – Docker CE (Community Edition) and Docker EE (Enterprise Edition). If you have a small-scale project, or you’re just learning, you’ll want to use Docker CE.

**Prerequisites**

Ubuntu 18.04 64-bit operating system
A user account with sudo privileges
Command line / terminal (CTRL-ALT-T or Applications menu > Accessories > Terminal)
Docker software repositories (optional)

### Install Docker on Ubuntu Using Default Repositories

**Step 1: Update Software Repositories**

As usual, it’s a good idea to update the local database of software to make sure you’ve got access to the latest revisions.
Therefore, open a terminal window and type:
> sudo apt-get update
Allow the operation to complete.

**Step 2: Uninstall Old Versions of Docker**

Next, it’s recommended to uninstall any old Docker software before proceeding.
Use the command:
> sudo apt-get remove docker docker-engine docker.io


