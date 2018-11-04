# Prepare Maven for CICD

## Prerequized:

Talend commandline installed in: /opt/talend/CommandLine641 


Environment variables: 
M2_HOME=maven install folder
MAVEN_HOME=$M2_HOME
M3=$M2_HOME/bin


## 1. Maven settings file 

There is tow options to configure the maven settings:

## Options 1:
In then maven settings.xml. file ($M2_HOME/confg/settings.xml) , added 

* The location of commandline .m2 : 

{localRepository}/Applications/CommandLine641/configuration/.m2/repository</localRepository>

* Configure the credential to log into Nexus server 

		<servers> 
		... 
		<server> 
		   <id>talendNexus</id> 
		   <username>admin</username> 
		   <password>Talend123</password> 
		</server> 
		... 
		</servers> 


**Optional:** to encrypt Nexus or maven password use [Maven password Encryption](http://maven.apache.org/guides/mini/guide-encryption.html): 

* Generate an encrypted password:
_mvn --encrypt-password Talend123_

* Result:
_{2mwseRlMeH0HoChGbO2D6Z/RPrjUIW+NYIeZAx++tk4=}_
 
The new configuration in the settings.xml file:

		<server> 
		  <id>talendNexus</id> 
		  <username>admin</username> 
		  <password>{2mwseRlMeH0HoChGbO2D6Z/RPrjUIW+NYIeZAx++tk4=}</password> 
		</server> 


## Option2

Move the path of the local repository, to talend user maven XML file, you need to set the path in settings.xml.

{user local folder}/.m2/settings.xml
or 
{commandline local folder}/configuration/talend_user_maven.xml

## Other Option 
is to declare local repository and nexus authentification in <user_home>/.m2/settings.xml

    <settings>
        <localRepository>/opt/talend621/cmdline/studio/configuration/.m2/repository/</localRepository>
        <servers>
                <server>
                        <id>tac</id>
                        <username>admin</username>
                        <password>Talend123</password>
                </server>
        </servers>
    </settings>


## 2. Import maven plugins into Nexus repository and install CI Builder into maven

Download from internet dependencies of Talend CI Builder, run this command from maven local folder :
we suppose that you decompressed Talend ci_builder zip file in /opt/talend/ci_builer

_mvn install:install-file -Dfile=/opt/talend/ci_builer/ci.builder-6.4.1.jar -DpomFile=/opt/talend/ci_builer/ci.builder-6.4.1.pom_


Added the customized pom.xml file per project, you can store this file into the GitHub  workspace and project folder or you share it on the local folder. You will use this file during the build and deploy opérations on Jenkins pipeline. It defines the goals that the first stage of the CI process will attempt by the Jenkins pipeline steps.

[talend_pom.xml](https://github.com/speinnov/jenkins/blob/master/maven/talend_pom.xml)

This file contains default information  about the project and configuration details used by Maven to build the talend project like dependencies, the plugins or goals that can be executed, the build profiles, the project version, description, developers, mailing lists and such can also be specified in this file

Try to customize the version number of talend CI_Builder in this file.

		<groupId>org.talend</groupId> 
		<artifactId>ci.builder</artifactId>  
		<version>6.4.1</version> 

The maven message after running mvn commandline:

_[INFO] --- maven-install-plugin:2.4:install-file (default-cli) @ standalone-pom ---_
_[INFO] Installing /opt/talend/talend_builder/Talend-CI-Builder-20170623_1246-V6.4.1/ci.builder-6.4.1.jar to /opt/talend/CommandLine641/configuration/.m2/repository/org/talend/ci.builder/6.4.1/ci.builder-6.4.1.jar_
_[INFO] Installing /opt/talend/talend_builder/Talend-CI-Builder-20170623_1246-V6.4.1/ci.builder-6.4.1.pom to /opt/talend/CommandLine641/configuration/.m2/repository/org/talend/ci.builder/6.4.1/ci.builder-6.4.1.pom_

No the jar and pom file transferred into the commandline local repository {commandline local folder}/configuration/.m2


