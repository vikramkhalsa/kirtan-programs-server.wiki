Welcome to the kirtan-programs-server wiki!

Monthly Releases with features:

### Oct 2016 
* Initial Commit
* Basic Sikh Events application which has the following features:
    + viewing list of programs
    + submitting a program
    + basic admin page for viewing/editing/deleting/moderating programs
    + registering new users 
    + API endpoint to retrieve JSON list of events


***

### Nov 2016 
*small fixes for login check,post check and user field 
-changed source field to user when committing new program,
-fixed log in check and added link to registration page,
-fixed post check in registration page and added link to submit program
-check for user login in admin page and order descending,
-fixed redirect bug in submit page
* Updated UI
-Made all pages "responsive", cleaned up programs listing and some fixes
to admin page (only 1 moderate button, correct link to add programs)
*added json locations database and autocomplete retreival using jqueryUI 
* Automatic email when creating a new user,
-only allow vikram access to admin page,
-minor cleanup on submit program page

* fixed issues on user registration page, changed 2 pages to retrieve events which have not ended yet, rather than events which have not started yet. WIP on adminpage

***
### Jan 2017
 Updated ui of programs listing to use bootstrap, have nav header and …

…responsive toggle button styles to be as similar as mobile app ui
 updated all files to work with new server and database at sikh.events…

…. Also moved header redirecting php code to the top to make it work properly and adjusted mysqli close to use conn instead of string (because server was complaining)
 Shared menu navbar header for all files

-turned programs listings page into index (main page)
-split navbar into header.html and navbar.css shared in all pages
-updated pages to use shared header
-added php page to return all locations as json for dynamic app updates
- fixed php redirects by moving to top because new server was
complaining
- fixed submit edit to work with new server db
 Minor style changes

-Styled submit program form with bootstrap
-fixed missing admin link on isangat page
-added edge padding on main page
-fixed header bar to highlight selected page with JS/jQuery
-fixed error handler on submit program page.
Email doesn't work for some reason!


***

### March 2017


 info description button

added popup button to display detailed info
converted description control in submit form from textbox to text area
to allow user to input more text easily.

 Polish UI

Styled Login and new user page with header menu and bootstrapped
controlls
Added ekhalsa page into website.

 Added support for user types, admin

took out hardcoded check for "vikram" and replaced with check for
usertype "admin" in session variable. user type is "user" by default.
Only way to give user admin rights is by modifying db directly (for now)

 Added Event type support to submit/edit events

Added header/styling to program committed page.
Updated commit page to put event type in db.
update submit page to allow event type selection and post it.  When
modifying, original type does not show. (fix later).
Updated column headers on admin page to show type

 Added Zip to events and location adding from event

changed send to email,
added zip code in commit, submit, admin pages,
added ability to add location from existing event to locations table.

 Added User account dashboard page

Now page will show for all users with different functionality enabled
for admins. Users can log out, edit, delete, and clone events that they
have submitted. Added logout functionality.
Styles buttons.

 Styled event submission message

used bootstrap to style and show friendlier message for submitted event
confirmation
 Added client-side form validation and enhancements

-Added client side form validation for submitting program and new user
using html5 tags
-Added css styling for validation states
-updated form to autofill zip
-added proper labels for form elements
-added placeholder values and show required fields

 export to ical, auto locations from table

-Don't update user when editing an event. (so admin doesn't overwrite
other's programs).
-Get locations directly from locationtable through PHP and put into JS
for autocomplete, instead of from json file. Less work for client.
Improve control validation and styling
-Added ability to export event to .ical file (should work in all
browsers)
-minor bugfix to escape quotes in description

 fix for required fields styling

to show asterisk on all except date
***
### April 2017

-removed old datetime picker
-switched to jquery based datepicker with time addon
-allowed am/pm and 12 hr time for better user experience
-originally was trying to separate fields into date/time/ampm and merge
them together onsubmit(). left in code but NOT using this. The datetime
values get copied to hidden field and formatted live, which is used to
POST to db.

 fixes for new datetime control

