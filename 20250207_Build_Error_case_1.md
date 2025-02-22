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

## 빌드에러 수정
에러 메시지를 보니 IntelliJ 플러그인 관련 의존성을 찾지 못하는 문제네요. 이는 Gradle IntelliJ 플러그인 버전과 관련된 문제입니다.
다음과 같이 plantuml-parser-plugin/build.gradle 파일을 수정해보세요:

``` gradle
plugins {
    id 'java'
    id 'org.jetbrains.intellij' version '1.13.3'  // 플러그인 버전 업데이트
}

// ... existing code ...

intellij {
    pluginName.set('plantuml-parser') 
    version.set('2020.1')  // 새로운 문법으로 변경
    type.set('IU')         // 새로운 문법으로 변경
    downloadSources = false
    updateSinceUntilBuild = false
    plugins.set(['org.jetbrains.kotlin'])  // 새로운 문법으로 변경
}

// ... existing code ...
```
주요 변경사항:
IntelliJ Gradle 플러그인 버전을 최신 안정 버전으로 업데이트
intellij 블록의 설정을 새로운 DSL 문법으로 변경
이렇게 수정한 후 다시 빌드를 시도해보세요:
``` bash
./gradlew clean
./gradlew build
```
이 변경사항으로 의존성 문제가 해결될 것입니다. 만약 다른 에러가 발생한다면 알려주시기 바랍니다.

[github issue](https://github.com/shuzijun/plantuml-parser/issues/32)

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