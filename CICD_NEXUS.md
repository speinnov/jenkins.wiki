# Prepare Talend & Nexus for CICD

Nexus server URL: http://localhost:8181/nexus/
Talend release used : 6.4.1 (adapt this version according to your talend version number)

## Nexus Continuous Integration repositories

**1. Create the next repositories on Nexus server **

* talend-updates (add patch in this repositoriy)
* talend-custom-libs (reserved for cicd)
* talend-custom-libs-release (reserved for cicd)
* talend-custom-libs-snapshot (reserved for cicd)

**2. Install Talend CI Builder and upload it on Nexus**

* Download from Talend software repository according to your talend version and Unzip the Talend-CI-Builder-V6.4.1.zip . Load it in the **thirdparty** reporsitory on Nexus server (declared in maven_user_settings.xml )

_V6.4.1 is the talend release version._

_mvn install:install-file -Dfile=ci.builder--6.4.1.jar -DpomFile=ci.builder-6.4.1.pom_

* Deploy the new repository into Nexus repository
From the folder were  Talend-CI-Builder-V6.4.1.zip  was decompressed run

_mvn deploy:deploy-file -Dfile=ci.builder-6.4.1.jar -DpomFile=ci.builder-6.4.1.pom -DrepositoryId=thirdparty -Durl=http://localhost:8181/nexus/repository/thirdparty/ -s <commandlinePath>/configuration/maven_user_settings.xml_
  
see talend commandline installation in this wiki for more detailed on <commandlinePath>/configuration/maven_user_settings.xml


**3. Talend snapshots and release repositories**

* talend-releases (reserved for release artifact)
* talend-snapshots (reserved for snapshot artifact)

  