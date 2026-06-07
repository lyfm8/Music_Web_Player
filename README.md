

# 🎵 Music Web Deploy (`music_web`)

## 1. Giới thiệu dự án

**Music Web Deploy** là một hệ thống website nghe nhạc và quản lý nội dung âm nhạc được xây dựng bằng Spring Boot. Ứng dụng cung cấp giao diện web render server-side bằng Thymeleaf, kết hợp các API REST để phục vụ tương tác động như bình luận, đánh giá, lịch sử nghe, yêu thích, xếp hạng và gợi ý nhạc bằng AI.

### Mục đích của hệ thống

- Xây dựng một nền tảng nghe nhạc trực tuyến có đầy đủ chức năng người dùng và quản trị.
- Cho phép quản lý bài hát, album, nghệ sĩ, thể loại, playlist và các tương tác của người dùng.
- Tích hợp các dịch vụ bên ngoài như Cloudinary, Google OAuth2 và Google Gemini để tăng trải nghiệm sử dụng.

### Các chức năng chính

- Đăng ký, đăng nhập, đăng xuất.
- Đăng nhập bằng tài khoản Google.
- Quản lý hồ sơ cá nhân, avatar, mật khẩu.
- Xem danh sách bài hát, album, nghệ sĩ, thể loại.
- Tìm kiếm, lọc và phân trang nội dung.
- Nghe nhạc, tăng lượt xem, ghi nhận lịch sử nghe.
- Yêu thích / bỏ yêu thích bài hát.
- Đánh giá và bình luận bài hát.
- Tạo và quản lý playlist cá nhân.
- Báo cáo nội dung vi phạm.
- Xếp hạng bài hát theo thời gian / thể loại.
- Gợi ý nhạc, chat AI và phân tích thói quen nghe nhạc qua Gemini.
- Trang quản trị: quản lý người dùng, bài hát, thống kê và nhật ký hệ thống.

---

## 2. Công nghệ sử dụng

### Frontend

- **Thymeleaf**: render giao diện HTML từ server.
- **Thymeleaf Layout Dialect**: tái sử dụng layout và fragment.
- **HTML5 / CSS3 / JavaScript**: xây dựng giao diện và tương tác động.
- **Font Awesome**: icon hiển thị trong giao diện.
- **Google Fonts (Roboto)**: font chữ giao diện.
- **Thymeleaf Extras Spring Security 6**: hiển thị nội dung theo trạng thái đăng nhập / phân quyền.

### Backend

- **Java 17**
- **Spring Boot 4.0.0**
- **Spring MVC**
- **Spring Data JPA**
- **Spring Security**
- **Spring Security OAuth2 Client**
- **Bean Validation**
- **MapStruct**
- **Lombok**
- **Jackson JSR310**
- **Commons IO**

### Database

- **MySQL**
- **Hibernate / JPA** cho ORM và đồng bộ bảng dữ liệu.

### Tích hợp / dịch vụ bên thứ ba

- **Cloudinary**: lưu trữ và xử lý file media (ảnh bìa, ảnh upload, file nhạc).
- **Google OAuth2**: đăng nhập bằng tài khoản Google.
- **Google Gemini API**: gợi ý nhạc nâng cao, chat AI, so sánh bài hát, phân tích thói quen nghe nhạc.
- **JWT**: tạo và xác thực token đăng nhập.

### Build & Deploy

- **Maven**
- **WAR packaging**
- **Spring Boot Maven Plugin**
- Hỗ trợ triển khai trên **Tomcat** bên ngoài (do cấu hình `provided` cho Tomcat).

> **Lưu ý:** Trong source hiện tại **không thấy** tích hợp **VNPAY** hoặc **Socket.io**. Nếu các tính năng này được bổ sung ở nhánh khác, cần cập nhật lại README tương ứng.

---

## 3. Kiến trúc và cấu trúc thư mục

### Tổng quan kiến trúc

Ứng dụng đang đi theo mô hình **MVC + Service Layer + Repository Layer**:

- **Controller**: nhận request từ trình duyệt / API.
- **Service**: xử lý nghiệp vụ, kiểm tra điều kiện, gọi dịch vụ ngoài.
- **Repository**: truy xuất dữ liệu qua JPA.
- **Entity**: mô hình bảng dữ liệu trong MySQL.
- **DTO / Mapper**: tách dữ liệu truyền giữa lớp nghiệp vụ và giao diện / API.
- **Security**: xử lý xác thực, phân quyền, OAuth2 và JWT.

