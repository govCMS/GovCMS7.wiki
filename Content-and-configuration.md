This page is about content and configuration staging and deployment, the assumption is you're working with Drupal 8 SaaS.

If you're working with Drupal 8 PaaS, then you may have more options and control than what is described in this article. If you're working with Drupal 7 then ignore the sections about config (Drupal 7 has a module called Features, which is out of scope for this article).

## Anatomy of Drupal

A runnable Drupal site consists of three parts: content, configuration (config) and code. The general rule applies that if you have these three components, you can reproduce any Drupal site in another environment - in fact GovCMS disaster recovery is architected on this premise.

Here's breakdown of the three aspects:

* Content generally lives in the database, in a GovCMS SaaS and in Drupal historically.
* Code lives in the file system, deployed from a Git. Best for control and security.
* Config lives in *both* the file system and the database, and can be syncronised between the two.

```

               A drupal site

           - +---------------------------------+
          |  |                 nodes     files |
          |  | *content*       users     terms |
          |  |                 blocks          |
   Lives  |  |                 paragraphs      |
      in -+  +---------------------------------+ -
database  |  |                 views           |  |
          |  | *config*        settings        |  |
          |  |                 webforms        |  |  Lives
           - +---------------------------------+  +- in
             |                 php             |  |  code
             | *code*          twig            |  |
             |                 css             |  |
             +---------------------------------+ -

```

## Config: Code or database?

In a running Drupal site, the config that matters is what is in the database. But to *deploy* config, it needs to get into code and usually this happens on a developer's local machine. (This is what `drush config-import` and `drush config-export` do.)

## Deployment process

GovCMS allows you to deploy code with a normal `git push` or through a Gitlab merge request. This process also deploys configuration.

```
                       Existing environment

                    +-----------------------+
                    |  content              |
                    |                       |
                    +-----------------------+
                    |  config               |
                    |                       |
                    +--+--------------------+
                       ^
                       |  2. Config import
                       |     from code
                       |
1. Push code or     +--+--------------------+
   merge branches   |  code                 |
   +----->          |                       |
                    +-----------------------+
```

## New environment process

GovCMS platform allows you to create a new environment by creating a special "feature branch" in Git. By default, this would happen if you created a branch called `feature/some-thing`. How does this site get built? The three steps below relate to the diagram.

1. The *code* is based on the Git branch. This actually could be any branch but in most cases it will be `master` (Production).

2. The database is a copy of the production database. This means that you get the latest *content* from production.

3. In step #2, because the database was copied, the new site starts with the same *config* as production. However the last step is to "import" the config from whatever is in the code. 
 
```
   Production                        New environment

+----------------+                +---------------------+
|  content       |                |  content            |
|                |  2. Database   |                     |
+----------------|     copy       +---------------------+
|  config        |     +------>   |  config             |
|                |                |                     |
+----------------+                +---------------------+
                                     ^
                                     | 3. Config
                                     |    from code
                                     |
+----------------+                +---------------------+
|  code (master) |  1. Git code   |  code               |
|                |     +----->    |  (new branch)       |
+----------------+                +---------------------+
```


