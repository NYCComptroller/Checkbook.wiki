Checkbook project uses different branches for development of different features . Current development activities of all branches.

**Current Branches**

* **Master:** This branch contains the initial version of the code for Checkbook.
* **checkbook_nyc:** This is used for ongoing maintenance and bug fixes. This is current version of the code that is live on the production site.
* **checkbook_edc:** This is used for implementing new development activities for implementing Other government  entities. 
* **checkbook_nyc_sandbox:** This branch was used for implementing the social media features by cgi. checkbook_sandbox is merged into checkbook_edc branch. 
* **checkbook_la:** This branch was created for Los Angeles team to contribute features to checkbook. This not being used right now .

**Future Branches**

After EDC branch goes live to production the following changes will take place. 

* **master:** checkbook_edc will become new master. After the merge master will always be used for new new development activities
* **checkbook_edc:** Any new bug fixes will be done on the checkbook_edc branch. 
* **checkbook_nyc_sandbox:** checkbook_edc branch will be merged to sandbox. This branch will be used accepting features from any third party developers. REI will review the contributed changes in this branch and merge with master or checkbook_edc branch as per direction from NYC.
* **checkbook_la:** This will be deleted an will not longer be used.
* **checkbook_nyc:** This will be deleted an will not longer be used.







