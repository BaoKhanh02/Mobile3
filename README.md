# README - APP2 ANDROID STUDIO (TƯƠNG ĐƯƠNG MIT APP INVENTOR + API)

## 1. Thông tin sinh viên

* Họ và tên: Vũ Bảo Khánh
* MSSV: K225480106028
* Môn học: Lập trình thiết bị di động
* Công nghệ sử dụng: Android Studio (Java)

---

## 2. Mô tả ứng dụng

Ứng dụng Android gồm 3 màn hình chính:

1. Màn hình About (Thông tin cá nhân)
2. Màn hình Giải phương trình bậc hai và gửi dữ liệu lên API
3. Màn hình WebView hiển thị website theo MSSV

Ứng dụng được xây dựng bằng Java trên Android Studio và có sử dụng kết nối Internet để giao tiếp với Web API.

---

## 3. Cấu hình quyền Internet

Trong file AndroidManifest.xml khai báo quyền truy cập mạng:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

Quyền này được đặt phía trên thẻ `<application>`.

---

## 4. Chức năng chi tiết

### Activity1 - About

#### Chức năng

* Hiển thị thông tin sinh viên.
* Hiển thị ảnh đại diện.
* Điều hướng sang các màn hình chức năng khác.

#### Thành phần giao diện

* TextView: Hiển thị họ tên, MSSV và thông tin cá nhân.
* ImageView: Hiển thị ảnh đại diện.
* Button:

  * btnGoGiaiToan
  * btnGoWebView

#### Điều hướng

Nút "Giải phương trình":

```java
Intent intent = new Intent(Activity1.this, Activity2.class);
startActivity(intent);
```

Nút "WebView":

```java
Intent intent = new Intent(Activity1.this, Activity3.class);
startActivity(intent);
```

##### Hình minh họa Activity1

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/a0e1306c-04d9-4f2b-868f-ffb0cd755bac" />

---

### Activity2 - Giải phương trình bậc hai và gửi API

#### Chức năng

* Nhập hệ số a, b, c.
* Giải phương trình bậc hai:

ax² + bx + c = 0

* Hiển thị kết quả nghiệm.
* Gửi dữ liệu tính toán lên API thông qua phương thức POST.

#### Thành phần giao diện

* EditText nhập a
* EditText nhập b
* EditText nhập c
* Button "Giải phương trình"
* TextView hiển thị kết quả

#### Thuật toán xử lý

1. Nhập các hệ số a, b, c.
2. Tính biệt thức Δ:

```text
Δ = b² - 4ac
```

3. Xét các trường hợp:

   * Δ < 0: Vô nghiệm
   * Δ = 0: Nghiệm kép
   * Δ > 0: Hai nghiệm phân biệt

4. Hiển thị kết quả lên giao diện.

#### Gửi dữ liệu lên API

URL API:

```text
https://k58kmt.tdh.io.vn/api
```

Dữ liệu được gửi dưới dạng JSON:

```json
{
  "app_by": "K225480106028",
  "input": {
    "a": 1,
    "b": -3,
    "c": 2,
    "name": "Vũ Bảo Khánh"
  },
  "output": {
    "ketluan": "Hai nghiệm phân biệt",
    "nghiem": 1
  }
}
```

Để tránh lỗi NetworkOnMainThreadException, ứng dụng sử dụng:

* ExecutorService
* Handler
* HttpURLConnection

Sau khi nhận phản hồi từ máy chủ, kết quả được hiển thị bằng Toast.

##### Hình minh họa Activity2

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/b79c5970-3e5f-41cb-a835-9e535bc19394" />

##### Hình minh họa Kết quả Activity2

<img width="362" height="810" alt="image" src="https://github.com/user-attachments/assets/77fa3481-ec0b-4798-b4bc-f0c1920a1402" />

##### Hình minh họa Phản hồi API

<img width="370" height="802" alt="image" src="https://github.com/user-attachments/assets/633402d4-f281-4ad6-a1f4-8eea2b601d69" />

---

### Activity3 - WebView

#### Chức năng

Hiển thị website:

```text
https://k58kmt.tdh.io.vn
```

và truyền MSSV thông qua tham số URL.

Ví dụ:

```text
https://k58kmt.tdh.io.vn?masv=K225480106001
```

#### Thành phần giao diện

* WebView

#### Xử lý

```java
WebView webView = findViewById(R.id.webView);
webView.getSettings().setJavaScriptEnabled(true);

String url = "https://k58kmt.tdh.io.vn?masv=K225480106001";
webView.loadUrl(url);
```

