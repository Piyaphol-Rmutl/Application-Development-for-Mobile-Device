# ENGCE307 การพัฒนาโปรแกรมประยุกต์สำหรับอุปกรณ์เคลื่อนที่ (Application Development for Mobile Device)

เอกสารประกอบการสอนและใบงานปฏิบัติการรายสัปดาห์ รายวิชา ENGCE307 การพัฒนาโปรแกรมประยุกต์สำหรับอุปกรณ์เคลื่อนที่ 3(2-3-5)
หลักสูตรวิศวกรรมศาสตรบัณฑิต สาขาวิชาวิศวกรรมคอมพิวเตอร์ (หลักสูตรปรับปรุง พ.ศ. 2565) มหาวิทยาลัยเทคโนโลยีราชมงคลล้านนา

## สารบัญ

- [ข้อมูลรายวิชา](#ข้อมูลรายวิชา)
- [เกณฑ์คะแนน](#เกณฑ์คะแนน)
- [กำหนดการสอนรายสัปดาห์](#กำหนดการสอนรายสัปดาห์)
- [เอกสารการสอนและใบงานรายสัปดาห์](#เอกสารการสอนและใบงานรายสัปดาห์)
- [ตำราและเอกสารอ้างอิง](#ตำราและเอกสารอ้างอิง)

## ข้อมูลรายวิชา

| รายการ | รายละเอียด |
|---|---|
| **รหัสวิชา** | ENGCE307 |
| **ชื่อวิชา (ภาษาไทย)** | การพัฒนาโปรแกรมประยุกต์สำหรับอุปกรณ์เคลื่อนที่ |
| **ชื่อวิชา (ภาษาอังกฤษ)** | Application Development for Mobile Device |
| **หน่วยกิต** | 3(2-3-5) — ทฤษฎี 2 ชั่วโมง ปฏิบัติ 3 ชั่วโมง ศึกษาด้วยตนเอง 5 ชั่วโมง/สัปดาห์ |
| **หลักสูตร** | หลักสูตรวิศวกรรมศาสตรบัณฑิต สาขาวิชาวิศวกรรมคอมพิวเตอร์ (หลักสูตรปรับปรุง พ.ศ. 2565) |
| **หมวดวิชา** | หมวดวิชาเฉพาะ วิชาเลือก (กลุ่มวิชาชีพเลือก) กลุ่มวิศวกรรมซอฟต์แวร์ |
| **ภาคการศึกษา / ชั้นปี** | ภาคการศึกษาที่ 2 ชั้นปีที่ 3 |
| **วิชาบังคับก่อน** | ไม่มี |
| **วิชาที่ต้องเรียนพร้อมกัน** | ไม่มี |
| **ผู้สอน** | ปิยพล ยืนยงสถาวร (piyaphol@rmutl.ac.th) |
| **สถานที่เรียน** | อาคารวิศวกรรมคอมพิวเตอร์ มหาวิทยาลัยเทคโนโลยีราชมงคลล้านนา เชียงใหม่ |
| **ตำราหลัก** | Google. (n.d.-a). Flutter documentation. สืบค้นจาก https://docs.flutter.dev/<br>Google. (n.d.-b). Learn Flutter: Learning pathway. สืบค้นจาก https://docs.flutter.dev/learn/pathway |

### คำอธิบายรายวิชา

ศึกษาและฝึกปฏิบัติเกี่ยวกับ หลักการของโปรแกรมบนอุปกรณ์เคลื่อนที่ เครื่องมือและภาษาที่ใช้สำหรับพัฒนาโปรแกรมประยุกต์ การติดต่อกับผู้ใช้ การสื่อสารกับระบบภายนอก การสร้างโปรแกรมประยุกต์ด้วยภาษาโปรแกรม การจำลองเพื่อทดสอบและแก้ไขบนระบบคอมพิวเตอร์

*Study and practice about mobile program principles, tools and languages for application development, user interface, communication with external systems, creating applications with programming languages, a simulation to test and fix on a computer system*

### จุดมุ่งหมายของรายวิชา

1. เพื่อให้นักศึกษามีความรู้ความเข้าใจหลักการของโปรแกรมบนอุปกรณ์เคลื่อนที่ แพลตฟอร์ม และวงจรชีวิตของโปรแกรมประยุกต์
2. เพื่อให้นักศึกษาสามารถติดตั้งและใช้เครื่องมือ Flutter SDK และภาษา Dart ในการพัฒนาโปรแกรมประยุกต์ข้ามแพลตฟอร์มได้
3. เพื่อให้นักศึกษาสามารถออกแบบและสร้างส่วนติดต่อกับผู้ใช้ที่ใช้งานง่าย ปรับตามขนาดหน้าจอ และรองรับการเข้าถึงได้
4. เพื่อให้นักศึกษาสามารถจัดการสถานะ ออกแบบสถาปัตยกรรม และจัดเก็บข้อมูลของโปรแกรมประยุกต์ได้อย่างเป็นระบบ
5. เพื่อให้นักศึกษาสามารถพัฒนาโปรแกรมประยุกต์ที่สื่อสารกับระบบภายนอก ได้แก่ เว็บเซอร์วิส บริการคลาวด์ และฮาร์ดแวร์ของอุปกรณ์
6. เพื่อให้นักศึกษาสามารถใช้เครื่องจำลองเพื่อทดสอบ ดีบัก และแก้ไขโปรแกรมประยุกต์บนระบบคอมพิวเตอร์ได้
7. เพื่อให้นักศึกษาตระหนักถึงความปลอดภัย ความเป็นส่วนตัวของข้อมูลผู้ใช้ และสามารถเตรียมโปรแกรมประยุกต์สำหรับการเผยแพร่ได้

### เครื่องมือและสภาพแวดล้อมที่ใช้

- เครื่องคอมพิวเตอร์ห้องปฏิบัติการ หน่วยความจำไม่น้อยกว่า 16 GB ที่รองรับการจำลองด้วยฮาร์ดแวร์ 1 เครื่องต่อนักศึกษา 1 คน
- Flutter SDK รุ่น stable ล่าสุด (ทดสอบใบงานด้วย Flutter 3.47 และ Dart 3.13) Android Studio, Android SDK และ Android Emulator, Visual Studio Code และ Google Chrome
- เครื่อง macOS พร้อม Xcode และ iOS Simulator สำหรับสาธิตการพัฒนาบน iOS
- โทรศัพท์เคลื่อนที่ระบบ Android หรือ iOS ของนักศึกษา (ถ้ามี) สำหรับทดสอบบนอุปกรณ์จริง
- Firebase Local Emulator Suite และบัญชี Firebase สำหรับการเรียนรู้, Git และบริการจัดเก็บซอร์สโค้ด
- เครื่องฉายภาพ (Projector) จอภาพ และระบบจัดการเรียนรู้ออนไลน์

## เกณฑ์คะแนน

### สัดส่วนคะแนน

| ที่ | วิธีการประเมิน | สัปดาห์ที่ประเมิน | สัดส่วนคะแนน |
|:---:|---|:---:|:---:|
| 1 | คะแนนจิตพิสัย: การเข้าชั้นเรียน ความตรงต่อเวลา และการปฏิบัติตามระเบียบห้องปฏิบัติการ ความซื่อสัตย์ทางวิชาการ จรรยาบรรณวิชาชีพ และการคุ้มครองข้อมูลผู้ใช้ | 1–18 | 5% |
| 2 | สอบกลางภาค | 9 | 20% |
| 3 | สอบปลายภาค | 18 | 20% |
| 4 | แบบทดสอบย่อยท้ายหน่วยเรียน | 2, 7, 10, 13, 14, 16 | 5% |
| 5 | แบบฝึกหัดเชิงวิเคราะห์และออกแบบ | 4, 6, 8, 10, 11, 14 | 10% |
| 6 | ใบงานปฏิบัติการ | 1–8, 10–16 | 30% |
| 7 | โครงงานกลุ่มพัฒนาโปรแกรมประยุกต์ (เอกสารความต้องการ ความก้าวหน้า รายงาน และการนำเสนอ) | 5–16 | 10% |
| | **รวม** | | **100%** |

### เกณฑ์การผ่านรายวิชา

| ที่ | เงื่อนไข | เกณฑ์ | หากไม่ผ่านเกณฑ์ |
|:---:|---|---|---|
| 1 | เวลาเข้าชั้นเรียน | ไม่ต่ำกว่าร้อยละ 80 ของเวลาเรียน | ได้ระดับคะแนน ต (F) |
| 2 | คะแนนรวมทั้งรายวิชา | ไม่ต่ำกว่าร้อยละ 50 | ได้ระดับคะแนน ต (F) |

### ระดับคะแนน (อิงเกณฑ์)

| คะแนนร้อยละ | ระดับคะแนน | ค่าระดับคะแนน |
|:---:|:---:|:---:|
| 80 ขึ้นไป | ก (A) | 4.0 |
| 75–79 | ข+ (B+) | 3.5 |
| 70–74 | ข (B) | 3.0 |
| 65–69 | ค+ (C+) | 2.5 |
| 60–64 | ค (C) | 2.0 |
| 55–59 | ง+ (D+) | 1.5 |
| 50–54 | ง (D) | 1.0 |
| ต่ำกว่า 50 | ต (F) | 0.0 |

## กำหนดการสอนรายสัปดาห์

| สัปดาห์ | หน่วยการเรียน | บทเรียน / หัวข้อ | ปฏิบัติการ | เอกสารอ้างอิง |
|:---:|---|---|---|---|
| 1 | หน่วยที่ 1 หลักการของโปรแกรมบนอุปกรณ์เคลื่อนที่ เครื่องมือ และภาษา | **1.1 หลักการของโปรแกรมประยุกต์บนอุปกรณ์เคลื่อนที่และเครื่องมือพัฒนา**<br>• ลักษณะของอุปกรณ์เคลื่อนที่และแพลตฟอร์ม Android และ iOS<br>• แนวทางการพัฒนาแบบ Native, Web, Hybrid และ Cross-platform<br>• สถาปัตยกรรมของ Flutter และเครื่องมือพัฒนา | ใบงานที่ 1 ติดตั้ง Flutter SDK, Android Studio, Android Emulator; flutter doctor, flutter create, flutter run, Hot Reload | เอกสารที่ 1–2<br>Get started, Quick install, Architectural overview |
| 2 | หน่วยที่ 1 หลักการของโปรแกรมบนอุปกรณ์เคลื่อนที่ เครื่องมือ และภาษา | **1.2 ภาษา Dart สำหรับการพัฒนาโปรแกรมประยุกต์**<br>• ชนิดข้อมูล ตัวแปร Null Safety และฟังก์ชัน<br>• คอลเลกชันและการเขียนโปรแกรมเชิงวัตถุ<br>• การเขียนโปรแกรมแบบอะซิงโครนัส | ใบงานที่ 2 Dart: Null Safety, คลาส, คอลเลกชัน, Future/async-await; dart create, dart run, dart test | เอกสารที่ 3<br>Dart language tour, Asynchronous programming |
| 3 | หน่วยที่ 2 การออกแบบและพัฒนาส่วนติดต่อกับผู้ใช้ | **2.1 วิดเจ็ตและโครงสร้างของโปรแกรมประยุกต์ Flutter**<br>• แนวคิดวิดเจ็ตและต้นไม้วิดเจ็ต (Widget Tree)<br>• โครงสร้างโปรเจกต์ pubspec.yaml และ StatelessWidget<br>• วิดเจ็ตพื้นฐาน ข้อความ รูปภาพ ไอคอน และแอสเซต | ใบงานที่ 3 MaterialApp, Scaffold, AppBar, Text, Icon, Image.asset, pubspec.yaml, Widget Inspector | เอกสารที่ 1–2<br>Widget fundamentals, Widget catalog, Assets |
| 4 | หน่วยที่ 2 การออกแบบและพัฒนาส่วนติดต่อกับผู้ใช้ | **2.2 การจัดวางเลย์เอาต์**<br>• หลักการ Constraints ของ Flutter<br>• วิดเจ็ตจัดวางแบบลูกเดียวและหลายลูก<br>• รายการและกริด | ใบงานที่ 4 Row/Column/Stack/Expanded, ListView.builder, GridView, แก้ RenderFlex Overflow ด้วย DevTools | เอกสารที่ 1–2<br>Layout, Understanding constraints, Lists & grids |
| 5 | หน่วยที่ 2 การออกแบบและพัฒนาส่วนติดต่อกับผู้ใช้ | **2.3 การรับข้อมูลจากผู้ใช้และวิดเจ็ตแบบมีสถานะ**<br>• StatefulWidget, setState และวงจรชีวิตของ State<br>• ปุ่ม ท่าทาง และการตอบสนองเหตุการณ์<br>• ฟอร์ม การป้อนข้อความ และการตรวจสอบข้อมูล | ใบงานที่ 5 StatefulWidget, setState, GestureDetector, Form/TextFormField validator, Checkbox, Switch, DropdownMenu, SnackBar | เอกสารที่ 1–2<br>User input, Stateful widgets, Forms |
| 6 | หน่วยที่ 2 การออกแบบและพัฒนาส่วนติดต่อกับผู้ใช้ | **2.4 การนำทางระหว่างหน้าจอและการออกแบบที่ปรับตามหน้าจอ**<br>• การนำทางแบบสแตกด้วย Navigator<br>• การนำทางแบบประกาศเส้นทางและเมนูนำทาง<br>• การออกแบบแบบ Adaptive และ Responsive และการเลื่อนด้วย Sliver | ใบงานที่ 6 Navigator push/pop, go_router, NavigationBar, LayoutBuilder, List–Detail บนโทรศัพท์และแท็บเล็ต | เอกสารที่ 1–2<br>Navigation, Adaptive layouts, Slivers |
| 7 | หน่วยที่ 2 การออกแบบและพัฒนาส่วนติดต่อกับผู้ใช้ | **2.5 ธีม แอนิเมชัน และการเข้าถึง**<br>• ระบบการออกแบบ Material 3 และ Cupertino และการกำหนดธีม<br>• แอนิเมชันแบบ Implicit และ Explicit<br>• การเข้าถึงและการรองรับหลายภาษา | ใบงานที่ 7 ThemeData/ColorScheme.fromSeed, Dark Mode, AnimatedContainer, Hero, Semantics, flutter_localizations | เอกสารที่ 1–2, 7<br>Theming, Animations, Accessibility |
| 8 | หน่วยที่ 3 การจัดการสถานะ สถาปัตยกรรม และการจัดเก็บข้อมูล | **3.1 การจัดการสถานะของโปรแกรมประยุกต์**<br>• สถานะชั่วคราวและสถานะของแอป<br>• ChangeNotifier, ListenableBuilder และ InheritedWidget<br>• แพ็กเกจจัดการสถานะ Provider | ใบงานที่ 8 ChangeNotifier, ListenableBuilder, provider (ChangeNotifierProvider, context.watch/read) | เอกสารที่ 1–2<br>ChangeNotifier, ListenableBuilder, State management |
| 9 | — | **สอบกลางภาค** | — | — |
| 10 | หน่วยที่ 3 การจัดการสถานะ สถาปัตยกรรม และการจัดเก็บข้อมูล | **3.2 สถาปัตยกรรมโปรแกรมประยุกต์และการจัดเก็บข้อมูลในเครื่อง**<br>• หลักการแยกส่วนและสถาปัตยกรรมแบบแบ่งชั้น (MVVM)<br>• การจัดเก็บข้อมูลแบบคีย์-ค่าและไฟล์<br>• ฐานข้อมูลในเครื่องด้วย SQLite | ใบงานที่ 9 MVVM (View/ViewModel/Repository), shared_preferences, sqflite CRUD | เอกสารที่ 1<br>App architecture guide, Persistence |
| 11 | หน่วยที่ 4 การสื่อสารกับระบบภายนอก | **4.1 การเชื่อมต่อเครือข่ายและเว็บเซอร์วิส**<br>• หลักการสื่อสารแบบ HTTP และ REST API<br>• การเรียกใช้ API ด้วยแพ็กเกจ http และการแปลง JSON<br>• การแสดงผลข้อมูลแบบอะซิงโครนัสและการจัดการข้อผิดพลาด | ใบงานที่ 10 http.get/post, jsonDecode, Model.fromJson, FutureBuilder, จัดการข้อผิดพลาด; ทดสอบกับ API จำลองบนเครื่องผู้สอน | เอกสารที่ 1–2<br>HTTP requests, Networking, JSON serialization |
| 12 | หน่วยที่ 4 การสื่อสารกับระบบภายนอก | **4.2 บริการคลาวด์สำหรับโปรแกรมประยุกต์บนอุปกรณ์เคลื่อนที่**<br>• แนวคิด Backend-as-a-Service และ Firebase<br>• การยืนยันตัวตนของผู้ใช้<br>• ฐานข้อมูลแบบเรียลไทม์ Cloud Firestore และกฎความปลอดภัย | ใบงานที่ 11 FlutterFire CLI, firebase_auth, cloud_firestore, StreamBuilder, Firebase Local Emulator Suite | เอกสารที่ 1, 5<br>Firebase for Flutter, Firestore, Authentication |
| 13 | หน่วยที่ 4 การสื่อสารกับระบบภายนอก | **4.3 การเชื่อมต่อกับฮาร์ดแวร์และแพลตฟอร์มของอุปกรณ์**<br>• แพ็กเกจและปลั๊กอิน และการเลือกใช้จาก pub.dev<br>• การขอสิทธิ์และความเป็นส่วนตัวของข้อมูลผู้ใช้<br>• กล้อง ตำแหน่งที่ตั้ง และเซนเซอร์<br>• Platform Channels | ใบงานที่ 12 image_picker, geolocator, permission (Manifest/Info.plist), MethodChannel, จำลอง GPS บน Emulator | เอกสารที่ 1, 4<br>Using packages, Platform channels |
| 14 | หน่วยที่ 5 การจำลอง การทดสอบ และการแก้ไขโปรแกรมประยุกต์ | **5.1 การจำลอง การดีบัก และการทดสอบโปรแกรมประยุกต์**<br>• เครื่องจำลอง Emulator และ Simulator และการดีบัก<br>• การทดสอบหน่วยและการทดสอบวิดเจ็ต<br>• การทดสอบแบบบูรณาการ | ใบงานที่ 13 Breakpoint, DevTools (Inspector, Logging), flutter test, Widget Test, Mock, integration_test บน Emulator | เอกสารที่ 1–2<br>DevTools, Testing, Debugging |
| 15 | หน่วยที่ 6 การผลิตและเผยแพร่โปรแกรมประยุกต์ | **6.1 ประสิทธิภาพ ความปลอดภัย และการเผยแพร่โปรแกรมประยุกต์**<br>• การวิเคราะห์และปรับปรุงประสิทธิภาพ<br>• แนวคิดความปลอดภัยของโปรแกรมประยุกต์บนอุปกรณ์เคลื่อนที่<br>• การสร้างไฟล์สำหรับเผยแพร่และการลงนามแอป | ใบงานที่ 14 Profile Mode, Performance View, flutter_secure_storage, flutter build apk/appbundle --obfuscate, keystore | เอกสารที่ 1, 6<br>Performance, Deployment, OWASP MASVS |
| 16 | หน่วยที่ 6 การผลิตและเผยแพร่โปรแกรมประยุกต์ | **6.2 แนวโน้มเทคโนโลยีและการบูรณาการโครงงานโปรแกรมประยุกต์**<br>• แนวโน้มเทคโนโลยีการพัฒนาโปรแกรมประยุกต์บนอุปกรณ์เคลื่อนที่<br>• การบูรณาการองค์ประกอบของโปรแกรมประยุกต์<br>• การนำเสนอและการประเมินโปรแกรมประยุกต์ | ใบงานที่ 15 ตรวจสอบรายการความพร้อมของโครงงาน, สาธิตบน Emulator/อุปกรณ์จริง, Git repository, การนำเสนอ | เอกสารที่ 1<br>AI in Flutter apps, Architectural overview |
| 17 | — | **ทบทวนบทเรียน** | — | — |
| 18 | — | **สอบปลายภาค** | — | — |

> เอกสารอ้างอิง: เลขเอกสารตรงกับรายการใน [เอกสารและแหล่งข้อมูลออนไลน์](#เอกสารและแหล่งข้อมูลออนไลน์) ตามด้วยชื่อหัวข้อในเอกสารนั้น

## เอกสารการสอนและใบงานรายสัปดาห์

ไฟล์ทั้งหมดอยู่ในโฟลเดอร์ [`weeks/`](weeks) แยกตามสัปดาห์ เอกสารประกอบการสอนประกอบด้วยใบเตรียมการสอน เนื้อหา แบบฝึกหัดท้ายบท และเอกสารอ้างอิง ส่วนใบงานมีเกณฑ์การให้คะแนนอยู่ท้ายใบงาน

| สัปดาห์ | หัวข้อ | เอกสารประกอบการสอน | ใบงาน |
|:---:|---|:---:|:---:|
| 1 | 1.1 หลักการของโปรแกรมประยุกต์บนอุปกรณ์เคลื่อนที่และเครื่องมือพัฒนา | [📄 PDF](weeks/week-01/ENGCE307_W01_lecture.pdf) | [🧪 ใบงานที่ 1](weeks/week-01/ENGCE307_Lab01.pdf) |
| 2 | 1.2 ภาษา Dart สำหรับการพัฒนาโปรแกรมประยุกต์ | [📄 PDF](weeks/week-02/ENGCE307_W02_lecture.pdf) | [🧪 ใบงานที่ 2](weeks/week-02/ENGCE307_Lab02.pdf) |
| 3 | 2.1 วิดเจ็ตและโครงสร้างของโปรแกรมประยุกต์ Flutter | [📄 PDF](weeks/week-03/ENGCE307_W03_lecture.pdf) | [🧪 ใบงานที่ 3](weeks/week-03/ENGCE307_Lab03.pdf) |
| 4 | 2.2 การจัดวางเลย์เอาต์ | [📄 PDF](weeks/week-04/ENGCE307_W04_lecture.pdf) | [🧪 ใบงานที่ 4](weeks/week-04/ENGCE307_Lab04.pdf) |
| 5 | 2.3 การรับข้อมูลจากผู้ใช้และวิดเจ็ตแบบมีสถานะ | [📄 PDF](weeks/week-05/ENGCE307_W05_lecture.pdf) | [🧪 ใบงานที่ 5](weeks/week-05/ENGCE307_Lab05.pdf) |
| 6 | 2.4 การนำทางระหว่างหน้าจอและการออกแบบที่ปรับตามหน้าจอ | [📄 PDF](weeks/week-06/ENGCE307_W06_lecture.pdf) | [🧪 ใบงานที่ 6](weeks/week-06/ENGCE307_Lab06.pdf) |
| 7 | 2.5 ธีม แอนิเมชัน และการเข้าถึง | [📄 PDF](weeks/week-07/ENGCE307_W07_lecture.pdf) | [🧪 ใบงานที่ 7](weeks/week-07/ENGCE307_Lab07.pdf) |
| 8 | 3.1 การจัดการสถานะของโปรแกรมประยุกต์ | [📄 PDF](weeks/week-08/ENGCE307_W08_lecture.pdf) | [🧪 ใบงานที่ 8](weeks/week-08/ENGCE307_Lab08.pdf) |
| 9 | **สอบกลางภาค** | [📄 PDF](weeks/week-09/ENGCE307_W09_lecture.pdf) | — |
| 10 | 3.2 สถาปัตยกรรมโปรแกรมประยุกต์และการจัดเก็บข้อมูลในเครื่อง | [📄 PDF](weeks/week-10/ENGCE307_W10_lecture.pdf) | [🧪 ใบงานที่ 9](weeks/week-10/ENGCE307_Lab09.pdf) |
| 11 | 4.1 การเชื่อมต่อเครือข่ายและเว็บเซอร์วิส | [📄 PDF](weeks/week-11/ENGCE307_W11_lecture.pdf) | [🧪 ใบงานที่ 10](weeks/week-11/ENGCE307_Lab10.pdf) |
| 12 | 4.2 บริการคลาวด์สำหรับโปรแกรมประยุกต์บนอุปกรณ์เคลื่อนที่ | [📄 PDF](weeks/week-12/ENGCE307_W12_lecture.pdf) | [🧪 ใบงานที่ 11](weeks/week-12/ENGCE307_Lab11.pdf) |
| 13 | 4.3 การเชื่อมต่อกับฮาร์ดแวร์และแพลตฟอร์มของอุปกรณ์ | [📄 PDF](weeks/week-13/ENGCE307_W13_lecture.pdf) | [🧪 ใบงานที่ 12](weeks/week-13/ENGCE307_Lab12.pdf) |
| 14 | 5.1 การจำลอง การดีบัก และการทดสอบโปรแกรมประยุกต์ | [📄 PDF](weeks/week-14/ENGCE307_W14_lecture.pdf) | [🧪 ใบงานที่ 13](weeks/week-14/ENGCE307_Lab13.pdf) |
| 15 | 6.1 ประสิทธิภาพ ความปลอดภัย และการเผยแพร่โปรแกรมประยุกต์ | [📄 PDF](weeks/week-15/ENGCE307_W15_lecture.pdf) | [🧪 ใบงานที่ 14](weeks/week-15/ENGCE307_Lab14.pdf) |
| 16 | 6.2 แนวโน้มเทคโนโลยีและการบูรณาการโครงงานโปรแกรมประยุกต์ | [📄 PDF](weeks/week-16/ENGCE307_W16_lecture.pdf) | [🧪 ใบงานที่ 15](weeks/week-16/ENGCE307_Lab15.pdf) |
| 17 | **ทบทวนบทเรียน** | [📄 PDF](weeks/week-17/ENGCE307_W17_lecture.pdf) | — |
| 18 | **สอบปลายภาค** | [📄 PDF](weeks/week-18/ENGCE307_W18_lecture.pdf) | — |

## ตำราและเอกสารอ้างอิง

### ตำราและหนังสือ

1. Bailey, T., & Biessek, A. (2023). Flutter for beginners: An introductory guide to building cross-platform mobile applications with Flutter 3 and Dart 3 (3rd ed.). Birmingham, UK: Packt Publishing.
2. Alessandria, S. (2023). Flutter cookbook (2nd ed.). Birmingham, UK: Packt Publishing.
3. Napoli, M. L. (2019). Beginning Flutter: A hands on guide to app development. Indianapolis, IN: John Wiley & Sons.
4. Windmill, E. (2020). Flutter in action. Shelter Island, NY: Manning Publications.
5. Zaccagnino, C. (2020). Programming Flutter: Native, cross-platform apps the easy way. Raleigh, NC: The Pragmatic Bookshelf.

### เอกสารและแหล่งข้อมูลออนไลน์

1. Google. (n.d.-a). Flutter documentation. สืบค้นจาก https://docs.flutter.dev/
2. Google. (n.d.-b). Learn Flutter: Learning pathway. สืบค้นจาก https://docs.flutter.dev/learn/pathway
3. Google. (n.d.-c). Dart documentation. สืบค้นจาก https://dart.dev/docs
4. Dart Team. (n.d.). pub.dev: The official package repository for Dart and Flutter apps. สืบค้นจาก https://pub.dev/
5. Google. (n.d.-d). Firebase documentation: Add Firebase to your Flutter app. สืบค้นจาก https://firebase.google.com/docs/flutter/setup
6. OWASP Foundation. (n.d.). OWASP mobile application security verification standard (MASVS). สืบค้นจาก https://mas.owasp.org/MASVS/
7. Google. (n.d.-e). Material Design 3. สืบค้นจาก https://m3.material.io/

---

© ปิยพล ยืนยงสถาวร หลักสูตรวิศวกรรมคอมพิวเตอร์ คณะวิศวกรรมศาสตร์ มหาวิทยาลัยเทคโนโลยีราชมงคลล้านนา