### Cấu trúc thư mục chính

```text
src/
├── main/
│   ├── java/com/example/music_web/
│   │   ├── MusicWebApplication.java      # Lớp khởi chạy ứng dụng Spring Boot
│   │   ├── ServletInitializer.java       # Hỗ trợ deploy WAR
│   │   ├── config/                      # Cấu hình hệ thống
│   │   ├── controller/                  # Controller MVC và REST API
│   │   ├── dto/                         # Object truyền dữ liệu request/response
│   │   ├── Entity/                       # Entity JPA ánh xạ bảng database
│   │   ├── enums/                        # Enum cho role, provider, trạng thái...
│   │   ├── exception/                    # Exception và handler toàn cục
│   │   ├── mapper/                       # Mapper giữa Entity và DTO
│   │   ├── repository/                   # Spring Data JPA Repository
│   │   ├── security/                     # JWT, OAuth2, filter, handler đăng nhập
│   │   └── service/                      # Xử lý nghiệp vụ
│   └── resources/
│       ├── application.properties        # Cấu hình DB, Cloudinary, OAuth2, Gemini...
│       ├── static/
│       │   ├── css/                      # CSS tĩnh
│       │   └── images/                   # Ảnh mặc định / tài nguyên tĩnh
│       └── templates/
│           ├── layout.html               # Layout chung
│           ├── index.html                # Trang chủ
│           ├── login.html                # Đăng nhập
│           ├── register.html             # Đăng ký
│           ├── profile.html              # Hồ sơ cá nhân
│           ├── favorites.html            # Danh sách yêu thích
│           ├── history.html              # Lịch sử nghe
│           ├── for-you.html              # Trang đề xuất cá nhân
│           ├── ai-dj.html                # Trang AI DJ / Gemini
│           ├── ranking.html              # Bảng xếp hạng
│           ├── admin/                    # Giao diện quản trị
│           ├── albums/                   # Giao diện album
│           ├── artists/                  # Giao diện nghệ sĩ
│           ├── genres/                   # Giao diện thể loại
│           ├── playlists/                # Giao diện playlist
│           ├── songs/                    # Giao diện bài hát
│           └── ...
└── test/
	└── java/com/example/music_web/       # Test ứng dụng
```

### Vai trò của từng thư mục chính

#### `config/`

- `SecurityConfig`: cấu hình Spring Security, form login, Google OAuth2, logout, filter chain.
- `CloudinaryConfig`: tạo bean Cloudinary từ cấu hình môi trường.
- `DataSeeder`: khởi tạo dữ liệu mẫu, bao gồm tài khoản admin mặc định.
- `WebConfig`: cấu hình web / tài nguyên tĩnh nếu có.

#### `controller/`

- Chứa toàn bộ route của website và REST API.
- Bao gồm controller cho người dùng, bài hát, album, nghệ sĩ, thể loại, playlist, bình luận, đánh giá, báo cáo, xếp hạng, tìm kiếm, AI Gemini và quản trị.

#### `dto/`

- Chứa các lớp request/response như `AuthDTO`, `SongResponse`, `UploadResponse`, `RatingRequest`, `ReportRequest`, `AdvancedAiRequest`...
- Giúp tách dữ liệu trao đổi khỏi entity để tránh phụ thuộc trực tiếp vào database model.

#### `Entity/`

- Chứa các entity JPA ánh xạ với bảng dữ liệu: `User`, `Song`, `Album`, `Artist`, `Genre`, `Playlist`, `Comment`, `Favorite`, `ListeningHistory`, `SongRating`, `Report`, `SystemLog`, `SongRanking`...

#### `enums/`

- Chứa enum dùng chung như `Role`, `Provider`, `ReportStatus`.

#### `exception/`

- Chứa `AppException`, `ErrorCode` và `GlobalExceptionHandler` để chuẩn hóa phản hồi lỗi và ghi log hệ thống.

#### `mapper/`

- Chứa các mapper giữa entity và DTO (`SongMapper`, `AlbumMapper`, `ArtistMapper`, `GenreMapper`).

#### `repository/`

- Chứa các interface kế thừa `JpaRepository` để thao tác database.
- Ví dụ: `UserRepository`, `SongRepository`, `PlaylistRepository`, `CommentRepository`, `ReportRepository`...

#### `security/`

