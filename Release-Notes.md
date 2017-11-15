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




