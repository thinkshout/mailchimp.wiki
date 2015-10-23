### Sign up for a MailChimp API key
http://mailchimp.com/

To find your API key, click your username in the upper right, Account, Extras, API keys.

### Install the dev environment for MailChimp.
In a folder in your home directory called Projects:
`git clone https://github.com/thinkshout/mailchimp_dev.git`

Create a mysql database called mc7. Assuming username and password are both root:
`mysql --u root --p` [root]

`create database mc7`

From ~/Projects/mailchimp_dev:
./scripts/build.sh ~/Sites/mc7 root root mc7

At http://[YOUR LOCAL SERVER URL]/admin/config/services/mailchimp, paste in your MailChimp API key.

### Install drush-iq.
Drush-iq helps creates branches and commits to help with review and pushing to drupal.org. It isn't necessary, but if your code will get more review before going to drupal.org, please create a branch. And commit formatting should follow the guidelines at the bottom of an issue page so that patch authors get attribution.
https://www.drupal.org/project/drush_iq

### Reproduce the issue.
Before you apply a patch, test that you have the original problem. If not, ask for more details about the conditions the bug was seen under.

### Apply the patch.
If you see the error, apply the patch with drush-iq. Syntax here:
http://cgit.drupalcode.org/drush_iq/plain/README.txt?id=refs/heads/7.x-1.x

### Test that the patch solves problem.
As best you can, make sure nothing that's changed in the new code is being returned or set as a reference that will break something down the road.

### Look at the code.
*   formatting
*   typos
*   !empty vs. isset
*   weird characters
*   other stuff

### Test the module functionality.
On mailchimp.com, add a list and add a subscriber to that list.

At http://[YOUR LOCAL SERVER URL]/admin/config/services/mailchimp/lists, Refresh lists from Mailchimp.

Add a signup form block:
http://[YOUR LOCAL SERVER URL]/admin/config/services/mailchimp/signup

Put the signup form block in the footer (or wherever).

Use the form to subscribe with an email address you can check.

Create a campaign:
http://[YOUR LOCAL SERVER URL]/admin/config/services/mailchimp/campaigns

Send the campaign

Now check that the fix still works.

### Nice to do:
* Add custom merge fields
* Get different with other settings each time
* Activities…?

### Webhooks
To test webhooks, [set up ngrok](https://github.com/thinkshout/ts_build/wiki/Setting-up-ngrok). You ena ble a webhook by clicking a link at admin/config/services/mailchimp/lists. 