- Xử lý xác thực và bảo mật: `JwtUtil`, `JwtAuthenticationFilter`, `CustomOAuth2UserService`, `LoginSuccessHandler`, `LogoutLogger`.

#### `service/`

- Chứa toàn bộ nghiệp vụ: upload Cloudinary, bình luận, đánh giá, lịch sử nghe, yêu thích, AI, đề xuất, quản lý user, log hệ thống...

#### `templates/`

- Giao diện Thymeleaf cho toàn bộ website.
- Có cấu trúc trang chính, layout, fragment, và các module riêng như bài hát, album, nghệ sĩ, playlist, admin.

#### `static/`

- Chứa CSS, ảnh mặc định và tài nguyên tĩnh dùng chung.

#### `uploads/`

- Thư mục lưu ảnh avatar người dùng upload cục bộ trên máy chủ.

---

## 4. Các chức năng của hệ thống

| Chức năng | Mô tả |
| --- | --- |
| Đăng ký tài khoản | Tạo tài khoản mới với username, password hợp lệ. |
| Đăng nhập / đăng xuất | Hỗ trợ đăng nhập bằng form và thoát phiên làm việc. |
| Đăng nhập Google | Cho phép người dùng đăng nhập qua Google OAuth2. |
| Quản lý hồ sơ cá nhân | Xem và cập nhật thông tin cá nhân, avatar, mật khẩu. |
| Quản lý bài hát | Danh sách, chi tiết, upload, chỉnh sửa, xóa bài hát. |
| Quản lý album | Tạo mới, xem chi tiết, chỉnh sửa album. |
| Quản lý nghệ sĩ | Danh sách, upload và quản lý nghệ sĩ. |
| Quản lý thể loại | Tạo mới, chỉnh sửa và duyệt thể loại nhạc. |
| Tìm kiếm và lọc nhạc | Tìm theo tên, nghệ sĩ, album, thể loại và từ khóa. |
| Phát nhạc / tăng view | Ghi nhận lượt xem khi người dùng nghe bài hát. |
| Lịch sử nghe | Lưu và hiển thị lịch sử nghe theo người dùng. |
| Yêu thích bài hát | Thêm / bỏ yêu thích để xây dựng thư viện cá nhân. |
| Playlist cá nhân | Tạo playlist, chỉnh sửa, thêm bài hát, xóa playlist. |
| Bình luận bài hát | Người dùng có thể viết bình luận theo từng bài hát. |
| Like / Dislike bình luận | Hỗ trợ phản ứng bình luận bằng like/dislike. |
| Đánh giá bài hát | Gửi rating, review và tính điểm trung bình. |
| Báo cáo vi phạm | Gửi báo cáo cho bài hát hoặc bình luận vi phạm. |
| Bảng xếp hạng | Xem top bài hát theo ngày / tuần / tháng và theo thể loại. |
| Trang For You | Gợi ý nội dung dựa trên hành vi và sở thích người dùng. |
| AI DJ / Gemini | Gợi ý bài hát nâng cao, chat AI, so sánh bài hát, phân tích thói quen nghe. |
| Quản trị hệ thống | Quản lý người dùng, khóa/mở khóa, xóa user, xem nhật ký hệ thống. |
| Upload media lên Cloudinary | Upload ảnh bìa, ảnh playlist, file nhạc lên Cloudinary. |
| Upload avatar cục bộ | Lưu avatar người dùng vào thư mục `uploads/avatars/`. |

---

## 5. Hướng dẫn cài đặt

> Dự án này là **Spring Boot + Maven**, **không phải Node.js**, nên không sử dụng `npm install` hay `npm run dev`.

### 5.1. Clone project

```bash
git clone <URL-repository>
cd music-web-deploy
```

### 5.2. Cài đặt package / dependency

```powershell
.\mvnw.cmd clean install
```

Hoặc nếu máy đã cài Maven toàn cục:

```bash
mvn clean install
```

### 5.3. Cấu hình file `.env` hoặc biến môi trường

Hiện tại dự án đang cấu hình trực tiếp trong `src/main/resources/application.properties`. Khi triển khai thực tế, nên chuyển các thông tin nhạy cảm sang biến môi trường hoặc file cấu hình riêng.

#### Các biến cần thiết / nên cấu hình

