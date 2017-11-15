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





