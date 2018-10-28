Jenkins job description

Repository
http://localhost:8181/nexus/content/repositories/talend-snapshots/

Syntax:

-DaltDeploymentRepository=id::layout::url

Variable to be defined : ${deploy_nexus} 

To deploy a snapshot artifact :
-DaltDeploymentRepository=snapshots::default::http://localhost:8181/nexus/content/repositories/maven-snapshots/

To deploy a release artifact :
-DaltDeploymentRepository=releases::default::http://localhost:8181/nexus/content/repositories/maven-releases/


Information to communicate from Jenkins Job:

## BUILD STEPS

**Option 1:**

      -Dproduct.path=<local path to commandline server>
      -Dgeneration.type=local
      ${deploy_nexus}


**Option 2:**

in Maven Options:

       -Dcommandline.workspace=<JENKINS_HOME>/workspace/<jenkins Job name>
       -Dcommandline.host=localhost
       -Dcommandline.port=8002
       -Dcommandline.user=jobbuilder@talend.com
       -DprojectsTargetDirectory=${basedir}/projectSources
       -DaltDeploymentRepository=talend-snapshots::talend-snapshots::http://localhost:8181/nexus


Config on Jenkins

       -Dcommandline.workspace=${cmdm_ProjectRoot}
       -Dcommandline.host=macbookprobigdata.local
       -Dcommandline.port=8002
       -Dcommandline.user=jobbuilder@talend.com
       -DprojectsTargetDirectory=${cmdm_ProjectRoot}${cmdl_targetBuild}
       -Ddeploy.version=${ArtifactVersion}
       -DaltDeploymentRepository=talend-snapshots::talend-snapshots::http://localhost:8181/nexus

The deployment process

mvn clean deploy -Dmaven.test.skip=true
