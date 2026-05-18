Phần 1 – Phân tích logic

Client nhận về chuỗi:

[Movie@3a1b2c3d, Movie@4f2e1a0b]

thay vì JSON vì trong code đang dùng:

return movies.toString();
Nguyên nhân
movies là một List<Movie>.
Khi gọi toString(), Java sẽ gọi tiếp toString() của từng object Movie.
Nhưng class Movie không override phương thức toString().

Vì vậy Java dùng toString() mặc định của class Object, có dạng:

TênClass@địa_chỉ_bộ_nhớ

nên kết quả là:

[Movie@3a1b2c3d, Movie@4f2e1a0b]
Gốc rễ vấn đề

Sai ở dòng:

return movies.toString();

API đang trả về String thay vì trả về object/list để Spring Boot tự động chuyển đổi sang JSON bằng Jackson.