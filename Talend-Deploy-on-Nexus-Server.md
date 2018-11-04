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


Options

In the Goals and options field of the Build area

    -pl to generate Jobs and related Tests that are located in a specific project (if you have more than one projects in your repository).

Ex:

    -pl CI_PROJECT to generate all Jobs and Tests located in the project named CI_PROJECT.

\jobs\process\job_feature400_0.1 -pl CI_PROJECT to generate the Job named job_feature400_0.1 located in the project named CI_PROJECT.

    -am (if the project has been specified with -pl) to generate the child dependencies of a specific Job.

Ex:

\jobs\process\parent_job_feature334_0.1 -pl CI_PROJECT -am to generate the parent Job named parent_job_feature334_0.1 as well as its child Job (child_job_feature334_0.1) and sub-child Job (subchild_job_feature334_0.1).

    -amd (if the project has been specified with -pl) to generate the parent dependencies of a specific Job.

Ex:

\jobs\process\subchild_job_feature334_0.1 -pl CI_PROJECT -amd to generate the sub-child Job subchild_job_feature334_0.1 that has been modified and re-generate the Jobs that depend on this one, child_job_feature334_0.1) and parent_job_feature334_0.1).

Note: As the -amd command builds all modules that depend on the specified Job, all the dependencies needed to generate this Job, such as routines, need to be pre-generated.

Example of Maven command used to clean the project build directory (deleting old files), launch the generation of all Jobs and Tests in the CI_PROJECT project and package the Java code in an output file (.jar, .war, .zip, etc).

    mvn clean package -pl CI_PROJECT -am

Example of Maven command used to clean the project build directory (deleting old files), launch the generation of all existing Jobs and Tests and deploy the packages on the snapshots Nexus repository :

    mvn clean deploy -DaltDeploymentRepository=snapshots::default::http://localhost:8081/repository/snapshots
