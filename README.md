# Lab 02 – Hello World across Mobile Frameworks

<p>
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-Kotlin-7F52FF?logo=jetpackcompose&logoColor=white">
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-3.50.3-02569B?logo=flutter&logoColor=white">
  <img alt="React Native" src="https://img.shields.io/badge/React%20Native-Expo%20SDK%2058-61DAFB?logo=react&logoColor=black">
  <img alt="Android" src="https://img.shields.io/badge/Android-17%20(API%2037)-3DDC84?logo=android&logoColor=white">
</p>

| | |
|---|---|
| **Môn học** | Mobile Programming – Lập trình di động |
| **Bài** | Lab 02 – Hello World trên nhiều nền tảng di động (bài tập cá nhân) |
| **Họ tên** | Nguyễn Tuấn Hưng |
| **MSSV** | 24090019 |
| **Video demo** | [Xem trên Google Drive](https://drive.google.com/file/d/1WuMRK8zV3jk814E-6-FAlN5eHAuUMROk/view?usp=sharing) |
| **Repository** | TODO: dán link GitHub |

---

## Mục lục
1. [Giới thiệu](#1-giới-thiệu)
2. [Cấu trúc repository](#2-cấu-trúc-repository)
3. [Môi trường phát triển](#3-môi-trường-phát-triển)
4. [Cài đặt và chạy từng project](#4-cài-đặt-và-chạy-từng-project)
5. [Mã nguồn chính](#5-mã-nguồn-chính)
6. [Lỗi gặp phải và cách khắc phục](#6-lỗi-gặp-phải-và-cách-khắc-phục)
7. [So sánh framework](#7-so-sánh-framework)
8. [Trả lời câu hỏi](#8-trả-lời-câu-hỏi)
9. [Ảnh minh chứng](#9-ảnh-minh-chứng)
10. [Video demo](#10-video-demo)

---

## 1. Giới thiệu

Cùng một ứng dụng **bộ đếm** được xây dựng trên 3 framework, tạo và chạy trên **máy tính cá nhân** với **máy ảo Android** (không dùng DartPad / Expo Snack).

**Yêu cầu chung (đã hoàn thành ở cả 3 app):**
- ✅ Hiển thị **“Hello World – [Tên framework]”**, họ tên và MSSV
- ✅ Bộ đếm bắt đầu từ **0**
- ✅ Nút **+** (tăng 1), **−** (giảm 1), **Reset** (về 0)
- ✅ Giao diện cập nhật ngay sau mỗi thao tác
- ✅ Chạy trên máy ảo Android (Medium Phone – Android 17, API 37)

**Thử thách tự chọn (bonus):**
- ⭐ **Không cho giá trị âm**: nút **−** tự vô hiệu khi bộ đếm bằng 0
- ⭐ **Nhấn giữ (long-press)** vào con số để reset về 0
- ⭐ **Tạo APK**: `gradlew assembleDebug` (Compose) và `flutter build apk --debug` (Flutter)

---

## 2. Cấu trúc repository

```
Lab02-Mobile-Frameworks/
├── HelloCompose/                 # Jetpack Compose (Kotlin) – Android Studio
│   └── app/src/main/java/com/example/hellocompose/MainActivity.kt
├── hello_flutter/                # Flutter (Dart) – Android Studio + plugin Flutter
│   ├── lib/main.dart
│   └── test/widget_test.dart
├── HelloRN/                      # React Native + Expo (JavaScript) – VS Code
│   └── App.js
├── screenshots/                  # Ảnh minh chứng cài đặt và chạy app
├── .gitignore
└── README.md
```

| Thư mục | Framework | Ngôn ngữ | File chính | Quản lý state | Sự kiện |
|---|---|---|---|---|---|
| `HelloCompose/` | Jetpack Compose | Kotlin | `MainActivity.kt` | `remember { mutableStateOf(0) }` | `onClick`, `detectTapGestures(onLongPress)` |
| `hello_flutter/` | Flutter | Dart | `lib/main.dart` | `StatefulWidget` + `setState()` | `onPressed`, `GestureDetector(onLongPress)` |
| `HelloRN/` | React Native (Expo) | JavaScript | `App.js` | `useState(0)` | `onPress`, `onLongPress` |

---

## 3. Môi trường phát triển

**Máy:** Windows 11 Home 23H2. Android SDK và máy ảo **dùng chung** cho cả 3 project.

| Thành phần | Phiên bản / vị trí |
|---|---|
| Android Studio | 2026.2.3 – `D:\android studio\android studioo` |
| Android SDK | `D:\dev\Android\Sdk` (đã chuyển từ ổ C sang ổ D) |
| SDK Platform | Android 17 (API 37), Android 16 (API 36) |
| Build-Tools / Platform-Tools | 36.0.0 / 37.0.3 |
| Android SDK Command-line Tools | latest (cài thêm cho Flutter) |
| NDK / CMake | 28.2.13676358 / 3.22.1 (Flutter tự cài khi build lần đầu) |
| Android Emulator | 37.3.10 |
| Máy ảo | Medium Phone – Android 17 (API 37), x86_64, lưu tại `D:\dev\Android\avd` |
| JDK | JetBrains Runtime 25 (đi kèm Android Studio) |
| Gradle / AGP | 9.6.0 / 9.5.3 (cache tại `D:\dev\gradle`) |
| Kotlin / Compose BOM | 2.2.10 / 2026.02.01 |
| Flutter / Dart / DevTools | 3.50.3 (stable) / 3.14.3 / 2.61.0 – `D:\dev\flutter` |
| Node.js / npm | v26.13.0 / 11.20.0 |
| Expo | SDK 58 (React Native 0.88.2, template `blank`), chạy bằng Expo Go |
| Git | 2.55.0 |
| Editor | Android Studio (Compose, Flutter) · VS Code (React Native) |

### Biến môi trường đã cấu hình (User variables)

| Biến | Giá trị | Mục đích |
|---|---|---|
| `ANDROID_HOME` | `D:\dev\Android\Sdk` | Expo / Flutter tìm Android SDK |
| `ANDROID_AVD_HOME` | `D:\dev\Android\avd` | Lưu máy ảo ở ổ D |
| `GRADLE_USER_HOME` | `D:\dev\gradle` | Thư viện Gradle tải về ổ D |
| `PUB_CACHE` | `D:\dev\pub-cache` | Thư viện Flutter tải về ổ D |
| npm `cache` | `D:\dev\npm-cache` (`npm config set cache`) | Cache npm ở ổ D |
| `Path` (thêm) | `D:\dev\flutter\bin`, `D:\dev\Android\Sdk\platform-tools` | Gọi `flutter`, `adb` từ terminal |

---

## 4. Cài đặt và chạy từng project

### 4.1 Jetpack Compose

1. Dùng lại Android Studio + Android SDK từ Lab 01.
2. **New Project → Empty Activity** (mẫu Compose) – Name `HelloCompose`, package `com.example.hellocompose`, Kotlin, Min SDK 24.
3. Viết lại `MainActivity.kt` (composable `CounterScreen`, `Header`; state bằng `remember { mutableStateOf(0) }`).
4. **File → Open → `HelloCompose`** → Gradle Sync → chọn máy ảo → **Run ▶**.

```powershell
# hoặc build bằng dòng lệnh
cd HelloCompose
.\gradlew.bat assembleDebug     # BUILD SUCCESSFUL
```

### 4.2 Flutter

1. Tải Flutter SDK bằng Git:
   ```powershell
   git clone https://github.com/flutter/flutter.git -b stable D:\dev\flutter
   ```
2. Thêm `D:\dev\flutter\bin` và `platform-tools` vào `Path`, tạo biến `ANDROID_HOME`, `PUB_CACHE`.
3. Android Studio → **Settings → Plugins** → cài **Flutter** (kèm Dart).
4. Android Studio → **SDK Manager → SDK Tools** → cài **Android SDK Command-line Tools (latest)**.
5. Kiểm tra môi trường:
   ```powershell
   flutter --version
   flutter doctor --android-licenses
   flutter doctor -v        # Flutter ✓ · Android toolchain ✓ · Connected device ✓
   flutter devices          # emulator-5554 • Android 17 (API 37)
   ```
   > Dòng *Visual Studio ✗* chỉ cần khi làm app Windows desktop, đề bài không bắt buộc.
6. Chạy project:
   ```powershell
   flutter create hello_flutter
   cd hello_flutter
   flutter pub get
   flutter run -d emulator-5554
   ```
7. **Hot Reload:** sửa `main.dart` → lưu → nhấn `r` trong terminal (hoặc nút ⚡ trong Android Studio), bộ đếm **giữ nguyên giá trị**.
8. Kiểm thử widget (bấm +, −, Reset, nhấn giữ): `flutter test` → *All tests passed!*

### 4.3 React Native (Expo)

1. Node.js LTS + npm, VS Code.
2. Tạo và kiểm tra project:
   ```powershell
   node -v
   npm -v
   npx create-expo-app@latest HelloRN --template blank
   cd HelloRN
   npx expo-doctor        # 20/20 checks passed. No issues detected!
   npx expo start         # nhấn "a" để mở trên máy ảo Android (Expo Go)
   ```
3. **Fast Refresh:** sửa `App.js` → lưu → máy ảo cập nhật ngay, bộ đếm giữ nguyên giá trị.

> Clone repo về máy khác: chạy `npm install` trong `HelloRN/` và `flutter pub get` trong `hello_flutter/` trước khi chạy.

---

## 5. Mã nguồn chính

<details>
<summary><b>Jetpack Compose – remember + mutableStateOf</b></summary>

```kotlin
@Composable
fun CounterScreen() {
    var count by remember { mutableStateOf(0) }
    // ...
    Text(
        text = "$count",
        modifier = Modifier.pointerInput(Unit) {
            detectTapGestures(onLongPress = { count = 0 })      // bonus: nhấn giữ để reset
        }
    )
    Row {
        Button(onClick = { count-- }, enabled = count > 0) { Text("−") }   // bonus: không âm
        OutlinedButton(onClick = { count = 0 }) { Text("Reset") }
        Button(onClick = { count++ }) { Text("+") }
    }
}
```
</details>

<details>
<summary><b>Flutter – StatefulWidget + setState()</b></summary>

```dart
class _CounterPageState extends State<CounterPage> {
  int _count = 0;

  void _increment() => setState(() => _count++);
  void _decrement() { if (_count > 0) setState(() => _count--); }   // bonus: không âm
  void _reset() => setState(() => _count = 0);

  // GestureDetector(onLongPress: _reset, child: Text('$_count'))     // bonus: nhấn giữ
  // FilledButton(onPressed: _count > 0 ? _decrement : null, ...)
}
```
</details>

<details>
<summary><b>React Native – useState() + onPress</b></summary>

```javascript
export default function App() {
  const [count, setCount] = useState(0);
  return (
    <View style={styles.container}>
      <Pressable onLongPress={() => setCount(0)}>              {/* bonus: nhấn giữ */}
        <Text style={styles.count}>{count}</Text>
      </Pressable>
      <CounterButton label="−" disabled={count === 0}           // bonus: không âm
        onPress={() => setCount((c) => Math.max(0, c - 1))} />
      <CounterButton label="Reset" outline onPress={() => setCount(0)} />
      <CounterButton label="+" onPress={() => setCount((c) => c + 1)} />
    </View>
  );
}
```
</details>

---

## 6. Lỗi gặp phải và cách khắc phục

| # | Framework | Lỗi | Nguyên nhân | Cách khắc phục |
|---|---|---|---|---|
| 1 | Flutter / RN | `flutter` và `adb` *is not recognized* | Flutter mới tải, `platform-tools` chưa nằm trong `Path` | Thêm `flutter\bin` và `Sdk\platform-tools` vào `Path`, tạo `ANDROID_HOME`, **mở terminal mới** |
| 2 | Flutter | `flutter doctor`: *cmdline-tools component is missing* | Android Studio chưa cài Command-line Tools | SDK Manager → SDK Tools → tick **Android SDK Command-line Tools (latest)** → Apply |
| 3 | Flutter | `flutter doctor --android-licenses` → *Android sdkmanager not found* | Cùng nguyên nhân với lỗi 2 | Cài Command-line Tools rồi chạy lại |
| 4 | Flutter | *WARNING: sdkmanager is deprecated… The --licenses option is no longer needed* | Android SDK mới thay `sdkmanager` bằng `android` CLI | Không cần làm gì thêm, chạy lại `flutter doctor` → Android toolchain ✓ |
| 5 | Flutter | Build Android lần đầu mất ~10 phút | Gradle tự tải SDK Platform 36, CMake 3.22.1, NDK | Chờ tải xong; các lần sau chỉ ~20 giây |
| 6 | Flutter | `flutter run` cài app xong thì tự thoát; `flutter attach` báo lỗi *The method 'notifyListeners' isn't defined…* trong `_window_win32.dart` | Bộ nhớ đệm biên dịch cũ trong `build/` và `.dart_tool/` | `flutter clean` → `flutter run` lại → kết nối được DevTools, Hot Reload hoạt động |
| 7 | Flutter | `flutter test` lỗi ở file test mặc định | Test mẫu bấm icon `Icons.add`, app mới dùng nút chữ `+` | Viết lại `test/widget_test.dart` theo app bộ đếm mới |
| 8 | Flutter | `flutter doctor`: *Visual Studio not installed* | Chỉ cần cho app Windows desktop | Bỏ qua (đề không bắt buộc) |
| 9 | React Native | Chạy `npx` trong Git Bash: *'"node"' is not recognized* | Git Bash không gọi được `npx.cmd` của Node | Dùng **PowerShell** / terminal của VS Code |
| 10 | Chung | Ổ C đầy dần (SDK, máy ảo, Gradle, Flutter, npm ~30 GB) | Mặc định mọi thứ cài vào ổ C | Chuyển hết sang `D:\dev\…`, đặt `ANDROID_HOME`, `ANDROID_AVD_HOME`, `GRADLE_USER_HOME`, `PUB_CACHE`, npm cache; sửa SDK path trong Android Studio và `local.properties` |
| 11 | Emulator | Sau khi chuyển, máy ảo khởi động xong là tắt ngay | Snapshot Quick Boot cũ còn lưu đường dẫn ổ C | Khởi động lạnh 1 lần: `emulator -avd Medium_Phone -no-snapshot-load` (hoặc Device Manager → Cold Boot) |
| 12 | React Native | `npx expo start --android` kẹt ở *Downloading the Expo Go app … 1%* (hơn 20 phút, thử 2 lần) | Bước tự tải Expo Go của Expo CLI bị treo | Tự tải APK chính thức (`https://github.com/expo/expo-go-releases/releases/download/Expo-Go-58.0.6/Expo-Go-58.0.6.apk`, ~214 MB, xong trong ~9 giây) rồi `adb install` vào máy ảo; mở app bằng `adb reverse tcp:8081 tcp:8081` + link `exp://127.0.0.1:8081` (hoặc nhấn `a`) |
| 13 | React Native | `npx expo start --android` → *No Android connected device found* | Máy ảo đã tắt (bị đóng theo cửa sổ lệnh đã bật nó) | Mở lại máy ảo, chờ khởi động xong rồi chạy lại |
| 14 | Android Studio | Sau khi cài plugin Flutter/Dart, Android Studio không mở được: *Cannot lock system folders… `.port`: The file cannot be accessed by the system* | Lệnh cài plugin bị lỗi lúc thoát, để lại file khóa `.port` không xóa được | Đổi tên thư mục `%LOCALAPPDATA%\Google\AndroidStudio2026.2.3` rồi chép lại mọi thứ trừ `.port` |
| 15 | Flutter | Android Studio báo *Flutter device daemon exited (255): Flutter failed to read a file at …AndroidStudio2026.2.3.bak\.home* | Flutter quét mọi thư mục `AndroidStudio*` trong `%LOCALAPPDATA%\Google`, gặp thư mục sao lưu không có `.home` | Đổi tên thư mục sao lưu thành tên không bắt đầu bằng `AndroidStudio` |
| 16 | TODO | _(thêm lỗi khác nếu gặp khi tự chạy)_ | | |

**Bài học rút ra:** phần lớn lỗi đến từ **môi trường** (PATH, thiếu thành phần SDK, cache build) chứ không phải từ code. Công cụ kiểm tra hữu ích nhất: `flutter doctor -v`, `npx expo-doctor`, `flutter clean`, và luôn mở terminal mới sau khi sửa biến môi trường.

---

## 7. So sánh framework

| Tiêu chí | Android Java (Lab 01) | Jetpack Compose | Flutter | React Native (Expo) |
|---|---|---|---|---|
| **Ngôn ngữ** | Java + XML layout | Kotlin | Dart | JavaScript |
| **Công cụ** | Android Studio, Gradle, SDK, Emulator | Android Studio, Gradle, SDK, Emulator | Flutter SDK, Android Studio + plugin Flutter/Dart, SDK + Command-line Tools | Node.js, npm, VS Code, Expo CLI, Expo Go |
| **Độ khó cài đặt** | Khó nhất lần đầu: Android Studio, SDK, máy ảo | Dễ: dùng lại toàn bộ môi trường Lab 01 | Trung bình: thêm Flutter SDK, PATH, Command-line Tools, license; build lần đầu lâu | Dễ: Node.js có sẵn, `expo-doctor` 20/20 ngay |
| **Cấu trúc dự án** | `java/` (Activity) + `res/layout/*.xml` tách riêng | Chỉ code Kotlin (`MainActivity.kt`, `ui/theme/`), không cần XML layout | `lib/main.dart`, `test/`, `android/`, `ios/`, `web/`, `windows/`…, `pubspec.yaml` | `App.js`, `index.js`, `app.json`, `package.json`, `node_modules/` |
| **Thành phần UI** | View: `TextView`, `Button`, `LinearLayout` | Composable: `Text`, `Button`, `OutlinedButton`, `Column`, `Row` | Widget: `Text`, `FilledButton`, `OutlinedButton`, `Column`, `Row`, `Scaffold`, `AppBar` | Component: `View`, `Text`, `Pressable`, `StyleSheet` |
| **Xử lý sự kiện** | `setOnClickListener`, `android:onClick` | `onClick = { … }`, `detectTapGestures(onLongPress)` | `onPressed: …`, `GestureDetector(onLongPress: …)` | `onPress={…}`, `onLongPress={…}` |
| **Quản lý trạng thái** | Biến trong Activity + gọi `setText()` thủ công | `remember { mutableStateOf(0) }`, UI tự recompose | `StatefulWidget` + `setState()` | Hook `useState()` |
| **Hot Reload / Fast Refresh** | Không, phải build lại (Apply Changes hạn chế) | Live Edit / Compose Preview | Hot Reload (`r`), giữ nguyên state | Fast Refresh tự động khi lưu, giữ nguyên state |
| **Nền tảng hỗ trợ** | Android | Android (Compose Multiplatform: iOS, Desktop, Web) | Android, iOS, Web, Windows, macOS, Linux | Android, iOS, Web (qua Expo) |
| **Trải nghiệm** | Code dài, phải `findViewById` và gọi `setText()` để cập nhật UI; mỗi lần sửa phải build lại | Dùng lại môi trường Lab 01 nên không phải cài gì thêm; code gọn, UI tự cập nhật theo state; build lần đầu ~1–2 phút | Phải cài thêm Flutter SDK + Command-line Tools; build Android lần đầu ~10 phút; gặp lỗi `flutter run` tự thoát (sửa bằng `flutter clean`); Hot Reload rất nhanh, giữ nguyên state | Node.js có sẵn, `expo-doctor` 20/20 ngay; Expo CLI kẹt khi tải Expo Go (phải tải APK thủ công); Fast Refresh tự động khi lưu, không cần build native |

---

## 8. Trả lời câu hỏi

### Framework nào dễ cài đặt nhất? Dễ lập trình nhất?
_(Nháp – hãy sửa lại theo cảm nhận của bạn)_

- **Dễ cài đặt nhất:** **Jetpack Compose**, vì dùng lại toàn bộ Android Studio + Android SDK từ Lab 01, tạo project là build được ngay. Trong các framework phải cài mới, **React Native (Expo)** dễ hơn: máy đã có Node.js, `npx expo-doctor` báo 20/20 ngay lần đầu; còn Flutter phải tải SDK, thêm PATH, cài Command-line Tools và chờ build Android lần đầu khá lâu.
- **Dễ lập trình nhất:** **Flutter**. Toàn bộ giao diện và logic nằm trong `lib/main.dart`, widget Material có sẵn (`FilledButton`, `OutlinedButton`, `GestureDetector`) nên không phải tự viết style như React Native; chỉ cần `setState()` là UI cập nhật, và Hot Reload giữ nguyên giá trị bộ đếm khi sửa giao diện.

### Bạn gặp lỗi gì và đã khắc phục như thế nào?
Xem chi tiết ở [mục 6](#6-lỗi-gặp-phải-và-cách-khắc-phục). Tóm tắt:
- **PATH chưa có Flutter / adb** → thêm vào `Path`, mở terminal mới.
- **Thiếu Android SDK Command-line Tools** → cài qua SDK Manager.
- **`flutter run` tự thoát / lỗi biên dịch khi attach** → `flutter clean`.

### Bạn chọn framework nào cho đồ án cuối kỳ? Vì sao?
_(Nháp – hãy sửa lại theo lựa chọn của bạn)_

Em chọn **Flutter** vì:
1. **Một mã nguồn chạy nhiều nền tảng**: `flutter doctor` trên máy em đã sẵn sàng cho Android, Web (Chrome) và có thể thêm Windows.
2. **Hot Reload nhanh và giữ nguyên state**, giúp chỉnh giao diện nhanh hơn nhiều so với build lại như Android Java.
3. **Bộ widget Material 3 có sẵn**, giao diện đẹp mà không phải tự viết style; kiểm thử widget bằng `flutter test` cũng đơn giản.
4. Sau khi cài xong, `flutter doctor -v` chỉ rõ từng thành phần còn thiếu nên dễ tìm và sửa lỗi môi trường.

---

## 9. Ảnh minh chứng

### Jetpack Compose
| SDK Manager – SDK Platforms | SDK Manager – SDK Tools |
|---|---|
| ![SDK Platforms](screenshots/compose-sdk-platforms.png) | ![SDK Tools](screenshots/compose-sdk-tools.png) |
| **Gradle build thành công** | **App chạy trên máy ảo** |
| ![Build successful](screenshots/compose-build-success.png) | ![Compose app](screenshots/compose-app.png) |

### Flutter
| `flutter --version` | `flutter devices` |
|---|---|
| ![flutter --version](screenshots/flutter-version.png) | ![flutter devices](screenshots/flutter-devices.png) |
| **`flutter doctor -v`** | **`flutter run`** |
| ![flutter doctor -v](screenshots/flutter-doctor.png) | ![flutter run](screenshots/flutter-run.png) |
| **App chạy trên máy ảo** | **Hot Reload** |
| ![Flutter app](screenshots/flutter-app.png) | ![Hot Reload](screenshots/flutter-hot-reload.png) |

### React Native (Expo)
| `node -v` · `npm -v` | `npx expo-doctor` |
|---|---|
| ![node -v, npm -v](screenshots/node-npm.png) | ![expo-doctor](screenshots/expo-doctor.png) |
| **`npx expo start`** | **App chạy trong Expo Go** |
| ![expo start](screenshots/expo-start.png) | ![React Native app](screenshots/rn-app.png) |
| **Fast Refresh đang bật** | |
| ![Fast Refresh](screenshots/rn-fast-refresh-on.png) | |

---

## 10. Video demo

[▶ Lab02_NguyenTuanHung_24090019.mp4 – Google Drive](https://drive.google.com/file/d/1WuMRK8zV3jk814E-6-FAlN5eHAuUMROk/view?usp=sharing) (4:57)

| Thời gian | Nội dung |
|---|---|
| 0:00 | Giới thiệu – họ tên, MSSV, 3 framework |
| ~0:10 | **Jetpack Compose**: SDK Manager, `MainActivity.kt`, Gradle build, demo bộ đếm |
| ~1:10 | **Flutter**: `flutter --version`, `flutter doctor -v`, `flutter devices`, `main.dart`, `flutter run`, demo, Hot Reload |
| ~2:10 | **React Native**: `node -v`, `npm -v`, `npx expo-doctor`, `npx expo start`, `App.js`, demo trong Expo Go, Fast Refresh |
| ~3:00 | Lỗi gặp phải & cách khắc phục |
| ~3:20 | Bảng so sánh & lựa chọn framework cho đồ án |

---

<p align="center"><i>Nguyễn Tuấn Hưng · 24090019 · Mobile Programming – Lab 02</i></p>
