**May 3 - May 9**
* Project setup & file management
* Hello World App
* Added navigation for empty pages and a basic appbar drawer
* Began collecting user input for login

**May 10 - May 16**
* Added an account creation including local form validation
* Added mechanics for logging in and out and maintaining login state outside of app session
* Connected project to Firebase & set up initialization upon app startup
* Improved navigation by removing old navigator pages
* Connected login and account creation process to Firebase Auth & set up Firestore to manage user info

**May 17 - May 23**
* App recognizes user roles and can give conditional access to widgets and pages accordingly
* Created expandable tile system for group lists in admin page & began tracking groups in Firestore
* Added floating action button to create new groups in admin page
* Created expandable tile for selecting groups to subscribe to using checkboxes, reflected in Firestore
* Added a cute bunny image for all group pictures

**May 24 - May 30**
* Ensured that all group cards for subscriptions appear automatically upon page load
* Added appbar search bar in admin page to find individual athletes/coaches
* Added more fields in account creation (birthday, gender)
* Added list of associated athletes to each group card

**May 31 - Jun 6 **
* Created a pop-up for each athlete tile inside a list to assign/reassign to a group
* Modified database pull routines to get all info upon app startup, with intent to modify later so that athletes and parents only pull info relevant to them, while coaches get all info
* Modified athlete lists to draw from local copy of athlete info
* Updated admin page to auto-refresh when an athlete is reassigned to a new group
* Fixed some minor cosmetic bugs with the login page

**Jun 7 - Jun 13**
* Created outline for the homepage/announcements page
* Created page for editing announcements
* Created file for decoration constants
* Added homepage auto-refresh upon new announcement creation
* Added support for a header/cover image in announcements, connected Firebase Cloud Storage to wrangle images
* Added database upload/retrieval for all announcements

**Jun 14 - Jun 20**
* Added sorting for announcements to automatically display in reverse chronological order
* Fixed several bugs with announcement creation & discovered a major issue with third party keyboards (reverted to basic Google keyboard for testing)
* Visual updates including fonts and a cleaner announcement viewer
* Started work on support for editing announcements that had already been published

**Jun 21 - Jun 27**
* Made announcement editing and deleting fully functional
* Added support for announcements without a cover image (was previously impossible)
* More minor visual changes to make the app more minimalist
* Added an admin-only option in the settings page to lock checkboxes (& therefore subscriptions) in admin page subscriptions
* Added a basic calendar UI from package
* Created page to add/edit calendar event
* Created an input field to add chips for groups/athletes that the calendar event will be pushed to

**Jun 28 - Jul 4**
* Began migrating event page to BLoC state management pattern to make space allocation on screen cleaner
* Using new BLoC system, added autocomplete feature to chip input field similar to Gmail, no database connection yet
* Added validation for datetime selection for start and end dates/times of event to ensure the start datetime is before the end datetime