# Installation

Installation of SMStoXMPP is quite simple and there are packages available for some distributions. Generally installing using one of the provided packages offers the easiest experience.


# Requirements

SMStoXMPP requires PHP 5.1.x+, ideally PHP 5.3.x or later, with the php-cli, php-xml and php-process packages installed.



# Install from RPM (Recommended)

SMStoXMPP is packaged for RHEL/CentOS 5 & 6, you can download packages from my Yum repositories or directly as RPM files.

Information for [accessing this repo can be found here](http://repos.jethrocarr.com).

You will need to enable the following repository:

* jethrocarr-custom (or amberdms-custom)

Note that this repository contain a number of RPMS for many other programs - take care when enabling to make sure they do not clash with any other packages you have developed/installed - although this is very unlikely.

Alternatively, you can download the RPMs directly at:

* [Direct RPM links for CentOS/RHEL 5](http://repos.jethrocarr.com/pub/amberdms/linux/centos/5/amberdms-custom/)
* [Direct RPM links for CentOS/RHEL 6](http://repos.jethrocarr.com/pub/amberdms/linux/centos/6/amberdms-custom/)

Once the RPM is installed, please continue on to "Configuration and Usage".


# Install from Source Tarball

Release Tarballs should be stable, open issues around any bugs found in them.

1. Download an appropriate release from http://repos.jethrocarr.com/pub/jethrocarr/source/smstoxmpp/
2. Unpack source to the desired location. (Suggest /usr/local/lib/smstoxmpp).
3. Create a symlink to the daemon (app/dispatcher.php) to smstoxmppd in desired bin directory (eg /usr/local/bin)
4. Install the bootscript (resources/smstoxmppd.rcsysinit) and adjust as required with application paths.
5. Install the configuration file (config/sample_config.ini) to desired location and create symlink at config/config.ini.
6. Install the apache configuration file (resources/smstoxmpp-httpdconfig.conf) and apply appropriate changes for your environment.



# Install from Git

Git isn't normally broken, but there's no promises if checking out from trunk - Git installation is intended for developers only.

Once checked out, refer to the "Install from Source Tarball" instructions above. Note that the application can be run directly from the checked out source whilst developing, just don't accidentally submit your configuration file when you send in patches. ;-)


# Configuration & Usage

The sample configuration file includes general information on the basic parameters.

* For more specific SMS Gateway configuration information, refer to [[Gateway-Guide]]
* For more information on using CardDAV address books (including Google Apps) see [[CardDAV]].


Quick Steps:

1. Edit configuration file (Default: /etc/smstoxmpp/config.ini)
2. Start the daemon (Usually: /etc/init.d/smstoxmppd start)
3. Once the application starts, a welcome XMPP IM message will be sent to the xmpp_reciver user. Once you get this, reply with "_help" to get a list of commands and their options.


# Troubleshooting

If you have any technical issues, please refer to the [[Troubleshooting]] page.
