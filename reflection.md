# Personal Reflection — Hoàng Sơn Lâm (sonlamhg)

**Dự án:** VinBiocare AI — Nhóm 5, Track Open: Vin Biocare  
**Vai trò:** Member / Full-stack Developer

---

## 1. Vai trò trong nhóm

Trong dự án VinBiocare AI, tôi đảm nhận vai trò **thành viên nhóm (Member)**, tập trung phát triển full-stack. Tôi chịu trách nhiệm:

- Phát triển các tính năng cốt lõi phía Frontend và Backend
- Viết tài liệu đặc tả sản phẩm (Spec Document)
- Hỗ trợ tổ chức cấu trúc tài liệu báo cáo cho nhóm

---

## 2. Đóng góp cụ thể (theo tính năng)

### 2.1. Tính năng OCR — Trích xuất chỉ số từ ảnh xét nghiệm
Phát triển tính năng cho phép người dùng upload ảnh kết quả xét nghiệm, hệ thống tự động nhận dạng và trích xuất các chỉ số sức khỏe (Hemoglobin, Cholesterol, Glucose,...) thông qua OCR kết hợp LLM. Bao gồm xây dựng API endpoint phía backend và viết prompt hướng dẫn AI đọc ảnh.

### 2.2. Tính năng phân tích & cảnh báo chỉ số sức khỏe
Xây dựng logic validation cho các chỉ số sức khỏe theo ngưỡng sinh lý hợp lý, phân loại mức độ triage (urgent / monitoring / normal), và đánh dấu các chỉ số nguy hiểm cần chú ý. Giúp người dùng nhanh chóng nhận biết tình trạng sức khỏe từ kết quả xét nghiệm.

### 2.3. Tính năng Right Sidebar — Hiển thị kết quả phân tích
Xây dựng sidebar bên phải hiển thị tổng quan kết quả phân tích, bao gồm: danh sách chỉ số bất thường, cảnh báo urgent, gợi ý theo dõi, và các quick action buttons hướng dẫn người dùng các bước tiếp theo.

### 2.4. Cải thiện giao diện & trải nghiệm người dùng
- Thêm disclaimer rõ ràng "AI không thay thế bác sĩ" ở header để người dùng luôn nhận thức
- Cập nhật các nút quick action trong sidebar để hướng dẫn người dùng tốt hơn
- Hiển thị thông báo urgent/monitoring dựa trên kết quả phân tích

### 2.5. Tài liệu sản phẩm
Viết tài liệu đặc tả sản phẩm (Spec Document), poster layout cho buổi trình bày, và demo script cho buổi demo.

---

## 3. Reflection cá nhân

### Điều tôi học được

**Về sản phẩm AI trong y tế:**  
Dự án này giúp tôi hiểu sâu hơn về việc xây dựng sản phẩm AI trong lĩnh vực nhạy cảm như y tế. Không chỉ là code chạy được, mà còn phải suy nghĩ về precision vs recall — khi nào cần ưu tiên không bỏ sót (recall cho cảnh báo nguy hiểm), khi nào cần ưu tiên chính xác (precision cho giải thích). Một false negative trong y tế có thể ảnh hưởng đến sức khỏe bệnh nhân, điều này khác hoàn toàn với các ứng dụng AI thông thường.

**Về augmentation vs automation:**  
AI không thay thế bác sĩ mà hỗ trợ bệnh nhân hiểu kết quả xét nghiệm nhanh hơn. Việc thiết kế sản phẩm theo hướng augmentation — luôn có disclaimer, confidence score, và khuyến khích liên hệ bác sĩ — là cách tiếp cận có trách nhiệm và thực tế.

**Về kỹ năng kỹ thuật:**  
- Tích hợp OCR với LLM để xử lý ảnh kết quả xét nghiệm là một bài toán thú vị — cần xử lý nhiều edge case (ảnh mờ, format khác nhau, đơn vị khác nhau)
- Sử dụng Claude Code (AI coding assistant) để tăng tốc phát triển — viết code nhanh hơn, refactor hiệu quả hơn, và tạo tài liệu chất lượng

**Về teamwork:**  
Làm việc nhóm 4 người (sonlamhg, luulinhly, TuNM17421, Le Tuan Dat) với mỗi người một thế mạnh khác nhau. Việc phân chia rõ ràng qua Pull Request giúp track được đóng góp và giảm conflict. Tuy nhiên, tôi nhận thấy cần cải thiện việc giao tiếp và sync giữa các thành viên sớm hơn để tránh duplicate work.

### Điều tôi sẽ làm khác

1. **Viết test sớm hơn** — Dự án tập trung vào prototype nên chưa có automated tests. Nếu làm lại, tôi sẽ viết ít nhất unit test cho logic phân tích chỉ số sức khỏe từ đầu.
2. **User testing sớm hơn** — Nên cho người dùng thật (bệnh nhân hoặc bác sĩ) thử nghiệm từ giai đoạn sớm để nhận feedback thực tế.
3. **Document API rõ hơn** — Mặc dù có FastAPI auto-docs, nhưng cần thêm tài liệu giải thích business logic phía sau mỗi endpoint.

### Tự đánh giá

Tôi đã hoàn thành tốt phần việc được giao — từ việc phát triển các tính năng core (OCR, phân tích chỉ số, sidebar) đến viết tài liệu sản phẩm. Điểm cần cải thiện là chủ động trao đổi với các thành viên khác sớm hơn để đồng bộ tiến độ và tránh duplicate work.

---

*Viết ngày 09/04/2026*
