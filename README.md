# Training_test_systems 🎓

Hệ thống quản lý Functional Testing - Tổ chức toàn diện các tài liệu SRS, PRD và Test Cases để thực hiện kiểm thử chức năng chuyên nghiệp.

## 📌 Giới thiệu

Dự án này được xây dựng để hỗ trợ quy trình **Functional Testing** một cách có tổ chức và có hệ thống, bao gồm:
- 📄 Tài liệu yêu cầu hệ thống (SRS)
- 📋 Tài liệu thiết kế chi tiết (PRD)
- 🧪 Bộ test cases toàn diện
- 📊 Báo cáo kết quả kiểm thử
- ✅ Quản lý Traceability Matrix

## 🎯 Mục đích

- Đảm bảo chất lượng phần mềm thông qua kiểm thử chức năng toàn diện
- Tổ chức và quản lý tài liệu yêu cầu và test case hiệu quả
- Theo dõi tiến độ kiểm thử và báo cáo kết quả
- Hỗ trợ traceability giữa requirement, PRD và test case
- Quản lý defect và retest

## 📂 Cấu trúc dự án

```
Training_test_systems/
├── README.md                              # File hướng dẫn chính
│
├── 📁 SRS/                                # Software Requirements Specification
│   ├── Testing-System-SRS.docx            # Tài liệu SRS chính của hệ thống
│   └── [other-srs-documents]              # Tài liệu SRS bổ sung
│
├── 📁 PRD/                                # Product Requirements Document
│   ├── login-prd.md                       # PRD chi tiết - Chức năng Login
│   ├── [feature-name]-prd.md              # PRD cho các chức năng khác
│   └── template-prd.md                    # Template PRD chuẩn
│
├── 📁 TestCases/                          # Test Cases và Test Data
│   ├── VTI_Login_TestCase_SUA.xlsx        # Test case - Login (Final)
│   ├── [module]_TestCase.xlsx             # Test cases cho các module khác
│   └── TestData/                          # Dữ liệu test
│       ├── users.json                     # Dữ liệu user test
│       └── credentials.xlsx               # Thông tin đăng nhập test
│
├── 📁 TestReports/                        # Báo cáo kết quả kiểm thử
│   ├── [date]_TestExecution_Report.xlsx   # Báo cáo thực hiện test
│   ├── [date]_Defect_Report.xlsx          # Báo cáo lỗi
│   └── Summary/                           # Tóm tắt báo cáo
│
└── 📁 Docs/                               # Tài liệu hỗ trợ
    ├── Testing_Procedures.md              # Quy trình kiểm thử
    ├── Bug_Report_Template.md             # Template báo cáo lỗi
    └── FAQ.md                             # Câu hỏi thường gặp
```

## 🔑 Các tính năng được kiểm thử

| # | Tính năng | SRS Section | PRD | Test Case | Status |
|---|-----------|-------------|-----|-----------|--------|
| 1 | Login | 4.2.1 | login-prd.md | VTI_Login_TestCase_SUA.xlsx | ✅ In Progress |
| 2 | [Feature 2] | [Section] | [prd] | [testcase] | ⏳ Planned |
| 3 | [Feature 3] | [Section] | [prd] | [testcase] | ⏳ Planned |

## 📖 Hướng dẫn thực hiện Functional Testing

### 1️⃣ Chuẩn bị ban đầu

**Đọc tài liệu yêu cầu:**
```bash
1. Tìm hiểu SRS: docs/Testing-System-SRS.docx
2. Nghiên cứu PRD: PRD/login-prd.md
3. Xác định yêu cầu chính
```

**Kiểm tra điều kiện tiên quyết:**
- ✅ Môi trường test sẵn sàng
- ✅ Dữ liệu test có sẵn (TestCases/TestData/)
- ✅ Quyền truy cập hệ thống được cấp

### 2️⃣ Thiết kế Test Cases

Dựa trên PRD, thiết kế test case bao gồm các loại:

