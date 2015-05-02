1. Fork project
2. Build with following command

`mvn clean install`

3. Build and deploy to AEM / CQ5 author instance

`mvn clean install -PautoInstallPackage`

4. Build and deploy to AEM / CQ5 publisher instance

`mvn clean install -PautoInstallPublish`

5. Go to system console http://localhost:4502/system/console/configMgr and check for 'Forward Slash Feature Toggle configuration'. Add comma separate feature list in featurelist field.

6. import `com.forwardslash.featuretoggle.Utils`. and use `Utils.isFeatureAvailable("featurename")` to enable / disable feature.