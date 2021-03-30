## Linux Docker images

The pipeline-mvp uses Linux Docker images.  For those with Windows OS machines, Docker Desktop allows you to run Linux Docker images by leveraging WIndow's Windows Subsystem for Linux (WSL) feature.

Despite this compatibility, there are still several issues.  Currently, the project has several shell scripts in the _/scripts/_ directory which are used to build the Docker image, and start and stop the Docker container.  In the future, this should be converted to Docker Compose so that building and starting the container is OS independent.  However given that they are currently shell, the easiest thing to do is run these using bash within a Linux distro in WSL.

### Install Docker Desktop in Windows.  
Go through the dialogue boxes.  This will enable WSL so that Linux images work on Windows.

### WSL configuration
Now you have WSL enabled, change the default version to WSL 2 which brings greater compatibility with Linux binaries than WSL 1.  In command prompt:

`wsl --set-default-version 2`

Now install a Linux distribution of your choice through the Microsoft Store.  Start > Microsoft Store the search for the distro.  I have had good success with Ubuntu 20.04 LTS. 

Now make sure we use WSL 2 rather than WSL 1 for the distro.  In command prompt (though you will have to change the name of the distro to the one you downloaded:

`wsl --set-version Ubuntu-20.04 2`

At this point the default WLS 2 distro might be docker-desktop-data which does not include Bash (essential for running shell scripts).  Change the default WSL 2 distro to Ubuntu:

`wslconfig /setdefault Ubuntu-20.04`

You can now run bash scripts.  From command prompt run   'bash <sh file>'.  Or to enter your 'wsl' from command prompt to enter your linux command.  Finally you can enter your distro through Start > Ubuntu 20.04 LTS.

### Install Docker on your Linux distro as well as your Windows.
Your Linux distro is a separate environment from Windows.  As we want to start the container from the WSL Linux distro we need to ensure Docker is installed here.  Note that the Linux Docker and Windows Docker installations appear to integrate so that you can start containers within WSL but also see and manage the containers through the Windows GUI.  To install Docker in your Linux distro: open the command line Start > Ubuntu 20.04 LTSh, then:

`sudo apt-get install docker`


### GitHub repos on WSL vs Windows
You can now download this GitHub repo and use the shell scripts to start the container.  Note, with line breaks:  WSL is expecting Linux line breaks but if you download the GitHub repo in Windows, it will have Windows line breaks.  The easiest solution is to download the repo through your Linux distro.

Bash needs Linux line breaks.  Open your distro:  Start > Ubuntu 20.04 LTS.  Install Docker (this will integrate with your Windows install so you can see things running through the Windows GUI).

 
To see where your data is being saved on your Windows hard drive run
`windows.exe .`