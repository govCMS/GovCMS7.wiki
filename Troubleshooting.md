This is a collection of issues encountered by govCMS users, and the ways they either got around them or died trying. If you've hit a problem you don't see here, add it in!


## Can't login (and ahoy login / docker-compose exec -T test drush uli failing)

You can generate a new password with drush with:

```bash
docker-compose exec -T test drush user:password exampleusername "examplepassword"
```

## Images not showing up on site
Enable stage file proxy module

## 'No input file specified'

```bash
docker-compose down
```
uncomment line 31 of .env file
```bash
docker-compose up -d
```

## Custom theme not showing up

### Issue
Git cloned my sub theme into theme directory but it wouldn't show up under Admin > Appearnences. I checked all files were correct, flushed cache, etc but no luck.

### Solution

Reset Docker Desktop sharing permission (as my window password had been updated)
```bash
docker-compose stop
docker-compose up -d
```
Flush cache

## Theme not rendering at all

### Issue
Theme was not rendering at all and various error messages regarding files were being displayed

### Solution
sites/default/files/tmp folder was missing

## Docker pull failing

### Issue
Using default tag: latest
Error response from daemon: Get https://gitlab-registry-production.govcms.amazee.io/v2/sandbox/_site_name_/mariadb-drupal-data/manifests/latest: unauthorized: HTTP Basic: Access denied

### Solution
```bash
 docker login gitlab-registry-production.govcms.amazee.io
```
Enter username (e.g. email address)
Enter password (e.g. Personal Access Token)

## Pygmy up failing

### MAC

Restarting the Mac fixed the issue - Docker was running on another user's profile which I think was causing the issue.

## MAC - Docker login failing

### Issue
Error saving credentials: error storing credentials - err: exit status 1, out: 'The user name or passphrase you entered is not correct.'

### Solution
Open Keychain and lock / unlock your login keychain. Right click on the padlock.

## Docker-compose up not working

### Issue - Instance 1
Creating network "gov8-site_default" with the default driver
Creating gov8-site_mariadb_1 ...
Creating gov8-site_solr_1    ... error
Creating gov8-site_redis_1   ... done
Creating gov8-site_mariadb_1 ... error
Creating gov8-site_php_1     ...
Creating gov8-site_nginx_1   ...
Creating gov8-site_test_1    ...

ERROR: for gov8-site_solr_1  Cannot start service solr: driver failed programming external connectivity on endpoint... ...input/output error

### Issue - Instance 2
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

### Solution 1
Didn't work: Tried 'netstat -a -b' but nothing run on port 80
Worked: Restarted docker

### Solution 2
10/4/2019  
Didn't work: Restarting docker  
Worked: CMD 'netstat -a -b' to see what was running on port 80 and killed the process via task manager - was httpd.exe, i.e Apache which is odd as I didn't have WAMP running.  