-fix showing correct friendly datetime format on edit ( so control can
parse it)
-fix real values to be set on hidden controls on edit (in case they
don't get changed!)

 get programs from multiple sources and retrun through source API

add ekhalsa source parser,
get programs takes soruce query param to retrun specific sources for
mobile apps (and eventually webapp) so there will be no need for iframes

 started working on recurring events, added dev file

added dev version of submitprograms to prevent modifying live site,
started implementing recurring events
WIp recurrence implementation 
 WIP Cleanup recurring events, almost complete

cleaned up dev_submit program and recurring events implementation, added
play store links to home page

 finished recurrence implementation for Daily repeating events

-fixed rrule not getting set on edit/clone event and set to null if
blank
-added dev changes from recurevents into get programs
-updated webite to use API for source instead of querying db directly
(getprograms.php )
-updated submitprogram to put blank recurr value for non recur events

***

### May 2017
 style update and minor bug fixes

-updated commit to not auto approve on edit.
-added new logo to header bar and link to help page
- added help page/faq
-added google analytics
-fixed submit page to show correct event time on edit

 minor security fixes

check for login on submit edits and commit program, redirect with
relative path to not lose https, don't reveal if username exists

 minor security fixes and ui tweaks

-check for admin user role in submitedit.php to approve/disprove/add
locations
-properly delete session cookies on logout
-fixed recurence panel showing by default
-improved error message styling on login
-removed unused code

Submitprogram Page:
-Escape html from db values
-Show correct recurrence value on edit
-use actual value from form for recurrence instead of harcoded

Newuser.php:
- Show styled success & error messages
-Email admin on new user registration
-enforce maxlength on form inputs

Getprograms.php:
-Handle weekly recurrence case

Eventdetails.php
- new page to view single event details by id. Needs styling

-added back query events by location name or type
-added option to filter by kirtan or katha types from nav bar on website
-take filter type as query param on main page of site
-only autocomplete 'public' locations (adding private  locations feature
in future)
-only change enddate when startdate is modified IF enddate is empty. add
2 hrs to start date. on submitprograms page.

-added new POST endpoint to create locations in database (from
submitprogram page)
-modified commitprogram to commit event with location id and not commit
address info with event in db
-modified getlocations to return unique states (until we make regions?)
used for dynamic location menu in app
-modified getprograms to return events in the same format to support
apps existing API by using foreign key to get address from location.
-modified programsadmin to get events location infro from foreign key as
above^, not display zip
-modified submitprogram to allow adding new locations from inline
mini-form using ajax postback. new events get location id set in hidden
field based on selected location. if user creates a new location,
validate server side through addlocation and set fields in gui and
hidden id field. If editing event, get location info from id. added
animations for location form and recurrence form

DB schema - modified events table to location id column which is foreign
key to location id in locations table. modified locations to have
address, city, state, zip, and private owner fields.

TODO: add front end for managing/editing/deleting locations. Show
private locations on per user basis
***


### June 2017

 improve new location validation and styling

validate location on lose focus,
show styled info message if location is invalid, check again on form
submit otherwise cancel.
set address on new location create, fadeout after delay,
use class for required *.
Moved location input into a group to have add new button in the control.

TODO: format code and comment

 fixed formatting and indentation

for most files. updated location submit to return id of newly created
location

-get isangat/ekhalsa from api instead of displaying iframes
-updated isangat getter to remove newline chars so description works for
web and mobile apps.
-added camp to header drop down

 Support for regions on main site and API

-require region when creating/submitting new location
-return all regions or only regions which currently have events in
getlocations API
-allow querying events by region in getprograms API
-added metadata to index for whatsapp and social media sharing
-show end date for multi-day events
-ability to show events by region on main website

***

### July 2017
 Support for image and link per event

-Be able to submit,edit, and commit an image url and a website url for
each event.
-show link and poster on main page
-Update some formatting and comments on getprograms page, replace
newlines with html <br>
fized z indexing of add new location inputs on submitprogram page

 Completed single event page, img thumbnails & links

show poster image thumbnail and popup for events on main page,
allow getting a single event by id on getprograms page,
styled and completed single event page

***

### August 2017
 send email when event gets approved

send email to user when their event gets approved, (still having issues
with hotmail, server config?)
- apisupport for alexa skill

***

### October 2017
added support for reading back monthly recurrence events
-added support for adding/editing monthly recurrence events in GUI
-add link to amazon android app
-only show locations whivh have programs (wastes less space in app side
panel)
improved styling
-added akj and samagams as sources (parsers separate)

 Reset Password flow and ability to view past events

-Enabled viewing past events by day through query param in
getprograms.php and through GUI in index.php.
- Added reset password functionality in resetpassword.php. Generates
secure token and sends email to user account with link. Handles link and
prompts user to create new password.
- Added link to reset password on failed login attempt
- Improved space/formatting and added minimum password length
restriction in newuser.php

 Server side validation and some bug fixes.

-Fix for end time being earlier than start time breaking recurring
events by setting duration to 2 hrs if it was negative
-fix for getting single page event details for recurring events by
letting them have just 1 ID. Doesn't seem to have any adverse effects.
-fix to able to get an event by id in the past
-Added validation in commitprogram.php to make sure required values are
present and end time isn't before start time.
- Show better error message for bad requests on single events detail
page.
-Added comments and improved formatting of submitprogam.php,
getprograms.php, commitprogram.php, event details.php

 Added Location Management.

-Added ability to delete and edit locations in api backend
(addlocation.php)
-added form for editing existing locations and deleting them (admins
only). Copied from submitprogram.php but also displays existing values
for edited locations. Should be shared and reused on that page if
possible.
-Added page to view all locations (for admin) or locations you have
added (for owners) along with edit links for each location.
locationsadmin.php. Currently only people who added the location can
view/edit them, and only admins can delete. Need to figure out manager
roles..
-Added comments and improved formatting of addlocation.php
= minor styling improvements in programsadmin.php and added links to
reset password and manage locations.
***

### November 2017

-Added favicon to website with variations for different platforms like
pinning as a shortcut on native devices.
- updated admin interface to have edit location links built in.
- consolidated external sources under one menu item, finally checked in
additional parsers.
- Added ability to import an event's details from its facebook link
using fb API. includes backend and gui
-limited max width of page content for better readability
-updated help page
- added caching to akj parser to improve performance and limit server to
server calls
- added basic users management page (admin only, read only for now)
-added additional functionality to try and match location if exists
during facebook event import in submitprogram.php, and improved code
formatting
-Improved formatting of code in index.php and added message in case of
error.
***



