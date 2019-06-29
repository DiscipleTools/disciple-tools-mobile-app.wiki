The following offline scenarios have been tested:

### T1. Edit Contact in WP instance while Mobile App is OFFLINE

*__PASS__ : Tested by [zdmc23](https://github.com/zdmc23) on __2019-06-29__* 

1. Edit Contact in WP instance
1. Refresh Contacts in Mobile App
1. Go OFFLINE
1. Repeat #1
1. Go ONLINE
1. Repeat #2 and confirm that WP Edits are now reflected in Mobile App data

### T2. Edit Contact in WP instance AND App (same Contact) while Mobile App is OFFLINE

*__FAIL__ : Tested by [zdmc23](https://github.com/zdmc23) on __2019-06-29__*

*__Plan to remediate__ : Check `REQUESTS` Queue for pre-existing `GET` Request, and insert `POST` (Edit) __BEFORE__ it*

1. Edit Contact in WP instance
1. Refresh Contacts in Mobile App
1. Go OFFLINE
1. Repeat #1
1. Edit the same Contact in Mobile App (different change)
1. Go ONLINE
1. Repeat #2, and confirm that WP Edits and the App Edits are now *__both__* reflected in Mobile App data

(workaround)

- Repeat #7 (because eventually the App Edit will succeed and the 2nd `GET` will reflect both changes)

### T3. Create New Contact/Group in Mobile App while OFFLINE ###

*__FAIL__ : Tested by [zdmc23](https://github.com/zdmc23) on __2019-06-29__*

*__Plan to remediate__ : Pre-load required New Contact options (i.e., Source, Location) at initial (or any subsequent) login of the App. (Display Placeholder to notify the User the Go ONLINE in order to Pre-load required content)*

1. Go OFFLINE
1. Create New Contact/Group in Mobile App
1. Refresh Contacts/Group in Mobile App and confirm that the New Contact/Group is present
1. Go ONLINE
1. Refresh Contacts/Groups in WP instance and confirm that the New Contact/Group is present
1. Refresh Contacts/Groups in Mobile App and confirm that the New Contact/Group remains present

### T4. Edit Contact/Group in Mobile App while OFFLINE ###

*__FAIL__ : Tested by [zdmc23](https://github.com/zdmc23) on __2019-06-29__*

*__Plan to remediate__ : Load Contacts/Groups List from local State rather than an API request/response*

1. Go OFFLINE (this assumes that you already have Contacts/Groups locally; if not, then Refresh Contacts/Groups in the Mobile App while still ONLINE before this step)
1. Edit Contact/Group (and Save)
1. Refresh Contacts/Groups in Mobile App and confirm that Edits remain as expected
1. Go ONLINE
1. Refresh Contacts/Groups in WP instance and confirm that Edits are reflected
