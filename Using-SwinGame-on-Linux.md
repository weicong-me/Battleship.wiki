# Installing the SwinGame libraries
SwinGame projects (regardless of the programming language) will not compile unless you first install the SwinGame libraries on your system.

Note that I have only tested the following installation procedure on the Ubuntu 14.04 family of distributions. Hence, the list of packages in Step 2 may need to be adjusted if you are using a different Linux distribution. In this case, you can ask for assistance from James Armstrong at the Programming Help Desk – for 2016 Semester 2, he is on shift on Mondays, Tuesdays and Wednesdays.

## Step 1
Install a Linux distribution that supports a version of the Free Pascal Compiler (usually called “fpc”) that is **older than** 3.0.0.

For example, Ubuntu 14.04 supports fpc 2.6.2, Debian 8 supports fpc 2.6.4, and Mageia 5 supports fpc 2.6.4; all of these distributions are therefore suitable. Ubuntu 16.04 supports fpc 3.0.0, which is **not** suitable.

## Step 2
Install the following packages:
* fpc
* libsdl1.2-dev
* libsdl-image1.2-dev
* libsdl-mixer1.2-dev
* libsdl-ttf2.0-dev
* libsdl-gfx1.2-dev
* libsdl-net1.2-dev
* libsmpeg-dev

## Step 3
Go to [http://www.swingame.com/](http://www.swingame.com/).

## Step 4
Go to the “DOWNLOADS” page.

## Step 5
Download the “SwinGame Source Code” package.

## Step 6
Extract the contents of the downloaded archive.

## Step 7
Open a Terminal in the “ProjectTemplate” directory. You can usually do this by right-clicking in the folder, and selecting something like “Open Terminal Here”.

Alternatively, you can open a Terminal from your applications menu, and then use the “cd” command to navigate to the “ProjectTemplate” directory.

## Step 8
Depending on your Linux distribution, run the following command(s):

### For distributions that use “sudo” (e.g. Ubuntu and Debian):
sudo ./build.sh -i

### For distributions that use “su” (e.g. Mageia):
su root

./build.sh -i

## Conclusion
You have now installed SwinGame on your system, so you should now be able to compile and run SwinGame projects, provided that you have installed support for the appropriate programming language.

# Installing C# support
To compile and run C# programs on Linux (regardless of whether you are using SwinGame), you will need to install Mono. I also strongly recommend installing MonoDevelop.

You can install the latest versions of Mono and MonoDevelop by following the instructions provided here:

[http://www.monodevelop.com/download/linux/](http://www.monodevelop.com/download/linux/)

Note that the installation procedures on the above website are only designed for Debian, Ubuntu, Red Hat Enterprise Linux / CentOS, Fedora and openSUSE / SUSE Linux Enterprise.

Alternatively, you can install Mono and MonoDevelop from your distribution’s repositories. This is useful if you are using a Linux distribution that is not listed above (e.g. Mageia, Arch Linux, Slackware Linux, etc.), or if you do not want your installation of Mono to receive major updates.