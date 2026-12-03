# Bài làm Applied AI

Họ tên: Nguyễn Lê Vũ
Mã sinh viên: N24DTCN094
Lớp: HCM-K24-CNTT1
Repository: https://github.com/Coder-LVUX/HCM-K24-CNTT1-AppliedAI_DanhGiaNangLuc.git
Công cụ AI đã dùng (ví dụ ChatGPT, Gemini, Claude, Copilot): Gemini, chatgpt

## 1. Nhật ký dùng AI (Mục 4.4 – tối thiểu 5 dòng, mỗi dòng đủ 4 cột)

| # | Bạn hỏi / giao việc gì cho AI | AI trả lời / sinh ra gì (tóm tắt) | Bạn giữ, sửa hay bỏ – vì sao | Bạn kiểm chứng bằng cách nào (lệnh, test, kết quả) |
|---|---|---|---|---|
| 1 | Nhờ đọc `JobController`, `JobService`, `JobRepository`, `ApplicationService` để tìm nguyên nhân 3 lỗi B1–B3 | Chỉ ra lỗi ở `JobRepository.search` (thiếu lọc `status='OPEN'`, so sánh bằng `j.skills = :skill`), `JobService.search` chưa đổi `skill` về chữ thường và `ApplicationService.apply` chưa kiểm tra trạng thái tin | Giữ phân tích này vì đối chiếu với code và `data.sql` thấy đúng | Chạy `.\gradlew.bat bootRun` rồi dùng `curl.exe` gọi `GET /api/jobs?skill=java`, `GET /api/jobs` và `POST /api/jobs/4/applications` để tái hiện đúng 3 lỗi |
| 2 | Hỏi cách sửa 3 lỗi B1–B3 sao cho không ảnh hưởng `GET /api/jobs/{id}` và giữ nguyên `ApiError` | Gợi ý lọc `j.status = 'OPEN'` và `lower(j.skills) like concat('%', :skill, '%')` trong `JobRepository`, thêm kiểm tra `!"OPEN".equals(job.getStatus())` trả `409 JOB_CLOSED` ở `ApplicationService` | Giữ cách sửa này, tự kiểm tra lại `JobService.getById` vẫn giữ `findById` để xem được tin `CLOSED` | Chạy `.\gradlew.bat test` pass và gọi lại các lệnh `curl.exe`: `skill=java`/`sql` ra 2 tin, `GET /api/jobs` chỉ còn 4 tin `OPEN`, nộp vào tin `CLOSED` trả 409 |
| 3 | Nhờ viết API `PATCH /api/applications/{id}/status` xử lý validate body, luồng chuyển trạng thái và đóng tin khi `HIRED` | Tạo `UpdateStatusRequest` dùng `@NotBlank` và `@Pattern`, thêm `updateStatus` vào `ApplicationService` và endpoint ở `ApplicationController` | Giữ khung code và kiểm tra kỹ lại bảng chuyển trạng thái (`SUBMITTED` sang `REVIEWING/REJECTED`, `REVIEWING` sang `REJECTED/HIRED`) để tránh thiếu case | Gọi `curl.exe` test body sai/thiếu (trả `400 VALIDATION_FAILED`), chuyển trạng thái sai (trả `409 INVALID_TRANSITION`), chuyển sang `HIRED` (trả `200`, kiểm tra `GET /api/jobs/2` thấy thành `CLOSED`) |
| 4 | Nhờ viết API `GET /api/jobs/{id}/applications?status=` trả danh sách hồ sơ theo thứ tự và lọc theo trạng thái | Dùng lại `findByJobIdOrderByAppliedAtAscIdAsc`, thêm `findByJobIdAndStatusOrderByAppliedAtAscIdAsc` và hàm `listByJob` kiểm tra `status` lạ bằng `BadRequestException` | Giữ lại, có kiểm tra kỹ trường hợp `status` để trống hoặc không truyền thì vẫn lấy tất cả hồ sơ | Gọi `curl.exe` kiểm tra `?status=INVALID` trả `400 BAD_REQUEST`, id không tồn tại trả `404 NOT_FOUND`, tin chưa có hồ sơ trả `200 []` |
| 5 | Nhờ viết `GET /api/jobs/stats` và viết test JUnit 5 cho các API vừa làm ở tệp riêng | Tạo `JobStatsResponse`, thêm 2 câu query đếm theo `level` ở `JobRepository` và `ApplicationRepository`, viết 5 test trong `JobMatchFresherTest.java` | Giữ, thêm `@DirtiesContext` sau mỗi test để dữ liệu không bị ảnh hưởng chéo giữa các test và vẫn giữ nguyên `TuKiemTraTest.java` | Chạy `.\gradlew.bat --no-daemon clean bootJar test`, toàn bộ test pass và build ra `build/libs/jobmatch.jar` thành công |

## 2. Lỗi đã sửa (Mục 4.1)

| Lỗi | Nguyên nhân (tệp, dòng) | Cách sửa | Test chứng minh |
|---|---|---|---|
| B1 | `JobRepository.java` (dòng 13–15) dùng `j.skills = :skill` (so khớp bằng tuyệt đối) và `JobService.java` (dòng 26) chưa đưa `skill` về chữ thường | Chuẩn hoá `skill.trim().toLowerCase()` ở `JobService` và đổi JPQL sang `lower(j.skills) like concat('%', :skill, '%')` | `JobMatchFresherTest#listJobs_onlyOpen_andSkillSubstringIgnoreCase` |
| B2 | `JobRepository.java` (dòng 13–15) trong câu JPQL `search` không lọc `j.status = 'OPEN'` | Thêm điều kiện `j.status = 'OPEN'` vào câu `@Query` của `JobRepository.search` | `JobMatchFresherTest#listJobs_onlyOpen_andSkillSubstringIgnoreCase` |
| B3 | `ApplicationService.java` (dòng 25–30) sau khi tìm `Job` chỉ kiểm tra trùng email, không kiểm tra trạng thái `OPEN`/`CLOSED` | Thêm kiểm tra `if (!"OPEN".equals(job.getStatus()))` ném `BusinessException(HttpStatus.CONFLICT, "JOB_CLOSED", ...)` | `JobMatchFresherTest#apply_openAndClosedAndDuplicate` |

## 3. Tính năng AI POST /api/ai/match (Mục 4.3)

*(Chưa thực hiện – mục tiêu bài làm tới mức Fresher: mục 4.1 và 4.2)*

### Prompt hệ thống bạn dùng (dán nguyên văn)

### Bạn xử lý thế nào khi mô hình trả sai định dạng, bịa dữ liệu, hoặc dịch vụ lỗi

### Một lần AI (trợ lý lập trình) gợi ý sai và bạn phát hiện ra
