## 🧩 Phiên thảo luận #1

### 1. Thông tin chung
- **Số hiệu phiên thảo luận:** #1  
- **Người chịu trách nhiệm chính:** PhamThuongBlog *(Maintainer)*

---

### 2. Checklist hoàn thành
- [x] Xác định phạm vi  
- [x] Thu thập yêu cầu chức năng  
- [x] Thu thập yêu cầu phi chức năng  
- [x] Chốt baseline  
- [ ] Tìm công cụ benchmark  
- [ ] Viết tài liệu Requirements hoàn chỉnh  

---

### 3. Kết quả thảo luận cuối cùng

#### ✔ Phạm vi Phase 1
- Java **1-method problems** *(LeetCode / Codeforces style)*  
- Sinh **JUnit 5 test**  
- Đánh giá **mutation score bằng PIT**  
- **API backend + UI viewer**

#### ✔ Baseline
- **EvoSuite** *(so sánh với LLM)*

#### ✔ Các yêu cầu (NFR, FR)
-**FR-01**: Upload & phân tích mã nguồn bài tập
-**FR-02**: Parse signature của hàm
-**FR-03**: Sinh test case bằng LLM
-**FR-04**: Sinh random test (baseline)
-**FR-05**: Sinh boundary test (heuristics)
-**FR-06**: Tính toán mutation score bằng PIT
-**FR-07**: Trả về test + đánh giá qua API
-**FR-08**: Lưu lại phiên bản test để tái sử dụng

- **FR-09:** Validate test cases  
- **FR-10:** Export test dưới dạng ZIP  
-**NFR-01**: Thời gian sinh test < 5 giây (LLM local có thể lâu hơn)
-**NFR-02**: API response < 2 giây
-**NFR-03**: Coverage > 80%
-**NFR-04**: Mutation score > 60%
-**NFR-05**: Dễ tích hợp vào LMS/OJ
- **NFR-06:** Chạy test trong **Docker sandbox**

#### ✔ Các ràng buộc (Constraints)
-**NFR-07**: Phải chạy được trên server Linux
-**NFR-08**: Giới hạn timeout LLM = 20s
-**NFR-09**: Dataset bài tập Java chuẩn hoá

#### ✔ Tính năng Phase 2
- Python support  
- Multi-function class  
- Auto repair test *(LLM test fixing)*

---

### ⏭ Next actions
- Convert Requirements thành **Issue → #1 Requirements Document**  
- Assign cho **@DangQuang_2006**  
- Link Issue vào **Project → Column: _In Analysis_**  
- Tạo **PR** viết tài liệu `REQUIREMENTS.md`  
- Ghi log quyết định vào **Wiki**  
  - `docs/decision-log/2025-req-discussion#2.md` → **Done**

*Source Discussion*: https://github.com/ictu-students-groups/main-ai-testops/discussions/1