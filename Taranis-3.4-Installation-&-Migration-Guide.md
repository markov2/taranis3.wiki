# 1	  Introduction
 
NCSC-NL is the Dutch National Cyber Security Centre. NCSC-NL supports the national  government and critical infrastructure in preventing and dealing with ICT-related security incidents. For this purpose, NCSC-NL has a 24/7 watch team that scans the internet for digital threats and vulnerabilities in software and operating systems. They do so by daily keeping track of over  1.000 sources like websites, public and private mailing lists, and RSS-feeds.

Relevant news items and email messages are investigated through analysis reports. Based on these news items, NCSC-NL publishes a number of products, each for its target audience: advisories, End-of-Week e-mails, End-of-Day e-mails, End-of-Shift e-mails, and e-mails to  internal mailing lists. The analysis reports also serve as input for a number of other products that NCSC-NL publishes, such as factsheets and white papers. 

Processing and enriching these quantities of information and transforming them into various publications is an exacting task and can only be performed by using specialized tools. To ease this process, NCSC-NL developed Taranis. Taranis is developed in-house and is specifically designed to fit the workflow generally seen in a CERT organization, for collecting, analyzing and publishing information. Traceability and transparency have been constant considerations in the design and development of the application.

## 1.1	Goal of this document 
The goal of this document is to explain and guide you through the installation of Taranis.

## 1.2	References
Beside this ‘Installation Guide’, there are some additional documents that will help you use Taranis in your organization:
*  	The ‘Taranis User Guide’, aimed at end users of Taranis.
*  	The ‘Taranis Administration Guide’, aimed at functional and technical administrators of Taranis.
*  	The Release Notes that describe the differences between Taranis 3.3 and 3.4.

## 1.3	Use of Taranis
NCSC-NL feels that Taranis can be a useful tool for other CERT organizations that more or less follow the same process. NCSC-NL first started sharing Taranis in 2009. Over the years, we have increasingly sought community involvement in discussing issues and bugs. More importantly, we have increasingly reached out to the growing Taranis community to determine which functionality would enrich the tool, while staying close to its goal of helping CERT-teams.

That’s why NCSC-NL decided to make Taranis available to the community free of charge under the European Union Public License (EUPL). You can find more information on this license on the European Commission website .
 

# 2	  Installation 

Taranis requires several components to be installed on the operating system. This chapter provides step-by-step descriptions on how to install the application. 

## 2.1	Major changes in the installation procedure
### 2.1.1	Automated installation process 
Taranis 3.4 includes a new installation process.  In previous releases of the Taranis software, you had to install various components of the application by hand.   In release 3.4, most steps got automated. The bootstrap and install commands will check whether the desired set-up is reached, and adjust your system when it is needed.

For instance, since 3.4 Apache, Postgres, and crontab get are configured automatically.   Special care is taken to allow you to modify your set-up without conflicting with the automated re-installation or upgrades.

### 2.1.2	Separation of local modifications
A second major change: you can cleanly overrule any standard component of Taranis without the need to modify the source code of the Taranis distribution. From now on, it will be very clear which files and changes are yours, and which files originate from a standard Taranis release. 

