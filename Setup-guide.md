## Build & run

sciNote is developed in [Ruby on Rails](http://rubyonrails.org/). It also makes use of [Docker](https://www.docker.com/) technology, so the easiest way to run it is inside Docker containers.

### Prerequisites

* `make`,
* [Docker](https://www.docker.com/),
* [docker-compose](https://github.com/docker/compose).

### Quick start

The following are minimal steps needed to start sciNote in development environment:

1. Clone this Git repository onto your development machine.
2. Create a file `config/application.yml`. Populate it with mandatory environmental variables (see [environmental variables](#user-content-environmental-variables)).
3. In sciNote folder, run the following command: `make docker`. This can take a while, since Docker must first pull an image from the Internet, and then also install all neccesary Gems required by sciNote.
4. Once the Docker image is created, run `make cli` command. Once inside the running Docker container, run the following commands: `rake db:create` - `rake db:migrate` - `rake db:seed`. This should initialize the database and fill it with (very minimal) seed data.
5. Exit the Docker container by typing `exit`.
6. To start the server, run command `make run`. Wait until the server starts listening on port `3000`.
7. Inside another CLI window (also from sciNote folder), run command `make worker`. This command should start the background worker process which is used by sciNote for a lot of demanding tasks.
8. Open your favourite browser and navigate to [http://localhost:3000](http://localhost:3000/). Use the seeded administrator account from [seeds.rb](https://github.com/biosistemika/scinote-web/blob/master/db/seeds.rb) to login, or sign up for a new account.

### OS-specific Install Instructions

**Debian**

1. Install Docker and add user `1000` to the docker group as described [here](https://docs.docker.com/engine/installation/linux/debian/).
2. Install Docker Compose as described [here](https://docs.docker.com/compose/install/).
3. Follow [Quick Start Guide](#user-content-quick-start) above as user `1000`.

**Mac OS X**

1. Install command line developer tools (there are many resources online, like [this](http://osxdaily.com/2014/02/12/install-command-line-tools-mac-os-x/)).
2. Install Docker Toolbox as described [here](https://docs.docker.com/mac/step_one/).
3. Inside CLI, run `git clone https://github.com/biosistemika/scinote-web.git`.
4. Run Docker Quickstart Terminal (also described [here](https://docs.docker.com/mac/step_one/)).
5. Inside this terminal, navigate to cloned Git folder.
6. Follow the [Quick Start Guide](#user-content-quick-start) above.
7. When opening sciNote in browser, instead of navigating to `localhost:3000`, navigate to `<docker-machine-ip>:3000` (you can get the docker machine IP by running command `docker-machine ip default`).

**Windows XP, Vista, 7, 8**

There is currently no good way to deploy sciNote onto older Windows operating systems. You can run sciNote inside [Docker Machine](https://docs.docker.com/machine/overview/) - the trouble is that Docker Machine is basically a lightweight Linux [VirtualBox](www.virtualbox.org) VM inside which Docker runs, and is very slow (due to nested virtualization), as well as having problems with file system mounting.

**Windows 10**

On Windows 10, you can use [Docker for Windows](https://docs.docker.com/docker-for-windows/) - this will install Docker inside a Hyper-V container, which is much faster than Docker Machine. We still suggest to ramp-up the VM's memory to at least 4GB though (right click Docker icon in Windows taskbar -> `Settings...` -> `Advanced`).

1. Install latest version of [Docker for Windows](https://docs.docker.com/docker-for-windows/).
2. Check version of docker-compose by running `docker-compose -v` from command prompt. It needs to be at least version `1.9.0` for sciNote docker-compose scripts to work. If you have an older version of docker-compose, download newer version for Windows from [releases repository](https://github.com/docker/compose/releases), and overwrite the `.exe` file of current docker-compose (it should be located in `<docker-install-dir>/Docker/resources/bin` directory).
3. Follow the [Quick Start Guide](#user-content-quick-start) above.

> **Important!** As of right now, sciNote does not provide any Windows `make` script (Linux `make` command will not work on Windows), therefore you need to call docker-compose commands directly. See [Makefile](https://github.com/biosistemika/scinote-web/blob/master/Makefile) to inspect which docker-compose calls `make` commands execute.

### Docker structure

The main sciNote application runs in a Docker container called `web`. The database runs in a separate container, called `db`. This database container makes use of a special, persistent container called `dbdata`.

### Commands

Call `make` commands to build Docker images and build Rails environment, including database.

Following commands are available:

| Command        | Description                                                                                     |
|----------------|-------------------------------------------------------------------------------------------------|
| `make docker`  | Downloads the Docker image and build Gems. This should be called whenever `Gemfile` is changed. |
| `make db-cli`  | Runs a `/bin/bash` inside the `db` container.                                                   |
| `make run`     | Runs the `db` container & starts the Rails server in `web` container.                           |
| `make start`   | Runs the `db` container & starts the Rails server in `web` container in background.             |
| `make stop`    | Stops the `db` & `web` containers.                                                              |
| `make worker`  | Runs the `rake jobs:work` (worker process) in `web` container.                                  |
| `make cli`     | Runs a `/bin/bash` inside the `web` container.                                                  |
| `make tests`   | Execute all Rails tests.                                                                        |
| `make console` | Enters the Rails console in `web` container.                                                    |
| `make export`  | Zips the head of this Git repository into a `.tar.gz` file.                                     |

## Environmental variables

sciNote reads configuration parameters from system environment parameters. On production servers, this can be simply be system environmental variables, while for development, a file `config/application.yml` can be created to specify those variables.

The following table describes all available environmental variables for sciNote server.

| Variable                | Mandatory | Description |
|-------------------------|-----------|-------------|
| **General**             |           |             |
| SECRET_KEY_BASE         | Yes       | Random hash for Rails encryption. Can be generated by running `rake secret`. |
| PAPERCLIP_HASH_SECRET   | Yes       | Random key for generating Paperclip hash key for URLs. Can be generated via following Ruby function (from e.g. `irb`): `SecureRandom.base64(128)`. |
| ENABLE_TUTORIAL         | Yes       | Whether to display tutorial (and auto-generate demo project) to first-time users. Defaults to `false` on development, and to `true` on production. |
| **File storage**        |           |             |
| PAPERCLIP_STORAGE       | Yes       | Set to `'s3'` to store files on Amazon S3, or `'filesystem'` to store files on local server. If storing on S3, additional parameters need to be specified. |
| PAPERCLIP_DIRECT_UPLOAD | No*       | If storing files on Amazon S3, this must be set either to `1` (to upload files directly from client-side to S3, without passing through sciNote server) or to `0` (to upload files to S3 through sciNote server). |
| AWS_SECRET_ACCESS_KEY   | No*       | If storing files on Amazon S3, this must contain access key for accessing AWS S3 API. |
| AWS_ACCESS_KEY_ID       | No*       | If storing files on Amazon S3, this must contain access key ID for AWS S3. |
| S3_BUCKET               | No*       | If storing files on Amazon S3, this must contain S3 bucket on which files are stored. |
| AWS_REGION              | No*       | If storing files on Amazon S3, this must contain the AWS region. |
| **Mailer**              |           |             |
| MAIL_FROM               | Yes       | The **from** address for emails sent from sciNote. |
| MAIL_REPLYTO            | Yes       | The **reply to** address for emails sent from sciNote. |
| SMTP_ADDRESS            | Yes       | The server address of the SMTP mailer used for delivering emails generated in sciNote. |
| SMTP_PORT               | Yes       | The port of the SMTP server. Defaults to `587`. |
| SMTP_DOMAIN             | Yes       | The server domain of the SMTP mailer used for delivering emails generated in sciNote. |
| SMTP_USERNAME           | Yes       | The username for SMTP mailer used for delivering emails generated in sciNote. |
| SMTP_PASSWORD           | Yes       | The password for SMTP mailer used for delivering emails generated in sciNote. |
| MAIL_SERVER_URL         | Yes       | The root URL address of the actual sciNote server. This is used in sent emails to redirect user to the correct sciNote server URL. Defaults to `localhost`. |

## Rake tasks

### Delayed jobs

sciNote uses [delayed jobs](https://github.com/tobi/delayed_job) library to do background processing, mostly for the following tasks:
* Sending emails,
* Extracting text from uploaded files (*full-text* search),
* Generating introduction tutorials,
* Copying/cloning large database objects,
* etc.

Best option to run delayed jobs is inside a worker process. To start a background worker process that will execute delayed jobs, run the following command:
```
rake jobs:work
```
To clear all currently queued jobs, you can use the following command:
```
rake jobs:clear
```
> **Warning!** This is not advised to do on production environments.

### Adding users

To simplify adding of new users to the system, couple of special `rake` tasks have been created.

The first, `rake db:add_user` simply queries all the information for a specific user via STDIN, and then proceeds to create the user.

The second task, `rake db:load_users[file_path,create_orgs]` takes 2 parameters as an input:
* Path to `.yml` file containing list of users & organizations to be added. The YAML file needs to be structured properly - field names must match those in the database, users need to have a name `user_<id>`, and organizations name `org_<id>`. For an example load users file, see [db/load_users_template.yml](https://github.com/biosistemika/scinote-web/blob/master/db/load_users_template.yml) file.
* A boolean ('true' or 'false') whether to create individual teams for each user or not.

### Generating fake data

For testing purposes, two special tasks that will populate the database with randomized, fake data, have been implemented.

The first, `rake db:fake:generate`, will add fake data to an existing database. Since the algorithm that generates randomized data relies heavily on querying existing entries in database, use of this task is **not advisable**.

It is **much better** to use `rake db:fake` task, that will drop the database first, recreate it, and populate it with fake data afterwards.

### Web statistics

To check current login statistics of registered users, use `rake web_stats:login` task. To check the last login of any user to the system, use `rake web_stats:last_login` task.

### Clearing data

Execute `rake data:clean_temp_files` to remove all temporary files. Temporary files are used when importing samples.
Execute `rake data:clean_unconfirmed_users` to remove all users that registered, but never confirmed their email.
Calling `rake data:clean` will execute both above tasks.

### Notifications

To generate a new system notification that will be sent to all sciNote users, execute `rake notifications:new_system[title, message]`. Title & message can contain `HTML` tags.

## Mailer

sciNote needs a configured SMTP mail server to work properly. See [environmental variables](#user-content-environmental-variables) for configuration of the mailer.

## Deploy onto Heroku

Before deploying to Heroku, install heroku client as describe on offical website. To use existing heroku application, add new git remote repository.

```
git remote add heroku git@heroku.com:my-random-app-name.git
```

Or create new heroku application by executing following command.

```
heroku create
```

Add additional heroku buildpacks in the same order as specified in [.buildpacks](.buildpacks):

```
heroku buildpacks:add --index <i> <buildpack>
```

e.g. for adding graphviz write:

```
heroku buildpacks:add --index 2 https://github.com/weibeld/heroku-buildpack-graphviz.git
```

Before pushing to heroku master branch, some environmental variables should be set.

### Heroku environmental variables

For deployment of sciNote onto Heroku, additional environmental variables need to be specified.

| Variable                 | Mandatory | Description                                                                                |
|--------------------------|-----------|--------------------------------------------------------------------------------------------|
| SKYLIGHT_AUTHENTICATION  | No        | The API key for [Skylight](https://www.skylight.io/) code profiler, if choosing to use it. |
| LANG                     | Yes       | The default localization language (e.g. `en_US.UTF-8`).                                    |
| RAILS_ENV                | Yes       | Rails environment: `production`, `test` or `development`.                                  |
| RACK_ENV                 | Yes       | Rack environment: `production`, `test` or `development`.                                   |
| RAILS_SERVE_STATIC_FILES | Yes       | Whether to serve static files. Must be set to `enabled`.                                   |
| WEB_CONCURRENCY          | Yes       | The concurrency of the server. See Heroku specifications for details.                      |
| MAX_THREADS              | Yes       | The max. number of threads. See Heroku specifications for details.                         |
| PORT                     | Yes       | The port on which the application should run. See Heroku specifications for details.       |
| S3_HOST_NAME             | No*       | If storing files on Amazon S3, this must contain the S3 service host name.                 |
| RAILS_FORCE_SSL          | Yes       | If set to `1`, enforce SSL communication on all levels of application.                     |
| DATABASE_URL             | Yes       | Full URL for connecting to PostgreSQL database.                                            |

## Testing

In current version, only *model* tests are implemented for sciNote. To execute them, call `rake test:models`.

## Development environment

sciNote team uses [Atom](https://atom.io/) text editor for code writing. Using various _Atom_'s packages and their plugins, we guarantee code validation and styling consistency throughout the application. The code styling rules are included in the repository, and can be read by Atom's packages. They're also bound with [Hound](https://houndci.com/), which posts comments on code and style violations in [GitHub](https://github.com/) pull requests, allowing the team to better review and maintain a clean codebase. All Hound violations must be resolved before a pull request can be accepted/merged (note that some violations can be falsely reported as such, so exceptions which can be ignored may occur!). To ease this process, you should use development environment which checks your code for code and styling violations on the fly, i.e. before you make a pull request. We suggest using _Atom_, as packages (plugins) used by our team aren't guaranteed to exist and/or work for other text editors!

### Atom packages and their plugins

* [linter](https://atom.io/packages/linter) - a base linter, which provides support for analysing code for potential code and styling errors and warnings.
* [linter-rubocop](https://atom.io/packages/linter-rubocop) - this _Linter_ plugin for provides an interface to [RuboCop](http://batsov.com/rubocop/). It's a _Ruby_ static code analyzer, based on the community Ruby style guide.
* [linter-eslint](https://atom.io/packages/linter-eslint) - this _Linter_ plugin for provides an interface to [ESLint](http://eslint.org/). It will be used with files that have the _JavaScript_ syntax. You also need to install [eslint-config-google](https://github.com/google/eslint-config-google) - _ESLint_ shareable config file for the Google coding style, on which our coding style is based.
* [linter-scss-lint](https://atom.io/packages/linter-scss-lint) - this _Linter_ plugin provides an interface to [scsslint](https://github.com/brigade/scss-lint). It will be used with files that have the _SCSS_ syntax.
* [linter-erb](https://atom.io/packages/linter-erb) - this package will lint your _ERB_ files in Atom by running them through `erb -x` and sending the output to `ruby -c` for checking.<br>
* [atom-beautify](https://atom.io/packages/atom-beautify) - styles the code of _HTML_, _CSS_, _JavaScript_, _PHP_, _Python_, _Ruby_, _Java_, _C_, _C++_, _C#_, _Objective-C_, _CoffeeScript_, _TypeScript_, _Coldfusion_, _SQL_, and more. We only use it only for _ERB_ files, because _linter-erb_ linter plugin only does code semantic validation, but not code styling validation. After installation, inside _Atom_ go to this package's settings and check _Beautify On Save_ for _ERB_.<br>
**NOTE**:
 * In some cases (e.g. when using `do` with _ERB_ methods like `link_to`, i.e. `<%= link_to ... do %>`, if the statement part doesn't have additional parameters (if any) in one line) _linter-eslint_ linter plugin reports additional falsely errors. To avoid this, always double-save a file, and you'll only get _"unexpected end-of-input, expecting ')'"_ error at the last (blank) line of the file, which can be ignored, since this is an issue of this package.
 * Check if the file was formatted correctly, because things like `< / div>` won't get corrected by itself to `</div>`, and hence the whole file won't be formatted correctly, until you correct these kind of things manually.
 * Some line length may get longer than the maximum allowed when saving (and hence formatting on save), but this is OK, since this is again an issue of this package.