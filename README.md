# BookMind

**Ứng dụng đọc sách cá nhân tích hợp AI và giọng nói trên Android.**

BookMind là trợ lý đọc sách và quản lý tri thức cá nhân. Ứng dụng giúp người dùng đọc, nghe, hiểu, ghi nhớ và áp dụng kiến thức từ sách và tài liệu.

> **Trạng thái:** repository đang ở giai đoạn khởi tạo từ mẫu Android. Các tính năng bên dưới mô tả sản phẩm dự kiến và chưa được triển khai. Mã nguồn hiện tại chỉ hiển thị màn hình “Hello World!”.

## Mục lục

- [Mục tiêu](#mục-tiêu)
- [Đối tượng người dùng](#đối-tượng-người-dùng)
- [Tính năng dự kiến](#tính-năng-dự-kiến)
- [Lộ trình](#lộ-trình)
- [Kiến trúc](#kiến-trúc)
- [Công nghệ](#công-nghệ)
- [Giao diện](#giao-diện)
- [Cấu trúc repository](#cấu-trúc-repository)
- [Bắt đầu](#bắt-đầu)
- [Quyền riêng tư và bản quyền](#quyền-riêng-tư-và-bản-quyền)

## Mục tiêu

1. Giúp người dùng tiếp cận nội dung sách thuận tiện hơn.
2. Giảm thời gian tìm kiếm và tổng hợp thông tin trong sách.
3. Hỗ trợ hiểu sâu những nội dung phức tạp.
4. Chuyển nội dung sách thành kiến thức có thể ghi nhớ và ứng dụng.
5. Xây dựng kho tri thức cá nhân từ nhiều nguồn tài liệu.
6. Cá nhân hóa trải nghiệm đọc theo sở thích và thói quen của người dùng.

## Đối tượng người dùng

| Đối tượng | Nhu cầu |
| --- | --- |
| Người thích đọc sách | Quản lý thư viện và theo dõi tiến độ đọc |
| Sinh viên | Đọc, tóm tắt và hệ thống hóa kiến thức |
| Người đi làm | Nhanh chóng nắm bắt nội dung tài liệu chuyên môn |
| Người tự học | Hiểu sâu, ghi nhớ và ôn tập kiến thức |
| Người đọc nhiều tài liệu | Tìm kiếm và liên kết thông tin giữa nhiều tài liệu |

## Tính năng dự kiến

### Tài khoản

Đăng nhập bằng **Firebase Authentication** với hai phương thức:

- **Email và mật khẩu:** đăng ký, đăng nhập, xác minh email và đặt lại mật khẩu.
- **Google:** đăng nhập bằng tài khoản Google.

Hai phương thức dùng cùng một email có thể được liên kết với một tài khoản để dùng chung thư viện.

### Personal Library – Thư viện cá nhân

- Thêm sách thủ công, import PDF hoặc EPUB, quét ISBN, mã vạch hoặc ảnh bìa.
- Tìm sách theo tên, tác giả và thể loại; phân loại theo danh mục.
- Quản lý trạng thái: Chưa đọc, Đang đọc, Đã đọc, Đọc lại.
- Đánh giá, nhận xét, đánh dấu yêu thích và lưu lịch sử đọc.
- Đồng bộ thư viện giữa các thiết bị.

### Smart Reader – Trình đọc thông minh

- Đọc EPUB với tùy chỉnh cỡ chữ, font, độ sáng và chế độ sáng, tối hoặc Sepia.
- Đọc PDF; ở giai đoạn đầu, PDF hỗ trợ đọc và đánh dấu trang.
- Đánh dấu trang, highlight, ghi chú và tìm kiếm trong sách.
- Tự động lưu và khôi phục tiến độ đọc.
- Chọn đoạn văn để AI giải thích, tóm tắt, dịch, tra cứu khái niệm, giải thích thuật ngữ, tạo câu hỏi hoặc trích xuất ý chính.

### Voice System – Tương tác bằng giọng nói

- **Nghe sách:** đọc toàn bộ sách, theo chương hoặc đoạn được chọn; điều chỉnh tốc độ và giọng đọc; tạm dừng, tiếp tục và tua.
- **Nhập bằng giọng nói:** ghi chú, tìm sách và đặt câu hỏi cho AI.
- **Lệnh điều khiển:** đánh dấu đoạn, lưu nội dung, đọc lại đoạn trước và chuyển chương. Bộ lệnh cố định được xử lý trên thiết bị.
- **Trợ lý giọng nói:** hỏi AI bằng giọng nói và nghe câu trả lời. Hệ thống phân biệt lệnh điều khiển trình đọc với câu hỏi dành cho AI.

### AI Book Intelligence – Phân tích nội dung sách

- Quét bằng camera hoặc tải tài liệu; OCR và nhận diện tên sách, tác giả, cấu trúc chương.
- Tóm tắt nhanh, tóm tắt theo chương, tóm tắt chi tiết, ý chính, khái niệm và nội dung có thể ứng dụng.
- Tùy chỉnh độ dài, ngôn ngữ, mức độ chi tiết, đối tượng đọc và phong cách diễn giải.
- Phân tích chủ đề, luận điểm, lập luận, thuật ngữ và quan hệ giữa các nội dung.
- Hỏi đáp dựa trên nội dung sách. Câu trả lời kèm đoạn trích, chương và vị trí nếu xác định được, đồng thời phân biệt thông tin trong sách với phần AI bổ sung.
- Báo cáo câu trả lời AI chưa chính xác ngay dưới câu trả lời.

### Personal Knowledge – Tri thức cá nhân

- Ghi chú gắn với sách, chương và trang; phân loại theo chủ đề.
- Lưu và tìm kiếm highlight.
- Flashcard, câu hỏi trắc nghiệm, bài kiểm tra và ôn tập giãn cách.
- Sơ đồ tri thức và liên kết các khái niệm liên quan.
- So sánh nội dung và quan điểm giữa nhiều cuốn sách.
- Tìm kiếm toàn bộ thư viện theo từ khóa hoặc ngữ nghĩa.

### Reading Analytics – Thống kê đọc

- Số sách, số trang và thời gian đã đọc.
- Thời gian đọc trung bình mỗi ngày và chuỗi ngày đọc liên tục.
- Tiến độ từng cuốn, thể loại thường đọc, số ghi chú và highlight.
- Thời điểm đọc, tốc độ đọc, chủ đề quan tâm và nội dung cần ôn tập.
- Mục tiêu đọc hằng ngày và lời nhắc.

### Trải nghiệm sử dụng

- Đọc, highlight và ghi chú khi mất mạng, sau đó tự đồng bộ.
- Nghe sách với điều khiển trên màn hình khóa và tai nghe, kèm hẹn giờ tắt.
- Xuất ghi chú ra Markdown hoặc PDF.
- Ôn lại highlight mỗi ngày và widget “Đọc tiếp”.

## Lộ trình

| Giai đoạn | Phạm vi |
| --- | --- |
| **MVP** | Đăng nhập bằng email hoặc Google, thư viện, đọc EPUB/PDF, highlight, ghi chú, nghe sách, tóm tắt và hỏi đáp một cuốn |
| **Giai đoạn 2** | Quét ISBN/OCR, lệnh giọng nói, trợ lý giọng nói, flashcard và thống kê đọc |
| **Giai đoạn 3** | Sơ đồ tri thức, phân tích và tìm kiếm trên nhiều sách, gói dịch vụ |

## Kiến trúc

Ứng dụng Android lưu dữ liệu cục bộ trong Room và đồng bộ dữ liệu người dùng với Cloud Firestore. Nội dung dùng cho hỏi đáp được lưu trong Supabase. Edge Functions tìm các đoạn liên quan rồi gọi Gemini để tạo câu trả lời.

```mermaid
flowchart LR
    App[Android App] --> Room[Room và file cục bộ]
    App --> Auth[Firebase Authentication]
    App --> Firestore[Cloud Firestore]
    App --> Storage[Supabase Storage]
    App --> Functions[Supabase Edge Functions]
    Firestore <--> Room
    Auth -->|Firebase ID token| Storage
    Auth -->|Firebase ID token| Functions
    Functions --> Vector[Postgres và pgvector]
    Functions --> Gemini[Gemini API]
```

Luồng xử lý nội dung cho AI:

1. Ứng dụng trích xuất văn bản trên thiết bị và chia nội dung thành các đoạn.
2. File được tải lên Supabase Storage.
3. Edge Function tạo embedding và lưu vào pgvector.
4. Khi người dùng đặt câu hỏi, Edge Function tìm các đoạn liên quan và gọi Gemini.
5. Câu trả lời được trả về kèm nguồn tham chiếu trong sách.

## Công nghệ

| Thành phần | Công nghệ dự kiến |
| --- | --- |
| Ngôn ngữ và giao diện | Kotlin, Jetpack Compose, Material 3 |
| Kiến trúc ứng dụng | MVVM, Repository, Coroutines/Flow, Hilt |
| Lưu trữ cục bộ | Room có FTS, DataStore, WorkManager |
| Đọc sách | Readium Kotlin Toolkit |
| Trích xuất văn bản | Readium cho EPUB, PdfBox-Android cho PDF |
| Âm thanh và giọng nói | Android TextToSpeech, SpeechRecognizer, Media3 |
| Quét sách | CameraX, ML Kit Text Recognition và Barcode Scanning |
| Tài khoản | Firebase Authentication: email và Google |
| Dữ liệu người dùng | Cloud Firestore |
| File | Supabase Storage |
| Tìm kiếm cho RAG | Supabase Postgres và pgvector |
| Xử lý phía máy chủ | Supabase Edge Functions |
| AI | Gemini Developer API, gọi qua Edge Functions |
| Vận hành | FCM, Crashlytics, Analytics, Remote Config, App Check |
| Phát hành bản thử | Firebase App Distribution |

Giai đoạn thử nghiệm ưu tiên gói miễn phí: Firebase Spark và Supabase Free.

## Giao diện

Phong cách tối giản, gam màu ấm và ưu tiên nội dung chữ. Màn hình đọc ẩn các thanh công cụ khi người dùng không thao tác.

| Vai trò | Chế độ sáng | Chế độ tối |
| --- | --- | --- |
| Primary | `#3F4FA8` | `#B8C1FF` |
| Accent | `#F2A93B` | `#FFC56B` |
| Nền | `#FAF8F4` | `#121318` |
| Bề mặt | `#FFFFFF` | `#1C1E26` |
| Chữ chính | `#1F2128` | `#E6E4DF` |
| Chữ phụ | `#62646D` | `#A7A8B0` |
| Lỗi | `#B3261E` | `#FFB4AB` |

- Nền đọc Sepia: nền `#F6ECD9`, chữ `#3E3428`.
- Màu highlight: vàng `#FFE58A`, xanh lá `#BDE8B5`, xanh dương `#B9DCF7`, hồng `#F7C4D4`.
- Nội dung do AI tạo dùng màu tím `#7A5AC8` và có nhãn “AI”.
- Font giao diện: Be Vietnam Pro. Font nội dung đọc: Literata.

Thanh điều hướng dưới gồm **Trang chủ**, **Thư viện**, **Thêm**, **Tri thức** và **Cá nhân**.

## Cấu trúc repository

Cấu trúc hiện tại:

```text
BookMind/
├── app/
│   ├── src/main/
│   │   ├── java/com/example/bookmind/MainActivity.kt
│   │   ├── res/
│   │   └── AndroidManifest.xml
│   └── build.gradle.kts
├── gradle/
│   ├── libs.versions.toml
│   └── wrapper/
├── build.gradle.kts
├── settings.gradle.kts
├── gradlew
├── gradlew.bat
└── README.md
```

Cấu trúc dự kiến khi triển khai:

```text
BookMind/
├── app/src/main/java/com/example/bookmind/
│   ├── core/
│   ├── data/
│   ├── domain/
│   └── feature/
│       ├── auth/
│       ├── library/
│       ├── reader/
│       ├── voice/
│       ├── ai/
│       ├── knowledge/
│       ├── analytics/
│       ├── profile/
│       └── scan/
└── backend/
    ├── firebase/       # Firestore rules, indexes và cấu hình
    ├── supabase/       # migrations, RLS và Edge Functions
    └── scripts/        # script gán quyền cho tài khoản
```

## Bắt đầu

### Yêu cầu

- Android Studio hỗ trợ Android Gradle Plugin 9.1.1.
- JDK 21.
- Android SDK 36.
- Thiết bị hoặc trình giả lập chạy Android 7.0 (API 24) trở lên.

### Build và chạy

1. Clone repository và mở thư mục dự án bằng Android Studio.
2. Chờ Android Studio đồng bộ Gradle.
3. Chọn thiết bị hoặc trình giả lập rồi chạy cấu hình `app`.

Build từ dòng lệnh trên Windows:

```powershell
.\gradlew.bat assembleDebug
.\gradlew.bat test
```

Trên macOS hoặc Linux:

```bash
./gradlew assembleDebug
./gradlew test
```

APK debug được tạo tại `app/build/outputs/apk/debug/`.

### Cấu hình dịch vụ

Mã nguồn hiện tại chưa kết nối Firebase hoặc Supabase. Khi tích hợp các dịch vụ này:

- Thêm `google-services.json` của project Firebase vào module `app` và không đưa thông tin bí mật vào repository.
- Bật đăng nhập bằng Email/Password và Google trong Firebase Authentication.
- Cấu hình Supabase chấp nhận Firebase Authentication và áp dụng Row Level Security theo từng người dùng.
- Chỉ lưu khóa Gemini trong secrets của Supabase Edge Functions.

## Quyền riêng tư và bản quyền

- File người dùng tải lên chỉ người đó được truy cập.
- Ứng dụng không hỗ trợ phá DRM.
- Gói miễn phí của Gemini cho phép Google sử dụng nội dung được gửi lên để cải thiện sản phẩm. Trong giai đoạn thử nghiệm, chỉ dùng tài liệu công khai và không chứa thông tin nhạy cảm.
