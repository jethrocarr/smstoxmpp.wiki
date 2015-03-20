# Introduction

SMStoXMPP supports using CardDAV address book stores as a source of contact information. This is extremely useful as it resolves inbound phone numbers against your address book and also allows you to lookup and select whom to chat with.


# Usage

Once configured and the application started, you can interact with it via XMPP.

Enter the command "_help" into the chat window and the contact options such as _find and _chat will be shown.


# Supported Backends

## Google Gmail / Google Apps

Google supports querying the contact address book via CardDAV. The following example configuration will download and resolve incoming numbers against the user@gmail account.

    contacts_lookup = true
    contacts_url = https://google.com/m8/carddav/principals/__uids__/user@gmail.com/lists/default/
    contacts_username = user@gmail.com
    contacts_password = password1234
    contacts_store = /var/lib/smstoxmpp/contacts/


## DAViCal

[DAViCal](http://davical.org/) is an open source CalDAV and CardDAV server written in PHP. It's compatible with a large number of clients and can store both calender and contacts information.

The following example configuration will download and resolve incoming numbers against a private DAViCal configuration

contacts_lookup         = true
contacts_url            = https://example.com/davical/caldav.php/USERNAME/addresses/
contacts_username       = USERNAME
contacts_password       = password1234
contacts_store          = /var/lib/smstoxmpp/contacts/


## Other

Any other CardDAV compatible server should work, generally the only variation is the particular URL to access the address book for that particular server.
