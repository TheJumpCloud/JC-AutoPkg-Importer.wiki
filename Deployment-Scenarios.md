## JC-AutoPkg Run Types

The JumpCloud AutoPkg Importer can be invoked to run in several different ways. The JC_TYPE variable can be passed the value of "self", "auto", "update" or "manual".

### Self

This type of AutoPkg run builds a group and command based on the JC_SYSGROUP variable. Given that System Insights is required to query systems for applications, a JC_TYPE of self would not invoke System Insights for this task. Manual assignment of systems would be required.

### Auto

This type of AutoPkg run queries systems in your organization and cross references the title and version of applications on systems with the title of software from an AutoPkg recipe. For example running the Firefox recipe would query JumpCloud systems for the following:
Does the system have Firefox?
Is the installed version of Firefox up to date (based on the recipe definition)?

If a system does not have Firefox or if a system has an out-of-date version of Firefox, it would be added to the group. Systems assigned to this group and corresponding command are scheduled to run the command once. After the command runs, the system is removed from the the group.

### Update

This type of AutoPkg run builds a system group (if it does not exist) and only adds systems which currently have the AutoPkg app installed. Those systems who's version of the app are out of data are kept in the system group. This run type can remove systems without the specified app from the system group if the group exists and systems without the group are in that group. Admins who only wish to update systems with an app can use the update type to run app updates.

### Manual

This type of AutoPkg run builds a command only.

## Deployment Scenarios

The following example scenarios are written to help explain the difference and advantages between the Self, Auto and Update JC-AutoPkg runs.

### Deploy an application to a group of systems

Suppose the employees in an organization requested that VisualStudioCode be installed on all the developer systems. A JumpCloud administrator could run the [VisualStudioCode Recipe](recipe_overrides/VisualStudioCode.jumpcloud.recipe) with the JC_Type set to "Self".

The recipe would run, check for the latest version of the App, upload the .pkg file to the specified S3 bucket and create a command and associated empty system group both titled "AutoPkg-VisualStudio-Code-1.45.1".

Developer systems could then be manually assigned to the "AutoPkg-VisualStudio-Code-1.45.1" system group. The "AutoPkg-VisualStudio-Code-1.45.1" command could then be run to install Visual Studio Code on all of those systems.

Systems that have successfully installed the VisualStudioCode-1.45.1.pkg with the auto generated command will be removed from the "AutoPkg-VisualStudio-Code-1.45.1" and added to the "AutoPkg-VisualStudio-Code-1.45.1-Completed" group. The two groups help keep track of which systems have and have not yet run the command.

In this example, the systems are manually assigned. The JC_Type of self does not assign systems to the group created during the AutoPkg recipe run.

### Update an application across a group of systems

Suppose Slack was installed on all systems in an organization. If Slack released an update and a JumpCloud administrator wanted to push that update to all of the systems in an organization. The [Slack Recipe](recipe_overrides/Slack.jumpcloud.recipe) with JC_Type set to "update" could be run.

The recipe would run, check for the latest version of Slack, upload the .pkg file to the specified S3 bucket and create a command and associated a system group both titled "AutoPkg-Slack-Code-4.6.0". Where 4.6.0 is the latest version of Slack.

Systems that do not have Slack version 4.6.0 would be added to the system group titled "AutoPkg-Slack-Code-4.6.0".

In this example, system insights data is used to compare application versions. Groups are automatically populated so the "AutoPkg-Slack-Code-4.6.0" command can be run without the need to manually add systems.

Systems that have successfully installed the AutoPkg-Slack-Code-4.6.0.pkg with the auto generated command will be removed from the "AutoPkg-Slack-Code-4.6.0" and added to the "AutoPkg-Slack-Code-4.6.0" group. The two groups help keep track of which systems have and have not yet run the command.

### Push an application to all systems in an organization

Suppose Slack was installed on **some** systems in an organization. If a JumpCloud administrator wanted to push Slack to all of the systems in an organization. The [Slack Recipe](recipe_overrides/Slack.jumpcloud.recipe) with JC_Type set to "auto" could be run.

The recipe would run, check for the latest version of Slack, upload the .pkg file to the specified S3 bucket and create a command and associated a system group both titled "AutoPkg-Slack-Code-4.6.0". Where 4.6.0 is the latest version of Slack.

Systems that do not have Slack version 4.6.0 would be added to the system group titled "AutoPkg-Slack-Code-4.6.0". In addition, systems that didn't have Slack installed would also be added to the system group "AutoPkg-Slack-Code-4.6.0"

In this example, system insights data is used to compare application versions. Groups are automatically populated so the "AutoPkg-Slack-Code-4.6.0" command can be run without the need to manually add systems.

In this example, system insights data is used to check application versions and if applications are installed on systems. Groups are automatically populated so the "AutoPkg-Slack-Code-4.6.0" command can be run without the need to manually add systems.

Systems that have successfully installed the AutoPkg-Slack-Code-4.6.0.pkg with the auto generated command will be removed from the "AutoPkg-Slack-Code-4.6.0" and added to the "AutoPkg-Slack-Code-4.6.0" group. The two groups help keep track of which systems have and have not yet run the command.