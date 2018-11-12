### Sign up for a MailChimp API key
http://mailchimp.com/

### Be a maintainer on Drupal.org
Get maintainer permissions for mailchimp on drupal.org. You have to be git vetted user. Request it by following these directions https://www.drupal.org/node/1047190

### Add an ssh key
1. log in on drupal.org
2. go to 'My Dashboard'
3. Profile
4. SSH Keys
5. Give it a title and paste in the public key
Instructions are here https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/ and here's https://www.drupal.org/user/3578420/ssh-keys where you go to save the public key on Drupal.org. You can find it on your local using the command `cat ~/.ssh/id_rsa.pub | pbcopy`

### Configure git
Edit your git configuration if you have an “anonymous” config
`git config user.email "rjacobsen0@gmail.com"`
or edit your .git/config file. This page https://www.drupal.org/project/mailchimp/git-instructions is customized for you when you are logged in. You can make git config match what you see.

### Local environment for Drupal 8
First, download Drupal and install the Standard profile:

```
cd ~/Sites
git clone https://git.drupal.org/project/drupal.git mailchimp-d8
cd mailchimp-d8
composer install
drush si standard -y --db-url=sqlite://.db.sqlite
```

Then download Mailchimp and the api library:

```
cd ~/Sites/mailchimp-d8
cd modules
git clone -b 8.x-1.x git@github.com:thinkshout/mailchimp.git contrib/mailchimp
cd contrib/mailchimp
git remote add drupalorg git@git.drupal.org:project/mailchimp.git
```

The Drupal 8 branch is 8.x-1.x

### Local environment for Drupal 7

First, download Drupal and install the Standard profile:

```
cd ~/Sites
git clone https://git.drupal.org/project/drupal.git mailchimp-d7
cd mailchimp-d7
git checkout 7.x
drush si standard -y --db-url=sqlite://.db.sqlite
```

The Drupal 7 branch is 7.x-4.x

Then download Mailchimp and the required libraries:

```
cd ~/Sites/mailchimp-d7
git clone -b 7.x-4.x git@github.com:thinkshout/mailchimp.git sites/all/modules/mailchimp
git clone git@github.com:thinkshout/mailchimp-api-php.git sites/all/libraries/mailchimp
drush en libraries mailchimp -y
cd sites/all/modules/mailchimp
git remote add drupalorg git@git.drupal.org:project/mailchimp.git
cd ../../libraries/mailchimp
composer install
```

### Configuring Mailchimp

At http://[YOUR LOCAL SERVER URL]/admin/config/services/mailchimp, paste in your MailChimp API key.

### Install drush-iq.
Drush-iq helps creates branches and commits to help with review and pushing to drupal.org. It isn't necessary, but if your code will get more review before going to drupal.org, please create a branch. And commit formatting should follow the guidelines at the bottom of an issue page so that patch authors get attribution.
https://www.drupal.org/project/drush_iq

### Reproduce the issue.
Before you apply a patch, test that you have the original problem. If not, ask for more details about the conditions the bug was seen under.

### Apply the patch.
If you see the error, apply the patch using git apply patchname.patch

Make sure you’re on the right branch.
git checkout 8.x-1.x

Download the patch you want to work with.
wget https://www.drupal.org/files/issues/2018-09-19/mailchimp-fix-failing-automated-tests-2889772-15.patch

Apply the patch.
git apply mailchimp-fix-failing-automated-tests-2889772-15.patch

Move the patch out of the way for checking changes in.
mv mailchimp-fix-failing-automated-tests-2889772-15.patch ..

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
git diff HEAD > mailchimp-2889772-20.patch
* You might want to make an inter-diff, that is a diff between the original patch and your new patch.
interdiff mailchimp-fix-failing-automated-tests-2889772-15.patch mailchimp-2889772-20.patch > inter-diff-2889772-15-20.txt


### Webhooks
To test webhooks, [set up ngrok](https://github.com/thinkshout/ts_build/wiki/Setting-up-ngrok). You ena ble a webhook by clicking a link at admin/config/services/mailchimp/lists. 