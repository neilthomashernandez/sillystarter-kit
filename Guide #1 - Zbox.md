This is a project started by Tommy Hernandez to provide an all-in-one 'kit' that provides the basic hardware and devices to begin one's homelabbing journey to facilitate learning and provide hands on experience. This guide is written from a first-person perspective, so the use of “I” reflects my (Tommy Hernandez) personal experiences, recommendations, and lessons learned homelabbing. Try to read it as if I am over your shoulder or teaching a class walking you through the document and in my voice. 

**Hardware: the parts of a computer that can be kicked**

## I. Getting Started
Here's what this kit covers, what you'll need to get started and what we will be going over

### Objectives
- Installing Linux Distros (Ubuntu Server and Open Media Vault)
- Basic Linux commands 
- Use SSH to remotely work on another computer
- Get comfortable using the terminal/command line 
- Host services using Docker Containers and access them from other systems in the network
- Basic hardware and service monitoring
- Get familiar with some tools/apps
- Setup a NAS and map a drive in Windows and Linux

### Provided Hardware 
- Three ZOTAC ZBOX CI320 Nano
	```
	CPU: Intel Celeron N2930
		- 4 cores 4 thread
		- Base Frequency: 1.83 GHz 
		- Burst Frequency: 2.16 GHz
	RAM: 4 GB DDR3 SO-DIMM 
	Storage: 250 gb samsung 2.5 sata SSD
	Graphics: Integrated Intel HD Graphics
	Networking: Gigabit Ethernet
	Video Ports: 1x HDMI, 1x DisplayPort
	USB Ports: 4x USB 3.0, 2x USB 2.0
	Cooling: Fanless (100% silent)
	Power Supply: 19V DC, 40W external adapter
	```
- 5-port 1gig unmanaged (dumb) switch
- Three custom length Cat5e Ethernet cables
- One long cat6 Ethernet cable
- 3D Printed Frame/Minirack that uses **M3**
- USB to case fan adapter 
- 140 mm Case fan
- USB to SSD Adapter 
- 500GB 2.5 Crucial SSD 
- Power Strip
- M3 Allen Wrench
  
### User Hardware Requirements 
- Home Internet (ISP router) 
- A personal computer that will act as your workstation
- An extra monitor (HDMI or DP) and cable
- Flash Drive(s)

### Setting Expectations 
The provided computers (Zbox) is quite old and does not have high computing capabilities compared to any computer made in the past 5 years. However, you will find out that these devices will be capable of hosting several services concurrently which should inform you that the hardware computing requirements needed to run a modest homelab isn't that high. At times, **these devices can be slow so be patient** despite the light load that we will mostly do. 

We will not be going over VLANs or any special networking as this is focused on services and hosting and we do not have a router in this setup. 

The Zboxes do not have any active cooling (there are no fans) on them. **Sometimes when the utilization is high and sustained, it can get quite hot. Please use the USB Fan** to provide some airflow through the cluster.

