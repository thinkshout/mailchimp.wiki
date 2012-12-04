**Goal:** Provide MailChimp activity for any entity with an email, not just Drupal users. E.g., RedHen contacts, comments, registrations.

## Basic approach
* Create a submodule called MailChimp activity
* Allow admins to define which entities should have MailChimp activity streams enabled.
* Each enabled entity will have a configurable email address to get activity for from it's list of properties

## Enabled entities
The enabled entities and their email property can be stored in a custom entity or in a serialized variable. I'm inclined to use entities. We have a clear example in what we're doing with Salesforce Mappings, although this is much simpler. So we'll need a custom entity, E.g., mailchimp_activity_entity, which would have the following properties, with the first two being a unique key.
* entity type (key)
* bundle (key)
* email field/property
* status (enabled/disabled)

## Module structure
* `hook_menu()` will loop through any enabled entities and add a local task for showing activity, similar to how we're doing for the first pass for Users.
* Page callback would accept an entity type and a fully loaded entity as parameters.
* Load our custom entity based on the entity type and bundle.
* Use an entity metadata wrapper to get the email address.

The following code is a rough estimation of how this works:
```php
$wrapper = entity_metadata_wrapper($entity_type, $entity);
$mailchimp_activity_entity = mailchimp_activity_load_by_entity($wrapper->entityType(), $wrapper->type);
$email = $wrapper->{$mailchimp_activity_entity->email_property}->value();
```

Then use the email to get the activity.