```env
SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3306/musicweb1
SPRING_DATASOURCE_USERNAME=root
SPRING_DATASOURCE_PASSWORD=your_password

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

SPRING_SECURITY_OAUTH2_CLIENT_REGISTRATION_GOOGLE_CLIENT_ID=your_google_client_id
SPRING_SECURITY_OAUTH2_CLIENT_REGISTRATION_GOOGLE_CLIENT_SECRET=your_google_client_secret

GOOGLE_GEMINI_API_KEY=your_gemini_api_key
GOOGLE_GEMINI_URL=your_gemini_endpoint

SPRING_SERVLET_MULTIPART_MAX_FILE_SIZE=50MB
SPRING_SERVLET_MULTIPART_MAX_REQUEST_SIZE=50MB

# Khuyến nghị bổ sung để bảo mật tốt hơn
JWT_SECRET=your_jwt_secret_key
```

> **Lưu ý quan trọng:** Trong source hiện tại, `JwtUtil` đang dùng secret key cố định trong mã nguồn. Khi triển khai thực tế, nên externalize secret này để tránh lộ thông tin bảo mật.

### 5.4. Chạy dự án

```powershell
.\mvnw.cmd spring-boot:run
```

Hoặc build WAR rồi chạy bằng Tomcat / môi trường triển khai bên ngoài:

```powershell
.\mvnw.cmd clean package
```

Sau khi chạy thành công, truy cập:

```text
http://localhost:8080
```

### 5.5. Tài khoản mẫu

`DataSeeder` sẽ tự tạo tài khoản quản trị mẫu nếu chưa tồn tại:

| Username | Password | Vai trò |
| --- | --- | --- |
| `admin` | `123456` | `ADMIN` |

> Nên đổi mật khẩu ngay khi triển khai thực tế.

---

## 6. API chính

### 6.1. Nhóm xác thực và người dùng

| Endpoint | Phương thức | Mô tả |
| --- | --- | --- |
| `/login` | `GET` | Hiển thị trang đăng nhập. |
| `/register` | `GET` | Hiển thị form đăng ký. |
| `/register` | `POST` | Xử lý tạo tài khoản mới. |
| `/profile` | `GET` | Hiển thị hồ sơ cá nhân. |
| `/profile/update` | `POST` | Cập nhật thông tin hồ sơ. |
| `/profile/change-password` | `POST` | Đổi mật khẩu. |
| `/profile/upload-avatar` | `POST` | Upload avatar người dùng. |
| `/api/users/{id}` | `GET` | Lấy thông tin người dùng theo ID. |

### 6.2. Nhóm bài hát

| Endpoint | Phương thức | Mô tả |
| --- | --- | --- |
| `/songs` | `GET` | Danh sách bài hát, có lọc và phân trang. |
| `/songs/{songId}` | `GET` | Chi tiết bài hát. |
| `/songs/upload` | `GET` | Hiển thị form upload bài hát. |
| `/songs/upload` | `POST` | Tạo mới bài hát. |
| `/songs/{songId}/edit` | `GET` | Hiển thị form chỉnh sửa bài hát. |
| `/songs/{songId}/edit` | `POST` | Cập nhật bài hát. |
| `/songs/{songId}/delete` | `POST` | Xóa bài hát. |
| `/songs/{songId}/increment-view` | `POST` | Tăng lượt xem khi nghe. |

### 6.3. Nhóm album / nghệ sĩ / thể loại

| Endpoint | Phương thức | Mô tả |
| --- | --- | --- |
| `/albums` | `GET` | Danh sách album. |
| `/albums/{albumId}` | `GET` | Chi tiết album. |
| `/albums/upload` | `GET` / `POST` | Tạo album mới. |
| `/albums/{albumId}/edit` | `GET` / `POST` | Chỉnh sửa album. |
| `/artists` | `GET` | Danh sách nghệ sĩ. |
| `/artists/{artistId}` | `GET` | Chi tiết nghệ sĩ. |
| `/artists/upload` | `GET` / `POST` | Tạo nghệ sĩ mới. |
| `/genres` | `GET` | Danh sách thể loại. |
| `/genres/{genreId}` | `GET` | Chi tiết thể loại. |
| `/genres/upload` | `GET` / `POST` | Tạo thể loại mới. |

### 6.4. Nhóm playlist

