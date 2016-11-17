# Installation
This document will outline how to get Comet up and running on a your computer. Before you begin, please make sure the following criteria are met:
 1. You have an active internet connection (to download any additional files).
 2. You have a Windows or Linux computer. You can still install Comet on a Macintosh, although I have not had a chance to test if it works. 

# Step 1: Installing Python 2.7
Comet runs on a programming language known as Python, so you'll need to install it on your computer. Make sure you download and install Python 2.7.12, which is available at [python.org/downloads](https://www.python.org/downloads/release/python-2712/).

### Not sure which version to get?  
Make sure you get the right version for your operating system (Macintosh or Windows). Once you've narrowed it down, use whichever guide below is applicable to your system.


#### For Windows Users:  
Look at the files which are labelled as 'installer'. One will mention 'x86' and the other will mention 'x86-64'. 'x86-64' is for 64 bit systems. If you're unsure whether your computer is a 64 bit system, download the one labeled 'x86', as this will work on any Windows machine. 


#### For Macintosh Users:
There are two installers available for Macintosh users. One for 32 bit systems, and one for 64 bit systems. If you're unsure which type of system you have, download the 32 bit one, as this will work on any Macintosh machine. 


#### For Linux Users:
If you're using Ubuntu, Python is available via 'apt-get'. If you're using a different distro, I'm certain you know how to download Python. 


# Step 2: Creating a folder for Comet
This step is really straight forward. All you have to do is move Comet from the USB it came on, and stick it somewhere on your computer. You may like to simply copy the folder called 'Comet' from the USB to your desktop, but the choice is up to you. 


# Step 3: Installing pip
Now that you've installed Python, you need to install Python's package manager: pip. It's possible you already have pip installed on your machine. So you should check if you have it installed first. This can be done by opening up your systems terminal. 

#### For Windows Users:
1. Open the start menu, and search for 'cmd.exe'.
2. Once cmd has opened, type the following command: `pip --version`.
3. If you don't get an error message and instead see a version number, then pip is installed on your computer! Still confused? Check to see if it looks similar to the following screenshot (it won't be identical).
![pip --version](http://i.imgur.com/GeOlnsf.png)
4. If pip has been installed, you can safely skip the rest of this step. If pip is not installed, don't fret. It's really easy to install. Start by closing cmd and heading to the 'Comet' folder you copied from the USB.
5. Once you've opened this folder, hold shift and right click in some empty space. You should see a menu similar to this: ![Context Menu](http://i.imgur.com/7tCIKuo.png)  
From here, click 'Open command window here'. If you don't see that option, double check that you clicked on empty space, and that no file is selected. It is also very important that you hold shift, or this option won't appear. 
6. Once a new cmd window opens, type in the command: `python get-pip.py`. This will run the script, and install pip. Once it's finished, you can verify that it worked by typing the command: `pip --version`, like we did above.
