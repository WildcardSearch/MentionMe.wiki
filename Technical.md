## ACP options

There is one setting added to the MyAlerts settingsgroup (if available) which allows global on/off for the mention alerts.

## UCP options

There is one additional checkbox added in UCP -> Alert Settings for the mention alerts that allows users to enable/disable mention alerts. To provide this functionality, an index has been added to myalerts_settings which is stored in the database table mybb_users. This index is initially set to enable mention alerts for all users by default.