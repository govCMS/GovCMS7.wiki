**Under review**


When using govCMS outside of the govCMS [hosted offering by the Department of Finance](https://www.govcms.gov.au/), you'll have more flexibility to modify the govCMS codebase. This page documents how to go about doing that while continuing to be connected to the community distribution. There are several advantages to this approach:
* **Continued support from the govCMS community.** You'll remain compatible to receive bug fixes, feature enhancements and security updates applied to the community distribution.
* **The changes you make may be contributable back the community.** This means others in the community can contribute bug fixes and feature enhancements against your contributions. It also means others will benefit from the contributions that you make.
* If you're able to get to a point where all your customisations are a contributed into the community distro, then your sites may be eligible for onboarding into the hosted service. **This is for Australian Government agencies only.**

## Forking govCMS
The first step is to "fork" the govCMS codebase. This means to clone a version of it that you may modify. Github supports this capability, all you need is a github account. On the [govCMS](https://github.com/govCMS/govCMS) homepage in the top left-hand corner is a "Fork" button. You can click this button to obtain a fork of govCMS. Github will create a copy of govCMS under your github user account. This version of govCMS is yours to modify as you would like! 

## Contributing back to govCMS
When you've made changes to your fork of govCMS, github will provide an option for you to create a **Pull Request**. Pull requests are how you contribute your changes back to the community distribution. You'll need to provide a summary of the changes you made and why you made them. This is to help the maintainers understand why you made them and why they're valuable to the govCMS community distribution.

![Pull request workflow](https://raw.githubusercontent.com/wiki/govCMS/govCMS/assets/img/pull_req.png)

### Tips for contributing changes to govCMS
* Never do work on `7.x-2.x`. Always create a new branch to complete changes on. Have a branch per change.
* When making git commits, commit small, logical pieces of code at a time. This granularity makes it easier to see what the changes are which makes them easier to review for acceptance.
* Make a pull request per change by feature/bug. If you're branching for each change you make, git will do this for you.
* Don't lope unrelated changes into a single pull request. If maintainers agree with some changes but not all of them, those changes they don't agree with will hold back those they do agree with from getting into the distribution.
* Don't contribute changes that are specific to your site build. That's not valuable to anyone else but you.

## Contributing in site build workflow
If you're using govCMS to build a site and you need to modify govCMS to complete the site build, you can add these modifications to your govCMS fork and submit a pull request back to the govCMS community. Good examples of modifications that could be contributed back are:
* Updates to existing modules inside govCMS
* Adding modules to govCMS
* Applying patches to existing modules
* Modifications to the build process to make the govCMS build process more flexible
* Enhancements or bug fixes to the govCMS profile or base theme

> **ProTip**: _govCMS uses Drupal modules to provide the majority of its functionality. Often govCMS contribution requires contributing changes to those Drupal modules on Drupal.org._

## Making non-contributable changes to govCMS
There can be many reasons why you may not want to contribute changes to govCMS:
* The changes contain site specific modifications that don't have any value to the community distribution
* The changes are not aligned with the vision or goal the govCMS maintainers want for govCMS
* You need to commit a site theme to version control

Because of these scenarios, you need to be able to keep separate the changes you make for your site and the change you make to your fork which will be contributable to the community. Therefore, in most project setups, developers use a version control instance for their site build and keep that separate from their modifications to govCMS tracked in their fork. However, the site repository will inherit changes from the govCMS fork.

![Workflow with custom site](https://raw.githubusercontent.com/wiki/govCMS/govCMS/assets/img/custom_workflow.png)

Note from the diagram above that the developers make changes to both the fork and the site repository.
* If a change is contributable to govCMS, it should be make in the fork and a pull request initiated. As the site repository inherits changes from the fork, this change will implicitly make it into the site repository.
* If the change is a site specific change, then it should be made exclusively to the site repository only.

## Where do I make changes?
| Type of change  | Where to make the change  | Why   |
| --------------- |---------------------------| ------|
| Adding a module | fork | Community maintainable code should be contributable to govCMS |
| Creating a theme | site repo   | Site specific change, not contributable (unless is base theme) |
| Modifying an existing module | fork | Should be modified on Drupal.org and a patch tracked in the fork till the change is comitted upstream |
| Writing a customer module | site repo  | Likely to be a site specific change. Otherwise should be contributed to Drupal.org and then to the fork |