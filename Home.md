# GovCMS Developer Wiki

Welcome to the GovCMS developer wiki. This is a community maintained wiki which is curated by the GovCMS team at the Department of Finance. The goal is to use clear language, useful overviews, and supplement this with links to other resources.

**_Important: this documentation is currently being re-written, and some sections may be incomplete or incorrect. If something doesn't make sense or is plain wrong, either fix it or [lodge an issue so it can be addressed for everyone](https://github.com/govCMS/govCMS/issues). Items marked with '@TODO' may have already been addressed somewhere in this guide, but might need re-writing._**

During 2019, you can contact [Simon Hobbs](mailto:simon@hobbs.id.au) if there are serious issues with accuracy or structure in the documentation.


## On this page

- [What this guide is for](#what-this-guide-is-for)
- [Wiki/Documentation principles](#wikidocumentation-principles)
- [Get started: What do you want to do](#get-started-what-do-you-want-to-do)
- [Migrating content from READMEs](#meta---migrating-content-from-readmes)


## What this guide is for

**What you can find here**

 - A overview of the various systems that form govCMS
 - @TODO: A detailed technical breakdown of how govCMS works, aimed mainly at developers
 - @TODO: Clear examples of how to use it on Windows, Linux and Mac OS
 - @TODO: A clear guide to start developing your own projects with it, including setting up local development sites
 - Troubleshooting information for common issues.

**What you won't find here**

 - The documentation of the various open-source projets that govCMS uses, like Docker, Lagoon, Ahoy, Kubernetes etc. This isn't a replacement or duplicate of their doco, but we do include [links to where some of it lives](https://github.com/govCMS/govCMS/wiki/1.0-GovCMS-Platform#services)
 - Sales information relating to the govCMS offerings - [see the govCMS website for that stuff](https://www.govcms.gov.au).


## Wiki/Documentation principles

Good doco saves lives. Here's how you can help make this resource useful for everyone:

1. **Anyone can update it**. If you know the answer, share the answer! We'd share it with you. Likewise, if something doesn't work or make sense, [edit the page](https://github.com/govCMS/govCMS/wiki/Home/_edit) or [lodge an issue](https://github.com/govCMS/govCMS/issues) so everyone is aware of it. 
2. **Write for where the developers are**. If you're reading this, it's probably because you either want to understand how govCMS works, start using it, or got stuck using it and need help. Everyone has different levels of experience and knowledge, and often work with different software and operating systems. Assume they're not using yours. 
3. **Don't just talk. Show**. Include _thorough, realistic_ examples of things in action wherever possible. Basically the polar opposite of [Git's doco](https://git-scm.com/docs/git-branch).
4. **Provide copy-paste-ready samples**. This lets everyone get on with it with minimal friction, and lets users see it work as intended.
5. **Include reminders whenever it's relevant**. Don't rely on users remembering specific details from other docos. If something matters, mention it. Balance duplication with the right time and place. 
6. **Write for Drupal 8 first**. [Drupal 7 will be officially End Of Life (EOL)](https://www.drupal.org/psa-2019-02-25) in November 2021. This doesn't mean neglect Drupal 7, but do consider if your contributions will still make sense when D7 is not longer supported.
7. **When using acronyms, include the full text at least once on each page**. Seriously, why the face (wtf)?
8. **If a page is getting long, include a Table of Contents (TOC) or 'On this page' list**. This lets users quickly scan the page and get to the relevant bits faster.
9. **Try to use existing top-level sections**. Consider where your changes will fit into the bigger picture - do they relate to existing sections, or are they significant enough to warrant another?.
10. **Perhaps most importantly, get it peer reviewed**! Ask someone unfamiliar with it to read it and see if it makes sense. When including examples or instructions, always ask someone to try and follow them _from start to finish_ - you'd be amazed what can get missed.


### Handy documentation tools

- Where practical, please use http://asciiflow.com to draw diagrams.
- Feel free to use the [Scratchpad](https://github.com/govCMS/govCMS/wiki/_Scratch-pad) for incoming material or questions.
- To quickly generate Github-style TOCs, try out [`MarkdownTOC`](https://github.com/naokazuterada/MarkdownTOC) for Sublime Text 3 - it's platform agnostic. 

## Get started: What do you want to do?

 - **I want to learn what govCMS is and how it works**

    Better start with the ['How it works' section of the govCMS website](https://www.govcms.gov.au/how-it-works), then come back here for greater detail.

 - **I want to build a new website using govCMS**

    If you're comfortable you understand how govCMS works, [read over the Developer Guide](https://github.com/govCMS/govCMS/wiki/An-all-in-one-developer-guide-govCMS-SaaS) for how to get a project started.

 - **I have an existing website, and want to...**

    * migrate it into govCMS SaaS

       @TODO: link to forklift process?

    * migrate it into govCMS PaaS

       @TODO: link to migration process

 - **I'm already using govCMS to host my website, but got stuck and need help!**

    There's a few places you can go:

    * Check out the [Troubleshooting section](https://github.com/govCMS/govCMS/wiki/Troubleshooting)
    * Read over the [Developer Guide](https://github.com/govCMS/govCMS/wiki/An-all-in-one-developer-guide-govCMS-SaaS), in particular the [Known issues and workarounds section](https://github.com/govCMS/govCMS/wiki/An-all-in-one-developer-guide-govCMS-SaaS#known-issues-and-workarounds)
    * Have you looked at the [Tips and tricks section](https://github.com/govCMS/govCMS/wiki/Tips-and-tricks)?
    * Use the community! Ask if [someone else has already encountered your issue](https://github.com/govCMS/govCMS/wiki/0.1-Finding-resources#user-content-communication-channels), and if a solution has been found
    * If you're a SaaS/PaaS customer, you can [lodge a support ticket](https://www.govcms.support/support/login).

 - **I'm managing a project that uses govCMS, and want to know more about governance and security**

    @TODO: Here's where to get information about govCMS's security

## *Meta* - migrating content from READMEs

It is currently hard to update documentation when it's stored in READMEs in git repos. Pull requests and code reviews aren't needed for instructions. Additionally, docs are being duplicated via the use of scaffolds and such. The plan is to move how-to's out of READMEs and into this wiki, and make some other wikis redundant.

During 2019, you can contact [Simon Hobbs](mailto:simon@hobbs.id.au) if there are serious issues with accuracy or structure in the documentation.

List of READMEs in scope:

| Project | Docs | Plan |
| - | - | - |
| govCMS/govcms8_uikit_starter | [readme](https://github.com/govCMS/govcms8_uikit_starter/blob/8.x-1.x/README.md), no wiki | No change |
| govCMS/govcms | [readme](https://github.com/govCMS/govCMS/blob/7.x-3.x/README.md) | rationalise README, Wiki is this wiki |
| govCMS/govcms8 | [readme](https://github.com/govCMS/govCMS8/blob/1.x/README.md), [wiki](https://github.com/govCMS/govCMS8/wiki) | rationalise README, Wiki already merged |
| govCMS/govcms7-scaffold | [readme](https://github.com/govCMS/govcms7-scaffold/blob/master/README.md), no wiki | rationalise README |
| govCMS/govcms7-scaffold-paas | [readme](https://github.com/govCMS/govcms7-scaffold-paas/blob/master/README.md), no wiki | rationalise README |
| govCMS/govcms8-scaffold | [readme](https://github.com/govCMS/govcms8-scaffold/blob/master/README.md), no wiki | rationalise README |
| govCMS/govcms8-scaffold-paas | [readme](https://github.com/govCMS/govcms8-scaffold-paas/blob/master/README.md), no wiki | rationalise README |
| govCMS/govcmslagoon | [readme](https://github.com/govCMS/govcmslagoon/blob/master/README.md), no wiki | No plan |
| govCMS/govcms8lagoon | [readma](https://github.com/govCMS/govcms8lagoon/blob/master/README.md), no wiki | No plan |

