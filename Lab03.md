# HW
1. วาด Dot จุดเคลื่อนที่ได้
2. Dot ตามจำนวนการกดปุ่ม

# PROJECT

คิดหัวข้อ และรายละเอียดฟังชัน
- login with fb, tw
- post to fb, tw
- แสดงข้อมูลได้ (ให้ดึงข้อมูลจากข้างนอกมาด้วย)
* download Dryrun เอาไว้รันโค้ด


# GUI Architecture of Android

Single thread (Main Thread or UI Thread) : 1 Android มี 1 Thread เข้าคิวไม่ได้ทำงานพร้อมกัน
* เขียนโค้ดยังไงก็ได้ห้ามให้ code catch อย่าให้มันปิดตัวเอง กระทบผู้ใช้

## Background Thread
เอา Blocking Operation ไปทำงานด้านหลังได้ผลลัพธ์แล้วค่อยเอากลับมาข้างหน้า ระวัง data ที่ทำงานเสร็จแล้ว
จะมาแสดงผิดหน้า
### Asynchronous Techniques

* Orio ถ้ารันนานๆ มันจะตัดทิ้ง แก้ปัญหาแบตต่ำของ android

Event-driven
แต่ละ event จะเข้าคิวไว้ Event-driven จะหยิบมันมาทำทีละอัน

Nestable components
view มันซ้อนกันได้ !!แต่ อย่าให้ layout ซ้อนกัน ไม่ควรเกิน 3-5 ชั้น มากกว่านั้นคือซ้ำซ้อน

* Model-View-Controller pattern *
Model : ส่วนแสดง เป็นเรื่องของ data ข้อมูลจะแสดงในรูปแบบของ model ทำหน้าที่เก็บข้อมูลหรือไปดีงข้อมูลมาเก็บไว้
View : เอาข้อมูลจาก data มาแสดงผม มีหน้าที่แค่แสดงผล (ส่วนกลางแสดงผล) ไม่ได้ตัดสินใจว่าจะแสดงเมื่อไหร่
 เทียบกับเครื่ิองคอม มันเปิิดเองไม่ได้จะเกิดได้ต้องมี event ซึ่งก็คือเรา extent from Android.view
 leaf node จะเป็นส่วนที่ผู้ใช้งานเห็น
Controller : ดักจับ event ต่าง ๆ จากผู้ใช้งาน ไปบอกให้ view แสดงผล

# Android View
## Widgets
ส่วนที่ผู้ใช้งานเห็น Display on Screen
## Container Views
ตู้ของ view ข้างในก็จะมี view เยอะเลย ไม่ได้แสดงผล


# MORE
```
Andriod Home
cd /Users/student/Library/Android/sdk
ls
cd tools
cd bin
./uiautomatorviewer
ช่วยดู UI
```

```
UI / Layout Inspector
Android > Tools > Android > Layout Inspector
```

```
Android device will refresh 60time/s (every 16ms)
```

```
### แหล่ง lib ของ Android
awesome android
android arsenal
```

#STRING
alt + enter ตรง text > Extract Resource มันจะเปลี่ยนเป็น str ให้
check > command + click
แก้ปัญหาเปลี่ยนภาษาจะได้ไม่ต้องทำทุกภาษา

```
Call back = listener in JAVA
```

