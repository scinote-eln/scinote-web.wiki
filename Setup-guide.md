## Build & run

For instructions on how to build & run SciNote - including minimal **quick-start** setup - visit [Build & run](Build-&-run) section.

## Environmental variables

SciNote is configured using environmental variables. To see list of available variables, and a minimal `application.yml` file, visit [Environmental variables](Environmental-variables) section.

## Production mode (in Docker containers)

To run SciNote in production mode (in Docker containers), visit the [Production mode](Production-mode) section.

## Rake/rails tasks

SciNote server uses `rake`/`rails` tasks for various operations. For details regarding `rake`/`rails` tasks, when to run them and how to set them up, visit the [Rake/rails tasks](Rake-rails-tasks) section.

## Mailer

SciNote needs a configured SMTP mail server to work properly. See [environmental variables](../Environmental-variables) for configuration of the mailer.

## Office Online integration

SciNote can be integrated with an Office Online Server to enable viewing and edition of documents directly in the browser. To enable this integration using the Microsoft Office Online servers, you will need to join the [Office Cloud Storage Partner Program](https://dev.office.com/programs/officecloudstorage) and set up the `WOPI_*` environment variables.

## Heroku

It's fairly simple to deploy SciNote onto [Heroku](https://www.heroku.com/). See the [Heroku](Heroku) section for details.

## Testing

In current version, only *model* tests are implemented for SciNote. To execute them, call `rails test:models`.