To improve the distinction between 'local' and 'core' code, the location of configuration files has moved.   Most configuration files now have a new name under **~taranis/var/**. Their content has a purpose close to knowledge contained in the database: they belong to your instance.   An existing installation will automatically be adapted to the new structure.

### 2.1.3	Maintenance scripts
The maintenance scripts are all being converted into sub-commands of the new 'taranis' command.

As example, after installation you can run:
> root#   su - taranis
> tara$   taranis collector scan-sources --no-mtbc   # new

This replaces the old: 
> root#   cd $taranis-code
> root#   ./collector/collector.pl --nomtbc # old

In most cases, the script doesn’t use root privileges anymore.

### 2.1.4	Versions of Taranis in parallel
When you login as user taranis, you are asked which version you want to maintain: more than one release of Taranis can be installed   in parallel. Additionally, you can also run Taranis from sources collected from git.

This feature of allowing parallel versions is limited: database incompatibilities and some mod-perl restrictions cannot be resolved. It should be safe between release with equal major and minor number: the alpha, beta, release candidates, and following bugfix releases.

## 2.2	Hardware requirements
It is difficult to provide hard requirements regarding CPU, internal memory and disk space needed to run Taranis. We recommend a minimal configuration with around 10 GB of disk space, 1 processor with 4 cores, and 4 GB of internal RAM. A typical minimal configuration is identified by the parameters shown in table 2-3.

Table 2-3 Minimal configuration

Parameter	Value / description
* Sources	Around 250 to 500 sources
* Items	Around 1.000 items collected daily from the 250 – 500 sources
* Users	1 to 3 concurrent users
* Threads	The collector runs with a maximum of 2 threads
* Clustering	Clustering is enabled for around a maximum of 50% of all your sources (125-250 sources)
* Screenshots	Incidentally used
* System	All services placed on one system

Changing the parameters from table 2-3 will change the hardware requirements. So if you e.g. start using the screenshot functionality this requires more CPU-power and more database storage (typically 1 to 3 MB/screenshot). If you decide to use more threads for the Collector this requires an according number of extra cores.

To ensure you have a robust setup, we recommend that your system/configuration is scalable.   Make sure you can add more disk space or internal memory to your system if needed. Also make sure that it is possible to change your configuration so that e.g. the collector no longer runs on the same server as the other Taranis components. This way you make sure that both your current Taranis configuration as well as future Taranis configurations can be handled by your infrastructure.

## 2.3	Supported Linux Distributions
Taranis installation is only supported for the latest version of CentOS (currently version 7 with or without SELinux), and Ubuntu (currently 16.04LTS ).   With some minor changes, you may be able to run Taranis on other Linux distributions. We also run Taranis on RedHat 6EL and OpenSUSE   42.3,   but those are not supported. It may work for you. 

NCSC will try to help you with Taranis on request, but without guarantee on success or response time (Best effort).

## 2.4	Before Bootstrapping
### 2.4.1	Prepare a server

Install a server or VM with one of the supported operating systems. Configure a hostname.

> NOTE: It is not easy to install Taranis in Docker, because we run multiple daemons. Although there are some tricks to get it work, of course.

### 2.4.2	Install if Perl not installed.

For CentOS, run "yum install perl”. 
On Ubuntu, run "apt-get install perl-modules" 

Upgrade Perl’s CPAN.pm to at least 1.94_63 (released in 2011) with perl -MCPAN -e 'install CPAN'

### 2.4.3	Configure an MTA (mail transfer agent)

The best results are with local delivery of email.   Probably you want to configure postfix.   Look careful at the headers of sent messages, to see that it does not expose too much details about your infrastructure.

### 2.4.4	Configure a Domain Name

You will need a name for the web-interface of   Taranis. Please configure this  before starting the installation.

## 2.5	Bootstrapping Taranis
### 2.5.1	Taranis Distribution Package

Taranis 3.4 will install under a username, by default **'taranis'**. You may already have an older version of Taranis installed on the same system, in a separate directory under **'/home**' or **'/opt**' (the suggestion of older installation guides)

On a freshly installed host, you need to start with a Taranis distribution package. A Taranis distribution package is named as **'taranis-<version>.tar.gz'**.

If you have not received the bootstrap script separately, you can collect extract it from the package:

> root# tar xzf taranis-<version>.tar.gz   taranis-<version>/taranis-bootstrap
> root# mv taranis-<version>/taranis-bootstrap

> tara$   taranis install --version 3.4    # Newest version in 3.4

With a recent bootstrap script, you run:
> root# ./taranis-bootstrap taranis-<version>.tar.gz

The bootstrap script will start with creating the   user   ‘taranis’(if the name doesn’t already   exist). It will unpack the sources (if not unpacked already) into **~taranis/sources/taranis-<version>**/ 

Then it starts the install scripts which are contained in the package.

### 2.5.2	Bootstrap Options