##### Hình minh họa Activity3

<img width="360" height="802" alt="image" src="https://github.com/user-attachments/assets/9eac16aa-d7f6-4bb8-b35d-219cd121c9d8" />

---

## 5. Công nghệ sử dụng

* Android Studio
* Java
* XML Layout
* Intent
* WebView
* HttpURLConnection
* ExecutorService
* Handler
* JSON Object
* REST API

---

## 6. Kết quả đạt được

* Xây dựng thành công ứng dụng Android nhiều màn hình.
* Thực hiện điều hướng giữa các Activity bằng Intent.
* Giải được phương trình bậc hai bằng thuật toán Java.
* Gửi dữ liệu JSON lên Web API bằng phương thức POST.
* Nhận và hiển thị phản hồi từ máy chủ.
* Hiển thị website bằng WebView và truyền tham số MSSV.

---
# Trả lời câu hỏi

## 1. AndroidManifest.xml là gì?

AndroidManifest.xml là tệp cấu hình trung tâm của ứng dụng Android.

Tệp này mô tả:

* Tên package của ứng dụng.
* Các Activity, Service, Broadcast Receiver.
* Phiên bản ứng dụng.
* Theme được sử dụng.
* Các quyền (Permission) mà ứng dụng cần.
* Các tính năng phần cứng hoặc phần mềm mà ứng dụng sử dụng.

Ví dụ:

```xml
<manifest package="com.example.myapp">

    <uses-permission android:name="android.permission.INTERNET"/>

    <application
        android:label="@string/app_name">

        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
        </activity>

    </application>

</manifest>
```

---

## 2. App cần quyền (Permission) để làm gì?

Android sử dụng cơ chế Permission nhằm bảo vệ dữ liệu và quyền riêng tư của người dùng.

Một số ví dụ:

| Chức năng         | Permission            |
| ----------------- | --------------------- |
| Truy cập Internet | INTERNET              |
| Camera            | CAMERA                |
| Đọc danh bạ       | READ_CONTACTS         |
| Định vị GPS       | ACCESS_FINE_LOCATION  |
| Đọc bộ nhớ        | READ_EXTERNAL_STORAGE |

Ví dụ khai báo quyền Internet:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
```

Ý nghĩa:

* Cho phép ứng dụng gửi và nhận dữ liệu từ Internet.
* Nếu không khai báo thì các API, WebView hoặc HTTP Request sẽ không hoạt động.

---

## 3. Vòng đời (Lifecycle) của Activity Android

Một Activity trải qua các trạng thái sau:

```text
onCreate()
    ↓
onStart()
    ↓
onResume()
    ↓
[Activity đang chạy]

onPause()
    ↓
onStop()
    ↓
onDestroy()
```

### Ý nghĩa các hàm

#### onCreate()

Được gọi khi Activity được tạo lần đầu.

Thường dùng để:

* Gắn giao diện XML.
* Khởi tạo biến.
* Khởi tạo sự kiện.

Ví dụ:

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
}
```

#### onStart()

Activity bắt đầu hiển thị.

#### onResume()

Người dùng bắt đầu tương tác với Activity.

#### onPause()

Activity bị che một phần.

#### onStop()

Activity không còn hiển thị.

#### onDestroy()

Activity bị hủy hoàn toàn.

---

## 4. Tại sao project mới tạo lại có sẵn hàm onCreate()?

Android Framework quản lý Activity theo vòng đời.

Khi Activity được khởi tạo, hệ điều hành Android tự động gọi:

```java
onCreate()
```

Do đó Android Studio sinh sẵn hàm này để lập trình viên có nơi viết code khởi tạo.

Thông thường các công việc sau được đặt trong onCreate():

* setContentView()
* findViewById()
* Khai báo sự kiện
* Khởi tạo dữ liệu

---

## 5. Ngôn ngữ lập trình Android

Android Studio hỗ trợ:

* Java
* Kotlin

Trong bài thực hành sử dụng Java.

Ví dụ:

```java
TextView tv = findViewById(R.id.tvHello);
tv.setText("Xin chào Android");
```

---

## 6. Kiểm tra quyền trước khi thực hiện chức năng

Một số quyền nguy hiểm (Dangerous Permission) phải được kiểm tra lúc chạy.

Ví dụ kiểm tra quyền Camera:

```java
if (ContextCompat.checkSelfPermission(
        this,
        Manifest.permission.CAMERA)
        == PackageManager.PERMISSION_GRANTED) {

    // Đã có quyền
}
```

Nếu chưa có quyền:

