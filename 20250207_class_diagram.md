```plantuml

@startuml
class com.shuzijun.plantumlparser.core.PUmlClass {
+ String getPackageName()
+ void setPackageName(String)
+ String getClassName()
+ void setClassName(String)
+ String getClassType()
+ void setClassType(String)
+ void addPUmlFieldList(PUmlField)
+ void addPUmlMethodList(PUmlMethod)
+ String toString()
}
class com.shuzijun.plantumlparser.core.PUmlField {
+ String getVisibility()
+ void setVisibility(String)
+ boolean isStatic()
+ void setStatic(boolean)
+ String getType()
+ void setType(String)
+ String getName()
+ void setName(String)
+ String toString()
}
class com.shuzijun.plantumlparser.core.ParserConfig {
+ String getOutFilePath()
+ void setOutFilePath(String)
+ Set<File> getFilePaths()
+ void addFilePath(String)
+ void addFieldModifier(String)
+ boolean isFieldModifier(String)
+ void addMethodModifier(String)
+ boolean isMethodModifier(String)
}
class com.shuzijun.plantumlparser.core.ClassVoidVisitor {
+ void visit(ClassOrInterfaceDeclaration,PUmlView)
}
class com.shuzijun.plantumlparser.core.PUmlMethod {
+ String getVisibility()
+ void setVisibility(String)
+ boolean isStatic()
+ void setStatic(boolean)
+ boolean isAbstract()
+ void setAbstract(boolean)
+ String getReturnType()
+ void setReturnType(String)
+ String getName()
+ void setName(String)
+ List<String> getParamList()
+ void addParam(String)
+ String toString()
}
class com.shuzijun.plantumlparser.core.PUmlView {
+ void addPUmlClass(PUmlClass)
+ void addPUmlRelation(PUmlRelation)
+ String toString()
}
class com.shuzijun.plantumlparser.core.PUmlRelation {
+ void setSource(String)
+ void setTarget(String)
+ void setRelation(String)
+ String toString()
}
class com.shuzijun.plantumlparser.core.VisibilityUtils {
+ {static} String toCharacter(String)
}
class com.shuzijun.plantumlparser.core.ParserProgram {
+ void execute(ParserConfig)
}


com.github.javaparser.ast.visitor.VoidVisitorAdapter <|-- com.shuzijun.plantumlparser.core.ClassVoidVisitor
@enduml

```

![uml image](https://www.plantuml.com/plantuml/png/lLJDRjim3BxxANnqiTLF40mjCXGOiAv6k-REo8pDJfO2YSxMPNttMN9WoPvHm6lGc_JnXzB7Zxoo38RRHYP2WhMfq4rkw_OtFRKgtqjGphO7Oz7aGXlCYyT6hhthCVcGFh0XLQKLSW7Y1rJu3HhCBZhBGLEPsZ7UUr-CudokILH0Nudv_hoFOm8QntWRbALxzGsXBB-IvMouJLrkaMiTVFfhL9jrV-ZglYmXp1UR4BOXIrkInC_nBs8uV6EhjKHGATa71YOnYZX19vynKrEIF33BwJyjYDX_AmF-lDPgHzM4XBkMRqXY0Lp7nMCyVWFooi6Vkj31RhEuYpDHmOIolDKbxGZDBBdp7Y63ryFhAMPT5d3bHRpfwZaTi3QUBr__u83Cs-_C5yLeTY3mCme91fYq-kYKjY7ykQ1SKFdxgJEuNsyj6n0y2XZ0MK7V8xT6JMGTuFyKjvluLN_rsYh0GEF0aROyUgQHEBKgFKRvXzMQ3QVfWhf7wNkTnPStloMaIeznwtHhHA0fMY9WAkGPm_2yiv0KnFR89Ar_sz5wFRs4lEiQd5p2i2rTJ8NHbO4cV1r_eMWPisXl-Qn9uZ9Mn7MxpP_W0ATSO3a_zEEQHwDxNSAUqQIhFvUNomS_kK9LTZv_0G00)