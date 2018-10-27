# Jenkins & Talend for CI/CD process

The Talend CI Server will integrate the next installation components:

* CommandLine (Talend component to generate source code and deploy artifacts )
* Jenkins: to create jobs for CI pipeline
* Maven (for build source code)
* CI Builder plugin (Talend libraries to generate source code)
* Nexus to centralize maven and talend plugins and store Talend project artifacts
* Tower Ansible to deploy talend project on the TAC server

Flow next steps to install your CI/CD servers

1. Install [Talend commandline](https://github.com/speinnov/jenkins/wiki/CICD_TALEND_COMMANDLINE)

2. Configure Nexus repositories for Talend CICD

3. Customize Maven for Talend CICD 

4. Configure Jenkins Jobs and pipelines

5. Deployment of Talend project on TAC