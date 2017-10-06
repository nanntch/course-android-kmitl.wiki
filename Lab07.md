**Android Network Library**
- HttpsURLConnection(Official)
- Volley
- Retrofit + OKHttp <<ทำได้มากกว่าอันอื่น
  1. Running ใน bg mode
  2. Support GSON/JACKSON
  3. REST Api
- Fast Android Networking<br>

```
ทุกอันทำงานใกล้เคียงกันหมด
```

**JSON**
```
{}
อ่านง่าย clean กว่า
มีตัวช่วย Parsing ข้อมูล
JSON Obj: เก็บข้อมูลโดด ๆ
JSON Array: {[]}
JSON Obj+Array: ใช้ทั้ง 2 อย่างรวมกัน 
```

**BG Process**
``` 
อยู่เฉยๆ ก็มีบางอย่างเปิดขึ้นบนแอปเรา Android เตรียมไว้ให้
เหมือนตอนตั้งนาฬิกาปลุก มันจะเตือนแม้จะไม่ได้เปิด
เป็นการทำานอยู่เบื้องหลัง 
+ เราสามารถทำอะไรไว้ด้านหลังได้ เช่น อัปโหลด ซิงค์หลังเครื่อง
- เปลืองแบต

แต่ Orio เปลี่ยนวิธีแล้ว มันตัด BG Process ออก เพื่อไม่ให้เปลือง battery
+ ถ้าเราต่อไม่ได้มันจะไม่ค้าง
```

## WORKSHOP
**เชื่อมต่อ internet เพื่อดึงข้อมูล**
```java
//AndroidManifest.xml
<user-permission android:name="android.permission.INTERNET"/>
```
**Download Lib ใน Internet**
```java
//build.gradle (Module: app)
compile 'com.squareup.retrofit2:retrofit:2.3.0'
compile 'com.google.code.gson:gson:2.8.1'
compile 'com.squareup.retrofit2:converter-scalars:2.3.0'
compile 'com.squareup.retrofit2:converter-gson:2.3.0' 
```
**สร้างInterface**
```java
เราจะเชื่อมต่อ Api ยังไง

//การ Map
public interface Api {
 String BASE_URL = "https://us-central1-retrofit-course.cloudfunctions.net"; //IP domain/Host
 
 @GET("/getProfile")  //เรียกไปยัง Api ตัวนี้ผ่าน 
 Call<String> getProfile(@Query("user") String userName); //ชื่อ meth อะไรก็ได้ //query user ด้วย userNameจากแอปเรา
}


private void getUserProfile(String name) {
 OkHttpClient client = new OkHttpClient.Builder().build();
 Retrofit retrofit = new Retrofit.Builder()
 .baseUrl(Api.BASE)
 .client(client)
 .addConverterFactory(ScalarsConverterFactory.create()) //เราจะทำการเชื่อมต่ออย่างไร
 .build();


 Api api = retrofit.create(Api.class);
 api.getProfile(name).enqueue(new retrofit2.Callback<String>() {
 @Override
 public void onResponse(retrofit2.Call<String> call, retrofit2.Response<String> response) {
 Log.d(TAG, "onResponse: " + response.body());
 }
 @Override
 public void onFailure(retrofit2.Call<String> call, Throwable t) {
 Log.d(TAG, "onFailure");
 }
 });
}
```

**RecyclerView**
```
Implement จาก RecyclerView ให้ได้เป็น List ต่าง ๆ ออกมา
| Vetical
_ Horizontal

RecyclerView ประกอบด้วย
1. RecyclerView เป็นวิวหลัก (ส่วนแสดงผล)
2. ItemView เป็นวิวย่อย ที่แสดงแต่ละอัน (แต่ละ list จะอยู่ในนี้)
3. Adapter เป็นตัวจัดการวิว
```