| Endpoint | Phương thức | Mô tả |
| --- | --- | --- |
| `/playlists` | `GET` | Danh sách playlist của người dùng. |
| `/playlists/create` | `GET` | Hiển thị form tạo playlist. |
| `/playlists/save` | `POST` | Lưu playlist mới hoặc cập nhật playlist. |
| `/playlists/edit/{id}` | `GET` | Hiển thị form chỉnh sửa playlist. |
| `/playlists/delete/{id}` | `GET` | Xóa playlist. |
| `/playlists/{id}` | `GET` | Xem chi tiết playlist. |
| `/playlists/{id}/add-song` | `POST` | Thêm bài hát vào playlist. |
| `/playlists/search-songs` | `GET` | Tìm bài hát để thêm vào playlist (JSON). |

### 6.5. Nhóm tương tác người dùng

| Endpoint | Phương thức | Mô tả |
| --- | --- | --- |
| `/api/history/{userId}` | `GET` | Lấy lịch sử nghe nhạc của người dùng. |
| `/api/history/log` | `POST` | Ghi nhận lượt nghe / lịch sử. |
| `/api/history/{historyId}` | `DELETE` | Xóa một mục lịch sử. |
| `/api/favorites/{userId}` | `GET` | Lấy danh sách bài hát yêu thích. |
| `/api/favorites/toggle` | `POST` | Thêm / bỏ yêu thích bài hát. |
| `/api/foryou/{userId}` | `GET` | Lấy dữ liệu đề xuất cá nhân. |

### 6.6. Bình luận, đánh giá, báo cáo

| Endpoint | Phương thức | Mô tả |
| --- | --- | --- |
| `/api/comments/song/{songId}` | `GET` | Lấy danh sách bình luận của bài hát. |
| `/api/comments/add` | `POST` | Tạo bình luận mới. |
| `/api/comments/react` | `POST` | Like / dislike bình luận. |
| `/api/ratings` | `POST` | Thêm hoặc cập nhật đánh giá bài hát. |
| `/api/reports/create` | `POST` | Gửi báo cáo vi phạm cho bài hát / bình luận. |

### 6.7. Xếp hạng và tìm kiếm

| Endpoint | Phương thức | Mô tả |
| --- | --- | --- |
| `/ranking` | `GET` | Hiển thị trang bảng xếp hạng. |
| `/ranking/data` | `GET` | Trả dữ liệu ranking dạng JSON theo `mode` và `genreId`. |
| `/search/fragment` | `GET` | Trả fragment kết quả tìm kiếm nhanh. |

### 6.8. AI / Gemini

| Endpoint | Phương thức | Mô tả |
| --- | --- | --- |
| `/api/gemini/advanced-recommend` | `POST` | Gợi ý bài hát nâng cao theo mood, genre, activity, BPM, rating... |
| `/api/gemini/recommend-by-mood` | `POST` | Gợi ý nhanh theo cảm xúc. |
| `/api/gemini/chat` | `POST` | Chat với trợ lý AI. |
| `/api/gemini/compare-songs` | `POST` | So sánh các bài hát. |
| `/api/gemini/analyze-listening-habits/{userId}` | `POST` | Phân tích thói quen nghe nhạc của người dùng. |

### 6.9. Upload media

| Endpoint | Phương thức | Mô tả |
| --- | --- | --- |
| `/upload/cover` | `POST` | Upload ảnh bìa / cover lên Cloudinary. |

### 6.10. Quản trị

| Endpoint | Phương thức | Mô tả |
| --- | --- | --- |
| `/admin/dashboard` | `GET` | Trang dashboard quản trị, thống kê user và log. |
| `/admin/user/toggle-lock/{id}` | `POST` | Khóa / mở khóa người dùng. |
| `/admin/user/delete/{id}` | `POST` | Xóa người dùng. |
| `/admin/manager` | `GET` | Trang quản lý tập trung bài hát, album, nghệ sĩ, thể loại. |

---

## 7. Quy trình hoạt động của hệ thống

### Luồng xử lý tổng quát

```text
Người dùng
   ↓
Giao diện Thymeleaf / JavaScript
   ↓
Controller MVC hoặc REST API
   ↓
Service xử lý nghiệp vụ
   ↓
Repository / JPA
   ↓
MySQL
   ↓
Cloudinary / Google OAuth2 / Google Gemini (nếu có)
   ↓
Phản hồi JSON hoặc HTML quay lại trình duyệt
```

### Ví dụ luồng nghe nhạc

