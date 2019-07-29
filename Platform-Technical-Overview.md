GovCMS hosting platform is designed to host Drupal CMS websites and support continuous deployment. Services run primarily in Docker containers. The tooling is almost exclusively open source, and the configuration for most of the tools is managed in code.

## Main components

The key points to the GovCMS platform are listed here, with additional information (or links) further down.

* Github is used for public code (ie. open source code)
* GitLab is used for continuous integration and test scripts
* GitLab for some private repositories
* The web server, PHP, etc run as individual docker containers
* Where possible, we use the same containers locally and in the cloud
* Lagoon (Amazee.io) co-ordinates the moving parts
* OpenShift (Kubernetes by Redhat) orchestrates Docker in the cloud
* Docker Compose orchestrates local development on Docker
* Projects are federated (eg. projects do not share containers)

## Basic Architecture

```
    site1.com  site2.com  
   +------------------------------+
L  | php     || php     || ...    |   <----- Containers are the
O  | ------- || ------- || ------ |          same local & remote.
C  | mariadb || ...     ||        |
A  | ------- || ------- || ------ |
L  | nginx   ||         ||        |
   | ------- || ------- || ------ |
   | test    ||         ||        |
   +------------------------------+
   | Docker                       |
   +---+--------------------------+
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
   +----------------+-------------+---------+---------+---------------+
P  |   |            | php     ||        ||        ||        ||        |
L  |   |            | ------- || ------ || ------ || ------ || ------ |
A  |   l----------> | mariadb ||        ||        ||        ||        |
T  |   |            | ------- || ------ || ------ || ------ || ------ |
F  |   | Lagoon     | nginx   ||        ||        ||        ||        |
O  |   | (Amazee)   +-------------------------------------------------+
R  |   |            |                                                 |
M  |   l----------> |    OpenShift (Kubernetes, Docker images)        |
   |                |                                                 |
   +------------------------------------------------------------------+
                    |                                                 |
                    |    AWS (Sydney)                                 |
                    |                                                 |
                    +-------------------------------------------------+
```

## OpenShift (https://www.openshift.com/learn/what-is-openshift)  

OpenShift is a security-focussed open source container application platform based on top of Docker containers, and is a tool to automate the build, deployment, and management of enterprise applications on Kubernetes. The OpenShift Container Platform is supported and maintained by RedHat, providing stability for version upgrades as well as managing any security patches.

## Kubernetes (https://kubernetes.io)

Kubernetes is an open source orchestration system, originally created by Google, for automating the deployment, scaling, and management of containerized applications, eliminating many of the manual processes involved in running at scale.

Kubernetes will automatically resolve issues with any container, site or availability zone. Self-healing capabilities ensure automated recovery of individual sites, or in the most extreme case, entire physical data centres (availability zones).

## GitLab (https://about.gitlab.com)

GitLab is an open source Git repository manager with issue management, version control, code review, monitoring, CI and CD. GitLab's included continuous integration and continuous deployment tools automate the merging of changes and updates to code, and to start the process to deploy those changes into the online environments.  

GitLab will also be used to manage the distribution release and patch process – allowing precise control over the availability of GovCMS releases, and the ability to create on-demand test environments for agencies to test upcoming features and releases.


MAYBE "FUTURE IDEAS"

## New processes and iterative improvements

As we deploy the new GovCMS platform, continuous improvement and optimisation of the platform will be a priority.  Finance will work collaboratively with Salsa Digital and amazee.io, tuning resource allocation, optimising content caching strategies and using the monitoring, logging and reporting tools to understand every aspect of the platform and its performance.  

Configuration of deployment workflows, the provision of easy-to-understand audit checkpoints and a range of automation enhancements such as automated regression testing will make it easier for agencies to develop, manage and enhance their websites. Finance is also exploring opportunities to embed automated visual regression and accessibility testing in the site deployment workflow.
Another enhancement planned for GovCMS customers will be a new service and support desk tool. The GovCMS service desk will also use Amazon AWS for hosting, in an Australian datacentre.

[MOVE TO GOVERNANCE]

## GovCMS SaaS and PaaS Security Roadmap

Work is already underway on the preparation of the necessary documentation required for IRAP certification.  GovCMS is going to take a two-stage approach, accrediting the whole platform (both SaaS and PaaS) to UNCLASSIFIED initially, but with a clear roadmap to achieving an UNCLASSIFIED-DLM rating in early 2019.
