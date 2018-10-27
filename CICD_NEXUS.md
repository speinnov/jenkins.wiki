# Prepare Talend & Nexus for CICD

Nexus server URL: http://localhost:8181/nexus/
Talend release used : 6.4.1 (adapt this version according to your talend version number)

## Nexus Continuous Integration repositories

**1. Create the next repositories on Nexus server**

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

**4. How to Deploy the Artifacts of a Project to Nexus, with Maven**

see this link [Maven deploy to Nexus](https://blog.sonatype.com/maven-deploy-to-nexus)

In the POM.XML the Talend Project you can added next elements : 

distributionManagement is the repository information where the packaged artifacts will be deployed,  
The deploy goal of the plugin is mapped to the deploy phase of the Maven build.

              <distributionManagement>
		   <snapshotRepository>
		      <id>nexus-snapshots</id>
		      <url>http://localhost:8181/nexus/content/repositories/talend-snapshots</url>
		   </snapshotRepository>
		</distributionManagement>
		  
		<!-- disable the existing, default mapping -->
		<plugin>
		   <groupId>org.apache.maven.plugins</groupId>
		   <artifactId>maven-deploy-plugin</artifactId>
		   <version>${maven-deploy-plugin.version}</version>
		   <configuration>
		      <skip>true</skip>
		   </configuration>
		</plugin>
		<!-- activate the nexus  plugin -->
		<plugin>
		   <groupId>org.sonatype.plugins</groupId>
		   <artifactId>nexus-staging-maven-plugin</artifactId>
		   <version>1.5.1</version>
		   <executions>
		      <execution>
		         <id>default-deploy</id>
		         <phase>deploy</phase>
		         <goals>
		            <goal>deploy</goal>
		         </goals>
		      </execution>
		   </executions>
		   <configuration>
		      <serverId>nexus</serverId>
		      <nexusUrl>http://localhost:8181/nexus/</nexusUrl>
		      <skipStaging>true</skipStaging>
		   </configuration>
		</plugin>

We customized the talend_user_settings.xml to decalre the login authentification to Nexus (see server section) 
  
     <servers>
        <server>
           <id>nexus-snapshots</id>
           <username>deployment</username>
           <password>the_pass_for_the_deployment_user</password>
        </server>
     </servers>

This part of** [pom.xml](https://github.com/speinnov/jenkins/blob/master/NEXUS_PARAM/pom_addon.xml)** can be added to the project by using talend studio and project parameters/maven
 
**5. Commandline to run with Maven and Jenkins deployment pipeline** 

mvn clean deploy -Dmaven.test.skip=true

for more details see [JENKINS-CICD-PIPELINE](https://github.com/speinnov/jenkins/wiki/JENKINS-CICD-PIPELINE) section in this wiki. 