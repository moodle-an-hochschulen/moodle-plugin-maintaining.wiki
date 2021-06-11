# Preface

* This step-by-step tutorial was built based on existing best practices. Please follow it as much as possible, but do not hesitate to diverge from the given steps if necessary for your particular plugin upgrade work. However, if you diverge in any way, please check always if this tutorial should be updated based on your scenario.

* The given version numbers and URLs are for upgrading to Moodle 3.11. Please adapt your reading to future Moodle versions on-the-fly.

# Backlog review

* Review existing Github issues and evaluate if you want / should solve them before / within your upgrade work for the new major release.

* Handle all necessary tasks which have been identified to be handled _before_ the major upgrade. For example a bugfix which should be fixed in the current plugin version as well.

# Technical upgrade preparation

* Create an issue on Github for the upgrade work
    * The issue name should be something like 'Upgrade plugin to Moodle 3.11'.
    * This issue will be the place for discussions about the upgrade work
    * It will also be a public signal that the upgrade work is being done by you.

* In the case that you do not have write permissions to the plugin's Github repository, create a fork of the repository on Github.

* Create a working branch for the upgrade work which is branched from the `master` branch.
```
git checkout master
git branch issue-42-upgrade-to-311
```

# Organizational upgrade preparation

* Review the official release notes and check if there is anything which you have to consider within your upgrade work. Look particularly at:
    * The [official release notes page](https://docs.moodle.org/dev/Moodle_3.11_release_notes) and there at the section 'for developers'
    * The [official upgrading instructions page](https://docs.moodle.org/311/en/Upgrading)
    * Ideally, you are also aware of the [general important changes in this Moodle major release](https://docs.moodle.org/311/en/New_features)

* Review the upgrade.txt files in the Moodle codebase and check if there is anything which you have to consider within your upgrade work.
    * Go to https://github.com/moodle/moodle/find/master
    * Search for `upgrade.txt`
    * Review the upgrade.txt file for the plugin type of the plugin which you want to upgrade
    * Additionally, review the upgrade.txt files for relevant APIs like `lib/upgrade.txt`, `user/upgrade.txt`, `admin/upgrade.txt`, or `cache/upgrade.txt`.

* If your plugin is producing any UI components, have a look at 'theme/upgrade.txt` as well and ideally do a diff of `/theme/boost` to get a feeling if recent changes in `theme_boost` could affect the appearance of your plugin.

* If your plugin has dependencies to any other plugins or has been created as a derivative of another plugin, review the changes / the diffs of the other plugin which have happened in the meantime to see if you have to consider anything within your upgrade work. 

# Upgrading the plugin

* Checkout your working branch.
```
git checkout issue-42-upgrade-to-311
```

* Modify `.github/workflows/moodle-plugin-ci.yml`
    * Upgrade the Moodle major branch:
      ```
      -        moodle-branch: ['MOODLE_310_STABLE']
      +        moodle-branch: ['MOODLE_311_STABLE']
      ```

* Modify `README.md`
    * Upgrade the required version:
      ```
      -This plugin requires Moodle 3.10+
      +This plugin requires Moodle 3.11+
      ```

* Modify `version.php`
   * Upgrade the required Moodle core version and the supported Moodle core version:
     ```
     -$plugin->requires = 2020110900;
     +$plugin->requires = 2021051700;
     -$plugin->supported = [310, 310];
     +$plugin->supported = [311, 311];
     ```
     where the required version number is set to the internal Moodle version number of the new Moodle major version which can be found in the [Moodle releases list](https://docs.moodle.org/dev/Releases). Do not change the `$plugin->version` number and `$plugin->release` string yet.

* Modify `CHANGES.md`
    * Add a new section which will hold the changelog of all changes until the next release:
      ```
       Changes
       -------
 
      +### Unreleased
      +
      +* 2021-06-01 - Prepare compatibility for Moodle 3.11.
      +
       ### v3.10-r2
      ```

* Commit these changes.
```
git commit -a -m 'Prepare compatibility for Moodle 3.11'
```

* Handle all necessary tasks which have been identified in the previous section to be handled _during_ the major upgrade.
    * Don't forget to make individual CHANGES.md entries for these tasks
    * Don't forget to make individual commits for these tasks

* Modify `version.php`
   * Upgrade the plugin version number and the release string:
     ```
     -$plugin->version = 2020110900;
     +$plugin->version = 2021051700;
     -$plugin->release = v3.10-r1;
     +$plugin->release = v3.11-r1;
     ```
     where the version number is set to the same number as `$plugin->requires`. Please note that following minor plugin updates will then just increment the last two digits of the version number [just like Moodle core does](https://docs.moodle.org/dev/Moodle_versions#How_to_increment_version_numbers_in_core).

* Modify `CHANGES.md`
    * Update the heading for the release:
      ```
      -### Unreleased
      -### Release v3.11-r1
      ```

* Commit these changes
```
git commit -a -m 'Release v3.11-r1'
```

* Push your working branch to Github
```
git push origin issue-42-upgrade-to-311
```

* Wait for the Github Actions run to finish. 
    * Look at the Github Actions log
    * If there are any errors or problems reported in the Github Actions log, fix them and push the branch again to Github. This applies both for errors and problems which you have introduced with your recent changes and errors and problems which have be triggered by upstream changes in Moodle core.

* While waiting for Github Actions to finish, do some manual tests of the upgraded plugin on a Moodle installation with the target Moodle core version. Especially have a look at the appearance of the plugin widgets as the design and styles are not covered yet by automated tests. If you see any weird UI components, please fix them. If you see any plugin functionality being broken, please fix it and add a new automated test to increase the test coverage for the broken functionality.

* As soon as Github Actions is all-green and you are confident with your manual testing, you are ready to proceed.

* In the case that you are working on a forked repository, you can now create a pull request and wait for the plugin maintainer to handle it. Afterwards, you are done now completely. Otherwise, if you are the plugin maintainer, you can go on and publish the release officially.

* Merge your working branch into the `master` branch and push the `master` branch to Github.
```
git checkout master
git merge issue-42-upgrade-to-311
git push origin master
```

* Delete your working branch locally and especially from Github
```
git branch -d issue-42-upgrade-to-311
git push origin --delete issue-42-upgrade-to-311
```

* Create a release branch which is based on the `master`branch.
```
git checkout master
git branch MOODLE_311_STABLE
```

* Push this release branch to Github as well.
```
git push origin MOODLE_311_STABLE
```

* Tag the new release version in the release branch and push the tag to Github
```
git checkout MOODLE_311_STABLE
git tag v3.11-r1
git push origin MOODLE_311_STABLE --tags
```
The Git tag is used to publish the new release on moodle.org easily in the next step.

# Releasing the new plugin release on moodle.org

* Go to the plugin repository page
    * Go to https://moodle.org/plugins and login with your moodle.org credentials
    * Go to the plugin overview page of the plugin which you just have upgraded, for example https://moodle.org/plugins/local_staticpage
    * Click on the `Developer zone` tab. If you do not see this tab, you do not have permissions to maintain the plugin yet. Please get in touch with the existing plugin maintainers first.
    * Click on the `Add a new version` button

* Fill the new version form
    * Pick the Github tag which you have just created from the dropdown and click the `Release` button
    * Wait until a .zip file has been added automatically to the filepicker
    * Click the `Continue` button

* Verify the new plugin version
    * On the following page, verify all entries thorougly.
    * Remember that, as soon as you have published the new plugin version, you cannot fully unpublish the new version anymore. You can just hide it.
    * Click the `Add a new version` button

# Aftermath

* If you have introduced any new strings to the plugin's language pack or have changed any existing strings, you should now update / translate them to german in [AMOS](https://lang.moodle.org/). Explaining the usage of AMOS is out of scope of this tutorial. 

* Close the Github issue for the upgrading job, referencing the new published version.

* Deploy and use the new plugin version whereever you are running the plugin.