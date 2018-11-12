### Sign up for a MailChimp API key
http://mailchimp.com/

### Become a maintainer on Drupal.org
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
```

Setup a database. You can either do this using sqlite, but I haven't had good luck with this.
```
drush si standard -y --db-url=sqlite://.db.sqlite
```
or you can do it with Sequel Pro. Create a new database then go to your local site: http://mailchimp-d8.localhost/ and go through the setup process.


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

### Dive in
You're ready to begin maintaining. Go to https://github.com/thinkshout/mailchimp/wiki/Testing-Patches to learn how to begin maintaining.
