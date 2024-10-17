# Continuous integration

The aims of this document is to explains how continuous integration is set up inside this project to ensure automatic code checks when new commits are pushed to the github repository.

## Context

Previously (before January 2022), this project was setup with travis-ci.org integration, but due to travis commercial plan changed (migration from free `.org` to paid solution `.com`, see  https://docs.moodle.org/dev/Travis_integration) the team decided to move to an open source alternative : [Github Actions integration](https://docs.moodle.org/dev/Github_actions_integration).

To operate this change in our repository, [moodle-plugin-ci](https://moodlehq.github.io/moodle-plugin-ci/) recommendations were followed.

# In practice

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



## References

* https://docs.moodle.org/dev/Github_actions_integration
* https://moodlehq.github.io/moodle-plugin-ci/
* https://moodlehq.github.io/moodle-plugin-ci/GHAFileExplained.html

## Fixing Errors/warnings

To detect problem before pushing to repository, some tools may help.

### Code Checker

Install [local_codechecker](https://github.com/moodlehq/moodle-local_codechecker) plugin, which is a wrapper to [CodeSniffer project](https://github.com/squizlabs/PHP_CodeSniffer), to your Moodle platform.

This plugin may be used from your Moodle web interface (visit `https://your_moodle_url/local/codechecker/`).

CLI operations, however, are more practicals, as they also allows launch of automatic fixes.

Tests can be run with

```sh
cd /path/to/moodle/root/folder
php local/codechecker/vendor/squizlabs/php_codesniffer/bin/phpcs --config-set default_standard moodle
php local/codechecker/vendor/squizlabs/php_codesniffer/bin/phpcs admin/tool/attestoodle
```

And re-run as many time as needed by reexecuting the last command.

[!NOTE]
To run tests on only one php file, its path can be added at the end of the command (for instance `php local/codechecker/vendor/squizlabs/php_codesniffer/bin/phpcs admin/tool/attestoodle/lib.php`).

Automatic corrections can be done with

```sh
php local/codechecker/vendor/squizlabs/php_codesniffer/bin/phpcbf -v -p admin/tool/attestoodle/
```

## Troubleshooting

### limited Personal Access Token (PAT)

if `git push` to github repository failed with such error message :

>  ! [remote rejected] essai_gituhb_action -> essai_gituhb_action (refusing to allow a Personal Access Token to create or update workflow `.github/workflows/moodle-ci.yml` without `workflow` scope)

It means your PAT needs to be extended to accept workflow. On github, once logged in, go to `Settings`, `developer settings`, `Personnal Access Token`, then click on your PAT to modify it. Tick `workflow` and save.