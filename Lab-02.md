
### gradle : project

`'com.android.tools.build:gradle:2.3.3' < อิงตามเวอร์ชันของ ADStudio`

### gradle : Module - app
```
minSdkVersion 15 < โปรเจคจะรันได้ต่ำสุดที่ sdk 15
targetSdkVersion 26 < ต่อให้ api มากกว่านี้ก็จะทดสอบได้มากสุดถึงเวอร์ชัน 26 นี้ 
versionCode 1 < dev
versionName "1.0" < ลูกค้าเห็น
testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner" < 

buildTypes < มันคือการเข้ารหัสให้โค้ดอ่านไม่รู้เรื่อง ป้องกันการรีคอมไพล์ 'proguard-rules.pro' 
เลยต้องหาโพรการ์ดเป็นชื่อที่ไม่รู้เรื่องเลย

dependencies
compile fileTree < ไว้ใส่โมดูล

constraint layout is default ให้devใช้

Activity = ส่วนติดต่อผู้ใช้งาน ให้ติดต่อกันได้ ใช้ในการแสดงผล
Inflated เข้ามาเพื่อแสดงผล

- UI
- Java

View group เอาวิวที่เป็นปุ่ม เท็กส์ไปอยู่รวมกัน
```

### UI
```
ACTION main ทุกแอพควรจะมี ตามใจเราออกแบบ เหมือน navigatin bar เราควรจะมีขอบแบบนี้ 

Attr แต่ละตัวจะอ้างอิงกันด้วย id
```

### ส่งงาน ตรวจแค่ layout
```
activity_linearlayout_lab_01
constain ไม่ต้องเอาเพราะเราทำ linear layout อยู่


***
Alt + l = จัดหน้าให้เองอัตโนมัติ
command + d = duplicate color
***

Horizental = แนวนอน
vertical = แนวตั้ง 


```