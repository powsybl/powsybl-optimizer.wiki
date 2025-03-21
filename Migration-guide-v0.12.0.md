# ![Breaking Change](https://img.shields.io/badge/-Breaking%20Change-red.svg) Breaking changes for all users 

## Report node V3 for i18n
The third version of the report node API from powsybl-core introduces a mechanism for internationalizing messages (i18n).

For all users
When creating a new `ReportNode` root, the i18n bundles should be loaded. You can either:

* Use the new ReportNode.newRootReportNode().withResourceBundles(String... bundleBaseNames) method, if you want to use specific bundles,
* Or call ReportNode.newRootReportNode().withAllResourceBundlesFromClasspath(), if you want to use all the bundles present in your classpath.

You also need to add a new dependency in your pom : 

`        <dependency>`  
            `<groupId>com.powsybl</groupId>`  
            `<artifactId>powsybl-optimizer-commons</artifactId>`  
`        </dependency>`  

Finally, translation into french is expected - please request for help if needed!