# Maintenance

Once you’ve installed and configured Taranis to your needs, it is important to maintain the installation to make sure that everything keeps on running smoothly. This chapter introduces some aspects that are relevant for the day-to-day administration of Taranis.

## The Taranis life-cycle
Daily maintenance of your installation is pre-configured during the installation, but you may want to improve on that.  To perform daily maintenance, you do not need to have root privileges: you need to be able to login as user 'taranis' (or the username you picked during installation). 

Give yourself ssh access to that username for easy and safe access. The (new in 3.4.0) `taranis` command has many sub-commands (and there will be more in the future).  Try `taranis --help` to list all sub-commands. Each of them also has a short help, for instance `taranis db --help` which shows the exact use and options.

Sub-commands which have to be run often, are grouped into three scripts which are triggered via cron.  You may change their frequency in the crontab (`crontab -e`).

The three default groups of commands are:

**~/var/cron.often**
Run (very) often, by default every five minutes.  
For example to update the dashboard information.

**~/var/cron.cycle** 
Run at each collector cycle, by default every twenty minutes. This controls the collecting itself, running some back-end scripts, statistics collector, and so on.

**~/var/cron.daily**
Daily maintenance, to update cve and cpe information, and more.

You may alter these scripts to your own likes: add, move, or disable steps, redirect output, etc.  Do not forget to document the reason for your changes. Commands can be started by hand, for instance to debug them.  When needed, the sub-commands will lock themselves to avoid accidents with critical activities.  It is not required to block them in cron.

When there are many extensions to your installation, it may be clearer to create your own separate cron scripts.

## Your Taranis instance 
Your Taranis instance is defined by the files in `~/var/` and the content of the database.  When you move your instance to a new machine, they have to be moved as they are.

The (new) wrapper command `psql` will let you login to the database without the need to remember how access is configured.

When you change files in `~/etc/` you have to rerun `taranis install`: they define your installation.  When your instance moves to a different machine, those files will change.

The files in `~/lib/` are produced during the installation process.  They should not be modified by hand.

## Make sure logging is in place
Beside the default OS and application logging, Taranis supports both system logging and Taranis specific application logging. 
* Apache logging
* PostgreSQL logging
* `journalctl -t TARANIS`
* Logfiles under `~var/log/taranis/`

## Archive your live database
Depending on the number of sources you add to Taranis and the number of items these sources generate, the list of items can grow pretty fast. All the items are stored in the items-table of the Taranis-database. Most items are not relevant anymore after a certain amount of time. To make sure Taranis performs well, we advise you to archive older items. The only disadvantage is that the information that is archived will not show up in e.g. the Assess-part of Taranis. However, you can still query the archived items through ‘Advanced Search’ - select ‘Yes’ for the option ‘Search in archive’.

Archiving of items is done based on a date. All items that were collected before this date are moved to the archive-tables. Only items that are linked to an analysis or dossier will not be archived because this would hinder  your analysis or dossier. Following is an example of how to archive all data before a certain date, let’s say January 1, 2014:

_Figure_

Once you archived items they will become visible in the Dashboard screen of Taranis. In the example of figure 6-1 you can see that an archiving action took place at the beginning of March which resulted in a decrease from 500k live items to around 200k items.

_Figure: Database characteristics_
 
## Database maintenance
PostgreSQL offers a function called vacuuming to, amongst others, allow for recovery and reuse of disk space occupied by updated or deleted rows. You should either run the VACUUM command on the database regularly or turn on autovacuuming.  

To manually vacuum the database, execute `VACUUM` from the psql command line. To enable autovacuuming, consult the PostgreSQL manual with regard to the different autovacuuming options available in the `postgresql.conf` configuration file.

## Keep your system up-to-date!
As a security team, you should practice what you preach: keep your system up-to-date and install security and bug fixes as soon as they become available.
