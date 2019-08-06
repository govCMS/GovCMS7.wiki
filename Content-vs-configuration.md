This page is about content and configuration. What is the difference in Drupal and how does it relate to staging and deployment.

The assumption is you're working with Drupal 8 SaaS. If you're working with Drupal 8 PaaS, then you may have more options and control than what is described in this article. If you're working with Drupal 7 then ignore the sections about config (Drupal 7 has a module called Features, which is out of scope for this article).

## Anatomy of Drupal

A runnable Drupal site consists of three parts: content, configuration (config) and code. The general rule applies that if you have these three components, you can reproduce any Drupal site in another environment - in fact GovCMS disaster recovery is architected on this premise.

Here's a breakdown of the three aspects:

* Content lives in the database.
* Code lives in the file system, deployed from a Git repository. This is best for control and security.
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

## Config: code or database?

A quick note about config. It has a double life:

* in code it lives in `config/default/*.yml`. 
* in the database it lives in the `config` table.

In a running Drupal site, the config is loaded from the database. But to *deploy* config changes between environments, we use the file system (in Git).

## Deployment process

GovCMS allows you to deploy code using git, with a `git push` or through a Gitlab merge request. This process also deploys your configuration. 

*WARNING*: There is a risk of overwriting config when you deploy code. If you have active site administrators working on the site you can revert their changes unexpectedly. See "Establishing a config baseline" section below.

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

1. The **code** is based on the Git branch. This actually could be any branch but in most cases it will be `master` (Production).

2. The database is a copy of the production database. This means that you get the latest **content** from production.

3. In step #2, because the database was copied, the new site starts with the same **config** as production. However the last step is to "import" the config from whatever is in the code. 
 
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

## Establishing a config baseline

Anytime you work with a GovCMS site, you should establish if there is any configuration in the Production site that needs to be in code. Exporting this config to code will ensure that you don't reverse any Production settings when you deploy your other changes.

The general steps are:

1. Create a branch from `master`
2. Get a copy of the production database (@todo link to instructions).
3. Import locally (eg `ahoy mysql-import ./download.sql`).
4. Export the config (eg `ahoy drush config-export`).
5. Commit any changes in `/config/default`
6. Push to Gitlab, merge request to `master`.
