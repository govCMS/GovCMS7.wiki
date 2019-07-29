GovCMS hosting platform is designed to host Drupal CMS websites and support continuous deployment. Services run primarily in Docker containers which run on OpenShift (Kubernetes) in AWS. The tooling is almost exclusively open source, and the configuration for most of the tools is managed in code.

## Main components

The key points to the GovCMS platform are listed here, with additional information (or links) further down.

* GitHub is used for public code (ie. open source code)
* GitLab is used for continuous integration and test scripts
* GitLab is used for some private repositories
* The web server, PHP, etc run as individual docker containers
* Where possible, we use the same containers locally and in the cloud
* Lagoon (Amazee.io) co-ordinates the moving parts
* OpenShift (Kubernetes by Redhat) orchestrates Docker containers in the cloud
* Docker Compose orchestrates containers for local development using Docker
* Projects are federated (eg. projects do not share containers)

## Basic Architecture

```
     a.gov.au    b.gov.au  
   +------------------------------------+
L  | php      | | php      | | php      |  <----- The same Docker images
O  | -------- | | -------- | | -------- |         are used locally as 
C  | mariadb  | | mariadb  | | mariadb  |         in the cloud.
A  | -------- | | -------- | | -------- |
L  | nginx    | | nginx    | | nginx    |
   | -------- | | -------- | | -------- |
   | test     | | test     | | test     |
   +------------------------------------+
   +------------------------------------+
   | Docker (Docker Compose)            |
   +---+--------------------------------+
       ^
       |
       |
    +--+--------------+        +----------------+
    |                 |--------|                |
    |  Gitlab         |        |  Github        |
    |                 |        |                |
    |  Testing        |        |  open source   |
    |  CI             |        |  code where    |
    |  Some code      |        |  possible      |
    |                 |        |                |
    |                 |        +----------------+
    +--+--------------+
       |                          
       |                          Multiple separate projects
       |                          |         |         |
       |                          |         |         |
       v                          v         v         v
   +----------------+---------+-+---------+-+---------+-+---------+
P  |   |            | php     | | php     | | php     | | php     |
L  |   |            | ------- | | ------- | | ------- | | ------- |
A  |   l----------> | mariadb | | mariadb | | mariadb | | mariadb |
T  |   |            | ------- | | ------- | | ------- | | ------- |
F  |   | Lagoon     | nginx   | | nginx   | | nginx   | | nginx   |
O  |   | (Amazee)   +---------+-+---------+-+---------+-+---------+
R  |   |            |                                             |
M  |   l------------>   OpenShift (Kubernetes, Docker images)     |
   |                |                                             |
   +--------------------------------------------------------------+
   |                                                              |
   |                    AWS (Sydney)                              |
   |                                                              |
   +--------------------------------------------------------------+
```

## Services

### OpenShift (https://www.openshift.com/learn/what-is-openshift)  

OpenShift is a security-focussed open source container application platform based on top of Docker containers, and is a tool to automate the build, deployment, and management of enterprise applications on Kubernetes. The OpenShift Container Platform is supported and maintained by RedHat, providing stability for version upgrades as well as managing any security patches.

### Kubernetes (https://kubernetes.io)

Kubernetes is an open source orchestration system, originally created by Google, for automating the deployment, scaling, and management of containerized applications, eliminating many of the manual processes involved in running at scale.

Kubernetes will automatically resolve issues with any container, site or availability zone. Self-healing capabilities ensure automated recovery of individual sites, or in the most extreme case, entire physical data centers (availability zones).

### Lagoon (https://lagoon.readthedocs.io/en/latest/)

Lagoon from Amazee.io is made up of a number of interconnected open source services working together on OpenShift - at a high level, these services and tools include things like GraphQL API, Rabbit MQ, Ansible scripts. By using Docker Compose locally, when you push your repository Lagoon determines what images to deploy for you from the same configuration files, which means your remote hosting uses the same images as your local setup.

### GitLab (https://about.gitlab.com)

GitLab is an open source Git repository manager with issue management, version control, code review, monitoring, continuous integration and continuous deployment. GitLab will also be used to manage the release and patch process – allowing precise control over the availability of GovCMS releases, with the ability to create on-demand test environments for agencies to test upcoming features and releases.
