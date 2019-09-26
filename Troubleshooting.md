This is a collection of issues encountered by govCMS users, and the ways they either got around them or died trying. If you've hit a problem you don't see here, [add it in](https://github.com/govCMS/govCMS/wiki/Troubleshooting/_edit)! 

**_Be sure to include any error messages, so users find this page when users google theirs!_**

## Contents

- [Can't login to my new local govCMS site](#can-t-login-to-my-new-local-govcms-site)
- [Content images don't appear up on my local site](#content-images-don-t-appear-up-on-my-local-site)
- [Browser shows `No input file specified` error when visitig project's URL](#browser-shows--no-input-file-specified--error-when-visitig-project-s-url)
- [Custom theme not appearing in browser](#custom-theme-not-appearing-in-browser)
- [No theme is rendering at all, just plain text on a white screen and errors about files!](#no-theme-is-rendering-at-all--just-plain-text-on-a-white-screen-and-errors-about-files-)
- [`docker pull` failing](#-docker-pull--failing)
- [`pygmy up` failing](#-pygmy-up--failing)
- [`docker login` failing](#-docker-login--failing)
- [`docker-compose up` failing](#-docker-compose-up--failing)


<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>



## Can't login to my new local govCMS site

GovCMS installs with a single-use login for the admin user, but refuses to allow setting a new password when propmted. This is a known bug. 

Running `ahoy login` or `docker-compose exec -T test drush uli` may fail with the error `Password may only be changed in 24 hours from the last change`.

To fix it, reset the admin user password via Drush:

```
Mac/Linux:  ahoy drush upwd admin --password='${your-new-password}'
Windows:    docker-compose exec -T test drush upwd admin --password='${your-new-password}'
```

## Content images don't appear up on my local site

If you've imported a website, it's normal not to include the entire filebase as this won't be tracked in the website's Git repository (unless you're clinically insane).

Freshly imported sites will only include the database and tracked codebase, so images won't be there. 

The [fix for this is detailed in the SaaS Developer Guide](https://github.com/govCMS/govCMS/wiki/An-all-in-one-developer-guide-govCMS-SaaS#to-set-up-stage-file-proxy).

## Browser shows `No input file specified` error when visitig project's URL

This normally indicates that there is no website living inside your project. 

e.g When first running the `govcms7-scaffold-paas` project containers, and visiting `http://govms7-paas.docker.amazee.io`, this error will appear in the browser as the `/docroot/` folder doesn't contain a website, so the server doesnt' know what to serve.

To fix this, either:

1. Add a copy of Drupal (new site or existing site) into `/docroot`; OR
2. Run `docker-compose down`, then uncomment `line 31` of `.env` file and run `docker-compose up -d`


## Custom theme not appearing in browser

If you've added a sub theme into your website's `theme` directory, but it isn't show up under `Admin > Appearances`, it may be a permissions issue preventing Docker from accessing the new files.

The fix is to:

1. Reset Docker Desktop to inherit and sharing permission changes:

    ```
    docker-compose stop
    docker-compose up -d
    ```
2. Then flush all your website caches:

    `docker-compose exec -T test drush cc all` 

    or 

    `ahoy drush cc all`

## No theme is rendering at all, just plain text on a white screen and errors about files!

This is normally caused by a missing `tmp` directory. 

To fix it, create a new directory called `tmp` under `sites/default/files` (or wherever you have Drupal set to store it's temporary files).

## `docker pull` failing

### Error shown in command line

``` 
Using default tag: latest
Error response from daemon: Get https://gitlab-registry-production.govcms.amazee.io/v2/sandbox/_site_name_/mariadb-drupal-data/manifests/latest: unauthorized: HTTP Basic: Access denied
```

This is normally caused by not being logged into the GitLab registry where the images live. To fix it, log in with:

`docker login gitlab-registry-production.govcms.amazee.io`

Log in with your govCMS GitLab username (e.g. email address) and your Personal Access Token (PAT) as the password. If you don't have a Personal Access Token (PAT), you may not have a GitLab account set up with GovCMS. GovCMS runs their own hosted instance of GitLab, which is separate from https://www.gitlab.com 

Setting up SSH access to GitLab will save you needing to do this repeatedly. 


## `pygmy up` failing

Discovered on MacOS.

Docker may be running on another user's profile. Try restarting your computer.


## `docker login` failing

Discovered on MacOS.

### Error in command line
```
Error saving credentials: error storing credentials - err: exit status 1, out: 'The user name or passphrase you entered is not correct.'
```

To fix this, open Keychain and lock/unlock your login keychain. Right click on the padlock.


## `docker-compose up` failing

Discovered on MacOS.

### Issue - Instance 1

```
Creating network "gov8-site_default" with the default driver
Creating gov8-site_mariadb_1 ...
Creating gov8-site_solr_1    ... error
Creating gov8-site_redis_1   ... done
Creating gov8-site_mariadb_1 ... error
Creating gov8-site_php_1     ...
Creating gov8-site_nginx_1   ...
Creating gov8-site_test_1    ...

ERROR: for gov8-site_solr_1  Cannot start service solr: driver failed programming external connectivity on endpoint... ...input/output error
```

### Issue - Instance 2

```
Starting gov8-sitename_mariadb_1 ... error
Starting gov8-sitename_redis_1   ...
Starting gov8-sitename_solr_1    ...
Starting gov8-sitename_cli_1     ...

Starting gov8-sitename_redis_1   ... done
Starting gov8-sitename_solr_1    ... error
ir /port/tcp:0.0.0.0:... input/output error

ERROR: for gov8-sitename_solr_1  Cannot start service solr: driver failed programming external connectivity on endpoint... ...Error starting userland proxy: mkdir /port/Starting gov8-sitename_cli_1     ... done
Starting gov8-sitename_php_1     ... done
Starting gov8-sitename_test_1    ... done
Starting gov8-sitename_nginx_1   ... done
Starting gov8-sitename_chrome_1  ... done

ERROR: for mariadb  Cannot start service mariadb: driver failed programming external connectivity on endpoint gov8-sitename_mariadb_1... Error starting userland proxy: mkdir ...input/output error

ERROR: for solr  Cannot start service solr: driver failed programming external connectivity on endpoint gov8-sitename_solr_1 '(...: Error starting userland proxy: mkdir /port/tcp:0.0.0.0:... input/output error
ERROR: Encountered errors while bringing up the project.
```

### Solution 1
Didn't work: Tried 'netstat -a -b' but nothing run on port 80
Worked: Restarted docker

### Solution 2
Didn't work: Restarting docker  
Worked: CMD 'netstat -a -b' to see what was running on port 80 and killed the process via task manager - was httpd.exe, i.e Apache which is odd as I didn't have WAMP running.  
