## LECTURE 1
**BUG**
```
เกิดจากความเข้าใจไม่ตรงกันของ คนให้ Requirement และคนรับ (ที่เกิดจากเราตีความตามที่เราเข้าใจ)
ต้อง Share understanding

ตกลงกันก่อนว่า (ในทีม)
Bug คืออะไร?
Defect
Issue 
Incident 
Change 
request 
Enhancement
```

**Defect**
```
- ต้องเก็บบันทึก Defect ไว้ใน Defect Tracking System (DTS) หรือ Bug Tracking 
ในวิธีแห่ง Agile ก็ใช้วิธีการเขียน Card ประเภท Defect แล้วก็เอาไปใส่ไว้บน Board แล้วก็มอบต่อให้กับ Developer
แต่ DTS จะเข้ามาช่วยเรื่องของการเก็บรายละเอียดของ Defect เช่น ขั้นตอนการทดสอบ, Broweser, Operating System และ Test Data ที่ใช้ในการทดสอบ ที่เจอ Defect เป็นต้น ดังนั้น ซึ่ง Card ไม่สามารถที่จะเก็บข้อมูลเหล่านี้ได้
Cr:Prathan D.

- เป็นผลลัพธ์ที่เกิดขึ้นจาก error หรือเรียกว่า fault เป็นตัวแทนของ error รูปแบบต่างๆ ซึ่งมีอยู่ 2 แบบคือ 
=> Fault of comission: ผู้พัฒนาทำผิดไปจากที่ได้รับมอบหมาย
=> Fault of omission: ผู้พัฒนาทำผิดเพราะละเลยหรือลืมสิ่งที่ต้องทำ ทำให้ไม่เกิดสิ่งผิดพลาดที่เป็นตัวแทนของ error นั้นซึ่งทำให้ค้นพบยากและแก้ไขได้ยาก
```

**Issue**
```
Bug = Defect = Issue
```

**Incident**
```
อาการผิดปกติที่บ่งบอกให้รู้ว่ามี failure เกิดขึ้น
```

**Change & request**
```
Informal Change Request
   ex: ลูกค้าเปลี่ยนใจ “ขอเป็นเริ่มซิ้งค์ข้อมูลตอนตีสองครับ”
Formal Change Request
   ex: ลูกค้าใช้แล้วพบว่า “อยากเปลี่ยนเวลาดึงข้อมูลกลับมาที่เที่ยงคืน” 

```

**Enhancement**
```
   ex: ลูกค้าใช้แล้วพบว่า “อยากเปลี่ยนเวลาดึงข้อมูลมาเป็นตีสองอีกแล้ว เริ่มรู้สึกอยากได้ฟังก์ชั่นที่อนุญาตให้เค้าเปลี่ยนเวลานี้เองจากหน้าเวป”
   (มันไม่เคยมีมาก่อนในระบบ)
```



## LECTURE 2
**Good Document**
```
ให้เหมือนภาพถ่าย ให้จำได้ว่าที่เราคุยกันไปคือเรื่องอะไร
```

**Software testing**
```
Testing  ไม่ควรอยู่ใกล้ช่วงส่งมอบ จะเหมือนการตีปิงปองที่โยนกลับไปกลับมา เทส/แก้ เรื่อย ๆ 
```

**ATDD**
```
(Acceptance Test Driven Development)
ส่วนใหญ่จะใช้การคาดเดา ว่าลูกค้าน่าจะชอบ
ควรใช้ Agile 
Discuss -> Deliver -> Develop
```
![ATDD](https://unmesh.files.wordpress.com/2013/08/atdd.png) <br>



## LECTURE 3
**ESPRESSO ANDROID TEST**
```
ทีมพัฒนาเป็นของ Google เอง เห็น UI เหมือนที่ user เห็น
*Android มีให้
Integrate test: ส่วนที่ผู้ใช้เห็นและส่วนที่เราเห็น
UI test: cost น้อย
run บน device ดีกว่า
Use with Hamcrest matches lib support custom

onView: เช็คว่ามันเจอคำนี้ที่หน้าจอจริง ๆ 
onData

withID()
withText()
อะไรก็ได้ที่ตาเรามองเห็น

//Check
click()
typeText()
```

```java
@Test
public void sayHello(){
   onView(withText("Say hello!")).perform(click());
   onView(withId(R.id.textView)).check(matches(withText("Hello, World!")));
}
```

**Concept การเขียน**
```
Find : หาตัว view ที่เราจะสั่งการหรือตรวจสอบ
Perform : สั่งการทำงานให้กับ view ตัวนั้น
Check : ตรวจสอบการแสดงผลของ view
```
![Example](https://cdn-images-1.medium.com/max/1600/1*2HWgaQ8iiOwl1VYDdjQaBQ.png)
```java
//Check textView, editText and button is diaplayed on the screen and 
//text in textView is "Hello" and button is clickable
onView(withId(R.id.textView))
        .check(matches(isDisplayed()))
        .check(matches(withText("Hello")));
onView(withId(R.id.editText))
        .check(matches(isDisplayed()));
onView(withId(R.id.button))
        .check(matches(isDisplayed()))
        .check(matches(isClickable()));

//Add "test" to editText and click button
onView(withId(R.id.editText))
        .perform(replaceText("test"));
onView(withId(R.id.button))
        .perform(click());

//Check text in textView is "test"
onView(withId(R.id.textView))
        .check(matches(withText("test")));
```

ถ้า view ตัวไหนมีการเรียกใช้ซ้ำบ่อย ๆ เราก็สามารถเรียกเก็บเป็น object แบบนี้ไว้ได้
```java
//Find
ViewInteraction textView = onView(withId(R.id.textView));
ViewInteraction editText = onView(withId(R.id.editText));
ViewInteraction button = onView(withId(R.id.button));

//Check
textView.check(matches(isDisplayed()))
        .check(matches(withText("Hello")));
editText.check(matches(isDisplayed()));
button.check(matches(isDisplayed()));
button.check(matches(isClickable()));

//Perform
editText.perform(replaceText("test"));
button.perform(click());

//Check
textView.check(matches(withText("test")));
```
![](https://cdn-images-1.medium.com/max/1600/0*QsjyBXQBFXUcvwMY.png)
![](https://cdn-images-1.medium.com/max/800/1*AbEfynbbIl_QOi9NaJyunA.png)