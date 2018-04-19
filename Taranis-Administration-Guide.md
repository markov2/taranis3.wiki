# 1	  Introduction

***
 
NCSC-NL is the Dutch National Cyber Security Centre. NCSC-NL supports the Dutch government and Dutch critical infrastructure in preventing IT-related security incidents. For this purpose, NCSC-NL scans the internet for digital threats and vulnerabilities in software and operating systems. They do so by daily keeping track of more than 1.500 sources like websites, both public and closed mailing lists, and RSS-feeds.

Relevant news items and mail messages get analyzed through analysis reports. Based on these news items, NCSC-NL publishes a number of products for its target audience: advisories, End-of-Week e-mails, e-mails to internal mailing lists, and alert e-mails. The analysis reports also serve as input for a number of other products that NCSC-NL publishes, such as factsheets and white papers. 

Processing and enriching large amounts of information and transforming them into various publications is an demanding task and can only be performed by using specialized tools. To ease this process, NCSC-NL developed Taranis. Taranis is completely developed in-house and is specifically designed to fit the typical workflow for a CERT organization; collecting, analyzing and publishing information. Traceability and transparency have been constant considerations in the design and development of the application.

## 1.1	Goal of this document 
This document is aimed at functional and technical administrators of Taranis. The goal of the document is to give administrators enough information to configure and maintain a Taranis installation.

## 1.2	References
Besides this ‘Administration Guide’, there are some additional documents that will help you use Taranis in your organization:

*  	The ‘Taranis 3.4 Installation Guides’, describing how to install Taranis 3.4 on CentOS or Ubuntu LTS.
*  	The ‘Taranis 3.4 User Guide’, aimed at end users of Taranis.
*  	The Release Notes that describe the differences between Taranis 3.3.3 and 3.4.

## 1.3	Use of Taranis
NCSC-NL feels that Taranis can be a useful tool for other CERT organizations that more or less follow the same workflow. NCSC-NL first started sharing Taranis in 2009. Over the years, we have increasingly sought community involvement in discussing issues and bugs. More importantly, we have increasingly reached out to the growing Taranis community to determine which functionality would enrich the tool, while staying close to its goal of helping CERT-teams.

That is why NCSC-NL decided to make Taranis available to the community free of charge under the European Union Public License (EUPL). You can find more information on this license on the European Commission website .

## 1.4	How to use this Administration Guide
This guide describes components of Taranis that are typically used by Taranis administrators. 

Chapter 2 introduces the Taranis system architecture and goes into its requirements. Chapter 3 focuses on the collection of items from the sources you configured. Chapters 4 and 5 are the main chapters of this guide: they describe the many configuration options that Taranis offers. The final chapter, chapter 6, gives you some tips on how to make sure that your Taranis installation will keep on running smoothly.

***
# 2	  Taranis architecture
 
Taranis is developed to support the prevention component of the CERT-process: collecting information about vulnerabilities and threats, analyzing the collected news items, and writing and publishing advisories judging the discovered security issues. These functions are described as the phases of the CERT-process. In addition to the core functionality, several additional tools are provided. Among these  is the possibility to maintain a Constituent administration, user information, and manage collectable sources. This chapter introduces the basic concepts of Taranis and its architecture.

> NOTE:
> Taranis was developed with the CERT-process in mind. That is why the Taranis documentation often refers to this process in general and to IT-vulnerabilities and threats. This does not mean Taranis isn’t useful in other processes or businesses. 

## 2.1	The five phase workflow

NCSC-NL collects, and enriches information by following a five phase process. Through these phases, relevant items are transformed from raw input into products of the security team, each for its specific target audience. The five phases summarized in table 2-1.

_Table 2-1 The five phase workflow_

_Table 2-1 The five phase workflow_
1. **Collect:** Collect news items from external  sources.
2. **Assess:** Determine the relevance of news items and discard when irrelevant.
3. **Analyze:** Analyze relevant news items and determine the appropriate publication(s) that are to be created on the subject.
4. **Write:** Write the product(s) (like advisories and alert e-mails) and apply the standard quality assurance cycle.
5. **Publish:** Send out the product(s) to the relevant target audience.

This workflow is used as the foundation of Taranis. While designing Taranis, NCSC-NL closely studied the way the team members work. This has resulted in an application that is streamlined to support this workflow.

## 2.2	Design principles
Based on the experience NCSC-NL had in executing the five phase workflow, a number of design principles were formulated at the start of the Taranis project. These principles may help you understand why some things in Taranis are the way they are. The more important design principles are outlined below:

**Principle 1: Traceability is key**

It must be possible to see what happened with a certain event or news item from the moment it was published on the web. Taranis must store information to be able to answer questions like:
*  	Did a member of the CERT staff analyze the event? 
*  	If so, who created the analysis? 
*  	What were the findings? 
*  	Did we write a product about this event?
*  	If so, what kind of product? 
*  	If not, why not?
*  	How long did it take us from the event occurring until the publication was sent out?

**Principle 2: Use of well-known security initiatives and standards**

There are some important initiatives in the security world that are very helpful to Taranis. Reported vulnerabilities are directly marked with Common Vulnerabilities and Exposures (CVE) IDs. The software list is based on the Common Platform Enumeration (CPE) list. Both lists are actively maintained and developed by MITRE. The CVE list is sponsored by the National Cyber Security Division of the U.S. Department of Homeland Security. Taranis implements mechanisms to keep both lists and the mapping between them up to date.

**Principle 3: Extensibility**

The security world is constantly changing. Therefore, Taranis supports mechanisms to easily add new features without the need to change the whole application.
 
**Principle 4: One interface to ‘do it all’**

In the past, NCSC-NL used different tools for each of the five phases of the workflow, resulting in a lot of copy-and-paste work and errors. It was very important that Taranis had a single interface, supporting all of the different phases.

**Principle 5: Flexible input and output**

Taranis must be able to support different input- and output mechanisms. Taranis started with support for HTTP(S)-based sources. From version 2.0.2 onwards, Taranis also supports IMAP(S) and POP3(S) based sources. On the output side Taranis currently only supports e-mails. Other output mechanisms such as SMS and CMS (websites) can be integrated manually.

**Principle 6: Security**

Of course, as a CERT, we put strong emphasis on creating a secure (web) application. We tried to prevent the introduction of vulnerabilities in the code: we have performed penetration tests on the application and we also incorporated an extensive authentication and authorization framework that enables the implementation of different user roles.

## 2.3	Basic architecture
Combining the five phase workflow and the design principles has resulted in the architecture depicted in figure 2-1.

_Figure 2-1 Taranis architecture_

