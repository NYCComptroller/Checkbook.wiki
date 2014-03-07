Checkbook project uses different branches for development of different features . Current development activities of all branches.

**Current**

* **Master:** This branch contains the initial version of the code for Checkbook.  It is *not* currently the main development branch, however.
* **checkbook_nyc:** This is used for ongoing maintenance and bug fixes to the production code live at [CheckbookNYC.com](http://checkbooknyc.com).
* **checkbook_edc:** This is used for implementing new development activity, in particular for adding support for other NYC government entities.  
* **checkbook_nyc_sandbox:** This branch was used for implementing the social media features by CGI. checkbook_sandbox has been merged into checkbook_edc branch.
* **checkbook_la:** This branch was created for Los Angeles team to contribute features to checkbook, but is not being used right now.

**Future**

After the checkbook_edc branch goes live in production, the following changes will take place:

* **master:** checkbook_edc will become new master. After the merge master will always be used for new new development activities
* **checkbook_edc:** Any new bug fixes will be done on the checkbook_edc branch. 
* **checkbook_nyc_sandbox:** checkbook_edc branch will be merged to sandbox. This branch will be used accepting features from any third party developers. REI will review the contributed changes in this branch and merge with master or checkbook_edc branch as per direction from NYC.
* **checkbook_la:** This will be deleted an will not longer be used.
* **checkbook_nyc:** This will be deleted an will not longer be used.







