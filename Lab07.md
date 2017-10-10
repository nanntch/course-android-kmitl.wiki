## LECTURE

**Android Network Library**
```
- HttpsURLConnection(Official)
- Volley
- Retrofit + OKHttp <<ทำได้มากกว่าอันอื่น
  1. Running ใน bg mode
  2. Support GSON/JACKSON
  3. REST Api
- Fast Android Networking<br>
```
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
อยู่เฉย ๆ ก็มีบางอย่างเปิดขึ้นบนแอปเรา Android เตรียมไว้ให้
เหมือนตอนตั้งนาฬิกาปลุก มันจะเตือนแม้จะไม่ได้เปิดแอปนาฬิกาปลุก
"เป็นการทำานอยู่เบื้องหลัง"
+ เราสามารถทำอะไรไว้ด้านหลังได้ เช่น อัปโหลด ซิงค์หลังเครื่อง
- เปลืองแบต

แต่ Orio(Android) เปลี่ยนวิธีแล้ว มันตัด BG Process ออก เพื่อไม่ให้เปลือง battery
+ ถ้าเราต่อไม่ได้มันจะไม่ค้าง
```


## WORKSHOP

**INTERNET CONNECTION FOR GET DATA**
```java
//AndroidManifest.xml
<uses-permission android:name="android.permission.INTERNET"/>
```

**DOWNLOAD LIB FROM INTERNET**
```java
//build.gradle (Module: app)
compile 'com.squareup.retrofit2:retrofit:2.3.0'
compile 'com.google.code.gson:gson:2.8.1'
compile 'com.squareup.retrofit2:converter-scalars:2.3.0'
compile 'com.squareup.retrofit2:converter-gson:2.3.0' 
```

**GLIDE**
```java
compile 'com.github.bumptech.glide:glide:4.1.1'
annotationProcessor 'com.github.bumptech.glide:compiler:4.1.1'
```

**RECYCLERVIEW**
```java
compile 'com.android.support:recyclerview-v7:26.+'
```

```
v7 ต้องเปลี่ยนให้ตรงกับ v7 ที่มีอยู่ในเครื่อง เปลี่ยนให้ตรงกันถึงจะไม่ error
```

**CREATE INTERFACE**
```java
เราจะเชื่อมต่อ Api ยังไง

//การ Map
public interface Api {
 String BASE_URL = "https://us-central1-retrofit-course.cloudfunctions.net"; //IP domain/Host
 
 @GET("/getProfile")  //เรียกไปยัง Api ตัวนี้ผ่าน getProfile

 Call<String> getProfile(@Query("user") String userName); 
 //ชื่อ meth อะไรก็ได้ ex: userName && query user ด้วย userName จากแอปเรา
 //ออกมาเป็น text เพราะ call<String>

 Call<UserProfile> getProfile(@Query("user") String user);
 //ออกมาเป็น Obj
}
```

**RECYCLERVIEW**
```
Implement จาก RecyclerView ให้ได้เป็น List ต่าง ๆ ออกมา
| Vetical
_ Horizontal

RecyclerView ประกอบด้วย
1. RecyclerView เป็นวิวหลัก (ส่วนแสดงผล)
2. ItemView เป็นวิวย่อย ที่แสดงแต่ละอัน (แต่ละ list จะอยู่ในนี้)
3. Adapter เป็นตัวจัดการวิว
```

**RETROFIT**
```java
//OK HTTP CLIENT
OkHttpClient client = new OkHttpClient.Builder().build();

        //ScalarsConverterFactory = get only string value(code is same func as Gson but Scalar)
        Retrofit retrofit = new Retrofit
                .Builder()
                .baseUrl(MylazyInstagramApi.BASE)
                .client(client)
                .addConverterFactory(ScalarsConverterFactory.create())
                .build();

        //GsonConverterFactory = change info from JSON to Obj
        Retrofit retrofit = new Retrofit
                .Builder()
                .baseUrl(MylazyInstagramApi.BASE)
                .client(client)
                .addConverterFactory(GsonConverterFactory.create())
                .build();
```

**FACTORY**
```java
//Factory: New obj by retrofit from Interface LazyInstagramApi
        final MylazyInstagramApi myLazyInstagramApi = retrofit.create(MylazyInstagramApi.class);
```

**CONNECT TO DB**
```java
        Call<UserProfile> call = myLazyInstagramApi.getProfile(name);
        call.enqueue(new retrofit2.Callback<UserProfile>() {
            @Override
            public void onResponse(retrofit2.Call<UserProfile> call, retrofit2.Response<UserProfile> response) {
                if (response.isSuccessful()) {
                    display(response.body());
                }
            }

            @Override
            public void onFailure(Call<UserProfile> call, Throwable t) {
            }
        });
    }
```

**DOWNLOAD IMAGE/LIST FROM URL TO IMAGEVIEW AND SHOW UP**
```java
        ImageView imageUser = findViewById(R.id.imageProfile);
        Glide.with(MainActivity.this).load(userProfile.getUrlProfile()).into(imageUser);

        String imageUrl = data.get(position).getUrl();
        Glide.with(context).load(imageUrl).into(holder.image);
```

**GRID VIEW**
```java
list.setLayoutManager(new LinearLayoutManager(MainActivity.this));
```

**LIST VIEW**
```java
list.setLayoutManager(new GridLayoutManager(MainActivity.this, 3));
```

**POST ADAPTER**
```java
//POST ADAPTER (SET DATA)
        PostAdapter adapter = new PostAdapter(MainActivity.this);
        adapter.setData(userProfile.getPosts(), mark); //mark = for check user view (1 = Grid view, 2 = List view)
        list.setAdapter(adapter);
```

**INFLATE ITEM (image)**
```java
//Create holder waiting for receive image
            View itemView = LayoutInflater.from(parent.getContext())
                    .inflate(R.layout.item_list, null);
            Holder holder = new Holder(itemView);
            return holder;
```
