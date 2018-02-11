**A Work-in-progress.**

The openscad Forum is [forum.openscad.org](http://forum.openscad.org).  
The Forum is hosted by [nabble.com](http://www.nabble.com/).

There are currently two administrators kintel & MichaelAtOz (contact kintel if you wish to volunteer).  
Admin is currently pretty _Ah-Hoc_, I (MichaelAtOz) will attempt to document it better here.
See [Nabble Help](http://n8.nabble.com/help/Index.jtp) for general information.

# Forum Admin

The main activity of the Forum Admins is to authorise new members.
Previously anyone could post to the forum after registering. However a spammer started registering fake users and posting junk. So the permissions were changed, requiring a use to be a 'member' before they can post.

## User Registration
How a user registers and seeks membership is laid out in a pinned [post on the forum](http://forum.openscad.org/Registration-amp-Subscription-Info-The-Forum-amp-the-Mailing-list-working-hand-in-hand-td21660.html).

## Grant Membership
When a user requests access the Admins get an email with the details and a link to the user's management page.

_<quick & dirty description until I work out how to show screen shots>_

Check the explanation in the email & check the format of the email address.

New users which have a username in ALLCAPS and an email like:

  `<name not the same as username><digits>@<one of the common free emails gmail/yahoo etc>`

match those used by the spammer, if the explanation shows nothing OpenSCAD related, it may be worth emailing the user asking why they want access. Whenever I have done this, I have never had a reply.

To approve the request, click the link on the email, this will show the user management page.

Click the 'Members' group box, click 'Save Changes'.

Then Select and Copy the user's email address, this is used in the next step.

Click 'Send Email to `<username>`', for the subject use 'Welcome - `<username>` - `<paste email address>`',
For the body use this:

> I've added you to the members group, you can now post to the Forum.
> You probably* also need to subscribe to the Mailing List, see the first pinned post.
>
> `<your forum username>` e.g.MichaelAtOz
> Forum Admin
>
> \* You may have subscribed already (+1), most people have not subscribed yet ...

Tick the 'Send a copy of this message to me' box, convince the robot that you are not a robot, Click 'Send Email'.

This keeps a handy list of the username & email address. Set up a email rule to store them somewhere for a while.

(Marius - If I'm away please forward me any such email you get)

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
