## BASIC UNIT TESTING

```
check source code
```

## Agile Testing Quadrants
```
ทดสอบแต่ละบรรทัด 4 Quadrants
Q1: Automated อัตโนมัติทั้งหมด
Q2: Automated & Manual
Q3: Manual ความสวยของโค้ด
Q4: Tools เรามีอะไรทดสอบบ้าง
```

## Mobile Testing with Android
- UI Testing **Final project ต้องมี - flow success
- UI-less Testing
  - Instrumentation test ต้องการ emu แต่ไม่เปิด UI
- Unit Testing **จำนวนต้องมากกว่า UI Test
  - JUnit (v.4) + Mockito (จำลองความต้องการ)
(มีเยอะ ไม่ต้องติดตั้งเลย Google team dev มีให้ใน Android Stu แล้ว)

```
test ถ้าเอามาใส่ที่ folder นี้มันจะไม่ต้องเปิด emu เลย
```

## JACOCO
```java
apply plugin: 'jacoco'
```
```java
debug {
            testCoverageEnabled true
        }
```
```
ให้เปิดการบันทึกผล coverage ใน debug
ให้ android เก็บผลการ coverage
```
```java
jacoco {
    toolVersion = "0.7.4+"
}
```
```
บอก version ถ้าบอกไม่ตรง/ผิด มันก็จะพัง มีหลาย version
```
```java
task fullCoverageReport(type: JacocoReport) {
    dependsOn 'createDebugCoverageReport'
    dependsOn 'testDebugUnitTest'
    reports {
        xml.enabled = true
        html.enabled = true
    }

    def fileFilter = ['**/R.class', '**/R$*.class', '**/BuildConfig.*', '**/Manifest*.*',
                      '**/*Test*.*', 'android/**/*.*',
                      '**/*_MembersInjector.class',
                      '**/Dagger*Component.class',
                      '**/Dagger*Component$Builder.class',
                      '**/*_*Factory.class',
                      '**/*ComponentImpl.class',
                      '**/*SubComponentBuilder.class']
    def debugTree = fileTree(dir: "${buildDir}/intermediates/classes/debug", excludes: fileFilter)
    def mainSrc = "${project.projectDir}/src/main/java"

    sourceDirectories = files([mainSrc])
    classDirectories = files([debugTree])
    executionData = fileTree(dir: "$buildDir", includes: [
            "jacoco/testDebugUnitTest.exec",
            "outputs/code-coverage/connected/*coverage.ec"
    ])
}
```
```
มันจะสร้าง coverage report ให้
แต่ละ packet มีค่า coverage กี่เปอร์เซ็น แก้ชื่อได้ ไม่ fullCoverageReport ก็ได้
```

```java
ในTerminal > LAB308-14:android-basic-testing student$ ./gradlew fullCoverageReport
รอจน BUILD SUCCESSFUL

/app/build/reports/jacoco/fullCoverageReport/html
เปิดใน chrome 

error java ให้ download JDK 1.8 > search JDK 1.8 download > web oracle > download ตามสเปคเครื่อง
```
```
unit เทสส่วนงานแต่ละคลาสแต่ละเมธอด

gradlew tasks: มี task อะไรให้ใช้งานบ้าง
gradlew testDebugUnitTest: หาtestDebugUnitTest แสดงชื่อเทสเคสด้วย มันเป็นรีพอร์ต

```

Ref:[code smells](https://sourcemaking.com/refactoring/smells)<br>
Ref:[Refactoring](https://sourcemaking.com/refactoring)<br>
Ref:[Design Pattern](https://sourcemaking.com/design_patterns)<br>