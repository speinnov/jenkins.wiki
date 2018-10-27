# Install and Prepare the Talend CommandLine for CICD


## **Folders Organization**

_<commandline_application>_ is the folder the the talend commandline is installed 

JENKINS_HOME = is the folder where Jenkins extract talend project from the GIT
commandline_workspace = is the folder where talend command line assembly the talend jobs (is the same folder declared in -data <user_path>/commandline_workspace )


## **Commandline configuration files:**

1. add at the end of the file _<commandline_application>/configuration/[config.ini](https://github.com/speinnov/jenkins/blob/master/commandite/config.ini)_  : 

Nexus and repository to build talend jobs:

_nexus.url=http://localhost:8181/nexus_
_nexus.user=admin_
_nexus.password=Talend123_
_nexus.lib.repo=talend-custom-libs_
_#nexus.lib.repo=talend-custom-libs-release_
_#nexus.lib.repo.snapshot=talend-custom-libs-snapshot_


2. add Maven user customized settings file for commandline server:
<commandline_application>/configuration/[maven_user_settings.xml](https://github.com/speinnov/jenkins/blob/master/commandite/maven_user_settings.xml)
 

3. Customize the starting commandline starting service

**file : commandline-mac-service.sh**
_./Talend-Studio-macosx-cocoa.app/Contents/MacOS/Talend-Studio-macosx-cocoa  --disableShellInput   -nosplash -application org.talend.commandline.CommandLine -consoleLog -data /Users/hadoop/talend_builder/commandline_workspace1  startServer -p 8002   -vmargs -Djava.awt.headless=true  -Dawt.toolkit=sun.awt.HToolkit  -Xms64m -Xmx1024m -XstartOnFirstThread   -Dorg.eclipse.swt.internal.carbon.smallFonts_

the next two files will helps us to start and stop commandline server.

**file start_commandline.sh**

echo "Starting commandline server ..."
./commandline-mac-service.sh &
echo "Started !"


**file stop_commandline.sh**

echo "Stopiing commandline server ..."
echo "stopServer" | nc localhost 8002
echo "Stoped!"


