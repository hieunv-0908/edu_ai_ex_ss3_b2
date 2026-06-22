Nội dung Prompt sau khi tối ưu

Hãy đóng vai một Giảng viên Java giàu kinh nghiệm, có khả năng giảng dạy trực quan và dễ hiểu cho sinh viên mới học.

Dựa trên đoạn tài liệu về Java Garbage Collection được cung cấp, hãy thực hiện các yêu cầu sau:

Tóm tắt nội dung dưới dạng bảng so sánh giữa Young Generation và Old Generation.
Bảng phải gồm các tiêu chí:
Các vùng con bên trong
Loại đối tượng lưu trữ
Điều kiện kích hoạt GC
Tốc độ thực thi của GC
Sau bảng so sánh, hãy vẽ một sơ đồ ASCII đơn giản mô tả đường đi của một đối tượng từ khi được tạo bằng từ khóa new cho đến khi được thăng cấp (promoted) sang Old Generation.
Giải thích ngắn gọn từng bước trong sơ đồ.
Trình bày dễ đọc, phù hợp cho việc ôn tập và ghi nhớ nhanh.

Đoạn tài liệu:

[Chèn đoạn văn về Java Garbage Collection vào đây]

Phản hồi mẫu từ AI sau khi chạy prompt

# Tóm tắt Java Garbage Collection (GC)

| Tiêu chí | Young Generation | Old Generation |
|-----------|-----------------|----------------|
| Các vùng con bên trong | Eden Space, Survivor S0, Survivor S1 | Không chia thành Eden/Survivor |
| Loại đối tượng lưu trữ | Đối tượng mới tạo, thời gian sống ngắn | Đối tượng sống lâu, tồn tại qua nhiều lần GC |
| Điều kiện kích hoạt GC | Khi Eden Space đầy → Minor GC | Khi Old Generation đầy → Major/Full GC |
| Tốc độ thực thi của GC | Nhanh hơn | Chậm hơn đáng kể |
| Ảnh hưởng hệ thống | Ít ảnh hưởng | Có thể gây Stop-The-World |

## Sơ đồ đường đi của đối tượng

new Object()
      |
      v
+------------+
| Eden Space |
+------------+
      |
      | Minor GC
      v
+-------------+
| Survivor S0 |
+-------------+
      |
      | Minor GC
      v
+-------------+
| Survivor S1 |
+-------------+
      |
      | Sống sót nhiều lần
      v
+----------------+
| Old Generation |
+----------------+
      |
      | Major/Full GC
      v
Đối tượng không còn được sử dụng
=> Giải phóng bộ nhớ

### Giải thích

1. Đối tượng mới được tạo sẽ nằm trong Eden Space.
2. Khi Eden đầy, Minor GC được kích hoạt.
3. Đối tượng còn sống được chuyển sang Survivor.
4. Sau nhiều lần sống sót qua Minor GC, đối tượng được promoted.
5. Đối tượng được chuyển sang Old Generation.
6. Khi Old Generation đầy, Major/Full GC sẽ chạy để dọn dẹp bộ nhớ.

Vì sao prompt này tốt hơn prompt thô?

Có Role: Giảng viên Java giàu kinh nghiệm.
Có Goal: Tóm tắt và hệ thống hóa kiến thức.
Có Constraint: Bắt buộc dùng bảng so sánh và sơ đồ ASCII.
Có Format: Quy định rõ cấu trúc đầu ra.
Giúp kết quả dễ học, dễ ghi nhớ và trực quan hơn thay vì chỉ nhận một đoạn văn tóm tắt ngắn