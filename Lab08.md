## LECTURE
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
**ESPRESSO ANDROID TEST**
```
ทีมพัฒนาเป็นของกุเกิ้ลเอง เห็น UI เหมือนที่ user เห็น
Android มีให้
Integrate test ส่วนที่ผู้ใช้เห็นและส่วนที่เราเห็น
UI test cost น้อย
run บน device ดีกว่า
Use with Hamcrest matches lib support custom

onView: เช็คว่ามันเจอคำนี้ที่หน้าจอจริง ๆ 
onData

withID()
withText()
อะไรก็ได้ที่ตาเรามองเห็น

click()
typeText()

```