**Positive Test Cases** - Flow thành công:
```
- TC_LOGIN_001: Đăng nhập thành công với credential hợp lệ
- TC_LOGIN_002: "Remember me" hoạt động đúng
```

**Negative Test Cases** - Xử lý lỗi:
```
- TC_LOGIN_003: Username rỗng → lỗi NDUY_09
- TC_LOGIN_004: Password quá dài → lỗi NDUY_10
- TC_LOGIN_005: Credential không hợp lệ → lỗi NDUY_11
```

**Edge Cases** - Trường hợp biên:
```
- TC_LOGIN_006: Username có diacritics
- TC_LOGIN_007: Password có ký tự đặc biệt
- TC_LOGIN_008: Credential chứa khoảng trắng
```

**Bộ test case chuẩn bao gồm:**
```
┌─────────────────────────────────┐
│ Test Case ID: TC_LOGIN_001      │
├─────────────────────────────────┤
│ Title: Đăng nhập thành công     │
│ Preconditions:                  │
│  - Hệ thống sẵn sàng            │
│  - User có account hợp lệ       │
│                                  │
│ Test Steps:                      │
│  1. Vào trang login             │
│  2. Nhập Username: admin        │
│  3. Nhập Password: admin123     │
│  4. Click "Đăng nhập"           │
│                                  │
│ Expected Results:               │
│  - Điều hướng tới Home Page     │
│  - Hiển thị tên user            │
│  - Logout button có sẵn         │
│                                  │
│ Actual Results: ________         │
│ Status: [Pass/Fail/Block]       │
│ Notes: ________________          │
└─────────────────────────────────┘
```

### 3️⃣ Thực hiện Kiểm thử

**Quy trình thực hiện:**

```bash
# Bước 1: Chuẩn bị
□ Mở file test case: VTI_Login_TestCase_SUA.xlsx
□ Kiểm tra hệ thống: Truy cập trang đăng nhập
□ Xác nhận dữ liệu test sẵn sàng

# Bước 2: Chạy từng test case
□ Đọc preconditions
□ Thực hiện từng test step theo đúng thứ tự
□ Ghi nhận kết quả thực tế (Actual Results)
□ So sánh với kết quả mong đợi (Expected Results)
□ Xác định Status: Pass ✅ / Fail ❌ / Block ⏸️

# Bước 3: Ghi nhận defect (nếu có)
□ Tạo Bug Report nếu test FAIL
□ Ghi chi tiết: Steps to reproduce, Expected vs Actual
□ Attach screenshot/video nếu cần

# Bước 4: Báo cáo kết quả
□ Cập nhật toàn bộ test case results
□ Tạo TestExecution Report
□ Tính toán Pass Rate: (Passed / Total) × 100%
```

### 4️⃣ Quản lý Defect

**Khi phát hiện lỗi:**

1. **Tạo Defect Report** 
   - Template: Docs/Bug_Report_Template.md
   - Ghi đầy đủ: Steps to reproduce, Severity, Expected/Actual
   - Attach bằng chứng (screenshot/log)

2. **Báo cáo cho Dev**
   - Chuyển Defect Report cho Dev team
   - Theo dõi status: New → Assigned → Fixed → Retest

3. **Retest**
   - Sau khi Dev fix, thực hiện test case lại
   - Verify defect đã được giải quyết
   - Update test case result

### 5️⃣ Báo cáo kết quả

**Tạo Test Execution Report:**

| Metric | Value |
|--------|-------|
| Total Test Cases | 20 |
| Passed | 18 |
| Failed | 2 |
| Blocked | 0 |
| Pass Rate | 90% |
| Execution Date | 2026-08-07 |
| Tested By | ductien1904 |

**Nội dung báo cáo:**
- 📊 Tóm tắt kết quả kiểm thử
- 📋 Chi tiết từng test case (Pass/Fail)
- 🐛 Danh sách defect tìm thấy
- 📈 Biểu đồ kết quả
- ✅ Khuyến cáo tiếp theo

## 🔍 Quy trình Functional Testing hoàn chỉnh

