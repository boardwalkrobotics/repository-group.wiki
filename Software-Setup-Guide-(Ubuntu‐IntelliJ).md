# Overview

This setup guide is based heavily on the [Guide to IHMC Software Setup (Ubuntu/IntelliJ)](https://ihmcrobotics.atlassian.net/wiki/spaces/Onboarding/pages/52035586/Guide+to+IHMC+Software+Setup+Ubuntu+IntelliJ).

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


***

# IntelliJ

You can install IntelliJ IDEA Community from the Ubuntu Software app or by googling the download online. We use the free version which is IDEA Community. If IntelliJ isn’t opening, try reinstalling it.

1. Navigate to **File > Open**, then click on the repository group folder inside the desired workspace. Click the **OK** button to open it. If it prompts you on how you want to open the project, choose **Gradle Project**. If it prompts you to trust the directory press yes and navigate through whatever else it prompts you to do:

![image](https://github.com/user-attachments/assets/7526cc93-e48a-4f71-9e16-3ddca500c4bb)

2. We need to setup the **Project Structure** correctly. Go to **File > Project Structure** and make sure the SDK is set to **17**, and change the Language level: to **17** as well. Then press **OK**:

![image](https://github.com/user-attachments/assets/dceaf018-41f4-4649-b2d9-f89d64f51eae)

3. Now we need to open the settings menu and setup Gradle and Java. The settings menu can be reached via **File > Settings…** or by pressing CTRL+ALT+S:

![image](https://github.com/user-attachments/assets/c4e8fe82-2c96-4594-9b8f-f99a09757e31)

4. Once you have the settings Menu open, please navigate to the **Build, Execution, Deployment > Build Tools > Gradle** section. Change the dropdowns for (**Build and run using:**) and (**Run tests using:**) to be the _IntelliJ IDEA_ option. Where it says (**Distribution**) change the dropdown to Local installation. To the left of that navigate to where Gradle is installed locally. This should look like /opt/gradle-8.1.1 when you are finished. The (**Gradle JVM**) should be set to 17 java version “17.0.8”. Other versions of Java may work as well, This was tested on this specific version. Once you have these changes click the **OK** button:

![image](https://github.com/user-attachments/assets/c8188f0c-d5fb-4da6-8a07-ee92dbe39f4f)

5. By default the Memory allocated by IntelliJ is not enough to run our software. We need to change the settings to allow for 4GB of storage. Do so by click **Help > Change Memory Settings** and set the value to 4096. Click save and restart and the change will be saved:

![image](https://github.com/user-attachments/assets/9ebd2151-ce36-4ddc-bddf-b40e6a053aac)

6. Refresh Gradle by clicking the spinning arrows in the Gradle menu. It's near the top right of IntelliJ by default:

![image](https://github.com/user-attachments/assets/8efbf184-f8e0-46fa-81b4-40eeb213866e)

7. Wait for the project to build. You will see if it's successful by looking at the results of the build window:

![image](https://github.com/user-attachments/assets/7dd95bdd-0982-448d-bfc2-90ac9dd490d2)

***

# Finishing Touches

If you want to edit or write code please import the IHMC Formatter. In order to send and receive ROS2 messages, you need to set up your network parameters. Downloading sources will allow you to view code inside **.jar** files. The additional steps are listed below:

<details>
<summary>IHMC Formatting</summary>

In IntelliJ navigate to **Settings > Editor > Code Style**, and set the _Line separator:_ dropdown menu to _Unix and macOS (\n)_. Next, click the gear icon next to the _Scheme:_ option. Click the _Import Theme_ option, and then click _IntelliJ IDEA code style XML_. Navigate to `../repository-group/boardwalk-open-robotics/ihmc-java-toolkit/CodeFormatTemplates`, select _IHMCIntelliJFormatter_, and click **OK**. Press **OK** in the settings window to save everything.

![image](https://github.com/user-attachments/assets/6d21b916-dc4b-4d86-b44d-881b9b30e1b1)

![image](https://github.com/user-attachments/assets/a09eb032-ef1c-400e-a1b5-222d66037a3c)

</details>

<details>

<summary>ROS2 Networking Parameters</summary>

We need to tell it to communicate with ROS2 correctly through specific parameters. Open the class `NetworkParametersCreater` in IntelliJ. To open a class press CTRL+N, type the class name, and press enter. To run the class press CTRL+SHIFT+F10 (there is also a little run button near the top right of IntelliJ). This will open a window (shown below). We have to change 2 values to set this up correctly, go to the next step:

![image](https://github.com/user-attachments/assets/de2f1fae-0396-4d44-9e02-c57038490166)

1. Where it says _RTPSDomainID_ we need to enter a number from 1 - 200. The _RTPSDomainID_ needs to be a whole number, and each machine on your network should have a different number. For example, at IHMC if there are 4 machines on the same network. Machine one sets the _RTPSDomainID_ to 12. Machine two sets it to 40. Machine three sets it to 128. The value doesn't matter, as long as each machine has a unique number:

![image](https://github.com/user-attachments/assets/ecc71535-02a2-4073-9821-0534e06845ac)

2. Where it says _RTPSSubnetID_, it is recommended that you put (0.0.0.0/24) to ensure the setup is correct initially. If you are familiar with ROS2 you can always change this later. The image below shows what you should have in that line:

![image](https://github.com/user-attachments/assets/40c8a44d-33d5-463b-90e7-6be7e2b30a6e)

</details>

<details>
<summary>Download Sources</summary>

Go to _Settings_ and scroll down to _Advanced Settings_ at the bottom. Click the checkbox that says _Download sources_ and press **OK** to save the changes:

![image](https://github.com/user-attachments/assets/ff996e5b-7785-4223-93d6-56ced6d94f08)

</details>


***

# Conclusion

Once everything is set up, you can proceed to the [Getting Started](https://github.com/boardwalkrobotics/alex-simulation/wiki/Getting-Started-with-Alex-Simulation) guide in the Alex-Simulation repository wiki.
