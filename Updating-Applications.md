## Running AutoPkg Generated Commands

The JC-AutoPkg-Importer dynamically generates a JumpCloud Command from an AutoPkg recipe. Generated commands are designed to be run once per system. If a system were to install an application with a command, the system should be removed from the command target list to avoid running the same application install multiple times.

The default behavior of the generated commands is to run the command once per system in the associated system group.

Running one of the example recipes should generate a command and corresponding system group. The [Firefox recipe](recipe_overrides/Firefox.jumpcloud.recipe) for example, generates both a command and group titled "AutoPkg-Firefox-76.0.1". In the screenshot below, the command is selected, the corresponding system group is bound to the command.

![firefox example](images/firefox_command.png)

Any systems added to the "AutoPkg-Firefox-76.0.1" group are thus associated with the "AutoPkg-Firefox-76.0.1" command. When the command is run on a system in that group, that system is then removed from the group meaning any remaining systems in the system group still require the update or application install.

### Updating system groups

The group membership of a corresponding AutoPkg group in JumpCloud can be updated by re-running a recipe. The JC-AutoPkg-Importer will update group membership based on the [JC_Type](Deployment-Scenarios.md) specified in each recipe override.

Suppose the [Firefox recipe](recipe_overrides/Firefox.jumpcloud.recipe) had already been run and auto generated the group and command in a JumpCloud tenant. Running the same recipe would check for changes in group membership. If a local admin had updated their Firefox app to the latest version on their own schedule, the rerun of the recipe would remove their system out of the system group.

The screenshot below displays the expected behavior when a recipe is run a second time, group membership is recalculated for the application and latest version.

![firefox command example](images/firefox_autopkg_run.png)

If an application is updated, the JC-AutoPkg-Importer uploads the new version to the S3 bucket and generates new commands and system groups for the latest version of the application. Older version commands and system groups can be manually deleted.

![firefox command past versions](images/firefox_versions.png)

## Running Commands

The name of the command and corresponding system group are used to identify the command and group during subsequent recipe runs.

The generated command triggers and timeout settings can be customized after it's created. To learn more about commands, check out the [getting started with commands](https://support.jumpcloud.com/support/s/article/getting-started-commands-2019-08-21-10-36-47) guide on JumpCloud's support site.
