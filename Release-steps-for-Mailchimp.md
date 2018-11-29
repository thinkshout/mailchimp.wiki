The release procedure for Mailchimp:
1. Check your environment - are you on the right branch? clean? pushed? pulled?
2. Check the issue queue and make sure no one is complaining about the dev branch.
3. Check that the tests have passed.
4. Create a tag `git tag 8.x-1.8
5. push --tags
6. generate release notes as above (drupalorg maintainer:release-notes 8.x-1.7 8.x-1.8)
7. Go to the release page (https://www.drupal.org/node/add/project-release/215311 This will show an error when there are no new tags, but will allow a release when a new tag has been created and pushed.)
8. Fill out the form and click next. Wait.

The only thing you can do wrong is use the wrong tag name (make sure the format is correct and it's only one version ahead of the last tag), and make sure you don't click "Insecure" or "Security release" when making the release.