![TaranisArchitecture](https://www.dropbox.com/home/public/business/NCSC/AdminGuide?preview=image013.png)


The basis of the architecture of figure 2-1 is formed by the different steps of the workflow (collect-assess-analyze-write-publish). The process is started by different kinds of input as HTML and POP3 and ends with different products as part of the publish phase. 

On top of the different steps in the workflow, you can see the User Interface (UI) and authorization framework. The idea behind this is that all of the steps are supported through the same interface and the same uniform authorization framework. 

The UI contains a plug-in called ‘mod_tools’. Mod_tools is the Taranis extension mechanism through which Taranis supports new functionalities. A tool added to mod_tools can make use of all the standard Taranis features, including authorization and user interface. This way it is quite easy to fully integrate new features in a safe and fast manner.

2.4	Elaborating on the workflow 
Let’s walk through an example of how Taranis is able to support the vulnerability management process of a security team.

Let’s assume a security team monitors vulnerabilities in product XYZ because an organisation in the constituency of the security team uses this product and that a new vulnerability in this product has been found.

First, the “collect” phase is used to scan the sources for new information. Taranis scans both web and e-mail sources for new messages. An automated process recognizes any changes in websites, mailboxes, and RSS feeds, collects the changes and stores them in a database. Different sources that the security team monitors, probably will report about the vulnerability in XYZ. These reports are stored in the database. If configured, the Collector (the Taranis component responsible for collecting news items), automatically extracts relevant identifiers from the reports for easy correlation of items. When, for example, the vulnerability is assigned CVE-2016-9999, different reports about the vulnerability will incorporate this same ID. Because Taranis records these identifiers, it is very easy to correlate news items about the same vulnerability from different sources.

Software companies report about vulnerabilities (e.g. the company behind XYZ), other sources might be vulnerability research companies (e.g. VUPEN and Secunia), blogs and mailing lists (e.g. Bugtraq).

The collected information is displayed in the Taranis interface, enabling the team to “assess” whether the collected news items are interesting and relevant for any of her target audiences. The duty officer of the security team sees all the collected news items about the vulnerability in XYZ (along with numerous other news items) and decides for each whether it is relevant for it’s constituency.

All the relevant items about the vulnerability in XYZ are transferred to the “analyze” phase and grouped into one analysis. This phase allows the analyst to further investigate the issue. The collected items give the duty officer a clear picture of the vulnerability, the impact, and the solution. The duty officer documents all his findings in the analysis for future reference. All findings are time stamped by the application.

Suppose the vulnerability is deemed relevant for the constituency of the security team, therefore the analysis is transferred to the “write” phase. This phase is where the advisories and warning mails are written, reviewed, and checked. Publication Quality Assurance is a mandatory part of the process. 

During the transfer from analysis to publication, all relevant information contained in the analysis (links, identifiers, hard- and software) are automatically saved to a newly created publication. The duty officer writes an advisory based on his findings in the analysis and, after he is satisfied with the advisory, he marks the advisory as ‘Ready for Review’. A colleague of the duty officer then checks the advisory for possible mistakes and completeness. If this colleague is satisfied with the content, the advisory is marked ‘Approved’. To enforce a ‘four-eyes’-principle the author of the advisory cannot mark his own publications as ‘Approved’.

Now the advisory is ‘Approved’, the “publish” phase helps this written advisory to be published to the various channels (i.e. websites and e-mail). A team member publishes the advisory to the relevant contacts after which Taranis records the recipients of each of the products. It updates the analysis to reflect the publication. Taranis automatically matches Constituents with the products selected in the advisory; this way, only Constituents that have marked the software as ‘in use’, will receive the advisory.

2.5	Components
Taranis is implemented as a Perl web application. Figure 2-2 gives an overview of the technical components used by Taranis.

 
Figure 2-2 Components used by Taranis
 

Taranis should be able to run on any recent Linux distribution. It uses standard Perl modules with additional 3rd party modules and specific Taranis Perl modules. The data is stored in a PostgreSQL database.

Installation of Taranis on CentOS (7) and Ubuntu (16.04 LTS) is officially supported by NCSC-NL. 

Taranis is mainly web-based, which means that most of the configuration of Taranis is done through a web browser.

***

# 3	  Collect 
The Collect phase is implemented by the Taranis Collector which is located in the collector folder of the Taranis installation.  The Collector – responsible for visiting all the sources and storing news items in the database is automatically started through a cron job (see ‘Installation Guide’) but you can also start it manually from the command line. This chapter describes the different options the Collector has and the process that is followed upon collection.

## 3.1	Collector infrastructure
From Taranis version 3.3 the Collector is no longer bound to the server, on which the rest of your Taranis installation runs. You can configure multiple Collector instances on remote systems. This allows you e.g. to collect information from different networks with distinct trust levels. Figure 3-1 depicts this concept.

_Figure 3-1 Using multiple Collector instances_
 

Figure 3-1 shows one central Taranis server that hosts the Taranis web interface and also runs one Collector instance to gather information from the local network. Next to this Collector instance there are also two remote Collector instances that gather information from external sources through internet connection 1 (ISP 1) and internet connection 2 (ISP 2).

Every time the Collector runs, it will check for new items published by the source, based on title, description and referral like.

When a newspaper  corrects a typo of a news item  in the title after an hour, Taranis will treat this change  as a new item.

## 3.2	Clustering
Clustering means that related items are sorted together.
Whether or not specific items will be clustered depends on many different variables:

*  	Is clustering for the source of the items enabled?
*  	Is there a cluster word pattern set for this specific category of items?
*  	Does this cluster definition support the language of the specific source (Dutch or English)?
*  	Can this item be clustered with other items based on timeframe and threshold?

More information on these variables can be found in chapter 4, which focuses on the web based configuration options that Taranis offers.

## 3.3	Statistics
Taranis collects external statistics and Taranis specific statistics. External statistics are image files that are downloaded from the external websites. The external statistics downloaded  are configured through the ~/var/stats/external.xml file. See the chapter on the configuration of Taranis for more info. By default, Taranis includes some sample statistics from SWITCH. 

Taranis specific statistics are statistics on items and sources in the database. These are updated on each cycle.

## 3.4	Running the Collector by hand
To start the Collector manually, run the following command:
> $ taranis collector scan-sources

Call the Collector with the ‘--help’ switch to get an overview of the available  switches:
> $ taranis collector --help

The only switch that might need some more explanation is the ‘--debug’ switch, witch  is used for troubleshooting purposes. For example, when  source ( ‘SourceA’) is experiencing problems, you can tell the Collector to exclusively  check this source and present detailed findings:

> $ taranis collector scan-sources --debug SourceA

With this switch, the Collector will ignore all other sources configured. The Collector will show a lot of debugging information as shown below:

> processing PHP http://www.php.net/news.rss
> $VAR1 = {
> category => 'security-vuln',
> clustering_enabled => 0,
> collector_id => 2,
> contains_advisory => 0,
> enabled => 1,
> fullurl => 'http://www.php.net/news.rss',
> language => 'en',
> mtbc => 60,
> mtbc_random_delay_max => 0,
> parser => 'xml',
> sourcename => 'PHP',
> use_keyword_matching => 0,
> [...]
> };
> request http://www.php.net/news.rss
> 200 OK
> Encoding: UTF-8
> >title: PHP 7.1.10 Release Announcement
> >description: The PHP development team announces the immediate [...]
> Vx5UKkFNoRKALFsdCH2jpw Exists in table item
> >title: PHP 7.2.0 Release Candidate 3 Released
> [...]

With debugging enabled, the Collector shows information about the parser used for the specific source as well as an overview of all the news items collected. 

## 3.5	Using cookies
The Collector supports the use of a cookie jar to automatically insert cookie information when checking a source. This is useful when you want to add a source that requires authentication based on a cookie. Cookie information is kept in: **~/var/collector/cookie_jar.txt **

When  you add a new source, let’s say www.thissiterequirescookies.com, you first add this source through the Taranis web interface (‘Configuration’  ‘Taranis Sources’; see chapter 4 for more information about adding sources). After that, you add the cookie to the cookie jar. Below is an example of a cookie for this website:

> Set-Cookie3: myid=123abc; path=”/”; 
> domain=.thissiterequirescookies.com; version=0

If you configure a rule like this, the Collector will send this cookie with every request to .thissiterequirescookies.com. When you add multiple lines with different cookies for the same domain, all of these cookies will be used in the request to the source. Of course you can specify a different “domain”-value on every line in the same file so that you can add cookies for all of your sources.

Every line in the cookie jar is constructed as follows:

> Set-Cookie3: <name>=<value>; <extra_option>=<extra_value>; 
> […]

A cookie line always starts with the text “Set-Cookie3:”. Then, the name of the cookie and the value of the cookie are specified followed by a semicolon. After the semicolon you can add extra option/value pairs. The table below shows an overview of the options supported.

Table 3-2 Cookie properties
**Property:** Description
**domain:** The domain name for which this cookie is valid.
**expires:** Expiration date and time for the cookie (forever if empty).
**path:** The path for which the cookie is valid (for example “/”).
**path_spec:**	True/false value indicating whether or not this cookie is valid for all the URLs in the domain or just the specific URL path.
**Port:** The port number for which the cookie is valid.
**secure:** True/false value indicating that the cookie should only be used over secure connections (https).
**version:** The cookie-spec version number (0).

## 3.6	Troubleshooting
If you experience problems with the Collector, the best thing to do is to start it manually and see what happens. If you experience problems with specific sources, you should use the debugging options described in §3.3.

The Collector will log  any problems with sources to the Taranis database. You can check the Collector-log through the Taranis web interface (‘Configuration’  ‘Collector Error Logging’). Figure 3-2 shows an example of an error the Collector encountered.

_Figure 3-2 Collector errors_
 

Every error reported by the Collector has an error type. In the example of figure 3-2, the Collector ran into a C012-error which means that this source results in items with hyperlinks that are too long. Most of the error codes are closely linked to standard HTTP error codes. The table below describes all the possible errors.

_Table 3-2 Collector error codes_

Code	Description
* C000	Unknown error
* C001	Time-out
* C010	IMAP/POP3 connection error
* C011	MIME-parsing error
* C012	Hyperlink for a given news item exceeds maximum length
* C013	No title or link for news item after parsing (invalid item)
* C014	Error during writing CVE / identifier
* C015	Advisory import error
* C016	Collector notification regarding Advisory imports
* C017	Software/hardware problem during advisory import
* C018	Imported advisory has references to original publisher
* C019	Screenshot failure
* C099	Found no news item after parsing the source (possible parser error)
* C301	Redirect
* C400	Webserver reports ‘bad request’
* C401	Webserver requires authentication
* C403	Access to this source is forbidden by the webserver
* C404	Source was not found on the server
* C500	Webserver reports ‘Internal server error’
* C503	Service unavailable

# 4	Configuration (XML Files)
 
The Collect phase is implemented Taranis offers a lot of configuration options, both through the web interface as through files on the file system. This chapter describes the options contained in the files. The next chapter, chapter 5, describes the web based configuration options.

## 4.1	Location of the configuration files 
The Taranis XML configuration files can be found in the ~/var directory of your taranis user. As a Taranis administrator you should become familiar with at least a few of those configuration files, especially these files that cannot be alterd through the Taranis web interface. 

Table 4-1 lists the different configuration files along with a short description of their purpose and whether or not you should edit these files by hand.

Table 4-1 Taranis configuration files
File	Description	Edit
* **~/etc/taranis.conf.xml:**	The main Taranis configuration file. It contains core settings, like database connection details and e-mail settings. It also list the exact location of the other config files.
* **~/var/dashboard.layout.xml:**	Influences the working of the Taranis dashboard. Controls e.g. the item categories shown in the tag cloud.	 
* **~/var/website/ entitlements.xml:**	Controls the authorizations that roles have on the different Taranis components and options.	 
* **~/var/dashboard/tagcloud_blacklist.xml:**	Words not to be included in the tagcloud on the dashboard	 
* **~/var/collector/ identifiers.xml:**	To be able to automatically extract unique identifiers from items, this file contains regular expressions for well-known identifiers. Add your own definitions for missing identifiers. Edited through the Taranis web interface.
* **~/var/publications/templates.xml:**	Defines the templates that are used by Taranis to create default products.	 
* **~/var/website/ path.shortcuts.html:**	Contains shortcuts so that users can create bookmarks to often used parts of the Taranis web interface.	 
* **~/var/stats/external.xml:**	Defines external statistics to be downloaded to the Taranis server. These statistics will show up in the Taranis web interface once downloaded.	 
* **~/var/collector/strips.xml:**	Sometimes using regular expressions for identifiers on items can result in undesired identifiers. By using strips you can strip off parts of a webpage before looking for identifiers. Edited through the Taranis web interface.	 
* **~/var/tools/external.xml:**	Defines the tools plugged into Taranis. Edited through the Taranis web interface.	 

As you can see from the table above, not all XML files are meant to be edited by hand or not meant to be edited at all. The next paragraphs describe those files that you should or could edit in more detail.

## 4.2	The central configuration file
The main Taranis configuration file is ~/etc/taranis.conf.xml: this is the file that should edited by every Taranis administrator. 

Table 4-2 lists  the parameters in the main configuration file. Not all of these settings are meant to be edited by system administrators. The more important settings, which you should review when configuring Taranis for the first time, are marked in red.

Table 4-2 Parameters in the main Taranis configuration file
Setting/description
**access_token_default_expiry**
Number of minutes  after which an accesstoken should expire. If left blank it will default to 60 minutes. This token is used by the REST interface which Taranis offers.

**advisory_id_length**
Number of digits to use for the advisory number. By default this is 4, which results in an ID like ‘NCSC-2016-1234’. Changing this setting to e.g. ‘5’ will result in something like ‘NCSC-2016-12345’.

**advisory_prefix**
Prefix added to every advisory ID. By default this NCSC but it can be changed to anything you like. If you change it to e.g. MyOrganization, the next advisory you write will receive ID MyOrganization-2016-0001.

**advisory_xml_template**
Path to the template used for XML advisories. Only change this value if you will be using a non-standard XML template in combination with the ‘Write Advisory’ functionality of Taranis.

**advisory_xsd**
Reference to the XML Schema Definition (XSD) used to create XML versions of advisories.

**analyze_published_status**
Statuses that are considered ‘end statuses’ by Taranis. These settings are used by Taranis for statistical purposes. The string specified here should be a subset of the statuses specified in analyze_status_options.

**analyze_status_options**
Subset of analyse statuses which will be offered to the user by the web-interface. Available options are: pending, done, eow, eow done, skipped, waiting and joined.

**back-end_tools**
Directory where back-end-tools are placed. Used by the Collector to run additional tools.

**banner_html**
Snippet of HTML that is displayed on top of the Taranis web interface. Use this to change the “branding” of Taranis.

**collector_alerter_to_address**
E-mail address for sending collector alerts.

**collector_secret**
Secret used by a collector to communicate with Taranis. This secret is generated upon Collector definition in the Taranis web interface.

**collector_threads**
Number of parallel processes used by the Collector. 

**cookie_jar**
File from which the Collector retrieves cookie-information for access to protected resources.

**customstats_imagepath**
Location of the directory to temporarily store dynamically generated statistics.

**dbdriver**
Driver that is to be used for database access. Currently we only support PostgreSQL so this field always contains ‘Pg’. 

**dbhost**
Host on which the Taranis PostgreSQL-database is running (by default this is on the same machine as Taranis).

**dbi**
The database scheme that is used, always ‘dbi’. 

**dbname**
The name of your Taranis PostgreSQL-database.

**dbpasswd**
Password for the Taranis database user (see dbuser).

**dbport**
Port on which PostgreSQL is listening (default 5432).

**dbsslmode**
SSL mode for database connection. Options are disable, allow, prefer and require. Please see PostgreSQL documentation on ‘SSL Support’.

**dbuser**
Username for the Taranis database user, defaults to ‘rss’.

**entitlements**
Specifies the file that contains all entitlement information.

**identifiersconfig**
Location of the file on the file system that is used to specify identifiers, such as CVE-IDs. This file is edited when doing web-based configuration.

**logdirectory**
Specifies the directory where the Collector will store log-information about sources visited.

**maillist**
Contains a semicolon separated list of all the e-mail addresses that users should be able to send email to. This list is used when users click the envelope icon next to a news item. The email addresses are separated by a semi-colon and a space. Example: one@myorganization.com; two@myorganization.com

**mail_from_address**
‘From’ e-mail address that is used by several back-end scripts, like back-end-tools and collector alerter.

**mimeparser_outputdir**
Path to be used to temporarily store MIME-related files.

**no_proxy**
URLs and IP addresses of websites that should not be accessed through the web proxy. The URLs and IP addresses are separated by a comma (,). Change this option if you use a proxy (proxy = yes) in combination with internal sources that should not be visited through the proxy. Examples: localhost, intranet.myorganization.com

**organisatio**n
Name of your organisation, used in different products.

**pgp_signing_advisory**
Indicates whether or not Taranis requires a PGP signature for publishing advisories.

**pgp_signing_endofday**
Indicates whether or not Taranis requires a PGP signature for publishing an End-of-Day, End-of-Day-Public  and End-of Day-White report.

**pgp_signing_endofshift**
Indicates whether or not Taranis requires a PGP signature for publishing an End-of-Shift report.

**pgp_signing_endofweek**
Indicates whether or not Taranis requires a PGP signature for publishing an End-of-Week report.

**phishdownkeysfile**
The Phishing Checker configuration file. This file contains phrases which usually indicate that the phishing site is down. 

**phishfrom**
‘From’ e-mail address to be used by the Phishing Checker in case it sends updates about phishing websites.

**phishto**
E-mail addresses where the Phishing Checker will send notifications to.

**phishreferencemandatory**
Set the reference setting of the phishing tool to mandatory. ON for mandatory, OFF for optional.

**phishreferencepattern**
Regular expression pattern rule for the reference setting of the phishing tool.

**proxy**
Defines whether or not to use a proxy server for HTTP and HTTPS-based connections.  Possible values: yes / no

**proxy_host**
http://URL:Portnumber of proxy server for HTTP-based connections. You should only specify a value if you set proxy to ‘yes’. Possible value: http://<IPaddress>:<Portnumber>

**publication_eod_orange**
Specifies the time from which Taranis shows the orange indicator as a reminder for sending out the daily End-of-Day report. Based on 24h standard (e.g. 1400 for 2pm).

**publication_eod_red**
Specifies the time from which Taranis shows the red indicator as a reminder for sending out the daily End-of-Day report. Based on 24h standard (e.g. 1600 for 4pm).

**publication_templates**
File that contains the available publication templates. This file is edited when the templates are configured through the web interface.
publish_advisory_from_address
Specifies the ‘from’ email address when sending advisories.

**publish_advisory_from_name**
Specifies the ‘from’ name when sending advisories.

**publish_advisory_to**
Specifies the ‘to’ email address when sending advisories without an XML-attachment. This can be a non-existent address as ‘real’ receivers of the advisory are placed in the ‘bcc’-section of the emails.

**publish_eod_from**
Specifies the ‘from’ email address when sending End-of-Day publications.

**publish_eod_to**
Specifies the ‘to’ email address where to send the End-of-Day to (this can only be one address!).

**publish_eos_from**
Specifies the ‘from’ email address when sending End-of-Shifts.

**publish_eos_to**
Specifies the ‘to’ email address where to send the End-of-Shift to (this can only be one address!).

**publish_eow_from**
Specifies the ‘from’ email address when sending End-of-Weeks.

**publish_eow_to**
Specifies the ‘to’ email address when sending End-of-Weeks. This can be a non-existent address as ‘real’ receivers of the advisory are placed in the ‘bcc’-section of the e-mails.

**publish_LL_advisory**
Define whether or not you want to block advisories with low probability and low damage. Set this to ‘no’ to block L/L advisories and to ‘yes’ if you want to send out these types of advisories. Possible values: yes / no

**publish_testing_to**
Specifies the ‘to’ email address when sending Advisories, End-of-Weeks and other publication when running in test mode (testmode = on).

**publish_xml_advisory_to**
Specifies the ‘to’ email address when sending advisories with an XML-attachment. This can be a non-existent address as ‘real’ receivers of the advisory are placed in the ‘bcc’-section of the emails.

**rt_ticket_url**
Defines the URL to your ticketing system. When you add a phishing website to the phishing checker and specify a ticket number, Taranis will use the URL defined here to create a clickable link to the ticket in your ticketing system.

**screenshot_module**
Specifies the module to be used to create screenshots of websites. By default, screenshots are made with PhantomJS.

**scriptroot**
Path component of a Taranis website URI, which refers to the directory containing scripts

**session_expire**
Defines after which period of time, the session of the web user must expire. By default this is 30 minutes (‘30m’).

**session_secure_cookie**
Specifies if the Taranis session cookie should be labeled ‘secure’. Set to ‘yes’ if you use SSL/TLS for the connection to the Taranis WebUI, and otherwise to ‘no’.

**shifts**
Sets the start, end, orange, and red time of shifts which are used for the Report and End-Of-Shift functionality.
The <shifts> container consists of <shift> elements for each shift.  The <shift> container consists of the elements <start>, <end>, <orange> and <red>. Expected values are times as 24 hour. Example: 2200 (means 10 pm).

**shortcutsconfig**
Specifies the file in which URL-shortcuts are configured.

**smtppass**
Specifies the password for logging in to the SMTP-server. Leave empty if no authentication is required.

**smtpport**
Specifies the port number on which to connect to the SMTP-server (this is most probably 25).

**smtpserver**
IP address of the SMTP server to be used by Taranis. If blank, emails use local delivery.

**smtpuser**
Specifies the username for logging in to the SMTP-server. Leave empty if no authentication is required.

**sso**
Allow Single Sign-On integration with Microsoft AD.

**statsconfig**
File that contains the configuration of all the stats.

**stripsconfig**
File that contains the configuration of the strips used to parse the content collected from the sources. This file can be modified through the web-interface. 

**syslog**
Specifies whether Taranis database errors  should be sent to syslog. Possible values: on / off

**syslog_facility**
Specifies the syslog facility.

**syslog_pid**
Specifies if the process ID must be logged.

**syslog_priority**
Specifies what kind of events must be logged to syslog. Possible values: debug, info, notice, warning (warn), error (err), crit, alert, emerg (panic).

**tagcloud_blacklist**
The file that contains words that should not show up in the tag cloud on the dashboard.

**testmode**
Run Taranis in ‘test mode’. This influences the e-mail addresses used for sending out advisories and other products. Possible values: on / off

**timeout**
Timeout to be used by different actions performed by the Collector.

**toolsconfig**
File that contains the configuration of the tools that are ‘plugged into’ Taranis. This file is modified by the web-based configuration of the add-on tools.

**twitter_consumer_key**
**twitter_consumer_secret**
**twitter_access_token**
**twitter_access_token_secret**
Settings used to access Twitter information based on OAuth. You can generate the consumer and access information from https://dev.twitter.com

**useragent_string**
The user-agent string used by Taranis when visiting web-based resources.

**webroot**
Directory of the Taranis web root.

## 4.3	dashboard.xml
 The dashboard.xml file contains attributes for the creation of the dashboard screen that is visible upon login and the minified dashboard on the right side of the screen. 

We advise you to leave most of the attributes of this file as they are. Only the two <categories> sections of this file are meant to be edited. The first categories section is for the numberOfUnreadItems data processor. The number of unread items in Taranis is shown both on the dashboard screen and the minified version of the dashboard (figure 4-2).

_Figure 4-2 Number of unread items_
 
You can control which categories are included in the count of unread items. When you have multiple teams working on Taranis, it can be that the number of unread items is only relevant for the team that runs the operational process and less for the team that uses Taranis for less operational activities (e.g. monitoring new whitepapers and reports). Therefore, Taranis allows you to only include the categories that you think are relevant. Every category you want to be included in the count must be added between <category> tags.

It is not possible to create different dashboard views for different users or roles. This can be confusing for users when they see there are still unread items in Taranis but they don’t see any of them because their role is not allowed to look into the categories involved.

The second categories section is for the assessTagCloud data processor. This is the process that creates the tag cloud that is visible on the dashboard screen (figure 4-3).

_Figure 4-3 Dashboard tag cloud_
 
You can control the tags that are included in the tag cloud by specifying the news categories that should be included in the tag cloud. Specifying these categories works in the same way as specifying the categories for the unread items.

## 4.4	shortcuts.xml
Taranis handles all requests from clients through a single URL.  This makes it impossible for users to bookmark specific pages of Taranis. In order to give users the possibility to use bookmarks, Taranis supports the use of shortcuts. An example shortcut is shown below:

> <anon>
>    <shortcut>assess/news</shortcut>
>   <modname>assess</modname>
>   <scriptname>assess</scriptname>
>   <action>displayAssess</action>
>   <parameters>category=4</parameters>
>   <menuitem>assess</menuitem>
> </anon>

Administrators can add their own shortcuts based on the desires of their users. Let’s go through an example to illustrate how this works. Let’s assume users want to bookmark the WHOIS tool. This is not possible by default, so the administrator decides to add a bookmark. First, the administrator needs to find out where the WHOIS script is located at: /opt/taranis/scripts/**mod_tools**/whois/**whois.pl**

 
The module name is mod_tools and the scriptname is whois.pl. The  string “mod_” is stripped of the module name and “.pl” is stripped off the script name so that the resulting attributes are:
*  	<modname>tools</modname>
*  	<scriptname>whois</scriptname>

Next you need to look into the script (whois.pl) and decide which function you want to call. In this case “displayWhois” is the sub that you most certainly are interested in:
*  	<action>displayWhois</action>

Your definition is now almost ready to be used, but there is a catch here. As you can see from the filepath, the whois.pl script is not placed in the mod_tools directory but under the whois subdirectory in the mod_tools directory. Because Taranis does not allow for subdirectories in the <scriptname> attribute, this is solved by adding an extra parameter for tools:
*  	<parameters>tool=whois</parameters>

To make sure that the right menu item is highlighted in the Taranis top menu you must define that the focus should be on the “Tools” section:
** 	<menuitem>tools</menuitem>**

Finally, you must decide the keyword through which users can reach this shortcut, e.g. “whoistool”:
** 	<shortcut>whoistool</shortcut>**

After adding this configuration to the configuration file in the same way as the “assess” example shown in this paragraph, users will be able to access your shortcut through the following URL:
> http(s)://<yourserver>/taranis/goto/whoistool/

## 4.5	stats.xml
Externally stored statistics can be any random image file available on the internet. The external paths are defined in stats.xml. You can use this feature to download statistics from remote websites about viruses, malware, botnets, port activity, etc.

View the downloaded statistics by choosing “Statistics” from the main menu and then selecting one of the statistics categories. 

Editing the list of externally stored statistics is not (yet) possible through the Taranis web interface. If you want to edit this list, you must do so by editing the XML-file.

This XML-file contains a list of all statistics to be downloaded. Each statistic is defined in <stat> container. To add new statistics, add a new container to the configuration file, and supply the information required.

Per statistic, you have to specify the following information:
 	* Description (<description>). Description of the statistic, to be displayed above the image.
*  	Link (<link>). A link to the page where this image will be downloaded from. Users will be redirected to this link if they click on the image in the Taranis web interface.
*  	Image (<image>).  The URI of the image-file to be downloaded.
*  	Mean Time Between Checks (<mtbc>). Just as with regular sources, this parameter defines how often a fresh version of the image file must be downloaded. MTBC is defined in minutes. If you want an image file to be downloaded every hour you must specify a MTBC of 60.
*  	Source (<source>). Name of the source. This name must match an icon file in source_icons .
*  	Category (<category>). The category for the statistic.

***
# 5	  Configuration (web based)

***

The settings of Taranis can be configured through the Taranis web interface or via the configuration files on the Taranis server. This chapter describes the different web-based configuration options Taranis offers.

The configuration of Taranis is opened through the “Configuration” link on top of every page. This chapter will focus on these configuration items only. Table 5-1 shows the panes you’ll find on the configuration screen.

_Table 5-1 Configuration screen options_

**Parameter**    Description
* **Collector configuration:** Configure which sources the Collector must process, and how the Collector must process them.
* **Constituent configuration**: Configure the consumers of your publications.
* **User configuration:** Configure the users of your Taranis installation.
* **Publication configuration:** Configure your publications and basic publication inputs.
* **Other configuration:** Configuration options that do not fall under one of the configuration groups mentioned. 
* **Logging:** See chapter 6.

Depending on the role the Taranis user has, some of these panes or options might not be visible. In this chapter we assume the user is an administrator, hence has access to all the configuration options.	

The following paragraphs will go into detail on the different configuration options. Every paragraph corresponds with one of the panes of the configuration screen (see figure 5-1).
 
_Figure 5-1 Configuration options_

## 5.1	Collector configuration
As described in chapter 2 of this guide, Taranis supports multiple collectors all reporting to the same Taranis database. The Collectors configuration option allows you to administer those collectors. When you want to add a new Collector to your installation, you click “Add new collector” on the top of the screen. A popup will then enable you to register this Collector based on a description (figure 5-2). 

_Figure 5-2 Add a new collector_
 
After saving the configuration Taranis will create a secret that you’ll need on the Collector side to successfully establish a connection to the Taranis server. As you will see, next to the Description the Secret will show up in the screen (figure 5-3). 

_Figure 5-3 Looking up the Collector secret_
 
## 5.2	Taranis sources
“Sources” is probably the most important configuration pane as sources are the primary input for Taranis. The Collectors of Taranis scan all sources for news items. New items are inserted into the database. 

Taranis supports the following types of sources:
*  	HTTP- and HTTPS-based sources.
*  	IMAP- and IMAPS-based sources.
*  	POP3- and POP3S-based sources.
*  	Twitter

You can add and edit all these sources by selecting ‘Sources’ from the main ‘Configuration’-menu. Figure 5-4 shows an example of a source.

Figure 5-4 Sources

Taranis shows all configured sources on one page. For each source, Taranis shows the icon used for displaying messages of this source, the full URL, the category, language and status of the source, and the action icons. The first action icon ( ) will open the source details screen and will delete the source. When you click on the status, the status will change into disabled. Clicking again will re-enable the source.

## 5.3	Importing and exporting sources
Taranis allows you to export and import the sources. By clicking on the    button, you open the main screen through which you can import sources from a file or export sources to a CSV file.

**Import**
Start an import by selecting an import file and then clicking on the button (see figure 5-5).
 
_Figure 5-5 Import sources_
 
Taranis will automatically create sources, parsers, and icons for the sources to be imported. Once completed, Taranis gives you an overview of the sources and parsers imported. It will also report problems encountered during the import.

**Export**
When you click on the export tab, you will see the different selection options available for exporting. You can select sources based on protocol, category, language, and parser (see figure 5-6).

_Figure 5-6 Export sources_

The result of the export is a tarball with icons (GIF files), parser definitions (taranis.parsers.xml), and source definitions (taranis.sources.xml).

> NOTE:
> Taranis will not export the original icons but create custom ones instead, based on the name of the source. In case you want to preserve the original icons, you must manually copy them from the /opt/taranis/webinterface/images/icons directory.

## 5.4	Adding a new source
Add a new source by clicking on the    button. The source details window will open in which you enter the details of the new source. The first thing you’ll have to configure is the type of source you want to add: http, https, imap, imaps, pop3 or pop3s. Depending on the type of protocol you choose, different configuration options will be shown. This paragraph describes the way in which you can add the different types of sources.

**HTTP(S)-based source**
A HTTP-source can be any source that is visited over HTTP and is properly structured so that it can be parsed in a standardized way. Figure 5-7 shows an example of a source.

_Figure 5-7 A HTTP-based source configuration_

With every HTTP(S)-based source, you’ll have to specify the hostname, port number and URL of the source. 

For instance to monitor the webpage ‘http://edition.cnn.com/WORLD/’ use the host ‘edition.cnn.com’, URL ‘/WORLD/’, and port number ‘80’. Sometimes, a website does not run on the default HTTP-port (80/tcp) in which case you can specify an alternative port number. Other available options are explained in table 5-2.

Table 5-2 Configuration screen options
Property	Description

**Parser:** Defines how you want to parse the webpage. If you’re adding an XML-based source (RSS, Atom, RDF), you can pick the default parser ‘xml’. In other cases you may have to write you own parser to be able to extract news items from a certain source.

**Source**: Defines the icon that is displayed next to all the news items that are fetched from the source. Choose an existing source icon or add a new source.  When you want to add a new source, check the checkbox ‘add new source’, after which additional input fields will appear (figure 11-6).

**Category**: Specifies in which category new items from this source will be placed The dropdown list shows all the categories currently defined. Use Configuration  Source categories to add new categories.

**Language**: Make sure you select the Language of the source if you want items of this source to be clustered.

**Collector**: Every source is bound to a specific Collector. Here you can specify which Collector instance should be used to monitor this source.

**Check ID**: If you set this value to ‘Yes’, Taranis will open the link of each new item collected and scan for CERT ID patterns in the contents of the revered page. Taranis then connect all the found IDs to the item.

**Clustering enabled**: Should new items of this source to be clustered with other items (from other sources).

**Take screenshot**: Additionally make screenshots of the pages revered to by the collected items. Users will see a screenshot and not visit this website. Use this functionality if you don’t want your users to open this website. Screenshots each take up around 1 to 3 MB of space in your database, which may add-up.

**Rating:** The rating of a source is an optional visual aid for the handler to determine how credible/important the source is. There is no difference in how the Taranis collector processes low-rated sources versus high-rated. The rating of a source is only displayed in the Assess tab under each individual item. It is for an organisation to determine what this rating represents.

**MTBC:** MTBC stands for ‘Minimum Time Between Checks’. It defines how often the source should be checked for new items, specified in minutes. When you set the ‘mtbc’ to ‘60’, the Collector will wait for a minimum of 60 minutes (1 hour) before checking the source again. 

How often a source is actually checked also depends on how often you run the Collector. When you set the mtbc to 10 (minutes) but run the Collector only every hour, the source will also be checked once an hour and not every 10 minutes.

_Figure 5-8 Add a new source (icon)_

When you add new source you are required to specify a name and a path to an icon image. Icon images must meet the following criteria:
*  	The size of the image must be exactly 72 x 30 pixels (width x height).
*  	The size of the image must not exceed 5 kb.

**IMAP(S)-based source**
Adding an IMAP(S)-source works almost the same as a HTTP(S)-based source. Instead of a URL you must specify a path to the mailbox on the IMAP(S)-server where Taranis should read the e-mails from. You can also specify an archive mailbox so that every e-mail processed by Taranis is automatically moved to another folder. Figure 5-9 shows an example where Taranis is configured to read the contents of a Gmail-account over IMAPS and move read messages to the ‘Done’ folder.

_Figure 5-9  Gmail as an IMAPS-source _
 
The way you specify the mailbox, depends on the specific IMAP(S)-implementation your organization is using. To read a public or subfolder on an IMAPS-installation you might need to configure something like ‘inbox.subfolder1.subfolder2’ where all the folders in the path are separated by a dot. Click on     to see whether the options you specified work with Taranis.

When you use IMAPS, you may need to use the STARTTLS command. Some IMAPS servers require this before they allow a TLS secured session.

**POP3(S)-source**
This type of source is mostly the same as the other types of sources already discussed. Specific to the POP3(S)-sources is that you cannot specify a path, mailbox, or URL. Taranis will connect to the POP3-server you specify with the credentials you entered and then just read out your mailbox. Specify whether or not Taranis should keep a copy of the message on the server or just delete it.

## 5.5	XML-Advisories from other CERTs
Taranis supports the use of XML-advisories written by other CERT’s as a source as long as those advisories were also created with Taranis. Using the XML advisories of related CERTs as a source will enable Taranis to transfer the newly collected advisory straight to the advisory write menu.

Figure 5-10  XML advisories as source

Note that this option is only available for email based sources and not for HTTP(S)-sources. Every advisory is linked to a specific author, so you must assign an author responsible for the automatically collected advisories.

## 5.6	Using wordlists
With every source you use, you can make use of word lists. Word lists allow you to reduce the number of items you collect from a specific source, based on a list of keywords. Usually,  every item that is published by a source will show up as an unread item in Taranis. By using a wordlist, all items will still be inserted into the Taranis database, but onley when the  item contains a keyword in your wordlist,  this item will be marked as unread. In other cases, the item will automatically be marked as read so that you don’t have to assess it.

To enable a wordlist for your source, first click on the “Wordlists” tab. On this tab, you have the option to turn keyword filtering on or off use one or two wordlists (figure 4-11).

When  you select one wordlist, Taranis will check whether a keyword on this list is found in the each item. If so, Taranis will mark the item as unread, otherwise as read.

_Figure 5-11  Wordlists_

You can also specify two wordlists. In that case, keywords from both wordlists will be combined. A new item needs a keyword match in either lists to become ‘unread’.

A possible use of this functionality is to filter on threats specific to your constituency. In this case, one wordlist lists names of your Constituents, and the other list is filled with threats. For example,  the first wordlist contains the organization name ‘NCSC’ and the other list contain threats like ‘powned’, ‘attacked’, ‘XSS’, etc. In this case, only when  an item describes a XSS vulnerability in the NCSC website, it will  show up in your assess view.

## 5.7	Source categories
The ‘Source Categories’ option under the main ‘Configuration’ menu allows you to administer the categories for your sources. By default, five categories are configured. Feel free to add new categories or remove default categories. See table 5-3 for an overview of the default categories.

_Table 5-2 Default source categories_

Property	Description
* **Ict-news:** ICT-related news, not necessarily security-related.
* **News:** General news, e.g. websites of newspapers.
* **Security-news:** Background information on developments in the ict-security area. Examples are blogs from security specialists security companies.
* **Security-tweets:** Security-related tweets, e.g. twitterfeeds of security specialists and Twitter searches for security-related terms.
* **Security-vuln:** Websites and feeds describing actual vulnerabilities in software, from vendors (e.g. Microsoft) and 3rd parties (e.g. SecurityFocus).

## 5.8	Assess clusters
Clusters are defined per category and per language. Taranis supports clustering of items collected from sources indicated as Dutch or English. Should you require clustering of news items in different languages, add a Clustering runs after each collector run.

_Figure 4-12  Cluster details_

The different configuration options available for clustering are listed in table 5-3.

_Table 5-3 Clustering settings_

Property	Description
* **Category:** Determines the category that the clustering settings are applied to.
* **Threshold:** The threshold determines the measure of reliability with which clustering is applied.  A higher value increases the reliability that clustered items are actually related. This consequently results in more and smaller clusters. Should you decide to experiment with these values, do so by beginning with value changes of 0.1 at a time.
* **Timeframe:** Defines the timeframe that a cluster is kept alive. Any news items that are older than the defined timeframe will be exluded from the cluster.
* **Recluster:** Reclustering is used to re-evaluate the currently formed clusters. Should specific news items belong to a different cluster or should a previously unclustered news item be deemed to be part of an existing cluster, the clusters will be re-shuffeled accordingly.
* **Disabled:** Indicates wether a category/language combination is clustered or whether clustering is disabled for the the particular category/language combination.

To give you an idea of typical settings you may use, figure 5-12 lists the settings that work well for regular news items on Dutch websites. 

## 5.9	Parsers
All data collected from HTTP(S)-based sources in Taranis is parsed based on parser-definitions. Initially  Taranis supports two parsers:

*  	the ‘xml’-parser that is valid for XML-based feeds like RSS and Atom. 
*  	the ‘Twitter’-parser which  is valid for sources that use the Twitter v1.1-API, e.g. Twitter feeds.

When  you want to monitor a website that does not support XML- or Twitter based feeds, you can still extract news items from it: as long as the website is properly structured. In this case, you have to configure a source specific ‘parser’ of the pages.

### 5.9.1	Twitter parser
We found that many security teams make use of Twitter feeds and Twitter searches to get the latest developments. Before you can add Twitter sources, first configure your Twitter credentials in the main Taranis configuration file (taranis.conf.xml). The table below shows a snippet of the installation guide with the relevant settings:

_Table 5-3 Twitter settings_

Property	Description
* **twitter_consumer_key** All these settings are used to access Twitter information based on Oauth. You can generate the consumer and access information from https://dev.twitter.com
* **twitter_consumer_secret**
* **twitter_access_token**
* **twitter_access_token_secret**

When the Twitter settings are configured, you can start adding Twitter sources.

> NOTE:
> For Twitter sources to function, it is important that the time on your server is set correctly. If the time is not set correctly, this can lead to authentication problems. 

In this example,  monitor the mentioning of the keyword ‘mykeyword’ on Twitter. First, you add a new source, linked  it to the ‘twitter’-parser and fill in the other settings. Figure 4-13 shows an example of such a source.

_Figure 5-13 Example Twitter source_

As shown in  figure 5-13, the source is configured to connect to api.twitter.com over port 443 (https) It queries for ‘mykeyword’ with a maximum of 100 results. In the same way you can add Twitter users you want to follow.

### 5.9.2	Custom Parser
Let’s have a look at a simplified  example to explain the working of parsers. Imagine you want to monitor new messages on a website that is displayed in figure 5-14.

_Figure 5-14 Example website_


To write a parser for this page, you must first take a look at its HTML-code behind the website:

Try to find out how the website is structured and especially look for strings defining the news items. In the previous example, we can see that every news item starts with <li> and is closed with </li>.  We use these start- and end-tags as the basis of our parser. If we tell Taranis that it should parse this page based on these tags, Taranis will find three items on this page:


Now that we isolated the different news items, we must further parse these items into titles, descriptions and links. Again, we will look for strings that help us split the different items into these components. Looking at the items, we can conclude the following:
*  	The message title starts at “> and ends at </.
*  	The message description starts at <br /> and ends at <br.
*  	The link starts at href=” and ends at “.

We almost have enough information to parse the contents of this webpage. Parsing the webpage with the information gathered, will result in three items with the following properties:

**Item 1**
Title		: Message 1
Description	: Description 1
Link		: /1.html

**Item 2**
Title		: Message 2
Description	: Description 2
Link		: /2.html

**Item 3	**
	Title		: Message 3
	Description	: Description 3
	Link		: /3.html

This seems to be good, except for the fact that the links are not absolute. If Taranis stores the items with these links, Taranis will not be able to redirect the user to the right page. That is why Taranis allows you to define a link prefix that will be prepended to the link that is extracted from the item. By specifying a prefix like ‘http://www.website.com’ the resulting links will point to ‘http://wwww.website.com/1.html’, ‘http://www.website.com/2.html’ and so on. 

The example described here is simplified. However, most websites that have a news page or the like, have a structured design. It can be a little bit tricky to figure out what the best way is to parse a website, but most of the time you will succeed. If, after parsing, you end up with both valid items and invalid items, you could consider to first strip the page from unwanted content. 

Let’s assume the page we are parsing is the same as the one before, but starts with the following HTML-code:

 

If we were to parse the webpage with the parser we just defined, not only would we see the messages we need, but also the ‘Unwanted content’ message at the top of the page. To prevent this, we configure to first strip of all the contents starting at <head> and ending at </ul>.  This way, the unwanted content is removed before parsing. The resulting parser configuration in Taranis is shown in figure 5-15.

_Figure 5-15 Parser example_

### 5.9.3	 Strips
By using ID patterns in combination with the ‘Check ID’ feature with sources, Taranis will automatically parse all IDs with a given item. Sometimes, you will receive ‘false positives’ because a webpage shows IDs that are related to some other message. Figure 5-16 shows an example of such a webpage.

_Figure 5-16 False positives on IDs_

The example of figure 5-16 shows a web interface for a mailing list, in this case the former ‘Full Disclosure’ list. The web interface not only shows the current message, but also references to other messages posted on the list (‘Prev by Date’ and ‘Next by Date’). If these references contain an ID, these IDs will be added to an item. If you want to prevent this, you can configure strips. By using a strip you make sure that unwanted content is stripped from an item before Taranis will search for IDs.

Figure 5-17 shows an example of a strip. You can specify a maximum of three strips per host (strip 0, strip 1 and strip 2). Each strip is a regular expression describing the contents that should be stripped off. The strip definition of figure 5-17 specifies that all content from ‘<HTML>…’ to ‘END PGP…’ should be stripped off in case the hostname is equal to ‘lists.vmware.com’.

_Figure 5-17 Strip example_

When checking items for IDs, Taranis will automatically apply all relevant strips to the page.

### 5.9.4	ID patterns
One of the prime goals of Taranis is to link different items, analyses, and publications with each other, based on common identifiers. When different news sources report about a vulnerability and include the same identifier in their report, it is simple to link these reports and to find-out whether or not you already created a publication for it. In order to extract identifiers from news items, you must define patterns for these identifiers first. By default, Taranis already has patterns for some of the most used identifier types like CVE-ID.

An identifier pattern is a Perl5 regular expression. Every identifier pattern has three properties: the name, the pattern, and an optional substitution. The substitution also is a regular expression that serves to substitute parts of the item in order to be able to extract identifier patterns. Figure 5-18 shows an example identifier pattern for Adobe security advisories.

_ _
_Figure 5-18 Example ID -pattern_

Click on the button to verify the regular expression(s) you enter. Every source that is visited by the Collector and has the option ‘Check ID’ set to ‘Yes’ will automatically be scanned against all identifier patterns defined.

## 5.10	Constituent configuration
Taranis uses the concept of Constituents. Constituents can be seen as customers of the security team. Constituent individuals are grouped into Constituent groups. Constituent groups are usually organizations within the constituency, whereas Constituent individuals are the employees of these organizations. Each Constituent group is of a specific Constituent type. The type of Constituent dictates what kind of products this Constituent group is allowed to receive.

The rest of this chapter will go into detail on the different aspects surrounding Constituents.

### 5.10.1	Constituent types
Users can define different Constituent types through the ‘Constituent Types’ option in the Configuration menu. Enter a name for a Constituent type and assign publication types to it. As described in further down in this chapter, linking publication types to a Constituent type will have a great impact on the publication types that Constituent individuals will be able to receive.

> NOTE:
> Taranis will warn you when you unlink a publication type from a Constituent type because this will break all links between Constituent individuals and publication types for all Constituent groups that are assigned to this specific Constituent type.

### 5.10.2	Constituent roles
Each Constituent individual has a role. This role describes the type of contact person this individual is to your organization. Examples of this role are: “operational contact” or “contract owner”. You can configure the Constituent role in the Constituent Roles configuration item. Each entry in this configuration item contains only one value. The possible values are given as the Role options in the Constituent individual information screen.

### 5.10.3	Constituent groups
You can manage the Constituent groups by choosing ‘Constituent groups’ from the Configuration menu. Figure 5-19 shows the information displayed for Constituent groups.

_Figure 5-19 Management of Constituent groups_

If you have a lot of Constituent groups configured, you can search through them based on Constituent type, keyword or status. For every Constituent group, the name of this group is shown. To the right of the Constituent group, a maximum of four action icons is displayed. The user can edit the Constituent group by clicking on the     icon. The      icon will give you an overview of this specific Constituent group, including Constituent individuals that are linked to this Constituent group. Clicking the     icon will delete the specific Constituent group. 

The icon does not have any action configured with it, but is simply an indicator that this Constituent group will have to be called in case of a high/high advisory.

When you edit a Constituent group or add a new Constituent group (by clicking on the   button), the details window for Constituent groups is opened. This window has four tabs to manage the different properties of a Constituent group. 
 
**General settings**
The ‘General settings’ tab allows you to administer general properties of the Constituent group. Figure 5-20 shows an example of these properties.
 
_Figure 5-20 Constituent group properties_

Many of the properties are pretty straight forward: you can edit the name, the type, and the current status of the Constituent group. The list of Constituent types available is based on the list of types you configured. The configured Constituent type defines what kind of publications the members of this group will be allowed to receive.

You must also indicate whether or not to use the software/hardware list (‘Software/Hardware list in use’) of this Constituent group. If you choose ‘Yes’, this Constituent group will only receive those advisories that are linked to hardware and software that are on the software/hardware list of this Constituent group. If you choose ‘No’, the software/hardware list will be ignored, which results in the Constituent group receiving all advisories.

The ‘Call for H/H incident’ property indicates whether or not the Constituent group wishes to be called in case of an advisory that has high chance and high impact. If you choose ‘Yes’, the Constituent group will automatically be added to the calling list of such an advisory.

**5.10.3.1 Configuring Constituent group members**
The ‘Members’ tab allows users to link Constituent individuals to Constituent groups. On the right side of this tab, a list of all configured Constituent individuals is displayed. By selecting one or more Constituent individuals and then clicking the button, Taranis will link the individuals to the group. You can select more Constituent individuals at once by holding down the [Ctrl]-key while selecting or double clicking on a specific Constituent individual to only select that individual. Please note that it is possible to add a Constituent individual to multiple groups.

**5.10.3.2 Populating the software/hardware list**
Taranis supports the use of CPE to populate a list of possible hard- and software in use by Constituent groups. The ‘Software/Hardware’ tab enables users to link hard- and software from this list to a Constituent group. By linking hard- and software to Constituent groups it is possible to only send relevant advisories to this Constituent group. 

You can link hard- and software by searching through the soft-/hardware list and then selecting all relevant items. Again, clicking the   button (or double clicking on an item) will link the selected hard- and software to the group.

_Figure 5-21 Populating the hard-/software list of a Constituent group_

**5.10.3.3 Notes**
You can add notes to a Constituent group. These notes enable users to record unstructured information about the Constituent. The notes show in a high/high caller list so that any particulars about the Constituent group is automatically presented to the person responsible for informing this group.

### 5.10.4	Constituent individuals
As described in the previous paragraph, Constituent individuals are part of a Constituent group. Constituent individuals can be managed by selecting the ‘Constituent individuals’ option from the Configuration menu. Figure 5-22 shows the information displayed for Constituent individuals.

_Figure 5-22 Management of Constituent individuals_

The action icons for each Constituent individual works basically the same as for the Constituent groups described in the previous paragraph: the user can edit the Constituent individual by clicking on the   icon and delete the Constituent individual by clicking on the icon. The icon is again an indicator that this Constituent individual will have to be called in case of a high/high advisory. Hovering your mouse pointer over the icon allows you to quickly see the main information about this individual.

When you edit a Constituent individual or create a new one, Taranis will open the Constituent individual details window. Split across three tabs, this window allows the user to specify individual properties, link the individual to Constituent groups, and specify the publication types the individual wishes to receive.

**5.10.4.1 Individual details**
The ‘Individual details’ tab enables the user to record contact information for this individual (e-mail, phone) and the role of the user. Regarding the preferences for contact over the phone in case of high/high advisories, the user cannot only specify whether the individual wants to be called, but also if he wants to be called outside office hours. Taranis will use these settings when it creates a calling list for a specific high/high advisory.

**5.10.4.2 Constituent role**
Each individual has a role. This role describes the type of contact this individual is to your organization. Examples of this role are: “operational contact” or “contract owner”. You can configure the Constituent role in the Constituent Roles configuration. Each entry in this configuration contains only one value. The possible values are given as the Role options in the Constituent individual information screen.

**5.10.4.3	Specifying publication types**
You can define which publication types a user wishes to receive. The publication types available depend on the Constituent group(s) the individual is a member of, the type of these Constituent group(s) and the publication types linked to these Constituent types. Figure 5-23 depicts this.

_Figure 5-23 Publication types for a certain individual_

Taranis currently supports the following publication types:

* **Advisory (email):** an email with the advisory text, without an XML-based version of the advisory attached to it.
* **Advisory (XML):** an email with the advisory text, with an XML-based version of the advisory attached to it. Based on the “advisory (email)”.
* **Advisory (forward):** a separate advisory product, which consists of a “raw” original (vendor) advisory along with added metadata.
* **End-of-Shift (email):** an email with the end-of-shift.
* **End-of-Week (email):** an email with the end-of-week.

### 5.10.5	Photo management
The list of hard- and software in use by constituents is called the ‘photo’. This is a historic term used by NCSC-NL that might lead to some confusion. It refers to the ‘snapshot’ of used hard- and software by a constituent. 

You can import and export these lists through the Taranis web interface.

**5.10.5.1	Import photo**
Change a list of software and hardware used by a constituent via the Taranis GUI based by uploading a CSV file. Taranis will link all the soft- and hardware in that file to the constituent you specify.

The CSV file you specify must contain all the soft- and hardware you want to import, one component per line. Each component must be defined as producer, soft-/hardware name, soft-/hardware type and CPE-ID, divided by colons, for example:

**“3Com”,”Router 5231”,”cpe:/h:3com:3c13750”,”Hardware”**

You start the import-process by clicking the   button in the Photo management-section. Next, the ‘Import photo’ screen will open. This screen allows you to import a photo and get an overview of all the previous imports.

_Figure 5-24 Import photo_

The list of imports shows the Constituent group for which a photo was imported, the time the import was created and the time the import was finalized (‘imported on’). For all pending imports (imports that still have issues), the ‘imported on’ property is empty. You can open such an import by clicking on the Constituent group name.

You start an import by selecting a Constituent group from the dropdown list and browsing for a CSV file. All Constituent groups, for which an import is pending, will not show up in the dropdown list. This is to prevent concurrency issues.

Once you have selected a Constituent group and a CSV file, click on the    button to start the import. If the CSV is properly structured, you get an overview of the items to be imported as shown in figure 5-25.

_Figure 5-25 Items to be imported_
 
Different colors indicate whether attention is needed before the import of the item can be executed. Items are colored white, green, light orange or dark orange.

White indicates that the item is already on the Constituents photo. Green indicates that the item can be linked to the Constituent group with no extra attention. Orange indicates that the user must consider creating an issue for this item and red indicates that the item cannot be linked to the Constituent group because the hard-/software could not be found. 

Depending on the status (color) of the item, you can perform different actions:

* Accept the import of the item. The item will be linked to the Constituent group.
* Create an issue for this item. An issue means that further action needs to be taken before this item can be linked to the Constituent group. Possible actions include: finding a source to be able to monitor vulnerabilities in this product, or creating a new soft- or hardware item in case the item is not part of the current soft-/hardware list.
* Remove the item from the import-list. The item will not be linked to the Constituent group and an issue will be created.

The status of each item is based on various factors. With every item on the import list, Taranis will check whether it can match the item based on CPE and/or name, and whether or not the item is in use by any of the other Constituents. Depending on the results, every item is colored green, orange and red. Table 5-4 shows the possible results:
 
**Table 5-4 Possible statuses for items to be imported**

CPE-match	Exact match	In use

Yes		Yes		Yes
Taranis found a match on both CPE-ID and name. This product is already in use by another Constituent so it is safe to link this item

Yes		Yes		No
Although Taranis found a match on both CPE-ID and name, attention is required because this product isn’t used by any of the other Constituents.

Yes		No	Yes
Taranis found a match based on CPE-ID and the product is already in use. We can link it without intervention.

Yes		No		No
Taranis found a match based on CPE-ID but the product is not in use by any of the other Constituents.

No		Yes		Yes
Taranis found a match (based on name) and this product is in use by at least one of the other Constituents. It is safe to link without intervention.

No		Yes		No
Taranis found a match (based on name) but this product is not yet in use by any of the other Constituents.

No		No		Yes
This situation cannot occur: a product that is in use but is not listed in the soft-/hardware list.

No		No		No
The product is not known by Taranis. You must first add a new item to the soft-/hardware list before you can import this item.

Every import will most probably result in issues that need to be resolved before the list can be linked to the Constituent group. The list of all open issues can be seen by just opening Photo management again. All open issues are indicated with a red background as illustrated in figure 5-26.

_Figure 5-26 Open issues_

You must resolve all open issues before you can actually import the photo of the Constituent. If no match was found for a particular software item you must first add a new item to the hard-/software list, and then reopen the issue. You can then link the issue to the new soft-/hardware item just created and then resolve the issue as illustrated in 

_Figure 5-27 Resolve issue_

Taranis remembers the choices you make. This means that an item you resolve will automatically be resolved in future imports when the same item shows up in this import.

Special attention is required if you add an item to a photo that is not yet in use by any of the other Constituents. In this case you must make sure that you have proper sources in Taranis to monitor for new vulnerabilities in that product. You must resolve these issues by following a workflow that mostly resembles the workflow of publications: add your comments, set the issue to ‘Ready for review’, and ‘Accept & resolve’ the issue (see figure 5-28).

_Figure 5-28 Accept and resolve issue_

**5.10.5.2	Export empty photo**
You can export the list of soft- and hardware by clicking from within Photo management. This will present you with a comma separated file (see figure 5-29) that lists the following information of all soft- and hardware:
 	Producer (vendor), e.g. ‘Oracle’.
 	Product, e.g. ‘PeopleSoft Enterprise’.
 	CPE-ID (if applicable), e.g. ‘cpe:/a:oracle:peoplesoft_enterprise’.
 	Soft-/hardware type, e.g. ‘Application.

Figure 5-29 Empty photo
 
 
You can send the soft-/hardware list to your constituents so that they can specify which products they use. The Constituent must then create a new CSV file in which only the products they use are listed. This file can then be imported through the ‘Photo import’ functionality (see previous section).

**5.10.5.3	Export all products in use**
The button   results in a CSV file, just like the CSV file described in the previous section. The only difference is that only soft- and hardware items that are in use by any of your Constituents will be placed in this file.

**5.10.5.4	Export all photos**
You can all the photos of your constituents. You can use this list e.g. as a backup in case Taranis is not available. The output is again a CSV-file just as with the empty photo. The only difference is that an extra column (“Constituent”) is added to the list. 

## 5.11	User configuration

### 5.11.1	Users
After installation of Taranis only the ‘admin’ user is defined. To add a new user or edit the properties of an existing user, open the users’ details window. It will show some basic properties of the user (figure 5-30). You can specify the full name, email address. and email name of this user. 

The “Role” tab allows the administrator to specify which roles the users will have. 

_Figure 5-30 User configuration_

By default only the role ‘Taranis Administrator’ is available, which allows full access to the configuration. You may link multiple roles to a single user; to do this, the access rights the user will receive are cumulative (the rights of all the roles combined).

The “Change password” tab allows the administrator to change the current password of the users. The “Actions” tab gives you an overview of the last actions by this user.

### 5.11.2	User roles
Taranis supports a granular authorization framework in which users can get access to the different features of Taranis. This authorization framework makes use of “roles”, “entitlements”, and “particularizations”. An entitlement defines the authorization a user can have on a very specific component of Taranis, e.g. authorizations to access the “Assess”-part of Taranis. 

A role is used to group a list of entitlements and to specify the exact rights on this entitlement. Possible rights on an entitlement are “Read” (R), “Write” (W) and “Execute (X). When a user has for example only Read-access to items he or she can read the items collected but cannot change the status of these items.

Table 5-5 lists of all the entitlements currently implemented in Taranis and the features they give access to.
Table 5-5 Entitlements

* Entitlement	Defines access to
* admin_generic	Generic administration features
* analysis	Analyses
* configuration_generic	Item categories, collector logs, ID patterns
* configuration_parser	Parser definitions
* configuration_strips	<currently not in use>
* Constituent_groups	Constituent groups, soft-/hardware linked to Constituent groups
* Constituent_individuals	Constituent individuals, Constituent roles
* cve	CVE Descriptions
* damage_description	Damage descriptions
* entitlements	<currently not in use>
* dossiers	The dossier functionality
* generic	Basic access (required for every user)
* item_analysis	Items from assessment to analyze, bulk analysis, multiple analyses
* items	Items
* membership	<currently not in use>
* photo_import	Photo management features under Configuration
* publication	Publications, soft-/hardware list, publishing, calling lists
* publication_template	Publication templates
* publication_type	<currently not in use>
* report	Report functionality
* rest_level_1-4	Access to the REST API
* role_right	Roles, role rights
* roles	Roles, role rights
* soft_hard_usage	<currently not in use>
* software_hardware	Soft-/hardware types, soft-/hardware list
* sources_errors	<currently not in use>
* sources_items	Sources, strips
* sources_stats	Statistics
* tools	Tools
* user_action	User actions
* user_role	User roles, users
* users	Users

The ‘Rights’ tab for a role shows all the entitlements from table 11-3 along with three checkboxes (R, W, X) and sometimes a particularization as depicted in figure 5-31.

_Figure 5-31 Role rights_

Some entitlements support a particularization. These particularizations enable the administrator to further limit the access of the user to certain subsets of the entitlement. The example of figure 11-27 shows that the role has read-, write- and execute-access to analyses, but only for analyses with the statuses ‘Done’, ‘Eow’, ‘Eow Done’ and ‘Pending’. This means that the user does not have access to analyses with another status than those. 

## 5.12	Publication configuration

### 5.12.1	Publication templates
Publication templates ease the process of advisory creation. You can create templates for texts that you often use in your publications. Taranis comes with several publication templates: ‘Advisory (email)’, ‘Advisory (update)’, ‘Advisory (forward), ‘Advisory (forward update)’, ‘End-of-Shift (email)’, and ‘End-of-Week (email)’. You can change these templates to adapt the standard NCSC-NL products for your own use. 

The strength of templates lies in the fact that you can easily create publications thereby avoiding errors and using uniform texts. To enable flexibility in your templates, you can use variables in your texts. 

When describing vulnerabilities and solutions, for example, you will regularly see updates from the same vendor. The texts you use to describe these solutions are often the same. To ease this process you decide to create a template to describe an update from Ubuntu. The text you use for Ubuntu-updates is something like this:

Ubuntu released updates for Ubuntu 12.04 LTS to resolve this issue. You can install these updates by using 'apt-get update' and 'apt-get upgrade'. More information about the vulnerability can be found here:
http://www.ubuntu.com/usn/USN-1439-1

You can create a template for the text shown above by choosing “Publication Templates” from the main configuration screen and then clicking   . The window that will open, allows you to specify some general properties of the template you’re about to create (figure 5-32).

_Figure 5-32 New publication template_

Make sure the title properly describes the contents of your template, as this is the name you will see when loading templates into your advisory or other publications. Also, specify in which product you want to normally use your template. 

The ‘Template’-tab contains the actual template, formatted as XML. Taranis fills in the following XML in this tab:

> <publication>
>   <template>
>   </template>
>   <fields>
>   </fields>
> </publication>

The template-text must be placed in the <template> container. Variables to be used in the text must be placed in the <fields> container.

If we use the example text for Ubuntu and replace the dynamic parts with variables, the text could look something like this:

> Ubuntu released updates for Ubuntu
> <_fld_ubuntuversion_> to resolve this issue. 
> You can install these updates by using 'apt-get update' 
> and 'apt-get upgrade'. More information about the vulnerability 
> can be found here:
> http://www.ubuntu.com/usn/USN-<_fld_ID_>



Variables in the text must be enclosed by underscores (_). The first variable in the text is the Ubuntu versions that are updated which we will call variable _fld_ubuntuversion_. The second variable is the ID of the Ubuntu advisory-ID which we will call variable _fld_ID_.  Now that we defined these two variables, we will have to tell Taranis what kind of variables these are. Taranis supports the following input types for variables:
*  	Text area;
*  	Textbox;
*  	Dropdown list;
*  	Radio buttons;
*  	Checkboxes.

The input type of the variables is defined in the **<fields>** container. For the Ubuntu version we want to show a list of supported versions that can be checked by the user:

> <fld_ubuntuversion desc="Ubuntu 
> version(s)">multiple:10.04 LTS:11.10:12.04 
> LTS</fld_ubuntuversion>

Each variable must be represented as an XML-tag. The description for the variable is stored in the desc-attribute. Between the variable tags, the user can specify the type of input field (textarea, text, dropdown, radio or multiple). Properties for the input field are placed behind the type-indicator, divided by colons. Table 5-6 lists some examples of these properties.

Table 5-6  Examples of type definitions
Example	Result
* textarea:10:20	Shows a text area with 10 columns and 20 rows.
* text:10	Shows a textbox with size 10.
* dropdown:a:b:c	Shows a dropdown list with values ‘a’, ‘b’ and ‘c’.
* radio:a:b:c	Shows three radio buttons with values ‘a’, ‘b’ and ‘c’.
* multiple:a:b:c	Shows three checkboxes with values ‘a’, ‘b’ and ‘c’.

To configure our Ubuntu-template we enter the following XML into the ‘Template’ tab:

> <publication>
> <template>
> Ubuntu released updates for Ubuntu _fld_ubuntuversion_ to resolve this issue. You can install these updates by using 'apt-get update' and 'apt-get upgrade'. More information about the vulnerability can be found here:
> http://www.ubuntu.com/usn/USN-_fld_ID_
> </template>

> <fields>
> <fld_ubuntuversion desc="Ubuntu version(s)">multiple:8.04 LTS:10.04 LTS:11.10:12.04 LTS:12.10</fld_ubuntuversion>
> <fld_ID desc="Ubuntu-ID (USN-XXX-X):">text:170</fld_ID>
> </fields>
> </publication>

After you’ve entered the template, press the   button to find out if your XML is syntactically correct. If validation of the template was successful, you can save it and use it in your publications. Figure 5-33 shows how the Ubuntu-template can be used in an advisory.
 
_Figure 5-33 Using templates_

### 5.12.2	Damage descriptions
To standardize the damage descriptions for advisories, Taranis enables you to administer a standard list of damage descriptions to include in your advisory.  Open the list of damage descriptions through “Damage description” on the “Publication configuration” pane.

Examples of damage description that NCSC-NL uses in its advisories are ‘Remote code execution’ and ‘Denial of Service’. All the damage descriptions you add to this list, will automatically be loaded into the advisory (figure 5-34).

_Figure 5-34: a list of possible damage descriptions loaded in the advisory_
 

### 5.12.3	Software/hardware
Taranis keeps a list of all soft- and hardware. This list is used to indicate vulnerable software in an advisory. By linking Constituent groups to soft- and hardware, it is possible to automatically send an advisory only to Constituent groups that use that vulnerable soft- or hardware. You can manually add new items to the list or use the CPE list maintained by MITRE. 

Figure 5-35 shows an example of the soft-/hardware list. For each piece of soft-/hardware, Taranis shows an icon that indicates the use of the soft-/hardware within the constituency. This can help in deciding to write an advisory or skip it because the soft-/hardware is not in use.

_Figure 5-35 The soft-/hardware list_

When a particular piece of soft-/hardware is in use (see the ‘in use indicator’ in figure 5-35), you can move your mouse pointer over the indicator to see which organizations use this soft-/hardware. An administrator can open the details of the soft-/hardware by clicking on the   -icon next to it. 

**5.12.3.1 Manually adding new hard- or software**
You can add new hard- or software to the list by clicking on the   button at the top of the page. This will open up a pop-up like the one shown in figure 5-36.

_Figure 5-36 Add new hard- or software_

Specify the name of the producer (vendor), the name of the product, and optionally a version number of the soft- or hardware. CPE ID is only used with soft- and hardware imported from the CPE-list. The type indicates what you want to add to the list:
*  	Hardware;
*  	Operating System; or 
*  	Software.

You can specify whether you are monitoring this piece of hard- or software by choosing ‘Yes’ or ‘No’ next to ‘Monitored’. This is just for administrative purposes; it does not influence the working of Taranis.

**5.12.3.2	Import from CPE**
Keeping the list of soft- and hardware up-to-date can be a daunting task. To ease the maintenance of this list, Taranis supports the use of the Common Platform Enumeration (CPE) list maintained by MITRE. According to MITRE :

“CPE is a structured naming scheme for information technology systems, platforms, and packages. Based upon the generic syntax for Uniform Resource Identifiers (URI), CPE includes a formal name format, a language for describing complex platforms, a method for checking names against a system, and a description format for binding text and tests to a name.”

You can import the latest CPE-dictionary by clicking on the button on top of the screen. Clicking on this button will open up the screen of figure 5-37.

**Figure 5-37 Import CPE dictionary**

MITRE offers the CPE dictionary in the form of an XML file that is regularly updated. You can import this file directly by specifying the URL or you can enter a full path to the file on the server. 

The CPE dictionary contains a lot of items. You can limit the number of items imported in Taranis by selecting the ‘Don’t import items with version’ option. Whether this is suitable for your situation mainly depends on the way your constituents specify the hard- and software they use. If they just specify the products without version numbers, you can use this filter without problems.

Click on ‘load file’ to start the import. This process is RAM intensive, so make sure you comply with the minimum system requirements (See 2.6). 
 
_Figure 5-38 Download and processing_

After Taranis successfully processed the dictionary, it will show you the outcome (figure 5-39).

_Figure 5-39 CPE-import_

Taranis presents you a list of all new and changed items from the CPE-list. All new items are flagged with  . Figure 5-40 shows an example of a CPE-item where the product name name in Taranis (‘Integrated Runtime’) is different from the product name in the CPE (‘Integrated Runtime (AIR)’). 

_Figure 5-40 Changed CPE-item_

It is up to you to decide how you want to process the information from the CPE. The easiest way to make your choice is by clicking on the words on the bottom of the page as shown in figure 5-41.

_Figure 5-41 Actions on CPE-items_

By clicking on the words you can define the actions to be taken on which pieces of information:
*  	What you want to do: import or discard.
*  	Which items it concerns: all new, all changed or all selected.

Usually you ‘discard all changed items’ and ‘import all new items’. Nevertheless, it is important to closely examine the changes so that your soft-/hardware list stays the way you want it to be.

After you finished the complete list, Taranis may ask you if you want to import items that are only listed with a version number (see figure 5-42). This will happen if you selected the ‘Don’t import items with version’ option at the start of the import. The reason Taranis asks you this question, is because there are apparently products listed in the CPE that are only listed with a version number and not without. If you would ignore these items, you would end up with an incomplete list of hard- and software. What Taranis can do in this situation is to create a new soft- or hardware item based on the information in the CPE but without a version-number. Because this item is not listed in the CPE, it will not receive a CPE-ID. If you want to do this, click on the   button. If not, choose the   button.

_Figure 5-42 Remaining CPE-items after the import_
 

### 5.12.4	Software/hardware types
All the records in the soft-/hardware list are linked to a soft-/hardware type. Taranis needs to know what type a specific piece of hard- or software is, in order to be able to distinguish operating systems from applications running on top of that. This is especially important for advisories as these publications have different sections for the selection of vulnerable operating systems and vulnerable applications.  Based on the CPE-list, Taranis distinguishes the following soft- and hardware types by default:

*  	Application;
*  	Hardware; or
*  	Operating System.

Users can add their own soft- and hardware types but these types are always linked to one of the main soft- and hardware types. For example, you could create a software type ‘E-mail clients’ that is a specialization of the ‘Application’ main type.

_Figure 5-43 Creating a custom soft-/hardware type_
 

## 5.13	Other configuration
The “Other configuration” pane is used to configure settings that do not fit under one of the other categories. Currently, the tools configuration, access tokens, CVE Descriptions and CVE Templates are part of this pane. 

### 5.13.1	Tools
The tools configuration pane enables you to administer the tools visible under de “Tools” menu on the frontpage. 

**5.13.1.1	Plugging in existing tools**
You can plug different tools into Taranis. By default, Taranis comes with four different tools: ‘WHOIS’, ‘Phishing Checker’, ‘Big Screen’ and ‘Feed Digest’. Every tool you define has three properties: 

*  	Name;
*  	Webscript; and
*  	Back-end script.

‘Name’ is just the name of the tool which will show up in the ‘Tools’-menu after configuration of the tool. The front-end of the tool (visible through the web interface of Taranis) is specified in the ‘Webscript’-property. An optional property of a tool is the ‘Back-end script’-property. The back-end script is called each time the Collector runs. The Collector retrieves a list of all the back-end scripts and then calls them one at a time. It is possible to have a tool configured without a back-end script (for example the WHOIS-tool). Figure 11-40 shows the configuration of the phishing checker that has both a front-end and back-end: the front-end shows the status of all phishing websites, the back-end checks the current status of those websites.
 
_Figure 5-44: tool configuration_

**5.13.1.2	Create your own tool**
You can easily add your own tools to Taranis. All you need is some creativity, some Perl knowledge, and the information provided in this paragraph. As an example we create a tool called the “Hello World” tool which will only display the message “Hello World”. In order to create this tool, you first create this very simplistic helloworld.pl script:

PLAATJE

The following things are important in creating this script:

* It must contain an @EXPORT_OK array defining the subs that you want to be accessible through the web interface.
* It must contain an _export-sub that returns this @EXPORT_OK array. The name of this sub corresponds with your tool name followed by the “_export” string (e.g. “helloworld_export”).
* The subs specified in the @EXPORT_OK array must be part of the same file.

Before users of Taranis are allowed to use your new tool, you must configure an entitlement for this tool in the conf/taranis.conf.entitlements.xml file:

Make sure that the ID of your entitlement matches the name of your script (without the .pl extension).

Place your helloworld.pl in a subdirectory of the mod_tools-directory of Taranis. The directory name and the script name should correspond. In this case you create the directory scripts/mod_tools/helloworld/ and copy the script helloworld.pl to this newly created directory.

Your tool is now almost ready to use. Make sure that the permissions and ownership of your new tool are set correctly. On Ubuntu you should e.g. issue the following commands:

Now add your tool definition by following the steps outlined in the previous paragraph. Use the settings as shown below:

_Figure 5-45 Tool details_

The last step is to restart or reload your Apache daemon and login to Taranis for all changes to take effect. If all went well, you should now see your tool listed in the Tools menu. Of course, the example shown is very simple but it should help you get up and running with the tools functionality. You could check the other tools scripts included with Taranis to see what other functionalities are offered by this functionality. You can make use of all core Taranis components which should enable you to easily integrate your extension into Taranis!

### 5.13.2	Access Tokens
Access Tokens are used to grant users access to the REST API of Taranis. Use the ‘Add new tokens’ to add them. Select a user and an expire time.

### 5.13.3	CVE Descriptions
CVE descriptions can be used to translate or describe a CVE once and then use it in multiple advisories. The original descriptions are provided by MITRE. The URL from which these descriptions are downloaded can be managed with the   button. This will show the page shown here:

_Figure 5-46 Manage CVE download files_

Use the add URL link to add additional URL’s. The descriptions are downloaded and processed by the cve_description.pl admin script.

### 5.13.4	CVE Templates
CVE descriptions can be very similar for vulnerabilities that are related to each other. In such a case you can use a CVE Template. A new template can be added with the   button. 

***
# 6	  Maintenance

***
Once you’ve installed and configured Taranis to your needs, it is important to maintain the installation to make sure that everything keeps on running smoothly. This chapter introduces some aspects that are relevant for the day-to-day administration of Taranis.

## 6.1	The Taranis life-cycle
Daily maintenance of your installation is pre-configured during the installation, but you may want to improve on that.  When you happen to know Taranis up to release 3.3, where all tasks were performed by a single 'collector.pl' script, you will discover that the 3.4 release has split that in convenient fragments.

To perform daily maintenance, you do not need to have root privileges: you need to be able to login as user 'taranis' (or the username you picked during installation). 

Give yourself ssh access to that username for easy and safe access. The (new) 'taranis' command has many sub-commands (and there will be more in the future).  Try 'taranis --help' to list all sub-commands. Each of them also has a short help, for instance 'taranis db --help' which shows the exact use and options.

Sub-commands which have to be run often, are grouped into three scripts which are triggered via cron.  You may change their frequency in the crontab ('crontab -e').

The three default groups of commands are:

> ~/var/cron.often

Run (very) often, by default every five minutes.  
For example to update the dashboard information.

> ~/var/cron.cycle

Run at each collector cycle, by default every twenty minutes. This controls the collecting itself, running some back-end scripts, statistics collector, and so on.

> ~/var/cron.daily

Daily maintenance, to update cve and cpe information, and more.

You may alter these scripts to your own likes: add, move, or disable steps, redirect output, etc.  Do not forget to document the reason for your changes. Commands can be started by hand, for instance to debug them.  When needed, the sub-commands will lock themselves to avoid accidents with critical activities.  It is not required to block them in cron.

When there are many extensions to your installation, it may be clearer to create your own separate cron scripts.

## 6.2	Your Taranis instance 
Your Taranis instance is defined by the files in ~/var/ and the content of the database.  When you move your instance to a new machine, they have to be moved as they are.

The (new) wrapper command 'psql' will let you login to the database without the need to remember how access is configured.

When you change files in ~/etc/ you have to rerun 'taranis install': they define your installation.  When your instance moves to a different machine, those files will change.

The files in ~/lib/ are produced during the installation process.  They should not be modified by hand.

## 6.3	Make sure logging is in place
Beside the default OS and application logging, Taranis supports both system logging and Taranis specific application logging. 

*  	Apache logging: 
*  	PostgreSQL logging:
*  	Systemctl -t Taranis
*  	Logfiles under ~var/log/taranis/ 

## 6.4	Archive your live database
Depending on the number of sources you add to Taranis and the number of items these sources generate, the list of items can grow pretty fast. All the items are stored in the items-table of the Taranis-database. Most items are not relevant anymore after a certain amount of time. To make sure Taranis performs well, we advise you to archive older items. The only disadvantage is that the information that is archived will not show up in e.g. the Assess-part of Taranis. However, you can still query the archived items through ‘Advanced Search’ - select ‘Yes’ for the option ‘Search in archive’.

Archiving of items is done based on a date. All items that were collected before this date are moved to the archive-tables. Only items that are linked to an analysis or dossier will not be archived because this would hinder  your analysis or dossier. Following is an example of how to archive all data before a certain date, let’s say January 1, 2014:

Once you  archived items they will become visible in the Dashboard screen of Taranis. In the example of figure 6-1 you can see that an archiving action took place at the beginning of March which resulted in a decrease from 500k live items to around 200k items.

_Figure 6-1  Database characteristics_
 
## 6.5	Database maintenance
PostgreSQL offers a function called vacuuming to, amongst others, allow for recovery and reuse of disk space occupied by updated or deleted rows. You should either run the VACUUM command on the database regularly or turn on autovacuuming.  

To manually vacuum the database, execute ‘VACUUM’ from the psql command line. To enable autovacuuming, consult the PostgreSQL manual with regard to the different autovacuuming options available in the postgresql.conf configuration file.

## 6.6	Keep your system up-to-date!
As a security team, you should practice what you preach: keep your system up-to-date and install security and bug fixes as soon as they become available.