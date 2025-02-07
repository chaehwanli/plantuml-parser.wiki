## soluiton 1
C:\GitHubRepo\plantuml_parser\plantuml-parser\build.gradle

``` gradle
repositories {
    mavenCentral()
// Added
    maven { 
        url "https://plugins.gradle.org/m2/org/jetbrains/"  // 올바른 URL로 변경하세요.
    }
//
}
```
=> 이건 실패

## 임시 처방
settings.gradle 에서 plantuml-parser-plugin 을 우선 disable

``` gradle
//include 'plantuml-parser-plugin'
```

## Error Msg


``` bash
./gradlew.bat build

FAILURE: Build failed with an exception.

* What went wrong:
A problem occurred configuring project ':plantuml-parser-plugin'.
> Could not resolve all files for configuration ':plantuml-parser-plugin:classpath'.
   > Could not find org.jetbrains.intellij.plugins:structure-base:3.139.
     Searched in the following locations:
       - https://plugins.gradle.org/m2/org/jetbrains/intellij/plugins/structure-base/3.139/structure-base-3.139.pom
     If the artifact you are trying to retrieve can be found in the repository but without metadata in 'Maven POM' format, you need to adjust the 'metadataSources { ... }' of the repository declaration.
     Required by:
         project :plantuml-parser-plugin > org.jetbrains.intellij:org.jetbrains.intellij.gradle.plugin:0.6.5 > org.jetbrains.intellij.plugins:gradle-intellij-plugin:0.6.5
   > Could not find org.jetbrains.intellij.plugins:structure-intellij:3.139.
     Searched in the following locations:
       - https://plugins.gradle.org/m2/org/jetbrains/intellij/plugins/structure-intellij/3.139/structure-intellij-3.139.pom
     If the artifact you are trying to retrieve can be found in the repository but without metadata in 'Maven POM' format, you need to adjust the 'metadataSources { ... }' of the repository declaration.
     Required by:
         project :plantuml-parser-plugin > org.jetbrains.intellij:org.jetbrains.intellij.gradle.plugin:0.6.5 > org.jetbrains.intellij.plugins:gradle-intellij-plugin:0.6.5

* Try:
> Run with --stacktrace option to get the stack trace.
> Run with --info or --debug option to get more log output.
> Run with --scan to get full insights.

* Get more help at https://help.gradle.org

BUILD FAILED in 2s
```