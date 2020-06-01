##  JC-AutoPkg-Importer

![automate it and relax](images/mac-management-transparent.png)

JumpCloud can leverage [AutoPkg](https://github.com/autopkg/autopkg) to automate package testing and deployment through the JumpCloud AutoPkg Importer. Those familiar with AutoPkg can use develop their own .pkg overrides which the JumpCloud AutoPkg Importer can use. To learn more about AutoPkg, visit the [AutoPkg wiki](https://github.com/autopkg/autopkg/wiki) page for documentation. The JumpCloud AutoPkg Importer was designed process AutoPkg packages to distribution points and dynamically create JumpCloud commands to install those package to system targets.

The JC-AutoPkg-Importer uses Amazon Web Services S3 Buckets to store .pkg files and the JumpCloud APIs to generate dynamic commands which link to the objects stored in S3. 