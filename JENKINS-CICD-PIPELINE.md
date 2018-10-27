# Prepare Jenkins jobs for Talend CI/CD

## Configure Jenkins folders

* Move default Jenkins folder ({home folder}/.jenkins) to a specific folder like : /opt/JENKINS_HOME

* Setup Environment variables:

export JENKINS_INSTALL_ROOT /opt/jenkins_server
export JENKINS_PORT=9090
export JENKINS_HOME=/opt/JENKINS_HOME

* Copy all files and folder from the old folder {home folder}/.jenkins to the new folder /opt/JENKINS_HOME

The best practice in the case of running several projects , fixe the path for JENKINS_HOME by editing the file JENKINS_INSTALL_ROOT/Jenkins.xml.

You will not have a Jenkins.xml file if the server is running as war file on tomcat for exemple.


Create a startup sh file for jenkins server:  [start_jenkins_server.sh](https://github.com/speinnov/jenkins/blob/master/jenkins_server/start_jenkins_server.sh)

       export JENKINS_PORT=9090
       export JENKINS_HOME=/opt/JENKINS_HOME
       java -DJENKINS_HOME=$JENKINS_HOME -jar jenkins.war  --httpPort=$JENKINS_PORT

and start the server : 
./start_jenkins_server.sh


## Plugins needed for Talend CI/CD

Next plugins should be installed and enabled:

* Maven Integration Plugin, 
* Subversion Plugin, the Gitlab Plugin or the Git and Github plugins 



Jenkins configuration depend on your system OS...

1.Manage Jenkins > Configure System.
Configure the 
JDK1_8 link. /Library/Java/JavaVirtualMachines/jdk1.8.0_92.jdk/Contents/Home
and Maven : MVN353   link /usr/local/Cellar/maven/3.5.3/libexec/bin



