<!--- TODO: Revisit this section, probably kick out the Open source Atlassian/Jira references. -->

We'd love to hear your feedback. *SciNote* was developed with the aim to be a collaborative open-source project, so please open new issues describing any bugs, feature requests or suggestions that you have.

> **DISCLAIMER: We firmly believe that our vision for the future of SciNote is the right one, therefore we reserve the right to accept OR reject any reported bugs and opened pull requests.**

### Non code-related feedback

This GitHub repository is a place to discuss *SciNote* source code. If you have any questions regarding usage of *SciNote*, tutorials, etc., please contact our support by sending an email to [support@scinote.net](mailto:support@scinote.net).

If we receive a lot of similar feedback, we will try to provide better instructions / readme-s / tutorials.

## Issue reporting

For issue reporting, please visit our [Jira page](https://scinote.atlassian.net). It is an open source Jira that requires no sign-up (you can report issues as anonymous user). Detailed instructions about issue reporting are documented there.

## Pull requests

We will consider high quality pull requests.

### Things to Keep in Mind

1. Whenever pull request requires additional work to be done on the client side (e.g. including a new Gem will requires calling of `make build`, adding database changes requires `rake db:migrate` task, ...), please specify that in the pull request description.

2. Whenever implementing changes to the database layer, make sure to apply changes on the following locations:
  * Code change/s inside `ActiveRecord`-s as needed,
  * Code database migrations that need to be:
    * **reversible** - this can be done by using `up` and `down` methods.
  * Fix model tests so they aren't potentially broken and (optionally) add new tests that will test the new functionality. Calling `rake test:models` **must result in 0 errors & 0 failures**.
  * *(related to model tests)* Fix the fixtures so they are in lieu with the database changes.
  * Fix the demo tutorial seeding method - [first_time_data_generator.rb](app/utilities/first_time_data_generator.rb), so it will auto-generate potential new changes.
  * When merging a database-related pull request, always make sure that [schema.rb](db/schema.rb) gets updated. This often means editing `schema.rb` by hand. Make sure all changes are persisted into this document, and that the schema version (`ActiveRecord::Schema.define(version: <version>)`) equals to the last migration in the application.
3. All contributions need to follow our [codestyle](#user-content-code-style). We use [Hound](https://houndci.com/repos), so all pull requests will automatically be reviewed for codestyle by Hound and raised comments for all code validations. With some exceptions (Hound is pricky on some occasions), all Hound comments must be resolved before a pull request can be merged into the codebase.

4. This [blog post](https://alexgaynor.net/2013/sep/26/effective-code-review/) from Alex Gaynor nicely explains the _whats_, _wheres_, and all the other things about quality pull requests, as well as how to open them and review them.

### Contributor License Agreement (CLA)

In order to accept your pull request, we need you to submit a CLA. You only need to do this once. If you are submitting a pull request for the first time, just let us know that you have completed the CLA and we can cross-check with your GitHub username.

[Complete your CLA here](https://www.clahub.com/agreements/biosistemika/scinote-web)

## Code style

<!--- TODO: This is old now, probably it should go out. -->

We keep SciNote's codebase consistent by using various code styling conventions. We want to keep this practice in the future, therefore all contributions should follow the below code styling rules provided by various linter configuration files:

* `Ruby` - [RuboCop](http://batsov.com/rubocop/) - [.rubocop.yml](https://github.com/biosistemika/scinote-web/blob/master/.rubocop.yml).
* `JavaScript` - [ESLint](http://eslint.org/) - [.eslintrc.json](https://github.com/biosistemika/scinote-web/blob/master/.eslintrc.json), [.jsbeautifyrc](https://github.com/biosistemika/scinote-web/blob/master/.jsbeautifyrc).
* `Sass` - [scss-lint](https://github.com/brigade/scss-lint) - [.scss-lint.yml](https://github.com/biosistemika/scinote-web/blob/master/.scss-lint.yml).

We suggest using [Atom](https://atom.io/), [SublimeText 3](https://www.sublimetext.com/3) or [Vim](http://www.vim.org/) for SciNote development, but you can of course use anything to your liking.

You are encouraged to install the [EditorConfig](http://editorconfig.org) plugin for your text editor / IDE to make sure your editor is properly configured in terms of indentation style / level and file encoding.

### Atom configuration

[Atom (1.16.0)](https://atom.io/) is an advanced text editor that supports all the mentioned linters. The code styling rules are included in the repository, and can be read by Atom's packages. Below is a list of packages/plugins that should get required linters working in _Atom_.

* [linter (2.1.4)](https://atom.io/packages/linter) - a base linter, which provides support for analysing code for potential code and styling errors and warnings.
* [linter-rubocop (2.1.1)](https://atom.io/packages/linter-rubocop) - this _Linter_ plugin provides an interface to [RuboCop (0.48.1)](http://batsov.com/rubocop/). It's a _Ruby_ static code analyzer, based on the community Ruby style guide.
* [linter-eslint (8.1.7)](https://atom.io/packages/linter-eslint) - this _Linter_ plugin for provides an interface to [ESLint](http://eslint.org/). It will be used with files that have the _JavaScript_ syntax. You also need to install [eslint-config-google](https://github.com/google/eslint-config-google) - _ESLint_ shareable config file for the Google coding style, on which our coding style is based.
* [linter-scss-lint (3.1.0)](https://atom.io/packages/linter-scss-lint) - this _Linter_ plugin provides an interface to [scss-lint (0.53.0)](https://github.com/brigade/scss-lint). It will be used with files that have the _SCSS_ syntax.
* [linter-erb (1.1.0)](https://atom.io/packages/linter-erb) - this package will lint your _ERB_ files in Atom by running them through `erb -x` and sending the output to `ruby -c` for checking.<br>
* [atom-beautify (0.29.23)](https://atom.io/packages/atom-beautify) - styles the code of _HTML_, _CSS_, _JavaScript_, _PHP_, _Python_, _Ruby_, _Java_, _C_, _C++_, _C#_, _Objective-C_, _CoffeeScript_, _TypeScript_, _Coldfusion_, _SQL_, and more. We only use it only for _ERB_ files, because _linter-erb_ linter plugin only does code semantic validation, but not code styling validation. After installation, inside _Atom_ go to this package's settings and check _Beautify On Save_ for _ERB_.<br>

> **NOTE**
> * In some cases (e.g. when using `do` with _ERB_ methods like `link_to`, i.e. `<%= link_to ... do %>`, if the statement part doesn't have additional parameters (if any) in one line) _linter-eslint_ linter plugin reports additional falsely errors. To avoid this, always double-save a file, and you'll only get _"unexpected end-of-input, expecting ')'"_ error at the last (blank) line of the file, which can be ignored, since this is an issue of this package.
> * Check if the file was formatted correctly, because things like `< / div>` won't get corrected by itself to `</div>`, and hence the whole file won't be formatted correctly, until you correct these kind of things manually.
> * Some line length may get longer than the maximum allowed when saving (and hence formatting on save), but this is OK, since this is again an issue of this package.