## LECTURE

**Preference**
```
SP - Shared Preferences
P - Preferences
```

**SQLite**
```
1. สร้าง cls
2. extend SQLiteOpenHelper
3. เก็บเป็น file อยู่ในเครื่อง
ใช้งานคำสั่ง sql ใน Android App
```
```
Querying
ต่อ 1 table 
```

**ORMLite**
```
Obj relational mapping
```

**realm**
```
```

**ROOM**
```
จัดการการทำงานเบื้องหลังให้ 
Room Database: obj ที่มีไว้คุยกับ SQLite
Data Access Object: เราจะทำไรกับตัว entities บ้าง 
Entities: table/data field อะไรบ้าง

```


**AsyncTask**
AsyncTask นั้นเป็น abstract class มีขึ้นเพื่อทำการประมวลผล หรือทำงานเป็น background โดยไม่ต้องไปยุ่งกับตัว UI หลัก
- doInBackground()
```
เมธอดนี้ จะเป็นเมธอดที่ คอยทำงานเป็น Background ให้เรา เช่น เชื่อมต่อ HTTP ไปยังเว็บไซต์ โดยรับ ที่อยู่ URI เว็บจากค่า String ตัวแรกของ AsyncTask มา จากนั้นก็ทำการประมวลผล
```
- onProgressUpdate(Integer... values)
```
เมธอดนี้จะเอาไว้แสดงค่า ProgressBar ว่าทำงานไปเท่าไหร่แล้ว โดยมากก็จะเป็นการนับ 0 ถึง 100 โดยค่า 0 - 100 มันก็ได้มาจาก Integer ซึ่งเป็น parameter ตัวที่สองของ AsyncTask ส่วนมากเอาไว้ใช้เวลาโหลดรูปภาพขนาดใหญ่ จะเห็นผลดีกว่า
```
- onPostExecute(String result)
```
เมธอดนี้จะถูกเรียกเมื่อการทำงานที่ Background นั้นจบลงแล้ว โดยรับ parameter เป็น String ที่ได้ผลลัพธ์มาจากเมธอด doInBackground ส่วนมากเมธอดนี้จะเอาไว้อัพเดท set ค่าต่างๆ เช่น setText ให้กับ EditText หรือ set ค่าให้กับ WebView เป็นต้น
```

   `AsyncTask<String, Integer, String>`
```
String : ตัวแรกนั้นคือ parameter ที่ส่งไป สมมติตัวอย่างนี้จะใช้ดึง content จากเว็บ params นี้ก็จะเป็น URI ของเว็บไซต์
Integer: ตัวนี้คือ ค่า Progress ไว้สำหรับแสดง ค่า Progressbar หรือทำพวก Loading ต่างๆ
String: ตัวที่สาม คือ ค่าผลลัพท์ ที่ต้องการ return กลับไป
```

##LAB
```
1.มีคลาสตัวแทน db
2. entity ตัวแทน table มีคอลัม ฟิล ไรบ้างมี primary key
complex obj ได้ เก็บของเป็น list ได้
3. interface DAO 1 entity = 1 DAO ใน db 1อันมีได้หลายคู่ en+DAO
4. เราไม่ควรไปฟรีซ
```
