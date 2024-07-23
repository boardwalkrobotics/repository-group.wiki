# Overview

This setup guide is based heavily on the [Guide to IHMC Software Setup (Ubuntu/Intellij)](https://ihmcrobotics.atlassian.net/wiki/spaces/Onboarding/pages/52035586/Guide+to+IHMC+Software+Setup+Ubuntu+IntelliJ) written by Nick Kitchel and others at IHMC.

It is recommended that your machine has at least 32 GB of RAM in order to get the best performance with our software. You can run with 16GB but you may have issues and occasionally run out of memory. We ask that you follow these instructions for setting up the software. This allows us to help if there are issues. If you setup the software in a different way it may be difficult to debug issues or errors. Listed below are the steps that can be followed to setup software for IHMC on a Ubuntu system using IntelliJ.

If you happen to be using a laptop, it may require more RAM then the recommended amount for IntelliJ. If you find that your laptop is crashing or freezing when running IHMC software, consider giving IntelliJ more RAM to use.

***

# Git

In order to download repositories your computer will need to have git installed. To check if you have Git installed open a terminal and try `git --version` and see if it tells you a version.

1. **Install Git** with `sudo apt install git`. Verify the installation with `git --version`.
2. **Install Git LFS**. Some of the repositories have large files and require Git LFS (Large File Storage) in order for the large files to be version controlled. To set that up correctly run through the steps at [Install Git LFS](https://docs.github.com/en/repositories/working-with-files/managing-large-files/installing-git-large-file-storage?platform=linux).
