The following offline scenarios have been tested successfully:

### Edit Contact in WP instance while Mobile App is OFFLINE ###

1. Edit Contact in WP instance
2. Refresh Contacts in Mobile App (ONLINE)
3. Go OFFLINE
4. Repeat #2
5. Repeat #1
6. Go ONLINE
7. Repeat #2 and confirm that WP Edits are now reflected in Mobile App data

### Create New Contact in Mobile App while OFFLINE ###

1. Go OFFLINE
2. Create New Contact in Mobile App
3. Refresh Contacts in Mobile App and confirm that the New Contact is present
4. Go ONLINE
5. Refresh Contacts in WP instance and confirm that the New Contact is present
6. Refresh Contacts in Mobile App and confirm that the New Contact remains present

### Edit Contact in Mobile App while OFFLINE ###

1. Go OFFLINE (this assumes that you already have Contacts locally; if not, then Refresh Contacts in the Mobile App while still ONLINE before this step)
2. Edit Contact (and Save)
3. Refresh Contacts in Mobile App and confirm that Edits remain as expected
4. Go ONLINE
5. Refresh Contacts in WP instance and confirm that Edits are reflected
