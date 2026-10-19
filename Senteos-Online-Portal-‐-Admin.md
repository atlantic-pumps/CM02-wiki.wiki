The Senteos portal is managed by logging into the separate admin site.

#### [1. Setup & remove: companies, sites, users, devices & parameters](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-Portal-%E2%80%90-Setup-&-remove-entities)
#### [2. Dose rate actions](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-Portal-Admin-%E2%80%90-Dose-Rate-Changes)
#### [3. Turbidity proportional dosing (TPD)](https://github.com/atlantic-pumps/CM02-wiki/wiki/Turbidity-Proportional-Dosing-(TPD))
#### [4. Senteos state machines](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-State-Machines)
#### [5. Notifications]()
***

## User roles
There are four available user roles with differing levels of permissions.
* `Client / Site User` is for end-customers. Access is scoped strictly to the sites they are explicitly associated with.
* `Admin` is for customer-service within Atlantic Pumps or an authorised partner company, able to log in to the admin site.
* `Technical` is a technical role, typically held within Atlantic Pumps but also available to authorised partner companies. Has all Admin capabilities plus access to additional device functionality.
* `Superadmin` is reserved for technical or engineering within Atlantic Pumps or development partners. Has global access across the entire platform.

| Capability	| Client / Site User	| Admin	| Technical	| Super Admin |
| --- | --- | --- | --- | --- |
| View assigned Sites	| ✓	| ✓	| ✓	| ✓ | 
| Invoke Actions	| Designated only	| Designated only	| ✓	| ✓ | 
| Access the Django admin	| ✗	| ✓	| ✓	| ✓ | 
| Manage Companies	| ✗	| ✓	| ✓	| ✓ | 
| Manage Sites	| ✗	| ✓	| ✓	| ✓ | 
| Manage Client / Site Users	| ✗	| ✓	| ✓	| ✓ | 
| Manage Devices	| ✗	| ✓	| ✓	| ✓ | 
| Manage Parameters	| ✗	| ✓	| ✓	| ✓ | 
| Manage Actions	| ✗	| ✗	| ✓	| ✓ | 
| Create Admin accounts	| ✗	| ✗	| ✓	| ✓ | 
| View Device Log	| ✗	| ✗	| ✓	| ✓ | 
| Manage State Machine configs	| ✗	| ✗	| ✓	| ✓ | 
| Manage unclaimed Devices	| ✗	| ✗	| AP Only	| ✓ | 
| Create Technical accounts	| ✗	| ✗	| ✗	| ✓ | 
| Global device access	| ✗	| ✗	| ✗	| ✓ | 



Information is assigned between companies, sites, devices and users in the following structure.
<p align="center">
<img width=30% src="https://github.com/user-attachments/assets/1356bf9c-1188-4a91-a8c9-949e15ccd09a">
</p>


## Log in to admin site
1. Go to https://api.senteosengine.com/admin/login or select the `Settings` gear icon in the left sidebar of the Senteos Portal.
2. Enter your username and password. This is the same as your Senteos portal login.

A page titled `"XYZ Company" Administration` should be displayed.

<p align="center">
  <img width=40% src="https://github.com/user-attachments/assets/801ac6a7-9de3-4c94-a174-8768053bb1cf">
</p>


## Notifications
Emails and SMS notifications are sent as alerts for parameters exceeding set limits, devices offline and for account administration. 
Notifications for a user can be enabled/disabled in settings.

A full list of possible notifications are below.

### Emails
####Invitation/account confirmation

Subject: Activate your Senteos Portal account
Hello { user },
You have been registered on the Senteos Portal to receive EnviroHub updates.
Your username is ‘{ username }’.
Please click on the link to confirm your registration:
{ invitation_link }
The link is valid for 24 hours.
Should you experience any issues with logging in, please contact your EnviroHub supplier.
Thank you!
The Senteos Engine Team



Password Reset

Subject: Reset your Senteos Portal password

Hello { user },

We received a request to change the password for your Senteos Portal account.

To continue, please follow the link:

{ reset_password_link }

Your username, in case you’ve forgotten: { username }

If you did not request a change, please ignore this email.

Your password will not change unless you follow the link and enter a new one.

Thank you!

The Senteos Engine Team



Device status

Subject: EnviroHub System offline alert

Hello,

{ device_display_name } ({ device_name }) has gone offline.

This may require action from yourselves.

Kind regards,

The Senteos Engine Team



Gateway status

Subject: Gateway has gone offline

Hello,

Gateway ‘{ gateway_id }’ related to the device ‘{ device_display_name }’ has gone offline.

Kind regards,

The Senteos Engine Team



Limit alert

Subject: { parameter_name } for { device_display_name } - { device_name } is out of its limit

Hello,

{ parameter_name } of { device_display_name } ({ device_name }) is outside of its { soft/hard } limits.

For further details, please see your EnviroHub dashboard: { dashboard_link }

Kind regards,

The Senteos Engine Team



Weekly report

Subject: Weekly reports from EnviroHub

Hello { username },

Please find attached the data from your assigned devices for the past week.

[Attachments: one PDF report per device]

Kind regards,

The Senteos Engine Team


SMS
Device status

{ device_display_name } ({ device_name }) has gone offline. This may require action from yourselves.



Gateway status

Gateway ‘{ gateway_id }’ related to the device ‘{ device_display_name }’ has gone offline.



Limit alert

{ parameter_name } of { device_display_name } ({ device_name }) is outside of its { soft/hard } limits. For further details, please see your Senteos dashboard.



Login authentication code

Your Senteos authentication code: { code }