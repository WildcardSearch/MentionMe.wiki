# MentionMe 1.0 for MyBB 1.6.x
### a plugin that allows Twitter-style @mention tags and supports MyAlerts if installed on the board

There isn't much to wiki so I will just put all the info on this page until that becomes a problem.

## Installation

Copy all the files in the upload directory to the root directory of your forum and then Install & Activate the plugin in Admin CP.

The plugin is designed to operate immediately by default.

## ACP options

There is one setting added to the MyAlerts settingsgroup (if available) which allows global on/off for the mention alerts.

## UCP options

There is one additional checkbox added in UCP -> Alert Settings for the mention alerts that allows users to enable/disable mention alerts. To provide this functionality, an index has been added to myalerts_settings which is stored in the database table mybb_users. This index is initially set to enable mention alerts for all users by default.

## Usage

To alert another user with a mention, just precede that users name (spelling is important) with an @ symbol.

@Shade

The username will be displayed as a link to that user's account profile and an alert will be sent (if appropriate) to the user who was mentioned.

If the username contains a space, or punctuation becomes an issue just use double quotes around the username.

@"User name"
Hi, @"newguy", and welcome to my forum! :)

## Removal

Uninstall the plugin in ACP and remove the files from your server.

inc/plugins/mention.php
inc/languages/mention.lang.php

## Upgrade

If there are upgrades that will require more than just uploading the new files then upgrade instructions will be included in that release and the main version number will increment. For all minor and maintenance point upgrades, just copy the new files into the root directory of your forum overwriting any existing files.

## Support

I make no guarantees of support, but will always try.

For help with usage make a thread on community.mybb.com

Report bugs/issues here. Collaborate here.

Download the official releases from mods.mybb.com

Download the latest (sometimes experimental) versions here on GitHub.

**If MyAlerts isn't installed on the forum before installation of this plugin alerts will not work until you have uninstalled and reinstalled this plugin.**

**If MyAlerts isn't installed on the forum at the time of installation, no ACP setting will be created and no alert hooks will be added**