# Continuous integration

The aims of this document is to explains how continuous integration is set up inside this project to ensure automatic code checks and release update when new commits are pushed to the github repository.

2 workflows are integrated

* Checks versus Moodle rules
* Automatic release publication on Moodle.org

See https://docs.moodle.org/dev/Github_actions_integration for generic information about CI on github.


## Moodle checks

### Context

Previously (before January 2022), this project was setup with travis-ci.org integration, but due to travis commercial plan changed (migration from free `.org` to paid solution `.com`, see  https://docs.moodle.org/dev/Travis_integration) the team decided to move to an open source alternative : [Github Actions integration](https://docs.moodle.org/dev/Github_actions_integration).

To operate this change in our repository, [moodle-plugin-ci](https://moodlehq.github.io/moodle-plugin-ci/) recommendations were followed.

### Inside the repository

* `.github/workflows/moodle-ci.yml` file was added
* `.travis.yml` was suppressed

### On the Github server

When viewing the commits list a new mark is present close to each commit, telling if automated tests failed (red mark) or succeeded (green mark) when this new commit was pushed.

![](images/github_actions_marks.png)

Clicking on this mark will open a detailed description of automated tests results for this commit.

Note : **Pull Request with failed CI tests shouldn't be accepted !**

Results can also be seen by viewing the `Actions` tab :

![](images/github_actions_tab.png)


### References

* https://moodlehq.github.io/moodle-plugin-ci/
* https://moodlehq.github.io/moodle-plugin-ci/GHAFileExplained.html

### Fixing Errors/warnings before push

To detect problem before pushing to repository, some tools may help.

Moodle use [Moodle pluginCode CI](https://moodlehq.github.io/moodle-plugin-ci/) to check new commits from its continuous integration chain on github.

Moodle plugin CI use different tools to make various checks. [CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer) is one of them.

Thoses tools can be used locally before pushing to github and detect problems earlier.

#### Moodle plugin CI Local install 

Moodle plugin CI can be installed locally on the server to be used via CLI directly. Thus it can be used to run all tests, including CodeSniffer tests **and automatic fixs**, but not only.

See chapter "Using in a Local Dev Environment" in page https://moodlehq.github.io/moodle-plugin-ci/.

Once installed, for instance as .phar closed to the `moodle/` directory, you can run CodeSniffer tests on our plugin as follows

```sh
cd /path/to/moodle/root/folder
php ../moodle-plugin-ci.phar phpcs admin/tool/attestoodle/
```

[!NOTE]
The path used as argument should be a plugin path only.

Automatic corrections can be done with
```sh
php ../moodle-plugin-ci.phar phpcbf -v admin/tool/attestoodle/
```


#### CodeSniffer only

It can be installed indirectly with a specific Moodle plugin, [local_codechecker](https://github.com/moodlehq/moodle-local_codechecker), which is a wrapper to [CodeSniffer project](https://github.com/squizlabs/PHP_CodeSniffer).

This plugin may be used from your Moodle web interface (visit `https://your_moodle_url/local/codechecker/`).

CLI operations, however, are more practicals, as they allows more commands.

Tests can be run, for instance, with

```sh
cd /path/to/moodle/root/folder
php local/codechecker/vendor/squizlabs/php_codesniffer/bin/phpcs --config-set default_standard moodle
php local/codechecker/vendor/squizlabs/php_codesniffer/bin/phpcs admin/tool/attestoodle
```

And re-run as many time as needed by reexecuting the last command.

[!NOTE]
To run tests on only one php file, its path can be added at the end of the command (for instance `php local/codechecker/vendor/squizlabs/php_codesniffer/bin/phpcs admin/tool/attestoodle/lib.php`).

Automatic corrections can be done as well with `php local/codechecker/vendor/squizlabs/php_codesniffer/bin/phpcbf`.


## Automatic release publication

Since realease v1.10.1 (specifically commit [3484cb4](https://github.com/grp-attestoodle/moodle-tool_attestoodle/commit/3484cb4ff4848062b153e4a705b8bf322470e5e8)), each release tag push to our github repository, trigger a github workflow that create automatically a new release on [moodle.org]( https://moodle.org/plugins/tool_attestoodle). 

This workflow is defined by 

* `.github/workflows/moodle-release.yml`

This file has been copied from [moodle-plugin-release](https://github.com/moodlehq/moodle-plugin-release/tree/main) project repository.

### Mise à jour de la compatibilité de versions Moodle

When the new release is pushed to moodle.org, `version.php` is automatically analyzed to create the list of Moodle compatible versions.

`$plugin->supported` value will determine which set of Moodle releases will be displayed as compatibles on the [Attestoodle plugin home page](https://moodle.org/plugins/tool_attestoodle) on moodle.org.

See 

* official doc on [version.php](https://moodledev.io/docs/4.4/apis/commonfiles/version.php)

## Troubleshooting

### limited Personal Access Token (PAT)

if `git push` to github repository failed with such error message :

>  ! [remote rejected] essai_gituhb_action -> essai_gituhb_action (refusing to allow a Personal Access Token to create or update workflow `.github/workflows/moodle-ci.yml` without `workflow` scope)

It means your PAT needs to be extended to accept workflow. On github, once logged in, go to `Settings`, `developer settings`, `Personnal Access Token`, then click on your PAT to modify it. Tick `workflow` and save.