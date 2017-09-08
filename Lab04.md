# HOMEWORK lab/lab04/SimpleMyDot
- แชร์หน้าปัจจุบันขึ้น fb


# INTENT AND FILTER

intent = มาตรฐานในการสื่อสารกันของ andriod ใช้เปิดคำสั่งของ activity นึง ไปอีกหน้านึงหรือไปหาแอพข้างนอกได้
* Explicit intent *
ยิงจาก Main --> Second
ก็คือต้องบอก start ก่อน

```
MainActivity

Button btnOpenActivity = (Button) findViewById(R.id.btnOpenActivity);
btnOpenActivity.setOnClickListener(new View.OnClickListener(){
Intent intent  = new Intent(MainActivity.this, secondActivity.class);
startActivity(intent); //จะทำแค่หน้าแรก เพราะถ้าทำหน้าหลังกลับมา มันจะเป็นการเปิดหน้าแรกอีกอีกครั้ง ไม่ใช่การกดกลับมา
```
### put Extra เข้า intent
intent.putExtra("X", value of X);
key = X
value = 30

```
Extra ธรรมดาส่งได้แค่นี้
int, float, string หรือ object ได้
```

```
เราสามารถทำให้ to String ได้ จากตรงที่เรากำหนดค่ามันเลย
String toString() << ทำให้ตัวแปรมีค่าเป็น String
public String toString() {
        return "DotSerializable{" +
                "centerX=" + centerX +
                ", centerY=" + centerY +
                ", radius=" + radius +
                ", color=" + color +
                '}';
    }
```

```
ส่งเป็น ทีละค่า

ผ่าน intent มันส่งนอกแอพได้ด้วย

ส่งเป็น obj
* Serialization *

* PARCELABLE * เหมาะกับ Android 
เหมือนการเรียงของเข้ากล่อง แล้วก็แกะออกตามลำดับ
เป็น พฐ การส่ง obj ผ่าน Activity
ส่ง "ค่า" มาทีละตัว เอาแต่ค่ามา
ตอนใช้งานก็แกะออกมาจาก Parceable ทีละตัว
```

### 3 Step

1. option(Alt) + enter >> Add parc.. implementation
มันจะเจน writetoparcel ให้
2. gen > constructure
3. gen > toString()

* Load Plugin *
ลง Parcelable จะได้ implement ง่ายๆ 
Android > preferent > Brows > plugin


## Technic เสริม
login แล้วไม่ควรกด back ได้ ควรออกจาก app ไปเลย
ควร finish(); หน้าแรกไว้
