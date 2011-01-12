* Edit the build.properties file as per normal. 
* Note the following new config items
  * **deploy.targets** - a list of targets that can be sequentially deployed to, comma separated. Note that the targets specified here MUST match up with the targets in subsequent config. 
  * **deploy.{target}.host** - the hostname of the target
  * **deploy.{target}.user** - user to deploy as
  * **deploy.{target}.pass** - password of the user to deploy as. This is OPTIONAL. If not specified, you will be prompted to provide this
  * **deploy.{target}.path** - The path on the remote system to store deployments at. You then must link your webroot to **deploy.{target}.path**/current using a symlink AS THE DEPLOY USER
  * **deploy.{target}.apache-group** - The apache group on the remote server. It is assumed that deploy.user is in this group
* Run an initial `phing deploy -Dfirst.deploy=true`, which will trigger a copy of the initial codebase. There will be errors, but these are skipped over make sure all the relevant structures are in place first. 
* On the remote system, create a symlink from the webroot to the just deployed folder (via the deploy.path/current path, NOT directly to the releases folder)
* Create the .htaccess and mysite/local.conf.php for the new system, and run dev/build. This should be enough to install the site and have it initially running
* Run `phing deploy` from the source system again; this should now successfully run through (you'll see the usual dev/build output)
* Verify that the /current symlink has moved to the new release
* Verify that the mysite/scripts/{date}.sql file exists in the PREVIOUS release folder. 
* The site should still be running with whatever changes were in that release. 