The more popular options of the taranis-bootstrap commands are: 
* -u --user USERNAME	(default 'taranis')
* -g --group GROUPNAME	(default 'taranis')
* -m --migrate DIR	(default '/opt/taranis')

Install the software under this username. You can safely run very distinct releases of Taranis under different usernames on the same server.

### 2.5.3	Questions During Installation

During installation, you will get some questions. These values will get stored in** ~taranis/etc/setup-generic** or **~taranis/etc/setup-<version>** may change them later, by hand in that file, but need to rerun **"taranis install"** to effectuate them.

Also, you may get some questions from the Perl modules during the installation. You can simply accept the defaults.

## 2.6	Migration
The first time you bootstrap install a 3.4 release, it will attempt to upgrade your existing 3.3 installation into the new set-up.   It knows how  to rename/replace configuration files and an attempt is made to separate your local changes into their new preferred spot. This includes modifying the main configuration file to reflect the new set-up.

The files in your running 3.3 installation will not get touched.   You may reuse that database (probably user 'rss', dbname 'rss'), or load a database dump during bootstrap. A fresh database and db-username will both default to 'taranis'.

**WARNING:**
Before you get started make sure you have created and tested the backups of the exsiting system and database.

## 2.7	Upgrading
When you wish to upgrade to a newer (3.4 rc ) release, you have the following options:

* Bootstrap with a new username: read the taranis bootstrap procedure.
* Share an installation under an existing username: become that user and run 'taranis install taranis-<new.version>.tar.gz'
* Install from GIT under the existing username

In both the second and third case, you must be careful which database you assign to the instances: you cannot share the database between 3.3 and 3.4 releases, but 3.4.0 and 3.4.1 can probably share one without too many problems. Read the release notes.

When you create a new username to install a parallel instance (or same username on a different server), you need the content of ~/var, ~/local*, and the database from your older installation.

Example: upgrading a minor release

> tara$   taranis install --version 3.4.1-rc2 # Explicit version
> tara$   taranis install --version 3.4       # Newest version in 3.4

If you have GIT configured:

> tara$  cd ~/sources/taranis-3.4.1
> tara$  taranis install –--git      # Reinstall from GIT

Once you have bootstrapped a Taranis user, you probably do not need to check for missing perl or distributions modules anymore. You may skip these checks via: 

> tara$  taranis install --no-internet   # Skip external  checks

## 2.8	Solving issues during installation

The installation procedure for 3.4 is new. It tries to be smart and is able to adapt to various of circumstances... but there are some things that may go wrong. Below a couple of tips that can help you solve some of the common issues witch sometimes happen during the installation.   

### 2.8.1	Fixing bootstrap and install problems

During installation bootstrap or upgrade, you will see the scripts which are executed. Each installation script can be run as often as you want: they will attempt to make minimal changes into the desired situation. Any failure will cause installation to stop. The lines before the error message show which script fails. You can ask our help to fix the script or attempt it yourself (please report the issue to info@ncsc.nl!)   Then simply rerun the bootstrap or install from the start. The modified install scripts will not get overwritten once unpacked.

### 2.8.2	Installation problems with Perl modules.

Taranis uses dozens of Perl packages, which are downloaded from Perl’s distribution archive 'CPAN'. That does not always work flawless: sometimes packages do not install smoothly. When you encounter installation problems, please inform us.   

There are two ways around it:

* Most Perl modules we install from CPAN are also available as package from your Linux distribution.   When you install it that way, the Taranis installation will not attempt to install the module anymore.

* Become user 'taranis' and install the module by hand, before attempting the bootstrap/install again:

> root#   su – taranis
> tara$   cpan -i <module>

* If that results in a regression test failure then attempt it again adding the ‘-f’ (force) option. Simply rerun the installation again.


 
# 3	      Configuration

Taranis can be configured on many different aspects. This chapter will guide you through the configuration options you should take a look at after installing Taranis.

