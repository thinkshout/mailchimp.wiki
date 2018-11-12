### Important
See https://github.com/thinkshout/mailchimp/wiki/Installation-for-Mailchimp-maintainer first. The issue queue can be found here: https://www.drupal.org/project/issues/search/mailchimp

### Reproduce the issue.
Before you apply a patch, test that you have the original problem. If not, ask for more details about the conditions the bug was seen under.

### Apply the patch.
If you see the error, apply the patch. Here are the steps:

Make sure you’re on the right branch.
`git checkout 8.x-1.x`

Download the patch you want to work with.
`wget https://www.drupal.org/files/issues/2018-09-19/mailchimp-fix-failing-automated-tests-2889772-15.patch`

Apply the patch.
`git apply mailchimp-fix-failing-automated-tests-2889772-15.patch`

Move the patch out of the way for checking changes in.
`mv mailchimp-fix-failing-automated-tests-2889772-15.patch ..`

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
* You might need to make a new patch. The naming convention is project-issuenum-commentnum.patch
git diff HEAD > mailchimp-2889772-20.patch If a patch is too old to be applied, apply manually and save a patch with `reroll.patch` at the end of the name.
* You might want to make an inter-diff, that is a diff between the original patch and your new patch.
interdiff mailchimp-fix-failing-automated-tests-2889772-15.patch mailchimp-2889772-20.patch > inter-diff-2889772-15-20.txt


### Webhooks
To test webhooks, [set up ngrok](https://github.com/thinkshout/ts_build/wiki/Setting-up-ngrok). You ena ble a webhook by clicking a link at admin/config/services/mailchimp/lists. 