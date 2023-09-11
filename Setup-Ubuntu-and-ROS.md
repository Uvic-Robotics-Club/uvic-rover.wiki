## Ubuntu Environment
Our dev environment needs Ubuntu 20.04. We need this version of Ubuntu because we want to run the version of ROS called 'noetic'. This is also the environment the base computer is running. We highly recommend running Ubuntu 20.04 LTS natively. This will be by far the smoothest experience. There are many tutorials on dual booting out there if you are not comfortable with daily driving Linux. You will likely need 40-60 GB of space for your Linux partition.

Here are some other options that I recommend

Several methods 
1) Ubuntu 20.04 LTS in a Virtual Machine
2) Ubuntu Docker container
3) Ubuntu 20.04 LTS running in WSL 

I personally have the Ubuntu 20.04 lts natively (this is the base station computer that controls the rover). I also highly recommend using a virtual machine, if you are not comfortable doing a partition. I run Windows 10 on my main computer, and I simply use VirtualBox to run ubuntu and it works really well. Windows 10 with WSL is probably the worst option here, I find that it is okay to build/compile the code, but cannot interface with USB ports and also no GUIs are available. 

This tutorial is pretty good. Just make sure you download the **ubuntu 20.04 ISO**

https://ubuntu.com/tutorials/how-to-run-ubuntu-desktop-on-a-virtual-machine-using-virtualbox#1-overview



## Set Up Your SSH Key
To clone our code repository from Github, you need to add SSH keys so that Github can authenticate you. If you just installed Ubuntu, this will not be configured automatically.

Github explains the SSH process [here](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account). Make sure to complete the linked prerequisites to generate an SSH key on your machine. Then add the key to your Github account following the instructions on the page.