## 3.1	The main Taranis configuration file
Most of the settings of Taranis can be changed in the file ~taranis/etc/taranis.conf.xml. You can keep much of the default settings in this file, but not all of them. Please see   paragraph 4.2 of the Administration Guide for a list of the settings that you should review at this time.

## 3.2	ChartDirector
Taranis optionally offers extensive statistics on all the information stored and produced. These statistics can be shown through different types of charts like pie charts and bar charts. Taranis makes use of ChartDirector to produce these graphs.

### 3.2.1	License
If you want to make use of these statistics, you are required to buy a ChartDirector license ($99) through the website of Advanced Software Engineering (ASE): http://www.advsofteng.com/purchase.html.

After you purchased a license, you must create the license file chartdir.lic with the license key you received and place it here: ~taranis/etc/chartdir.lic

If you don’t purchase a license, you will see a message on the bottom of every statistic you generate.

## 3.3	Web-based configuration 
After you’ve performed all the basic configuration steps as outlined in this chapter it is time to login to the Taranis web interface and start adding sources, parsers, users, etc. Please refer to the ‘Taranis Administration Guide’ for more information or the   configuration options Taranis offers. We advise you to at least configure the following items in Taranis before actual use.

See the administration for details on these items:

Start adding sources to your installation.  
* Compile a list of possible damage descriptions if you plan to use the advisory-functionality of Taranis.
* Create at least one constituent type, followed by at least one constituent group, one constituent role and one constituent individual.
* Create another Taranis-user. You’ll need at least two users to be able to approve any product (advisory, End-of-Week)

## 3.4	Software/Hardware definitions (CPE)

Published advisories contain information about the inflicted software and/or hardware. The international "CPE" (Common Platform Enumeration) registration contains over 120k unique identifiers.   When you want to use them all, run:

> tara$   cpe dictionary --versions

This action can take up to five minutes or longer depending on your environment.

One complication with using CPEs, is that products have many versions, which are each represented as separate record.   For example, when you want to link **"any linux kernel version"** to an advisory, you have to link over 2100 CPEs.

For the purpose of Taranis, it is sufficient to work without all the detailed version numbers.   The number of products decreases to 18k. To use the simplified CPEs, run:

> --no-versions is default
> tara$   cpe dictionary

In either case, put your dictionary import in cron for your taranis user. Run this at least once a month.

Alternatively you may choose to add your own definitions via the web-interface. Via **"Taranis configuration" -> "publication configuration" -> "Software/Hardware"**, the product specification can be added manually. You may delete (hide) items you do not want to use anymore, even when they were imported as dictionary.

Please refer to the **‘Taranis Administration Guide’** for more information.


# 4	Migration

This guide will help you migrate from Taranis 3.3 to Taranis .3.4 with step-by-step actions.

When you’re currently running Taranis 3.3 you can upgrade to 3.4 directly. If you’re using an older version of Taranis, you first have to upgrade your Taranis installation one version at the time (e.g. from 2.2.0 to 3.0.0, then from 3.0.0 to 3.1.0 and finally from 3.1.0 to 3.3). Please contact us on info@ncsc.nl for more information should that be the case.

The database upgrade itself takes minutes. Taranis 3.4 will get installed under a new directory, so you will have access to your old setup later. However: you will not be able to login to 3.3 anymore once the database is upgraded (patch available)

## 4.1	Stopping Taranis 3.3

Collectors should be stopped and disabled before anything else. You can disable your collector(s) by preceding the collector entry in the crontab file with a # (hash).

> crontab -u taranis -e
> */20 * * * * /opt/taranis/collector/collector.pl 1>/dev/null 2>/dev/null
> (Enter ‘:wq<enter>’ to close the crontab)
> crontab: installing new crontab

You can check if a collector is running with:
> ps aux | grep collector.pl

If there are entries with collector.pl (other than grep) you can either wait until the collector is finished or kill the collector process.

## 4.2	Stopping Taranis 3.4

When upgrading from one 3.4 release to another, you login as the user and then run:
* tara$   taranis stop
* tara$    taranis install $tarball

The application will start automaticly after installation .