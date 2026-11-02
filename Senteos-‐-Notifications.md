Emails and SMS notifications are sent as alerts for parameters exceeding set limits, devices offline and for account administration. 
Notifications for a user can be enabled/disabled in settings.

A full list of possible notifications are below.

## Notification Frequency
System status is checked every 5 minutes for limit and offline alerts.

For limit alerts, a notification will be sent every 3 hours for hard limits, and every 12 hours for soft limits until the parameter is no longer beyond the limit. (These are tracked separately, so if a soft limit breach turns into a hard limit breach, a notification will be sent regardless of when the soft limit alert was sent.)

For the device/gateway offline status alerts, a notification is only sent once when the status changes, and no more often than once per hour if the device/gateway is cycling online/offline.


# Email Notifications
### Invitation/account confirmation

`Subject: Activate your Senteos Portal account`

`Hello { user },`

`You have been registered on the Senteos Portal to receive EnviroHub updates.`

`Your username is ‘{ username }’.`

`Please click on the link to confirm your registration:`

`{ invitation_link }`

`The link is valid for 24 hours.`

`Should you experience any issues with logging in, please contact your EnviroHub supplier.`


### Password Reset

`Subject: Reset your Senteos Portal password`

`Hello { user },`

`We received a request to change the password for your Senteos Portal account.`

`To continue, please follow the link:`

`{ reset_password_link }`

`Your username, in case you’ve forgotten: { username }`

`If you did not request a change, please ignore this email.`

`Your password will not change unless you follow the link and enter a new one.`


### Device status

`Subject: EnviroHub System offline alert`

`Hello,`

`{ device_display_name } ({ device_name }) has gone offline.`

`This may require action from yourselves.`


### Gateway status

`Subject: Gateway has gone offline`

`Hello,`

`Gateway ‘{ gateway_id }’ related to the device ‘{ device_display_name }’ has gone offline.`


### Limit alert

`Subject: { parameter_name } for { device_display_name } - { device_name } is out of its limit`

`Hello,`

`{ parameter_name } of { device_display_name } ({ device_name }) is outside of its { soft/hard } limits.`

`For further details, please see your EnviroHub dashboard: { dashboard_link }`


### Weekly report

`Subject: Weekly reports from EnviroHub`

`Hello { username },`

`Please find attached the data from your assigned devices for the past week.`

`[Attachments: one PDF report per device]`


# SMS Notifications
### Device status

`{ device_display_name } ({ device_name }) has gone offline. This may require action from yourselves.`


### Gateway status

`Gateway ‘{ gateway_id }’ related to the device ‘{ device_display_name }’ has gone offline.`


### Limit alert

`{ parameter_name } of { device_display_name } ({ device_name }) is outside of its { soft/hard } limits. For further details, please see your Senteos dashboard.`

### Login authentication code

`Your Senteos authentication code: { code }`