The guide is made by just some dude who tried his best so don't expect the guide to be perfect, I tried to put myself in the shoes of a beginner and listed things step by step, but I can't guarantee perfection. In addition, the computing and sysad world is moving at an extra fast pace lately, so things in this guide can be out to date. With that, I expect you that if you encounter issues, you do your best at googling, asking people, ai (no, ai doesn't count as people which is why they are another line), read through documentation, etc. 

This guide will only utilize 2 of the Zboxes provided. The third Zbox is intentionally left open for you to decide what you want to deploy and experiment with.

I believe a big part of homelabbing is the learning process and the wonder of finding new things. This can happen through time spent googling, researching, watching videos, etc. and having the confidence that you can possible deploy that is very rewarding. 

However, I am aware as well that due to limited hardware, it is understandable to be hesitant on experimenting or trying out something new when the risk of breaking something on a device that is working properly is possible. The whole, *if it ain't broke, don't fix it* is definitely a mantra that I can empathize with. Which is why I left the third Zbox unused. 

## II. Naming Reference and Semantics
- I will be referring to the Zotac ZBOX(s) as just **zbox** to keep it short and simple. 
	- We will then refer to them based on the OS installed 
- **switch** refers to the unmanaged switch that came with the SillyStarter.
- When referring to IP addresses, since I will not know how your networking goes, I will refer to your IP as **192.168.1.###** just make sure you are aware of yours, keep track of it and modify any command that requires the IP address. 
- I will use **CLI/Terminal/shell/ssh** interchangeably, just use whatever contextually make sense
- If you do take some liberty to edit the commands I provide, be careful for future commands as they can change based on previous results so be aware. I DO RECOMMEND that you do this occasionally to get more comfortable with it and to get the brain juices working regardless of how simple tasks are. 
- I at times will use **Container/Service** interchangeably referencing the docker container or the service.

## III. Connecting Everything (5 mins)
- Plug in the power cable for the Switch and the 3 Zboxes.
- Plug in the ethernet cable to each of the Zboxes into the switch, ideally on ports 2, 3, and, 4. One of the ethernet cables is shorter so use that one for the center Zbox
- Connect the switch to your router (or personal switch).
	- If you are able to, connect a device to the switch right now that can test if you are able to get an IP address and reach the internet.
	- **If you wish to ditch the Switch completely, feel free to do so.** We will not be configuring any static IP addresses at all unless you want to do that yourself since that is actually best practice. 

## IV. Workstation Setup (15 minutes) 
This section will go over some of the software and tools that we will be using

**Rufus** or **Balena Etcher** - application that formats and create bootable drives 
- Install Rufus on your system. Here is the official site: https://rufus.ie/en/ feel free to use either the standard or portable installer
- Install Balena Etcher on your system. Here is the official site: https://etcher.balena.io/

**ssh** - industry standard secure protocol for remoting in to other devices into the command line. 
- Install/Setup SSH Client on your system, open powershell or terminal and run the following to see if you have the ssh client:
```powershell
ssh -V
```
- If you get something like "OpenSSH_for_Windows9.x###" then you are good, otherwise run the following to install it: 
```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server
```


**OPTIONAL: devolutions Remote Desktop Manager (RDM)** - All in one remote connection workspace. Provides a neat and all in one GUI for managing multiple remote connections including ssh, RDP, VNC, rust desk, and many others. I will not teach you how to use it, just find a guide or just press buttons, I think you can figure that out. Whenever I mention to ssh or access your server, feel free to use this tool. 

**Minecraft** - Part of this project is that we will be hosting a Minecraft server. This was one of the things I learned early on in my journey of homelabbing since it was something that was adjacent to both my interest, my wallet, and what I was learning during that time and I believe it still is a good example of what can be self hosted. **If you don't have it, feel free to just skip the parts we launch Minecraft, but still go through the technical stuff still.** I am not forcing you to buy a 17 year old game. 


## V. Ubuntu Server - General Purpose Server OS Install (45 mins)
We will install Ubuntu Server LTS on one of the Zboxes. This server will act as the primary server that will be hosting several services. We are using Ubuntu Server LTS because it is stable, beginner-friendly, googleable, easy to troubleshoot and has plenty of guides. 

### Setup Install Media (10 mins)
- Acquire a Ubuntu Server 24 LTS .iso from: https://ubuntu.com/download/server/thank-you?version=24.04.4&architecture=amd64&lts=true 
- Flash it using Balena Etcher with defaults Or if Rufus flash it with: MBR Partition Scheme and ISO Image Mode

### Prepping the Device (15 mins)
- Stick in one of the Zboxes in one of the USB 3.0 ports, (the ones in the back) otherwise the OS install will take longer
- Open the *bios* to menu using the **Delete** key
- Set the following: 
	- Features > SATA Config > AHCI
	- Boot > Boot Mode > Legacy Only
	- Boot > OS Selection > Windows 8.X
	- Boot > Launch PXE Option Rom > Disabled 
	- Power > LAN Wakeup Support > Enabled 
- Save and Exit > Save Changes and Exit, device will reboot
- Open the **bios again** to menu using the **Delete** to review the changes did get applied (For some reason, sometimes it doesn't take the changes from my experience)
- Once confirmed, save and exit and reboot the device 
- Open the *boot device selection* to menu using the **F8** key
- Select the USB Drive
- On the Grub Loader (initial screen), select **Try or Install Ubuntu Server**
- The following will now be the install wizard, use your best judgement whenever applicable

### Ubuntu Server Wizard (30 mins)
- Go through the wizard and go through the selections 
	- Language Screen: English 
	- Installer Update Available: Update to the new installer if available (installer will restart if do)
	- Keyboard Layout: English (US)
	- Type of Installation: Default Ubuntu server
	- Network Configuration: Wait until it gets an IP (Hoping you have DHCP, otherwise, just manually add an IP)
	- Proxy Address: Blank / Default
	- Ubuntu Archive Mirror Config: Wait until test completed or passed
	- Storage Configuration: Keep defaults (Use Entire Disk and Setup disk as an LVM Group checked)
	- Default on the next storage window and Select Continue on the confirm destruction window
	- Profile Configuration: Fill these out yourself and make sure to remember!!!
	- Ubuntu Pro Skip 
	- SSH Configuration > Enable or Install OpenSSH 
	- Featured Server Snaps: select none
- It should now begin installing, be patient 
- Estimated time for the install ~15-20 minutes
- Once completed, there will not be an obvious window or congratulations message, the bottom buttons will just change to **Reboot Now** and view log, select Reboot now. 
- You will be informed to remove the installation medium and hit enter

### First Boot
- The device should now automatically boot into Ubuntu Server OS. If not, go to the BIOS and adjust the boot order
- Once you boot into the OS the Command Line will spit out a lot of commands, it would be ready to login once you get to a place where you get something like "hostname login: .... cloud-init [####] and in the bottom there is a section about END SSH HOST KEY KEYS 
- Hit Enter on your keyboard and you should get *hostname login:* 
- Input your username from the Profile Configuration during the wizard
- Password: will appear, input your password, no characters will appear to the right of it, just hit enter once you have typed it out. 
- If successful, you should get a "Welcome to Ubuntu 24.04 LTS" appear and a bunch of information about the device. 
- Congratulations! 
- Feel free to play around with Linux for now, some commands to try and be familiar with
- (Keep in mind you by default are located under /home/username)

### Linux Terminal Basics
Read through this section to learn the basic terminal shortcuts and commands that will help you navigate, manage, and troubleshoot a Linux system more efficiently.

#### Linux Commands
**cd** (Change Directory) - Changes your current directory. Use `cd [folder name]` to navigate. You can press **Tab** to autocomplete folder names.
**ls** (List) - Lists the files and folders in the current directory. Use `ls -l` for a detailed list or `ls -a` to include hidden files.
**cat** (Concatenate) - Displays the contents of a text file in the terminal. Example: `cat notes.txt`.
**chmod** (Change Mode) - Changes the permissions of a file or folder. Commonly used to make scripts executable, such as `chmod +x script.sh`.
**apt** (Advanced Package Tool) - Debian-based package manager used to install, update, and remove software.
  - `sudo apt update` - Updates the package list.
  - `sudo apt upgrade` - Installs available updates.
  - `sudo apt install [package]` - Installs a package.
  - `sudo apt remove [package]` - Removes a package.

#### Getting command documentation 
Linux includes built-in documentation for almost every command: 

**man** (Manual) - Opens the manual page for a command. Example: `man ls`.
	- Press **Q** to exit a manual page when using `man`.
**--help** - Displays a quick help page for many commands. Example: `ls --help` or `apt --help`.

#### Terminal Shortcuts
Pressing these shortcuts should help you navigate and interact with the terminal and processes

**Ctrl + C** (Interrupt) - Stops the currently running command or process. This is commonly used when a command is taking too long or you want to exit a running program.

**Ctrl + Z** (Suspend) - Temporarily pauses the current process and sends it to the background. The process is not stopped completely and can be resumed later.

**Ctrl + D** (EOF / Exit) - Exits the current terminal session or closes programs waiting for input.

**Ctrl + L** (Clear Screen) - Clears the terminal screen. This is the same as running the `clear` command.

**Tab** (Autocomplete) - Automatically completes commands, file names, and folder names.
  - Example: Typing `cd Doc` and pressing **Tab** may complete it to `cd Documents`.

**Up Arrow / Down Arrow** - Scrolls through previously entered commands.

#### Terminal Tips
- Linux commands are **case-sensitive**. `File.txt` and `file.txt` are considered different files.
- Most commands follow the format:
  - `command [options] [arguments]`
  - Example: `ls -la /home/user`
- If a command appears frozen, try pressing **Ctrl + C** before closing the terminal.
- When working over SSH, avoid closing the terminal while important commands are running unless you understand what will happen to the process.

### SSH into your server
- Open up a terminal or powershell on your system
- Run the following command, *you can get the IP address from the terminal on the server itself*. 
```
ssh username@192.168.1.###
```
- Since this is the first time you SSH in, there will be a Host Fingerprint Verification that occurs. Type in **Yes** to continue connecting, this will then add the server's fingerprint to your system and this message will not be asked in the future when you SSH with this method. However, some other tools will require you to do this again. 
- If you get the same Welcome screen you got during the first login during the first boot, congratulations, you are now remotely connected to that system and can use the terminal as if you are in front of the system
- From here on out, **you can simply copy paste from this guide into your ssh session** when running commands. You might have to just *right click the terminal* to paste
- Since we are let's go ahead and do some updates
```sh
sudo apt update
sudo apt upgrade -y
```
- Reboot the server since its a good idea to do so after upgrades
```sh 
sudo reboot
```

## VI. Docker Install (5 mins)
Docker is a platform that deploys applications inside lightweight, portable software packages called containers. Docker is the easiest way that I find these days to host services and tools. Documentation is widely available and most services now provide Docker Install instructions. 

### Oneshot script
You can install it this convenient script by docker itself:
```
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

### Manual Installation
If you want to install it manually to get more hands on experience, follow the instructions below: 

Add Docker's official GPG key:
```sh
sudo apt-get install ca-certificates curl
```
Create Docker's GPG key directory
```sh
sudo install -m 0755 -d /etc/apt/keyrings
```
Download Docker's GPG key
```sh
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
```
Set the correct permissions:
```sh
sudo chmod a+r /etc/apt/keyrings/docker.asc
```
Add the repository to Apt sources:
```sh
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
Update package lists
```sh
sudo apt update
```
Install docker, these should pull it now from the newly add repo
```sh
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### Verification
Check if the service is running, you should see something like: Active: active (running) 
```sh
sudo systemctl status docker
```
Now that we confirmed that the service is running, let us run the following command which pulls an image/container that all it does is runs a simple CLI that spits out "Hello World" in the shell: 
```
sudo docker run hello-world
```
should see something along the lines:
```
latest: Pulling from library/hello-world
e6590344b1a5: Pull complete
Digest: sha256:424f1f86cdf501deb591ace8d14d2f40272617b51b374915a87a2886b2025ece
Status: Downloaded newer image for hello-world:latest
Hello from Docker!
This message shows that your installation appears to be working correctly.
```
Success!

If you ever need to review docker commands, feel free to google or just run 
```sh
docker --help
man docker
```

## VII. Excalidraw - First Service Deployment (10 mins)
We will deploy Excalidraw as it is a simple web service that we can deploy. Excalidraw is a free, open-source virtual whiteboard that allows you to sketch diagrams. 

### Docker Run Basics
**docker run** is fundamentally the most used and most basic command to get a container up and running. 

Below is the command to deploy the Excalidraw container: 
```sh
sudo docker run -d --name excalidraw -p 5000:80 excalidraw/excalidraw:latest
```
There are a couple of switches added so let's try and go over them 
**-d** (Detached Mode) - runs the container in the background, *Without it Docker attaches your terminal directly to the container’s output stream. Closing your terminal will stop the container.* 
**-p** (Port Mapping) - Maps a port on the host machine to a port inside the container. Another way to look at it is that it creates a *redirect* or *route* or *rule* to send network traffic addressed to the server's port to a specific container's port. In order to find the port that the container uses, look at container documentation, usually this can be easily identified by seeing what their docker command is and just use that. This is used very frequently since it allows external traffic to reach the service running inside the container. **Keep in mind, each of the host port should be unique**. Lastly here is the format visualized:  
```
BroadcastedPort####:ContainerPort####
```
**-name** (name) - A name or string for the container made by you. There are many cases on online documentation that this isn't included, however *in my opinion*, **it should always be done/used** as sometimes the name can be generated, appended by numbers or what not. I would rather name it myself rather than leave it to someone else. **Container names are unique**, so make sure to name them well. 
**repo and project** - the last string is just the path that gets checked against the docker image library

### Deploying Excalidraw 
SSH on to your server and run the following command, based on what we learned earlier, feel free to modify: 
```sh
sudo docker run -d --name excalidraw -p 5000:80 excalidraw/excalidraw:latest
```
You should see that it tries to check locally if there is a container/image but then it will eventually pull it from the internet. Once you get terminal is done (you see your username), it has been deployed. Below is sample: 
```
Unable to find image 'excalidraw/excalidraw:latest' locally
latest: Pulling from excalidraw/excalidraw
8a4eeabc2c25: Pull complete
f18232174bc9: Pull complete
81bd8ed7ec67: Pull complete
61ca4f733c80: Pull complete
b464cfdf2a63: Pull complete
34a64644b756: Pull complete
39c2ddfd6010: Pull complete
d7e507024086: Pull complete
197eb75867ef: Pull complete
aaab95e0c6c1: Download complete
Digest: sha256:f7ee194addd607bf831d2af0f0a34463dd4225e426cf35199ef0b12a803398e9
Status: Downloaded newer image for excalidraw/excalidraw:latest
8a6010573253ec7b7face9bf9b0e803d3a60437aa8840c19f1dff55930be7070
```
Visit the website on your workstation: 
```
http://192.168.1.###:5000/
```
You should be greeted with a webpage where you can draw diagrams and what not. You have successfully deployed your very first Service!

### Basic Container management 
Back to the Ubuntu Server, let's run the following command to see the list of **running** containers, this is a very commonly used command so get familiar with it. 
```sh 
sudo docker ps
```
Let's actually go ahead and stop the container. Get the value of the Excalidraw container from the "name" column 
```sh
sudo docker stop excalidraw
```
Do a hard/full refresh on the web page now or start a new incognito session. (reason being is that browsers are able to cache websites and Excalidraw is lightweight so it can continue to function on memory)
```
Press Ctrl + F5
OR
Press Ctrl + Shift + R for most browser
```
It should now be inaccessible. Let's list **all** docker containers Excalidraw should be there along with hello-world and their status show now be **Exited**
```sh 
sudo docker ps -a
```
You remember how I mentioned in the Docker Basics Section how I would prefer to always name containers?  if you check it out, the hello-world container has some random generated name that has nothing to do with anything. 

Let's go ahead and bring Excalidraw back up, use the following command: 
```sh
sudo docker start excalidraw
```
Access the website again in your workstation, (hard refresh if needed) and it should be back up. 

Done!

## VIII. Website Nginx - Showcase Docker Benefits (30 mins)
We will deploy an html website which we will use to demonstrate the benefits of docker, and some additional container management commands. 

### Deploying a website using Docker
SSH on to your server and run the following command, based on what we learned earlier, feel free to modify: 
```sh
sudo docker run -d --name site_accounting -p 5071:80 nginx:alpine
```
Visit the website on your workstation: 
```
http://192.168.1.###:5071/
```
If you get a "Welcome to nginx!" website, that means the website is up and you successfully deployed a website. We want to customize this a bit to make it feel like an accounting website, so we will be doing some adjustments to the container.

### Customize/Edit the HTML file 
We will now open a shell to the container with the following command: 
```sh
docker exec -it site_accounting sh
```
You should be greeted with a sub terminal, it should look like this:
```
/#
```
If you type in "ls", you should see something like, if you do that means we are successfully running a cmd line in the container. 
```
bin                   docker-entrypoint.sh  lib                   opt                   run                   sys                   var
dev                   etc                   media                 proc                  sbin                  tmp
docker-entrypoint.d   home                  mnt                   root                  srv                   usr
```
We will now try to edit the file: **/usr/share/nginx/html/index.html** to customize, 2 methods: 
- Echo command (easy):
```sh
echo "<h1>Accounting</h1><p>This is for accounting people only</p>" > /usr/share/nginx/html/index.html
```
- Text editor nano (preferred): 
	Run the following to install nano, a lightweight text editor
	```sh
	apk update
	apk add nano
	```
	Open the html file 
	```
	nano /usr/share/nginx/html/index.html
	```
	Make your edits, might be a good idea to google outside a quick rundown on nano or follow my instructions below: 
	```
	While at the top, or move to the top left 
	ALT + T this should delete everything
	type in or paste your new html file 
	Ctrl + X
	Y to save
	```
Exit out of the container > shell 
```sh
exit 
```
Refresh your browser and it the new website should reflect immediately, (if it doesn't do a hard refresh or incognito browser). It should now show the new changes we have made. 

### Docker Benefits Explanation
Now, let's go try deploying another instance of nginx. Wait, but we already have nginx deployed? Why would we want to do this? This is to show one of the benefits of Docker Containers (containerization tech stack as whole). 
- **Efficiency and Density** - Historically, when Servers were only able to deploy one instance of a given software and serve it. However, creating a new Server for lightweight services is kind of overkill especially with multi-core high frequency CPUs. 
- **Multi-Tenancy and Segmentation** - Having separate instances lets you isolate deployments completely. For example, you could give Instance A to your accounting department and Instance B to everybody, where everyone can access. Each group gets their own distinct URL and environment, with zero risk of them seeing or editing each other's whiteboards (typically done with the assistance of networking technologies for proper routing). You can take down Instance B for example while keeping Instance A running. This makes it extremely scalable while minimizing its impact footprint. 
- **Consistency, Portability and Dependency Conflicts** - We are not encountering the issue here but the other major benefit Docker addresses still: 
	- Dependency Conflicts - Its ability to run numerous apps/services with completely different system requirements side-by-side without them interfering with each other. For example: running one app that needs Python 2.2 right next to one that needs Python 2.3, and another one running Python 3.1 and so on and so forth.
	- Ease of Deployment and Management - To deploy the app since you can just run a few commands to deploy it on a vast majority of servers. *If images are created well, they include all the dependencies* already and it doesn't matter what else the server is running. In addition, the way the service will run and operate will be the same regardless of how the server is configured. Uninstalling is super simple; unlike traditional installs, you don't get random things and garbage left behind on the server when you do. 
As for hosting websites specifically, Historically, hosting a website often deploying a brand new physical or virtual server dedicated to running that one website. If they didn't they made much more complex HTML websites and configuration and through networking, were able to logically create artificial separation. This became much more problematic the more configs and implementations were made which made it much more complicated for teams and especially new people to manage. 

### Deploying Second Website
Since we already have one instance of nginx running, what do we need to do to the following command we ran earlier, so that we can get multiple nginx websites running? If you review to the Docker Run Basics section, there are 2 things that we need to change. the container **name** and especially the **port** in order to have a different site. So feel free to modify yours, but here is a sample functional command
```sh
sudo docker run -d --name site_hr -p 5072:80 nginx:alpine
```
Modify the html file using the instructions we did earlier
```
<h1>HR</h1><p>This is for HR people only</p>
```
Now on your workstation, you can open 2 browser tabs and open each one in individually. 
```
http://192.168.1.###:5071/
http://192.168.1.###:5072/
```
If you see your changes on both, congrats you have now setup 2 services on one server. I suggest you play around starting and stopping servers to get comfortable managing them.

Done!

## IX. Kavita Service - Using Docker Compose (45 mins)
We will deploy Kavita using Docker Compose in which we will use to demonstrate managing mounts and setting some environment values. We will also create a folder on the host and actually copy over some files to it. 

Kavita is a Digital Library Site to manage your books. It has options to collect and apply metadata to your files from public scrapers 
Official website: https://www.kavitareader.com/

### Docker Compose Explanation
So far, we have been deploying Docker containers using the Docker Run command, however, we will go over how to use the Docker Compose method of Deploying Containers. A **compose file** is a YAML config file (.yml / .yaml) contains and neatly organizes what you would normally put in a docker run command, but it in a formatted way. I recommend going over to: [Official Docker Compose Documentation](https://docs.docker.com/compose/intro/compose-application-model/) since I think it goes over it very well. 

Rather than remembering long commands and storing those as text. At some point, even containers can get quite lengthy and complicated so this medium came about. Another benefit is that Docker Compose files acts as documentation on its own especially if you have modified settings from the default. In addition, since they are files, you can store files locally in servers for easy reference. 

Here is an example, of using a docker run command that we used and what it would look like if it was a compose file. Both commands work, (a \ is used to signify a new line)
```sh
sudo docker run -d --name site_accounting -p 5071:80 nginx:alpine

OR it can be written/run as:

sudo docker run -d \
  --name site_accounting \
  -p 5071:80 \
  nginx:alpine
```
Here is what it would be for a compose file 
```yml
services:
  site_accounting:
    image: nginx:alpine
    container_name: site_accounting
    ports:
      - "5071:80"
```

### Additional new docker switches
We get new ones this time:
**-v** OR **volume** - Configures a path in the host machine to be mounted by the container. This is used very frequently since it is used if the service keeps files and it needs data persistence through closing, launching, migrating, and modifying containers. You can even use network shares for locations if you want data to be identical between different docker services. You can view this as **/path/on/host:/path/in/container**
**-e** OR **environment** - Allows us to set environment variables of the container. Visit container documentation to find what variables can be set

#### Prepare the Environment
Make folder to on docker server to house files:
```sh
sudo mkdir docker_kavita
```
Go inside the newly made directory:
```sh
cd docker_kavita
```
Create another folder that will house our files 
```
sudo mkdir printedmedia
```

#### Kavita Compose File
Here is the official template provided by Kavita
```yml
services:
    kavita:
        image: ghcr.io/kareadita/kavita:latest    # Using the stable branch from ghcr.io
        container_name: kavita
        volumes:
            - /your/path/to/manga:/manga
            - /your/path/to/comics:/comics
            - /your/path/to/books:/books
            - /your/path/to/saved/config:/kavita/config     # /kavita/config must not be changed
        environment:
            - TZ=Your/Timezone
        ports:
            - "5000:5000"
        restart: unless-stopped
```

The 2 ones that we want to change are: 
	**Volumes** - For this example, since I have some knowledge on how the application works, I will take some liberty to simplify and combine the manga, comics, and books into one folder for everything. **If a folder is not on the location, it will get created by docker**. But I still make those due to habit since some applications will require files for it to function/work. 
	**TZ** - Timezone, I don't think there is an official docker document on this, but I remember googling it and finding the one for where we at. 

For now, we will keep this simple and use the following: 
```yml
services:
  kavita:
    image: lscr.io/linuxserver/kavita:latest
    container_name: kavita
    environment:
      - TZ=America/New_York
    volumes:
      - ./config:/config
      - ./printedmedia:/data
    ports:
      - 5873:5000
    restart: unless-stopped
```

note: using paths ./ refers to the location of where the compose file is located

#### Prepare the Environment cont. 
Create kavita docker compose file, copy + paste our compose file 
```sh
sudo nano compose.yml
```
To save
```
CTRL + X 
Y
Enter
```
Setup permissions for your USERNAME on the folder we created, since we used sudo: 
```sh
sudo chown -R username:username /home/username/docker_kavita/printedmedia
```
Download some books (epub files) from Project Gutenberg (good website btw): 
```
https://www.gutenberg.org/
```
Copy your book files to any location, open Terminal on your workstation and we will use scp/ Secure Copy Protocol (a command-line utility used to securely copy files and directories between hosts over a network. comes with windows). 
The following command which will copy all files in the folder 
```
scp -r "C:\temp\folder\*" username@192.168.1.###:/home/username/docker_kavita/printedmedia/books
```
SSH back to your ubuntu server and confirm if they got copied over 
```
ls /home/username/docker_kavita/printedmedia/books
```
Navigate back to the docker_kavita folder
```
cd docker_kavita
OR
cd /home/username/docker_kavita
```

### Deploying and Using Kavita
Start up the container with the following command:
```sh
sudo docker compose up -d
OR 
sudo docker compose -f /home/USERNAME/folder/compose.yml up -d
```
Access the website:
```
http://192.168.1.###:5873
```
Usage Guide: 
- Register as needed (you do NOT need to put a real email there, so just use a dummy)
- Since it is the first time launching it, we are greeted in the landing page asking us to Create a library, go ahead and click **Server Settings** > Add Library
- General:
	- Name - Whatever you like 
	- Type - You decide
- Folder: 
	- Browse for Media Folders - Find /data which we is a volume we mounted 
		- *Kavita doesn't like any folders at the root of the folder,* which is why we added a books subdirectory
- Cover Image: skip for now 
- Advanced: you do you
- Save
Navigate back to the Home page and you should see 2 books now.

Since these files live in your mounted/bound folder, whenever you restart the container, reboot the server, etc. your 2 files will still be there. Go ahead and try it out and experiment. 

### Clarifying some terms about Volume vs Mounts (bind mount)
This is going into some hard details but bear with me: 

When working with Docker containers, you will commonly see the terms **volume** and **bind mount** (Mounts) used when connecting storage to a container. Both basically do the same thing at the end of the day which is to allow **data inside a container to persist** outside of the container deployment itself. 

The main difference is **who manages where the data is stored**.

A **bind mount** maps an existing folder on the Docker host directly into the container. This is what we actually did. Example:
```
volumes:
  - ./config:/config
  - ./printedmedia:/data

Following the format of:
/path/on/host:/path/in/container
```

Docker is not creating or managing these folders. We created these folders inside the service folder (to keep things tidy, this is a personal way I do it based on observations on how people do this). They already exist on the server and Docker simply creates the binding from the host path to the container. 

Bind mounts are commonly used for:
- Media libraries
- Configuration files
- Game server worlds
- Files you want to manually edit or back up

A **volume** or Docker named volume, is a folder/storage location managed by docker itself, we rarely touch these except for real deep troubleshooting scenarios. These are often used still because these should be files that we don't typically need to mess with and we would prefer if Docker just handles it all. 

You can manage docker managed volumes with 
```sh
docker volume ls
```

Docker Volumes are commonly used for:
- Databases
- Application internal data
- Services where the files should not be manually edited

So from my experience, these two terms feel interchangeable because the application does not know or care where or how the storage comes from, or in what form it is provided. It simply sees files and directories.

However, the important takeaway is understanding when you need to set up a bind mount. For homelab cases especially, bind mounts make **file management (especially for homelabs)**, backups, migrations, and troubleshooting easier because you set it up. 

For Docker-managed volumes, I would generally leave them untouched if they are created and managed by default Docker commands or Compose files. Let Docker handle those unless you have a specific reason to interact with them.

## X. Basic Monitoring (30 mins)
We will go over some very basic monitoring our server and services. 

### Adhoc Linux Monitoring Tool
For adhoc monitoring, we can use **btop** which is a simple Linux tool for us to monitor our server's CPU, RAM, networking, and lists some services. Let's install with the command: 
 ```sh 
 sudo apt install btop
 ```
Run with the following command:
 ```sh 
 btop
 ```
If you hit ESC key > Options, you can modify how it can look

### Service Monitoring with Uptime Kuma 
Uptime Kuma is a lightweight monitoring tool for websites, APIs, and network services. 

Deploy Uptime Kuma with the following command
```sh
sudo docker run -d --name uptime-kuma --restart=always -p 3001:3001 -v uptime-kuma:/app/data louislam/uptime-kuma:2
```

**--restart=CHANGEME** or **restart** Restart Policy - 4 values: no (default), always, unless-stopped and on-failure. The restart policy tells Docker what to do if a service stops. This includes reboots, container crashes, etc. Since we want to use this to monitor, --restart=always ensures the service comes back automatically after failures or server reboots. 

Access the web portal
```
http://192.168.1.###:3001
```
Go through the Setting up stage: 
- Select Embedded MariaDB as this doesn't require additional work since the container is already set
- Create an admin account and Login 
Let's add one of our services to monitor > Click Add New Monitor:
- Monitor Type: HTTP(s) 
- Friendly Name: Fill it out with a name you can easily refer to, using the container name itself would be a good idea
- URL: http://192.168.1.###:5000
- The rest can be left default, or if you want to experiment feel free, 
This should create an entry on the left, with bars, these bars will change color depending if the service is running or not. Give it some time to fill the bars on the left to be green then go ahead and stop one of your contianers to see it reflecting: 
```sh
sudo docker stop CONTAINERNAME
```
New bars coming in should be red. 

Feel free to add more of the services we have deployed and/or any future ones. Maybe play with some of the other settings like notifications perhaps. 

### Device Hardware Monitoring with Netdata
Netdata is a lightweight, real-time monitoring tool that provides live graphs and data about the system's hardware. It provides some visualizations and it comes with all of this out of the box. 

Link to their welcome page: https://learn.netdata.cloud/docs/welcome-to-netdata

Make folder to on docker server to house files:
```sh
sudo mkdir docker_netdata
```
Go inside the newly made directory:
```sh
cd docker_netdata
```
Create kavita docker compose file, copy + paste our compose file 
```sh
sudo nano compose.yml
```
Here is a ready-to-use default compose file
```yml
version: '3'
services:
  netdata:
    image: netdata/netdata
    container_name: netdata
    pid: host
    network_mode: host
    restart: unless-stopped
    cap_add:
      - SYS_PTRACE
      - SYS_ADMIN
    security_opt:
      - apparmor:unconfined
    volumes:
      - netdataconfig:/etc/netdata
      - netdatalib:/var/lib/netdata
      - netdatacache:/var/cache/netdata
      - /:/host/root:ro,rslave
      - /etc/passwd:/host/etc/passwd:ro
      - /etc/group:/host/etc/group:ro
      - /etc/localtime:/etc/localtime:ro
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /etc/os-release:/host/etc/os-release:ro
      - /var/log:/host/var/log:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /run/dbus:/run/dbus:ro

volumes:
  netdataconfig:
  netdatalib:
  netdatacache:
```

So why are we not specifying the port in this compose file? 

The reason Netdata often uses **host** networking is because Netdata is not a web application, it is a system monitoring agent. It needs access to the host machine's hardware and operating system information. Normally, Docker containers are isolated from the host (kind of its purpose), but since this application is monitoring itself, we need to make this exception. 

Start up the container with the following command:
```sh
sudo docker compose up -d
OR 
sudo docker compose -f /home/USERNAME/folder/compose.yml up -d
```
Access the web console: 
```
http://192.168.1.####:19999
```

On the bottom right, there should be a button that says something like Skip and use Anonymously, you should now get to the dashboard. Netdata is a very comprehensive tool so I would suggest actually to watch a youtube video or read through some tutorials/documentation for itself or you can just click around and figure that out yourself. 

Done!

So we went through some monitoring services and deployed them. I hope you managed to get a feel for these. As we continue with the guide, feel free to monitor containers with Uptime Kuma to get some reps in. 

## XI. Minecraft Server - Post Deployment Management and Console Access (1 hour)
We will deploy Minecraft Server preferably using Docker Compose in which we will use to demonstrate attaching or connecting to the console within a container. This allows us to view console logs of the Minecraft server to give you a taste of game server management. We will have a mount/volume for our world and setting some environment values. We will also make some changes to the server after the first install based on some performance constraints by making some adjustments to the Minecraft server configuration and the docker compose file as well. 

**If you do not own Minecraft, you can still just go through the steps, just skip the part when you have to launch Minecraft.** 

### Prepare the Environment
SSH on to your server
Let's make a folder 
```sh
sudo mkdir docker_minecraft-server
```
Change to the created directory:
```sh 
cd docker_minecraft-server
```
Create a folder to hold the Minecraft world data (data folder in the compose file)
```
sudo mkdir minecraftdata
```

### Minecraft Server Compose file and Run command
Here is the default docker compose file, edit it as needed
```yaml
services:
  mc:
    image: itzg/minecraft-server
    environment:
      EULA: "true"
    ports:
      - "25565:25565"
    volumes:
      - data:/data
    stdin_open: true
    tty: true
    restart: unless-stopped
volumes:
  data: {}
```

Here is the default docker run command to host the Minecraft server if you want to do it this way:
```sh
docker run -d -it -p 25565:25565 -e EULA=TRUE -v /path/on/host:/data itzg/minecraft-server
```

There are a bit more switches/variables on this so let's try so here's a breakdown:
**-i** (Interactive + -i keeps STDIN (standard input) open, allowing you to send keyboard input to the container even if not attached. 
**-t** (tty) gives you a pseudo-TTY (a terminal) to interact with the container. It formats the output and allows interacting with it with bash or sh

### Deploying Minecraft Server
Start up the container with the following command:
```sh
sudo docker compose up -d
OR 
sudo docker compose -f /home/USERNAME/folder/compose.yml up -d
```

### Minecraft Server Test
On your **Docker Server**, we will launch the Minecraft Server Console with the following command to see outputs, messages, data, etc. come in: 
```sh
sudo docker attach minecraftcontainername
```
If you start a new line or what not, it should be good. 

On your **workstation**, launch Minecraft > multiplayer > Direct Connection and input your server IP + port then Join Connect: 
```
192.168.1.####: 25565
```

On your **Docker Server**, you should now have lines that start appearing, For me, i had the following line appear saying I managed to connect:
```
[00:01:48] [Server thread/INFO]: sillyboy_tomato joined the game
```
Sometimes, you need to login and fail connecting once, then the world will get generated, so don't be discouraged if it didn't work the first time. Wait a bit and try again. 

A Command you can test to send a message to everyone in the server
```
say CHANGMETOSOMETHING YOU WANT TO SAY
```
To **detach** (exit out of being in the mc server)
```
Hold Ctrl, press P
Release
Hold Ctrl, press Q
```
You should see something like:
```
read escape sequence
```
Now would probably be a good idea to see how hard Minecraft is pushing the server:
```sh
btop
```
Oooof! You can probably tell it gets to the 90% nearly all the time. The next section is optional, but if this interests you go for it:

### Minecraft Server Performance Improvements
First thing we do is to stop the container 
```sh
sudo docker stop CONTAINERNAME
```
So the easiest thing we can adjust is to edit the server.properties file in Minecraft. This file contains server world settings. Here is a link to some wiki for it: https://minecraft.wiki/w/Server.properties  

But for our case, let's start with the following fields
```
view-distance=10 > view-distance=5
simulation-distance=10 > simulation-distance=6
```
Start back up the container and it should improve the performance by a bit
```sh
sudo docker start CONTAINERNAME
```

If you feel like this is lacking, we can deploy Minecraft Paper which is a Mojang heavily optimized fork of Vanilla Minecraft. To do this, we need to make a modification on the Compose File itself. So, let's stop the container again:
```sh
sudo docker stop CONTAINERNAME
```
Modify the compose file
```sh
sudo nano compose.yaml
```
Add the line under environment. **YAML is a language that cares about the indents/spaces** so make sure to follow the formatting.
```yml
TYPE: "PAPER"
```
Start the container back up, it will detect the changed environment variable and recreate the container. But because the Minecraft data is stored in the mounted /data directory (or whatever you used), your world and configuration files remain intact so the world will not be destroyed. 
```
sudo docker compose up -d
```
You can run the following command in the **server console** 
```
version
```
Here is sample output
```
This server is running Paper version 26.2-84-main@26e81c4 (2026-07-26T18:11:33Z) (Implementing API version 26.2.build.84-stable)
You are running the latest version
```

Done!

I am hoping this exercise showed you how some changes to environment variables and the compose file modifies the behavior and the service directly. If you think about it, we just added or changed some lines in a text file to get it done. I hope this showed some of the benefits of docker. 

A final note about Minecraft server hosting, there are other tools that simplify the management of minecraft servers like Crafty Controller, Lodestone, Pterodactyl, and many more that provides a GUI and better ability to manage multiple servers (as opposed to just one). What we went through is a simple 1 container = 1 server. 

## XII. Open Media Vault - Network Attached Storage OS Install (30 mins) 
We will install OMV (Open Media Vault) on one of the Zboxes with one of the USB to 2.5" SSD as the actual storage drive that will be configured as a file share. Open Media Vault is a lightweight Debian-based network-attached storage (NAS) solution featuring a web-based management interface (it is actually built on top of Debian Linux). 

Even though any device can behave as a NAS (such as our Ubuntu Server), I don't think there is a point to re-inventing the wheel and over complicating it when we have specialized software/OS that provides a very functional, capable, and scalable NAS experience. Thus, we will not be configuring our Ubuntu Server as a NAS even though that would be a good learning experience in my opinion.  

- Install and configure a basic OMV server.
- Learn basic NAS/storage terminology such as shares, permissions, SMB, and NFS.
- Implement permissions using users and groups
- Create a single storage pool and file share.
- Configure a SMB file share for Windows clients and how to mount it
- Configure a NFS file share for Linux clients and how to mount it 

### Setup Install Media (10 mins)
- Acquire the latest Open Media Vault .iso from: [https://www.openmediavault.org/download.html](https://www.openmediavault.org/download.html)
- Flash it using Balena Etcher with defaults Or if Rufus flash it with: GPT Partition Scheme and ISO Image Mode

### Prepping the Device (5 mins)
- Stick in one of the Zboxes in one of the USB 3.0 ports, (the ones in the back) otherwise the OS install will take longer
- **Do not plug in the USB to 2.5" SSD yet** just to be for certain that we do not install the OS on it. 
- Open the *bios* menu using the **Delete** key
- Set the following: 
	- Features > SATA Config > AHCI
	- Boot > Boot Mode > Legacy Only
	- Boot > OS Selection > Windows 8.X
	- Boot > Launch PXE Option Rom > Disabled 
	- Power > LAN Wakeup Support > Enabled 
- Save and Exit > Save Changes and Exit, device will reboot
- Open the **bios again** to menu using the **Delete** to review the changes did get applied (For some reason, sometimes it doesn't take the changes from my experience)
- Once confirmed, save and exit and reboot the device 
- Open the *boot device selection* to menu using the **F8** key
- Select the USB Drive
- On the Grub Loader (initial screen), select the first option to **Install Open Media Vault** 
- The following will now be the install wizard, use your best judgement whenever applicable
Shutdown the system and plug in the USB to 2.5" SSD and ensure that it is booting fine into OMV. 

### Installing Wizard (15 mins)
- Go through the wizard and go through the selections 
	- Select a Language: English
	- Select a Location: USA
	- Configure Keyboard: American English
	- Configure Network: select the ethernet port, should be like enp2s0 or something like that
	- Configure Network (Hostname): Enter a unique hostname for this system
	- Set User and Passwords for Root: input a password. *This password is only for the 'root' account, it will not be your login to the application* but still a good idea to keep saved since it is used for troubleshooting directly on the underlying OS. 
	- Configure Clock: Eastern (EST)
	- Partition Disk: Select the onboard 2.5 Samsung SSD 
	- It should now begin installing the OS
	- Estimated time for the install ~7 minutes
	- Once completed, it will reboot itself
	- It will get to the terminal with some information such as the IP, OMV workspace etc. 
- Access the web portal for OMV
```
http://192.168.1.###/ 
```
- Login with the default username and password (not the root PW) 
```
username: admin
password: openmediavault
```

## XIII. OMV Managing a NAS (1.5 hours)
We will now do some general setup, housekeeping, some recommended first time practices, and start enabling some services. 

Note: Whenever we make any changes and hit save, A new yellow bar appears saying: "Pending Configuration Changes" appears at the top. Hit the check mark to apply those changes. Sometimes, it may take a bit before the message appears so pause after hitting save, refresh the page, or navigate to other sections. I will refer to this several times in this section and I will just refer to this as **Apply pending configuration change** so make sure to apply those. 

### Initial Configurations
Change the admin password:
	- Click on the silhouette of the person on the upper right > change your password > Apply

Enabling NFS:
	- Services > NFS > Settings > Check Enable
	- On the Versions, check everything but NFSv2 
	- Save
	- Apply pending configuration changes

Enabling SMB:
	- Services > SMB/CIFS > Settings > Enable the Service (should be a the top as a checkbox) 
	- Defaults are fine for the rest 
	- Save 
	- Apply pending configuration changes

Run Updates 
	- System > Update Management > Updates 
	- Click the button on the upper left (arrow pointing down) to initiate the updates.
	- A new window should appear that goes over the updates.
	- Just review the CLI window's last line to determine if its done. It should say something like, "end of line" or "updates completed." Once you see that go ahead and close it.  

Notification on the Upper right, there should be notification: 
	- System restart required A reboot is needed to fully apply the changes introduced by package installation or upgrade. 
	- Go ahead and reboot
	
Create Users
	- Users > Users > Create | Import (Plus Button) 
	- Create a test-user1, fill in just Name and password, you can leave the rest blank
	- Save
	- Create a test-user2
	- Save
	- Apply pending configuration changes
	
- Create Groups 
	- Users > Groups > Create | Import (Plus Button) 
	- Create a USERGROUP 
	- For Members, let's add the first test-user1
	- Create a ADMINGROUP
	- For Members, let's add the first test-user2
	- Apply pending configuration changes

### Permissions/ACLs/File + folder Owner Explanation
This will go over some concepts that you need to know when it comes to how access is granted. 

I look at **Share ACLs the entry/doorman checking a list** to determine who is allowed to access the share.
**File Permissions** determine what users or groups can do with the files. **File Owner** is a special case. It will always be checked last (if necessary) and the owner's permissions apply rather than the group/other permissions

What we will implement is a very simple configuration, where we always apply read/write permissions to the Admin group, and user groups always get read permissions. If this is possible, this is always a good way to implement things since it keeps things uniform and simple.

It may seem straightforward, however, access can get real complicated when you have a mix of different access levels which is much more present whenever you have subfolders, subshares, top level memberships and entries, etc. It is always a good idea to confirm permissions you set by using test accounts and test mappings. 

### Setup SMB fileshare
We're going to setup our first fileshare and use SMB to map it to our workstation. I hope we understand the few things that determine how a user gets access to a file/folder. SMB is the standard network file-sharing protocol used by Windows and integrates well with File Explorer. It makes accessing network shares feel like working with a normal Windows folder. Also this comes default with Windows unlike NFS. 

Configure the Drive:
- Storage > Disks 
- Select the USB SSD
- Wipe the SSD
- Confirm
- CLI window "end of line" Close 

Create the filesystem
- Storage > File Systems
- Create a File system (Plus Button)
- Select the following: 
	- Type: Ext4
	- Device: Select our USB SSD
- CLI window "end of line" Close 

Mount the USB Drive
- Storage > File Systems
- Mount an existing File System (Play Button/Triangle)
- Select the FS we just created > Save
- Apply pending configuration changes

Create a Drive / Shared Folder
- Storage > Shared Folder > Create (Plus Button)
- Select the following
	- Name: Anything you want
	- File System: Select the FS we configured- 
	- This is the name of the folder/share, use anything you want
	- File Owner and Group:
		- Owner: root[0] Permission: Read/Write/Execute
		- Group: Tester-Admin [####] Permission: Read/Write/Execute
		- Others: None 
	- File access control lists:
		- This is the generic permission for the root folder. 
		- Admin Group: Read/Write
		- Users Group: Read-only
		- Leave the 2 user accounts blank because we want to grant permissions to groups. This is best practice as you want to avoid granting users/accounts direct permissions. 
- Save
- Click around, to apply config
- Click the Share > Permissions (Folder with a key on it)
		- Admin Group: Read/Write
		- Users Group: Read-only
- Save
- Apply pending configuration changes

Setup the shared folder in SMB/CIFS
- Services > SMB/CIFS > Shares > Create (Plus Button) 
- Set it up with the following:
	- Check Enable
	- Shared Folder: select the share we setup earlier
	- Public: no (we want to test our groups, perms and ACLs)
	- For the rest, defaults should be fine 
	- Save
- Apply pending configuration changes

### Windows System - Map a Drive/Fileshare using SMB 
We are going to do a simple test our configs if its behaving as intended:
- Add a Network Drive with the path and login with the Test Admin account and its corresponding password:
```
\\192.168.1.###\Sharename
```
- I would make a simple .txt file with the admin, make edits 
- Make a folder and make another text file inside and make edits. 
- Disconnect the Drive and log back in with the Test User account. 
- You should be able to view/read the text files and the subfolders, however you should not be able to edit the files. 
- If it is working, congrats! You have configured a NAS / fileshare!

What I urge you to do is to play around and experiment with the Permissions on OMV, Share ACLs, sub folder permissions, and various implementations on this to better understand how it works and behaves. Since this is something I do in a daily basis in my professional life, **I can absolutely assure you that getting reps is the best way to understand it** and there are concepts that I might not have presented perfectly for you to conceptualize. So get some hands on experience, getting another device could be very helpful. 

### Ubuntu Server - Map a Drive using SMB
In Linux, unlike in Windows, Drive mappings are simply just a folder which is pointing a network location and this is called a mount. The most common location used by everybody is the /mnt folder. 

Install cifs support
```
sudo apt-get install cifs-utils
```
Create a mount point folder
```
sudo mkdir /mnt/changeme
```

#### One Time SMB mount 
```
sudo mount -t cifs -o username=your_username //192.168.1.###/Sharename /mnt/changeme
```
Confirm you see the files and folders
```
ls /mnt/changeme
```
Go ahead and read some files, make some changes, perhaps make a new file, edit any of the existing files, etc. to test permissions based on the account you used. 

#### Persistent SMB mount 
Edit the /etc/fstab file to have it automatically mount on boot
```
sudo nano /etc/fstab
```
Add the following line which mounts the share to /mnt/changeme
```
//192.168.1.###/Sharename /mnt/changeme cifs user=USERNAME,password=CHANGEME,iocharset=utf8,noperm 0 0
```
Restart the mount daemon
```
sudo systemctl daemon-reload
```
Mount the drive
```
sudo mount -a
OR
sudo mount /mnt/changeme
```
Confirm you see the files and folders
```
ls /mnt/changeme
```
Done!

### Setup NFS fileshare
NFS is a native file-sharing protocol in Linux. NFS is significantly less scalable than SMB when it comes to managing multi-user environments and distinct user permissions due to it requires using UID and/or IP matching unlike SMB which uses a username and Password. However, NFS is faster and is used more often for services that require higher speeds. 

Acquire UIDs
- Access the Server using SSH
- Run the following command:
```sh
cut -d: -f1,3 /etc/passwd | grep -E '[1-9][0-9]{3}'
```

Or if you want to do it through the OMV workbench, this is the easiest way I found 
- Go to Storage > Shared Folders > Select our Share Folder
- Under File access control lists, search for the user account and the UID should be next to the account name 
- Note the UID of the test Admin user (the user account that is a member of the admin group)
- Note the GID as well of the Admin group. 

Setup the shared folder in NFS
- Services > NFS > Shares > Create (Plus Button) 
- Set it up with the following:
	- Shared Folder: select the share we setup earlier
	- Client:
		- Enter a single asterisk * to allow any device on any network to connect
		- Use CIDR notation to allow any in your network (192.168.1.0/24) 
	- Permission: Read/Write
	- Extra Options: insecure,all_squash,anonuid=####,anongid=####,no_subtree_check
	- Save
- Yellow Bar Apply Changes 

### Ubuntu Server - Map a Drive/Fileshare using NFS 

Access your Ubuntu Server using SSH

Install the NFS Client Tools
```sh
sudo apt install nfs-common -y
```
Create a directory for the mount  
```sh
sudo mkdir /mnt/CHANGEME
```

#### One Time NFS mount
Mount the share (this is a one time command, this will not persist after reboots). 
```sh
sudo mount -t nfs 192.168.1.###/first /mnt/CHANGEME
```
List that directory and confirm.
```sh
ls /mnt/CHANGEME
```
Since we have read write access, go ahead and make some changes, perhaps make a new file, edit any of the exsting files, etc. 

Once that, let's go ahead and reboot. 
```sh 
reboot
```
Let's confirm that the mount folder should be empty
```
ls /mnt/CHANGEME
```

#### Persistent NFS mount 
Edit the /etc/fstab file to have it automatically mount on boot
```sh
sudo nano /etc/fstab
```
On the bottom of the file, add the line
```
192.168.1.100:/export/your_share /mnt/CHANGEME nfs defaults,nofail,_netdev 0 0
```
Restart the mount daemon
```
sudo systemctl daemon-reload
```
Mount the drive(s)
```
sudo mount -a
```
Confirm you see the files and folders
```
ls /mnt/changeme
```
If it looks good go ahead and reboot
```sh 
reboot
```
After booting backup, confirm that the mount is setup
```
ls /mnt/changeme
```
Done!

You have now gotten some hands on experience setting up a NAS. You configured a drive, applied permissions and map and made it accessible by different operating systems. The NAS is a fundamental server that is always present in organizations of all shapes and sizes. Even though we deployed simple things that have limited scopes (a few users, few groups, single share, single storage drive), these concepts still hold true and the only real way to get better is to get more reps with different configurations (software and hardware), more complex file structures, and larger scale implementations. I urge you to look into implementing a NAS with more drives, redundancy, creating a backup plan, etc. in the future. 

## XIV. Metube - Docker and NAS Integration (30 mins)

In previous sections, we learned how to deploy a NAS using Open Media Vault and how to deploy applications using Docker. In this section, we will combine these concepts by deploying Metube which is a YouTube downloader, and configure it to store downloaded files directly to the share we setup. Since this share is mapped on our workstation, we can access and run those videos directly. This goes over a very common homelab pattern where containers provide application functionality while the NAS provides persistence and the ability to interact with files directly through our existing drive mapping in our workstation. 

Make folder to on docker server to house files:
```sh
sudo mkdir docker_metube
```
Go inside the newly made directory:
```sh
cd docker_metube
```
Create a mount let's create a new folder inside our NFS/SMB share
```
/mnt/changeme/metube
```
Create Metube docker compose file:
```sh
sudo nano compose.yml
```
Here is a sample compose file:
```yml
services:
  metube:
    image: ghcr.io/alexta69/metube
    container_name: metube
    restart: unless-stopped
    ports:
      - "8081:8081"
    volumes:
      - /mnt/CHANGEME/metube:/downloads
```
Start up the container with the following command:
```sh
sudo docker compose up -d
```
Access the web portal:
```
 192.168.1.####:8081
```
Go to Youtube and download a file. Once completed, visit the location in the Ubuntu Server that the file got downloaded and see if the file is there. Then do the same in your Workstation. If it appears and you can open it, Congratulations!

You have now deployed a service that incorporates the NAS into the workflow. This setup is a very common configuration in a vast majority of homelab services that people deploy. With this knowledge, I am confident that you can start searching for services that you could possibly use and deploy. 

Done!

## XV. Next Steps: Experiment, Learn, and Build

I hope this guide has provided you the foundation for building a functional homelab. From here, the direction you take is entirely up to you. The purpose of a homelab is not just to run services, but to learn, explore new technologies, solve problems, and build confidence through hands-on experience. Some of which can even be used for your resume. 

As mentioned in the expectations section, I purposely left out a 3rd Zbox out. Use this machine as your sand box/learning playground/experimentation victim. Try new stuff, wipe the system, reinstall, start over, flip it upside down, name it. The goal is not just to deploy services, but to develop the confidence and experience needed to troubleshoot and build your own homelab environment. 

Here are some suggestions that I you might want to do
- What if you want to start from scratch completely? feel free to wipe all of them and do whatever you want. 
- Configure the 3rd system as a dedicated monitoring system that monitors both the NAS and the Ubuntu server. Zabbix could be an option
- Installing a network adblocker using pi-hole and AdGuard is a very common starter service that the homelabbing community recommends. 
- If you have some smart home stuff, check out Home Assistant, maybe that device is support. Many people are active in the Home Assistant community and they constantly increase the amount of devices that can get integrated. 
- Perhaps you want to sail the seven seas and pirate/data hoard? The "Arr" Suite might be up your alley or a simple seedbox could be good enough 
- If you want to be able to access your services and your devices outside of your home network, maybe look into Tailscale/Wireguard/Cloudflare Tunnels/OpenVPN
- If you want to go ham on docker containers, maybe try some of the Docker Container Management tools like Portainer, Dockge, Yacht
- If you want some get into the whole Server management deal, maybe setup the 3rd zbox as another ubuntu server and implement ansible on them. 
- Kubernetes is a common go to when it comes to clusters as it is quite a orchestration tool for managing containers and understanding scaling and availability. 
- Deploy another NAS
- Setup a backup job 
- Are you a programmer but don't know git? Maybe setup your first git repo
- Setup a Honeypot / Security Lab environment if you are diving in to IT security. 
- Start researching and buy your own hardware :D

## XVI. Returning the Learning Kit 

When it is time to return the kit, please wipe all the drives/SSDs. You can either:
- Setup an ISO with a live Linux environment and go to a disk manager tool and wipe the drive there
- Open up all the Zboxes and use the USB to SSD, plug in to your workstation and wipe it. 

Send Tommy an email or message about your experience going through the guide, suggestions for improvements or changes, and what you would expect on a part 2. 

