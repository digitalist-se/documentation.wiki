You'll be a wizard after reading this, yeah!

## Set up a local new environemnt of Drupal 8 + Lando
1. install Lando <https://docs.devwithlando.io/installation/installing.html>
2. Run composer to get Drupal 8  `composer create-project drupal-composer/drupal-project:8.x-dev [Folder-name] --stability dev --no-interaction`
3. cd into your new local folder [Folder-name]
4. `lando init`
5. `lando start`
6. `lando drush si --account-name="admin" --account-pass="admin" --site-name="json" --db-url="mysql://drupal8:drupal8@database/drupal8" --locale=en --notify -y`
7. Rock on your new local environment.

Here we will have a quick guide with most common things we use and links to documentation.

# Logs in Lando
[Lando documentation for Logs](https://docs.devwithlando.io/cli/logs.html)

`lando logs -t -f`
