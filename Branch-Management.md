Checkbook project uses different branches for development of different features . Current development activities of all branches.

**Current**

* **Master:** This branch contains the initial version of the code for Checkbook.  It is *not* currently the main development branch, however.
* **checkbook_nyc:** This is used for ongoing maintenance and bug fixes to the production code live at [CheckbookNYC.com](http://checkbooknyc.com).
* **checkbook_edc:** This is used for implementing new development activity, in particular for adding support for other NYC government entities. 
* **checkbook_edc_maint_fork:** This branch is to merge edc code to maintenance code base. Created a fork of the edc branch to comment out the code for edc changes. This would be simple for developers rather then merging all code changes into checkbook_nyc branch. Once this goes live this will become new master.

* **checkbook_nyc_sandbox:** This branch was used for implementing the social media features by CGI. checkbook_sandbox has been merged into checkbook_edc branch.
* **checkbook_la:** This branch was created for Los Angeles team to contribute features to checkbook, but is not being used right now.

**Future**

After the checkbook_edc branch goes live in production, we will switch to the following branch management scheme:

* **master:** This will be the primary development branch.  (That is: checkbook_edc will be merged into master,  *and* the same revision of checkbook_edc will be branched to create checkbook_nyc_prod, which is described below.)  Bugfix and feature branches will be created from, and merged back to, master, as described further down.
* **checkbook_nyc_prod:** Any bug fixes or updates to the production site will be done in branches rooted here, as described further down.  This branch does not track master, because it is meant to be a stable deployment branch.
* **_(other development branches as needed)_** Development branches will be created from master on a per-fix or per-feature basis as needed, by both REI and by third-party developers.  REI will review all branches before they are merged into master.  Similarly, per-fix branches will be made from checkbook_nyc_prod, and merged back into it, as needed to address any production site issues.  When a fix is needed both on master and in production, the fix branch will be created from master and addressed there, and then ported over and merged via a separate branch made from checkbook_nyc_prod.  (Naturally, when it is a security fix, this branching and merging may happen in private repositories until the production site is patched and any other known production sites have been given time to update as well.)
* **checkbook_la:** This will be deleted and will no longer be used.
* **checkbook_nyc:** This will be deleted and will no longer be used.
* **checkbook_nyc_sandbox:** This will be deleted and will no longer be used.

