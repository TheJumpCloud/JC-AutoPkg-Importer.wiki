## Verbose logging

The JC-AutoPkg-Importer will optionally log additional output if an AutoPkg recipe is run with any verbosity setting. By default, verbose logging is disabled. Invoking an AutoPkg recipe override with any level of verbosity will trigger additional verbose output to the terminal window.

```bash
autopkg run Firefox.jumpcloud.recipe -v
```

## Performance troubleshooting

The JC-AutoPkg-Importer was designed to help automate some of the manual work required to group systems. Running a recipe override with JC_TYPE of "auto" or "update" will query system insights data for every system in an organization. This could take a while depending on the number of systems in an organization.

Bulk assignment of systems can be processed through the [JumpCloud PowerShell module](https://github.com/TheJumpCloud/support/wiki). If a recipe override JC_Type is set to "self", only the corresponding system groups are created, systems are not queried for Application installation information. It's quite possible that large organizations may want to assign systems to the auto generated system groups after running a JC-AutoPkg-Importer recipe.

## Name Dependancies

The JC-AutoPkg-Importer relies on matching system group names and command names. The JC_SYSGROUP variable controls how the generated system groups and commands are named. Editing the name of either the system groups or commands after they are built will generally create duplicate groups and commands if a same recipe override is run again.

## Cleaning up old commands and groups

The default action of the JC_SYSGROUP is to name the system groups and command with the AutoPkg-NameOfPkg-VersionOfPkg syntax. If multiple packages are managed through the JC-AutoPkg-Importer, the search term "AutoPkg" can be used to identify all system groups or commands generated with the JC-AutoPkg-Importer. Older versions of system groups or commands can be easily deleted through the JumpCloud Console.

## Errors or suggestions

Check the parent recipe, it's quire possible that something changed and a parent recipe may not operate as expected. If the issue can be traced to expected behavior of the JC-AutoPkg-Importer, please open an issue on the GitHub repository.
