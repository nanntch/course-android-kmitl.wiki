# Fragment
```
สร้างมาเพื่อแก้หน้าจอที่มีหลายขนาด เริ่มจาก android level 11 
Fragment ของที่มี life cycle เป็นของตัวเอง แปะอยู่บน activity
เราต้องแยก fragment เป็นกลุ่ม ๆ (สามารถวางซ้อนกันหลายชั้นได้) 
แต่ถ้าถูก view อื่นขึ้นมาบังมันจะตาย มันจะเก็บประวัติไว้ bundle 
แล้วถ้าเราเคลียร์จอมาจนหน้าในสุดของมันก็จะเอาประวัติมาแปะบน activity ให้
Fragment เป็นคนถือ view มันจะเอาไปยัดในที่อื่น ๆ 
* Activity จะใช้ group งาน ประเภทเดียวกันอยู่ด้วยกัน
```

## Cycle of Fragment
```
Attach จองเมมบนเครื่อง
   |
Create สร้างตัวตน fragment
   |
CreateView
   |
ActivityCreated
   |
Start
   |
Resume -  Running จับคู่กับอีกฝั่ง
```

## <fragment> ใช้ tag
<fragment> in .xml
ใช้ LenearLayout

```` java
<fragment
        android:id="@+id/fragmentContainer"
        android:name="natcha.natcha58070069.kmitl.a01_lab05_workshop.fragment.MainFragment"
        android:layout_width="368dp"
        android:layout_height="495dp"
        tools:layout="@layout/fragment_main"
        tools:layout_editor_absoluteY="8dp"
        tools:layout_editor_absoluteX="8dp" />

```

## MainActivity

FragmentManager

fragment_main.xml
MainFragment.java
````
# import v4
import android.support.v4.app.Fragment;

#NewInstant ส่งค่าเข้าไป