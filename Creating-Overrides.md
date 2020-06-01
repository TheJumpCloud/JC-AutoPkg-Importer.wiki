## AutoPkg Overrides

[Recipe Overrides](https://github.com/autopkg/autopkg/wiki/Recipe-Overrides) allow for additional package automation steps or configuration changes from a parent recipe. Creating overrides of a particular package enables the JC-AutoPkg-Importer to ingest any .pkg recipe. An override configured to run the JC-AutoPkg-Importer, would run the same parent recipe and pass variables into the JC-AutoPkg-Importer to create commands in JumpCloud and upload a .pkg file to an AWS S3 Bucket.

To create an override of a package, user the ```make-override``` verb to generate an override file.

```bash
autopkg make-override Firefox.pkg
Override file saved to /Users/Administrator/Library/AutoPkg/RecipeOverrides/Firefox.pkg.recipe.
```

The override file is saved to /Users/Administrator/Library/AutoPkg/RecipeOverrides/Firefox.pkg.recipe and can be modified to run the JC-AutoPkg-Importer by adding the "Process" block lines directly below a ParentRecipe key string pair.

```XML
<key>ParentRecipe</key>
<string>com.github.autopkg.AutoPkgGitMaster</string>
```

Copy and paste the following code block into a recipe override below the "ParentRecipe" key string pair

```XML
<key>Process</key>
<array>
    <dict>
        <key>Processor</key>
        <string>JumpCloudImporter</string>
        <key>Arguments</key>
        <dict>
            <key>JC_DIST</key>
            <string>AWS</string>
            <key>JC_SYSGROUP</key>
            <string>AutoPkg-%NAME%-%version%</string>
            <key>JC_TYPE</key>
            <string>auto</string>
        </dict>
    </dict>
</array>
```

The XML block instructs the recipe to run the JC-AutoPkg-Importer processor during each recipe run. Additional Argument key/string pairs can be specified to customize the type of command and system group to be generated.
