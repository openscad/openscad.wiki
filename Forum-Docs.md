**A Work-in-progress.**

The openscad Forum is [forum.openscad.org](http://forum.openscad.org).  
The Forum is hosted by [nabble.com](http://www.nabble.com/).

There are currently two administrators kintel & MichaelAtOz (contact kintel if you wish to volunteer).  
Admin is currently pretty _Ah-Hoc_, I (MichaelAtOz) will attempt to document it better here.
See [Nabble Help](http://n8.nabble.com/help/Index.jtp) for general information.
# Nabble Internals:
There are two aspects, the nabble configuration and nabble customisation.  
## Nabble Configuration:
Nabble is managed via the 'Options' drop down menu on the Forum main page.
...

## Nabble Customisation:
nabble.com is coded in NAML, Nabble Application Markup Language, NAML is not well [documented](http://naml.nabble.com/), apparently it is intuitive. NAML codes macros, nabble.com is built with many macros, macros call other macros and a base set of 'binary commands defined in Java', I have yet to discover how to examine these Java commands and/or whether they are customisable (I think not by admins), or documented - apart from their names.  
In nabble an administrator can customise macros, this is done by coding an override of the original macro.  
Access to the macros is via the 'Edit this page' link on the bottom right of any page.

Luckily you do not need to do much in NAML for basic functionality.  
There are three customised macros on the openscad Forum.
- people_page_length (the simplest - basic - lengthens the number of entries on the 'people' list page)
- send_request_email (customises the email sent to admins when a user requests access)
- mailing_list_information (the message on the Forum header about the linked Mailing-list)

# Current(about to be ATM) Nabble Configuration
...