```java
ActivityCompat.requestPermissions(
        this,
        new String[]{Manifest.permission.CAMERA},
        100);
```

Ý nghĩa:

* Kiểm tra người dùng đã cấp quyền hay chưa.
* Nếu chưa có thì yêu cầu cấp quyền.
* Tránh ứng dụng bị lỗi khi truy cập tài nguyên hệ thống.

---

## 7. Giao diện Android

Giao diện được mô tả bằng XML trong thư mục:

```text
res/layout
```

Ví dụ:

```xml
<TextView
    android:id="@+id/tvHello"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/hello"/>
```

Android Studio cung cấp:

* XML Design
* Design Preview

giúp xem giao diện trực quan ngay trong lúc thiết kế.

---

## 8. Không nên Hardcode Text

Không nên viết:

```xml
android:text="Xin chào"
```

Nên lưu trong:

```text
res/values/strings.xml
```

Ví dụ:

```xml
<string name="hello">Xin chào</string>
```

Tham chiếu:

```xml
android:text="@string/hello"
```

---

## 9. Cú pháp tham chiếu Resource

### String

```xml
@string/hello
```

### Color

```xml
@color/red
```

### Drawable

```xml
@drawable/logo
```

### Layout

```xml
R.layout.activity_main
```

### View

```xml
R.id.btnSubmit
```

---

## 10. Ưu điểm của việc tham chiếu Resource

* Dễ bảo trì.
* Dễ thay đổi giao diện.
* Tái sử dụng nhiều nơi.
* Hỗ trợ đa ngôn ngữ.
* Hỗ trợ Dark Theme.
* Giảm trùng lặp dữ liệu.

---

## 11. Android tự động theo Location, Language, Theme

Ví dụ:

```text
res/values/strings.xml
```

Tiếng Anh:

```text
res/values-en/strings.xml
```

Tiếng Việt:

```text
res/values-vi/strings.xml
```

Android sẽ tự chọn file phù hợp với ngôn ngữ thiết bị.

Tương tự:

```text
values-night
```

cho Dark Mode.

---

## 12. Việc hỗ trợ tự động giúp được gì?

Ứng dụng có thể:

* Quốc tế hóa (Internationalization).
* Hỗ trợ đa ngôn ngữ.
* Tự chuyển giao diện sáng/tối.
* Tăng trải nghiệm người dùng.
* Không cần viết code xử lý thủ công.

---

## 13. Đối tượng chứa (Layout Container)

Layout là đối tượng chứa các View con.

Ví dụ:

### LinearLayout

Sắp xếp theo chiều dọc:

```xml
<LinearLayout
    android:orientation="vertical">
</LinearLayout>
```

Sắp xếp theo chiều ngang:

```xml
<LinearLayout
    android:orientation="horizontal">
</LinearLayout>
```

### Gravity

Canh vị trí đối tượng:

```xml
android:gravity="center"
```

Ví dụ:

```xml
<LinearLayout
    android:gravity="center"
    android:orientation="vertical">
</LinearLayout>
```

---

## 14. Hiển thị Text phù hợp Language và Theme

Không nên:

```java
tv.setText("Xin chào");
```

Nên:

```java
tv.setText(R.string.hello);
```

hoặc

```java
tv.setText(getString(R.string.hello));
```

Android sẽ tự lấy nội dung phù hợp theo:

* Ngôn ngữ thiết bị.
* Theme hiện tại.
* Region của người dùng.

---

## 15. Event (Sự kiện)

Là hành động người dùng thực hiện trên giao diện.

Ví dụ:

* Click Button
* Click TextView
* Long Click
* Touch
* CheckBox Change

---

## 16. Để xử lý sự kiện thì Layout cần làm gì?

### Cách 1: Khai báo trong XML

```xml
<Button
    android:onClick="btnClick"/>
```

Trong Java:

```java
public void btnClick(View view){
    Toast.makeText(this,
            "Button Click",
            Toast.LENGTH_SHORT).show();
}
```

---

## 17. Xử lý sự kiện bằng Java (Cách 2)

Khai báo Listener.

XML:

```xml
<Button
    android:id="@+id/btnSubmit"/>
```

Java:

```java
Button btn = findViewById(R.id.btnSubmit);

btn.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {

        Toast.makeText(
                MainActivity.this,
                "Button Click",
                Toast.LENGTH_SHORT
        ).show();

    }
});
```

Hoặc Lambda:

```java
btn.setOnClickListener(v -> {
    Toast.makeText(
            this,
            "Button Click",
            Toast.LENGTH_SHORT
    ).show();
});
```

---

