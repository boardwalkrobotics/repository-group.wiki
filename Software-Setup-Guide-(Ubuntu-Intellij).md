# Overview

This setup guide is based heavily on the [Guide to IHMC Software Setup (Ubuntu/Intellij)](https://ihmcrobotics.atlassian.net/wiki/spaces/Onboarding/pages/52035586/Guide+to+IHMC+Software+Setup+Ubuntu+IntelliJ) written by Nick Kitchel and others at IHMC.

It is recommended that your machine has at least 32 GB of RAM in order to get the best performance with our software. You can run with 16GB but you may have issues and occasionally run out of memory. We ask that you follow these instructions for setting up the software. This allows us to help if there are issues. If you setup the software in a different way it may be difficult to debug issues or errors. Listed below are the steps that can be followed to setup software for IHMC on a Ubuntu system using IntelliJ.

If you happen to be using a laptop, it may require more RAM then the recommended amount for IntelliJ. If you find that your laptop is crashing or freezing when running IHMC software, consider giving IntelliJ more RAM to use.

***

# Git

In order to download repositories, your computer will need to have Git installed. To check if you have Git installed open a terminal and try `git --version` and see if it tells you a version.

1. **Install Git** with `sudo apt install git`. Verify the installation with `git --version`.
2. **Install Git LFS**. Some of the repositories have large files and require Git LFS (Large File Storage) in order for the large files to be version controlled. To set that up correctly run through the steps at [Install Git LFS](https://docs.github.com/en/repositories/working-with-files/managing-large-files/installing-git-large-file-storage?platform=linux).


***

# Java

Our software requires Java JDK 17. Open the terminal app and try `java --version`. If it is not installed you should see `Command 'java' not found, but can be installed with:` with a few options listed. To download Java 17, do the following:

1. Run `sudo apt update` from the command line.
2. Run `sudo apt install openjdk-17-jdk`.
3. Type `java --version` to see the results.

Check that the printed version is 17 something and you are all set.


***

# Gradle

Open the terminal app so we can install Gradle. We will use Curl to allow for data transfer when downloading Gradle. The Gradle install will be done via the terminal. The following commands download Gradle using Curl, unzip the download, move it into the /opt folder, and symlink the Gradle folder so all Gradle locations are treated as one:

1. Run `sudo apt install curl` from the command line
2. Run `cd ~/Downloads`
3. Run `curl -sL https://services.gradle.org/distributions/gradle-8.1.1-all.zip -o gradle.zip\`
4. Run `unzip -q gradle.zip -d gradle`
5. Run `sudo mv gradle/gradle-8.1.1/ /opt/`
6. Run `sudo ln -s /opt/gradle-8.1.1/ /opt/gradle`
7. Run `sudo ln -s /opt/gradle/bin/gradle /usr/bin/gradle`

To verify the install was successful run `gradle -v` from the command line. It should tell you that you are using Gradle 8.1.1

In order for Gradle to work properly with our software setup, we have to setup a `gradle.properties` file:

8. Run `echo "org.gradle.jvmargs=-Xms4g -Xmx4g -Dfile.encoding=UTF-8" > ~/.gradle/gradle.properties`

This will create the `gradle.properties` file in the right place and add the text to allocate 4 GB of memory to the JVM. This is the recommended amount to allocate to prevent running out of memory.


***

# Repositories

Now that we have Git, Java, and Gradle installed, we can clone the required repositories.

**Please Note**: Github requires that you set up [SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) or create a [Personal Access Token (PAT)](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) in order to push code to and pull code from private repositories.

We will create a workspace directory in which to clone `repository-group`. A separate workspace directory is not strictly necessary, but it provides a convenient place to sequester any work related to the project.

1. Open a terminal window
2. Run `mkdir ~/ws_alex`
3. Run `cd ws_alex/`
4. Run `git clone git@github.com:boardwalkrobotics/repository-group.git` or `git clone https://github.com/boardwalkrobotics/repository-group.git` depending on whether you are using SSH or a PAT.
5. Run `cd repository-group/` to go into the repository you just cloned.

That last step is important, as we will be cloning the remaining repos inside of `repository-group`, as its name suggests. For more details on why we do this and how it works, check the [readme](https://github.com/boardwalkrobotics/repository-group) for `repository-group`. The remaining repositories can be cloned by repeating step 4 from above and replacing the clone link with the appropriate repository link. This link can be found by clicking the **<>Code** button on a given repository's home page. We need to clone the following repositories inside of `repository-group`:

* [boardwalk-open-robotics](https://github.com/boardwalkrobotics/boardwalk-open-robotics)
* [alex-simulation](https://github.com/boardwalkrobotics/alex-simulation)
* [alex-operator-ui](https://github.com/boardwalkrobotics/alex-operator-ui)

Finally, we need to initialize and update the `alex-robot-models` submodule inside of `alex-simulation` to ensure we have all the necessary robot URDFs and meshes. Navigate to `<path-depending-on-your-install-location>/repository-group/alex-simulation/src/main/resources` and run the following:

1. Run `git submodule init`
2. Run `git submodule update`

You will need to update the submodule whenever you change your `alex-simulation` branch in order to see the contents of `alex-robot-models` on that branch. Check out [Git Tools - Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) for more information.