```
┌─────────────────────────────────────────────────────────┐
│ FUNCTIONAL TESTING WORKFLOW                             │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  1. Phân tích yêu cầu                                   │
│     ↓ Đọc SRS & PRD                                     │
│                                                          │
│  2. Thiết kế test case                                  │
│     ↓ Tạo bộ test case chi tiết                         │
│                                                          │
│  3. Thực hiện kiểm thử                                  │
│     ↓ Chạy test case và ghi kết quả                     │
│                                                          │
│  4. Báo cáo defect                                      │
│     ↓ Tạo bug report cho lỗi tìm thấy                   │
│                                                          │
│  5. Retest & Verification                               │
│     ↓ Test lại các defect đã fix                        │
│                                                          │
│  6. Báo cáo cuối cùng                                   │
│     ↓ Tóm tắt kết quả kiểm thử                          │
│                                                          │
│  7. Sign-off & Release                                  │
│     ↓ Xác nhận quyền release sản phẩm                   │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

## 📋 Hướng dẫn PRD - Login Feature

**File:** `PRD/login-prd.md`

### Tóm tắt chức năng
- Cho phép User (Member/Manager/Admin) đăng nhập từ AMS
- Xác thực credential và cấp quyền tương ứng
- Hỗ trợ "Remember me" để lưu thông tin đăng nhập

### Validation Rules:
| Rule | Error Code | Message |
|------|-----------|---------|
| Username 1-15 ký tự | NDUY_09 | User name không đúng định dạng |
| Password 1-25 ký tự | NDUY_10 | Password không đúng định dạng |
| Credential không hợp lệ | NDUY_11 | User name và password không hợp lệ |

### Success Flow:
```
1. User vào Home Page → Click "Đăng nhập"
2. Nhập Username (1-15 ký tự) & Password (1-25 ký tự)
3. Tùy chọn check "Remember me"
4. Click "Đăng nhập"
5. System validate format & check AMS
6. ✅ Success: Điều hướng tới Home Page (logged-in)
7. ❌ Fail: Hiển thị lỗi, giữ Username, xóa Password
```

### Test Coverage:
- ✅ Positive: Đăng nhập thành công, Remember me
- ✅ Negative: Username/Password sai, quá dài, rỗng
- ✅ Edge: Diacritics, special characters, whitespace

## 🎓 Best Practices

### ✅ DO's
- ✔️ Đọc kỹ PRD trước khi thiết kế test case
- ✔️ Tạo test case từ requirement không từ UI
- ✔️ Test cả positive và negative cases
- ✔️ Ghi đầy đủ defect details (steps, screenshot, log)
- ✔️ Thực hiện retest sau khi dev fix
- ✔️ Cập nhật traceability matrix
- ✔️ Báo cáo định kỳ progress

### ❌ DON'Ts
- ❌ Không bỏ qua preconditions
- ❌ Không thay đổi test case mid-execution
- ❌ Không quên ghi "Actual Results"
- ❌ Không báo cáo defect mà không có steps to reproduce
- ❌ Không test mà không có test plan
- ❌ Không duplicate test cases không cần thiết

## 📞 Liên hệ & Hỗ trợ

**Tác giả:** ductien1904  
**Email:** boyndt1904@gmail.com  
**GitHub:** https://github.com/ductien1904  

**Nếu có câu hỏi:**
- 📝 Tạo Issue trong repository
- 💬 Xem FAQ tại `Docs/FAQ.md`
- 📚 Tham khảo tài liệu chi tiết trong `Docs/`

## 📝 Giấy phép

Dự án này được phát triển cho mục đích học tập và kiểm thử chất lượng phần mềm.

---

## 📊 Thống kê dự án

- 🗂️ **SRS Documents:** 1+
- 📋 **PRD Documents:** 1+  
- 🧪 **Test Cases:** 20+ (dự kiến)
- ✅ **Testing Progress:** In Progress
- 📅 **Last Updated:** 2026-08-07

---

**⭐ Mẹo:** Đọc file `Docs/Testing_Procedures.md` để hiểu chi tiết quy trình kiểm thử từng bước!

**Happy Testing! 🚀**
