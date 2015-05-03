(1) Fork project
(2) Build with following command

`mvn clean install`

   Build and deploy to AEM / CQ5 author instance

`mvn clean install -PautoInstallPackage`

   Build and deploy to AEM / CQ5 publisher instance

`mvn clean install -PautoInstallPublish`

(3) Go to system console http://localhost:4502/system/console/configMgr and check for 'Forward Slash Feature Toggle configuration'. Add comma separate feature list in featurelist field.

(4) import `com.forwardslash.featuretoggle.Utils`. and use `Utils.isFeatureAvailable("featurename")` to enable / disable feature.

(5) To use feature toggle condition in javascript, include feature-toggle component and feature-toggle clientlib.

`<cq:include path="feature-toggle" resourceType="/apps/feature-toggle/components/feature-toggle"/>`
`<cq:includeClientLib js="eb.publish.featuretoggle" />`

### Note: Include feature-toggle component and clientlib in parent jsp to access feature-toggle condition in all child pages.