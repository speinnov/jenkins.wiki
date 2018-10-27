Prepare the Talend CommandLine for CICD


**Install Commandline**
configuration of reporsitories:
<commandlinePath>/configuration/maven_user_settings.xml

**Folders Organization**

<commandline_application> is the folder the the talend commandline is installed 

JENKINS_HOME = is the folder where Jenkins extract talend project from the GIT
commandline_workspace = is the folder where talend command line assembly the talend jobs (is the same folder declared in -data <user_path>/commandline_workspace )


add at the end of the file <commandline_application>/configuration/config.ini  : 

nexus.url=http://localhost:8181/nexus
nexus.user=admin
nexus.password=Talend123
nexus.lib.repo=talend-custom-libs
#nexus.lib.repo=talend-custom-libs-release
#nexus.lib.repo.snapshot=talend-custom-libs-snapshot



commandline-mac-service.sh
./Talend-Studio-macosx-cocoa.app/Contents/MacOS/Talend-Studio-macosx-cocoa  --disableShellInput   -nosplash -application org.talend.commandline.CommandLine -consoleLog -data /Users/hadoop/talend_builder/commandline_workspace1  startServer -p 8002   -vmargs -Djava.awt.headless=true  -Dawt.toolkit=sun.awt.HToolkit  -Xms64m -Xmx1024m -XstartOnFirstThread   -Dorg.eclipse.swt.internal.carbon.smallFonts



start_commandline.sh

echo "Starting commandline server ..."
./commandline-mac-service.sh &
echo "Started !"


stop_commandline.sh

echo "Stopiing commandline server ..."
echo "stopServer" | nc localhost 8002
echo "Stoped!"