## How to deploy SciNote onto Heroku

<!--- TODO: This needs to be revisited, and this could maybe be packaged as a sub-section to Production mode. -->

Before deploying to Heroku, install heroku client as describe on offical website. To use existing heroku application, add new git remote repository.

```
git remote add heroku git@heroku.com:my-random-app-name.git
```

Or create new heroku application by executing following command.

```
heroku create
```

Add additional heroku buildpacks in the same order as specified in [.buildpacks](https://github.com/biosistemika/scinote-web/blob/master/.buildpacks):

```
heroku buildpacks:add --index <i> <buildpack>
```

e.g. for adding graphviz write:

```
heroku buildpacks:add --index 2 https://github.com/weibeld/heroku-buildpack-graphviz.git
```

Before pushing to heroku master branch, some environmental variables should be set.

### Heroku environmental variables

For deployment of SciNote onto Heroku, additional environmental variables need to be specified.

| Variable | Mandatory | Description |
|--------  |-----------|-------------|
| LANG | Yes | The default localization language (e.g. `en_US.UTF-8`). |
| RAILS_ENV | Yes | Rails environment: `production`, `test` or `development`. |
| RACK_ENV | Yes | Rack environment: `production`, `test` or `development`. |
| RAILS_SERVE_STATIC_FILES | Yes | Whether to serve static files. Must be set to `enabled`. |
| WEB_CONCURRENCY | Yes | The concurrency of the server. See Heroku specifications for details. |
| MAX_THREADS | Yes | The max. number of threads. See Heroku specifications for details. |
| PORT | Yes | The port on which the application should run. See Heroku specifications for details. |
| RAILS_FORCE_SSL | Yes | If set to `1`, enforce SSL communication on all levels of application. |
| DATABASE_URL | Yes | Full URL for connecting to PostgreSQL database. |
| **Whacamole** | | |
| HEROKU_APP_NAME | No* | If using [Whacamole](https://github.com/arches/whacamole), the deployed Heroku app name. |
| HEROKU_API_TOKEN | No* | If using [Whacamole](https://github.com/arches/whacamole), the Heroku API token. |
| WHACAMOLE_DYNO_RESTART_THRESHOLD | No* | If using [Whacamole](https://github.com/arches/whacamole), the threshold when to restart the dyno. |
| WHACAMOLE_DYNO_RESTART_TIME_IN_SEC | No* | If using [Whacamole](https://github.com/arches/whacamole), the period of time after which to restart the dyno/s. |