On any given Thursday (Wednesday in the US), the Drupal Security Team may announce Drupal core or Drupal contrib security advisories and sometimes those advisories affect govCMS. When that happens we need to update our Drupal distribution. Anybody can help us do this, here is how!

## Applying Security Updates through pull requests
govCMS needs a pull request for each security vulnerability that applies to us. For example, if there were security advisories announced for Drupal 7 core, Views and CTools, than we'd need three pull requests generated. One for each Drupal project being updated.

Learn how to [Create a pull request](https://help.github.com/articles/creating-a-pull-request/)

### What's in the pull request
govCMS tracks contrib and core through [drush make](http://www.drush.org/en/master/make/) files. Applying an upgrade is really simple, its just a matter of editing the make file and changing the version number to the correct version. Here are some examples of how this works:
* [Updateing CTools](https://github.com/govCMS/govCMS/pull/44)
* [Updating Drupal core](https://github.com/govCMS/govCMS/pull/43)

## Validating the pull request
govCMS has [travis CI](https://travis-ci.org/govCMS/govCMS) plugged into github. Whenever a pull request is submitted, a travis CI build is executed. The build checks for available security updates in the distro and fails if it finds any. So to keep our continuous development cycle going, we need to fix the security vulnerabilities promptly so our builds continue to succeed.

Once passing, we'll release govCMS so our upstream projects can apply the changes. 