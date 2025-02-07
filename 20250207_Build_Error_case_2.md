## Explain
### **에러 메시지 설명**  
**`exception in phase 'semantic analysis' in source unit '_BuildScript_' Unsupported class file major version 65`**

이 오류는 **빌드 스크립트(`build.gradle` 또는 `build.gradle.kts`)를 실행하는 과정에서, 사용된 Java 버전과 Gradle이 지원하는 Java 버전이 맞지 않아서 발생하는 문제**입니다.

---

### **원인 분석**  
- **`Unsupported class file major version 65`**  
  - "Unsupported class file major version" 오류는 일반적으로 **JVM이 실행하려는 클래스 파일의 버전을 지원하지 않을 때 발생**합니다.  
  - `major version 65`는 **Java 21**을 의미합니다.
  - 즉, **현재 사용 중인 Gradle 버전이 Java 21의 클래스 파일을 인식하지 못하는 경우 발생**합니다.

- **Gradle의 Java 버전 지원 문제**  
  - Gradle 버전에 따라 지원하는 최대 Java 버전이 다릅니다.
  - Gradle **7.x** 버전에서는 **Java 17**까지만 안정적으로 지원됩니다.
  - Gradle **8.1 이상**에서 **Java 21**이 지원됩니다.
  - 만약 Gradle이 Java 21을 지원하지 않는 상태에서 Java 21 환경에서 실행되면, 해당 오류가 발생할 수 있습니다.

---

### **해결 방법**  

#### **1. Gradle 버전 확인 및 업데이트**
먼저 현재 사용 중인 Gradle 버전을 확인합니다.

```sh
gradle -v
```

출력 결과에서 **Gradle 버전**을 확인한 후, 최신 버전이 아니라면 업데이트합니다.

- Gradle 최신 버전으로 업데이트하는 방법:

  ```sh
  gradle wrapper --gradle-version 8.5
  ```

- 수동으로 업데이트할 경우:
  1. [[Gradle 공식 사이트](https://gradle.org/releases/)](https://gradle.org/releases/)에서 최신 버전 다운로드  
  2. 기존 Gradle을 삭제하고 새 버전으로 교체  
  3. 환경 변수(`GRADLE_HOME`)를 새 버전의 Gradle 경로로 설정  

#### **2. Java 버전 확인 및 변경**
현재 사용 중인 Java 버전을 확인합니다.

```sh
java -version
```

출력 결과 예시:
```
openjdk version "21" 2023-09-19
```
이 경우, Java 21을 사용하고 있습니다. 만약 Gradle이 Java 21을 지원하지 않는다면, Java 17로 변경하는 것이 좋습니다.

**Java 버전 변경 방법 (Linux/Mac)**
```sh
export JAVA_HOME=$(/usr/libexec/java_home -v 17)
```

**Java 버전 변경 방법 (Windows)**
```sh
setx JAVA_HOME "C:\Path\To\Java\17"
```
또는 **`gradle.properties`** 파일에 Java 버전을 명시할 수도 있습니다.

```properties
org.gradle.java.home=C:/Path/To/Java/17
```

#### **3. Gradle 실행 시 특정 JDK 지정**
Gradle 실행 시 특정 Java 버전을 지정할 수도 있습니다.

```sh
./gradlew build -Dorg.gradle.java.home="C:\Path\To\Java\17"
```

---

### **결론**
- **Gradle 7.x 사용 중이라면** → Gradle 8.x 이상으로 업그레이드  
- **Java 21 사용 중이라면** → Java 17로 변경 (또는 최신 Gradle 사용)  
- **Gradle과 Java 버전을 맞추는 것이 가장 중요한 해결 방법**  

이후 다시 빌드를 실행하면 정상적으로 동작할 가능성이 큽니다. 🚀

## Error Msg
``` bash
./gradlew.bat build

FAILURE: Build failed with an exception.

* What went wrong:
A problem occurred configuring root project 'plantuml-parser'.
> Could not open cp_proj generic class cache for build file 'C:\GitHubRepo\plantuml_parser\plantuml-parser\build.gradle' (C:\Users\chaeh\.gradle\caches\7.5\scripts\59gyus8eccd2p4b6z8qwbzss2).
   > BUG! exception in phase 'semantic analysis' in source unit '_BuildScript_' Unsupported class file major version 65

* Try:
> Run with --stacktrace option to get the stack trace.
> Run with --info or --debug option to get more log output.
> Run with --scan to get full insights.

* Get more help at https://help.gradle.org

BUILD FAILED in 1s
```