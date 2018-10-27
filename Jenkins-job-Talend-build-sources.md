pom racine: maven/pom.xml
Goals et options: org.talend:ci.builder:6.4.1:generate -X

JVM OPTS:
-Dcommandline.workspace=${cmdm_ProjectRoot}
-Dcommandline.host=macbookprobigdata.local
-Dcommandline.port=8002
-Dcommandline.user=jobbuilder@talend.com
-DprojectsTargetDirectory=${cmdm_ProjectRoot}${cmdl_targetBuild}
-DitemFilter=${JobitemFilter}
-Ddeploy.version=${ArtifactVersion}

Repertoire de travail:
/Users/hadoop/talend_builder/Talend-CI-Builder-20170623_1246-V6.4.1/JENKINS_HOME/workspace/talend_buildsource/

Settings file:
/Users/hadoop/talend_builder/Talend-CI-Builder-20170623_1246-V6.4.1/JENKINS_HOME/workspace/talend_buildsource/commandline/maven_user_settings.xml
