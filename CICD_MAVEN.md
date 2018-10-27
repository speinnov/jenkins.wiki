# Prepare Maven for CICD
Talend commandline installed in: /opt/talend/CommandLine641 


Environment variables: 
M2_HOME=maven install folder
MAVEN_HOME=$M2_HOME
M3=$M2_HOME/bin


There is tow options to configure the maven settings:

Options 1:
In then maven settings.xml. file ($M2_HOME/confg/settings.xml) , added 

the location of commandline .m2 : 

<localRepository>/Applications/CommandLine641/configuration/.m2/repository</localRepository>

The credential to log into Nexus server 
<servers>
...
<server>
   <id>talendNexus</id>
   <username>admin</username>
   <password>Talend123</password>
</server>
...
</servers>


Optional: to encrypt Nexus or maven password use [Maven password Encryption](http://maven.apache.org/guides/mini/guide-encryption.html): 

generate an encrypted password:
_mvn --encrypt-password Talend123_

result:
{2mwseRlMeH0HoChGbO2D6Z/RPrjUIW+NYIeZAx++tk4=}

new configuration in the settings.xml:

_<server>_
   _<id>talendNexus</id>_
   _<username>admin</username>_
   _<password>{2mwseRlMeH0HoChGbO2D6Z/RPrjUIW+NYIeZAx++tk4=}</password>_
_</server>_

Review the instructions on the Maven site: Password Encryption.