1. Người dùng mở trang danh sách hoặc trang chi tiết bài hát.
2. Frontend gọi controller để lấy dữ liệu bài hát, album, nghệ sĩ và bình luận.
3. Khi người dùng phát nhạc, hệ thống ghi lại lịch sử nghe và tăng lượt xem.
4. Dữ liệu được lưu vào MySQL qua service và repository.
5. Nếu người dùng tương tác như thích bài hát, bình luận hay đánh giá, các API tương ứng sẽ cập nhật dữ liệu ngay lập tức.
6. Hệ thống dùng lịch sử nghe, lượt thích và dữ liệu ranking để tạo trang `For You` và gợi ý AI.

### Luồng đăng nhập

1. Người dùng đăng nhập bằng form hoặc Google OAuth2.
2. Spring Security xác thực thông tin, sau đó gọi `LoginSuccessHandler` để ghi log và điều hướng.
3. `CustomOAuth2UserService` đồng bộ thông tin Google vào database nếu là tài khoản mới.
4. `JwtAuthenticationFilter` và `JwtUtil` hỗ trợ lớp xác thực token nếu cần dùng JWT trong các request đã đăng nhập.

---

## 8. Các tính năng nổi bật

- 🎧 **Giao diện nghe nhạc hiện đại**, bố cục web rõ ràng, có layout dùng chung.
- 🔐 **Xác thực và phân quyền** với Spring Security, Role `USER` và `ADMIN`.
- 🪪 **Đăng nhập Google** thông qua OAuth2.
- 🪙 **JWT** hỗ trợ bảo mật và xác thực token.
- ☁️ **Upload media lên Cloudinary** cho ảnh bìa và file nhạc.
- 📝 **Bình luận, đánh giá, báo cáo nội dung** giúp tăng tính tương tác.
- ❤️ **Yêu thích / lịch sử nghe / playlist cá nhân** cho trải nghiệm người dùng tốt hơn.
- 📈 **Bảng xếp hạng** theo thời gian và thể loại.
- 🤖 **Tích hợp Gemini AI** cho gợi ý nhạc, chat và phân tích thói quen nghe.
- 🛠️ **Trang quản trị** có dashboard, thống kê và nhật ký hệ thống.
- 🗂️ **Kiến trúc tách lớp rõ ràng**: Controller / Service / Repository / Entity / DTO / Security.
- 📱 **Giao diện tối ưu đa thiết bị** nhờ cấu trúc HTML/CSS linh hoạt và `viewport` meta.

---

## 9. Hướng phát triển trong tương lai

- Tách riêng frontend và backend thành hai ứng dụng độc lập nếu cần mở rộng lớn hơn.
- Externalize toàn bộ secret key sang biến môi trường / vault để tăng bảo mật.
- Bổ sung **VNPAY** hoặc cổng thanh toán khác nếu triển khai gói premium.
- Bổ sung **Socket.io / WebSocket** để cập nhật realtime bình luận, thông báo hoặc lượt nghe.
- Hoàn thiện API chuẩn hóa hơn theo RESTful, thống nhất mã lỗi và response model.
- Thêm phân trang, cache và tối ưu truy vấn cho ranking / recommendation.
- Bổ sung test cho controller, service và security layer.
- Đóng gói Docker và triển khai CI/CD tự động.
- Tăng cường kiểm thử AI prompt và bộ lọc nội dung cho Gemini.
- Bổ sung dashboard thống kê nâng cao cho admin.

---

## 10. Thông tin nhóm phát triển

> Thông tin thành viên chưa được ghi nhận trong mã nguồn hiện tại. Vui lòng cập nhật trước khi bàn giao chính thức.

### Thành viên thực hiện

| STT | Họ tên                | Vai trò                       |
| --- |-----------------------|-------------------------------|
| 1 | Lê Nguyễn Đăng Khoa   | Fullstack                     |
| 2 | Phạm Nguyễn Đăng Khoa | Fullstack |
| 3 | Phan Kế Duy           | Fullstack         |

---

## 📌 Ghi chú bổ sung

- Ứng dụng đang sử dụng `application.properties` để cấu hình DB, Cloudinary, Google OAuth2 và Gemini.
- Một số giá trị nhạy cảm trong source nên được chuyển sang biến môi trường khi triển khai thực tế.
- `DataSeeder` hiện tạo sẵn tài khoản quản trị mẫu `admin/123456`; nên đổi mật khẩu ngay sau khi khởi chạy.
- Thư mục `uploads/avatars/` được dùng để lưu avatar local của người dùng.



