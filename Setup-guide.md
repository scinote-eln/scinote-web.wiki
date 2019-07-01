## Technical overview

To view the technical overview of SciNote, its architectural components, and everything related to containerization, visit [Technical overview section](Technical-overview).

## Build & run (development mode)

For instructions on how to build & run SciNote - including minimal **quick-start** setup - visit [Build & run section](Build-&-run).

## Environmental variables

SciNote is configured using environmental variables. To see list of available variables, and a minimal `application.yml` file, visit [Environmental variables section](Environmental-variables).

## Production mode

To host SciNote on a server, and run it in production mode (in Docker containers), visit the [Production mode section](Production-mode).

## Rake tasks

SciNote server uses `rake`/`rails` tasks for various operations. For details regarding `rake`/`rails` tasks, when to run them and how to set them up, visit the [Rake tasks section](Rake-tasks).

## Mailer

<!--- TODO: Just for organization, I'd suggest to move this to a separate page/section. Even if it's small. -->

SciNote needs a configured SMTP mail server to work properly. See [environmental variables](Environmental-variables) for configuration of the mailer.

## Office Online integration

<!--- TODO: I think integrations generally need to be packaged into its own section (e.g. also we're adding Protocols.io integration, and possibly more, into the Core.). -->

SciNote can be integrated with an Office Online Server to enable viewing and edition of documents directly in the browser. To enable this integration using the Microsoft Office Online servers, you will need to join the [Office Cloud Storage Partner Program](https://dev.office.com/programs/officecloudstorage) and set up the `WOPI_*` environment variables.

## Heroku

It's fairly simple to deploy SciNote onto [Heroku](https://www.heroku.com/). See the [Heroku section](Heroku) for details.

## Testing

There is an automated test suite available for SciNote. See [Testing section](Testing) for details.