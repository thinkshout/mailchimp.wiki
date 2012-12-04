**Goal:** Provide MailChimp activity for any entity with an email, not just users.

## Basic approach
* Create a submodule called MailChimp activity
* Allow admins to define which entities should have MailChimp activity streams enabled.
* Each enabled entity will have a configurable email address to get activity for from it's list of properties

## Enabled entities
The enabled entities and their email property can be stored in a custom entity or in a serialized variable. I'm inclined to use entities. We have a clear example in what we're doing with Salesforce Mappings, although this is much simpler. So we'll need:
* Custom entity, E.g., mailchimp_activity_entity, which would have the following properties:
  ** entity type
  ** bundle
  ** email field/property