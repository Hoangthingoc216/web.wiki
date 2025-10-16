# week Coursera review
# User Story 1: PHP
### 1.1  Giới thiệu php  
- PHP, viết tắt của "Hypertext Preprocessor"-thành phần quan trọng trong phát triển web cho phép máy chủ tạo ra các trang web động.  
- PHP hoạt động liền mạch với HTML, cho phép các nhà phát triển kết hợp nội dung tĩnh và động trong một trang web duy nhất. 
*  Thường dùng để viết backend xây dưng ứng dụng Web mở rộng
* Điều khiển kêt nối và làm việc với cơ sở dữ liệu quan hệ và không quan hệ (ví dụ: MySQL, splite)

### 1.2  Cú pháp php:
* Mã PHP đucợ đặt trong cặp thẻ:
```
<?php
   // Code PHP;
?>

```
* PHP có phân biệt chữ hoa và chữ thường (case-sensitive)
* kết thúc câu lệnh bằng dấu ";"
* Comment trong PHP:  
```
// comment 1 dòng  
# comment 1 dòng   
/* comment nhiều dòng */
```

### 1.3 Cấu trúc điều khiển   
1.3.1 if-elseif-else:   
* Thường dùng kiểm tra điều kiện logic   
* Ví dụ:   
```
if (điều_kiện_1) {
    // Khối lệnh chạy khi điều_kiện_1 đúng;
} 
elseif (điều_kiện_2) {
    // Khối lệnh chạy khi điều_kiện_2 đúng;
} 
else {
    // Khối lệnh chạy khi không điều kiện nào đúng;
}

```   
1.3.2 switch-case   
* Dùng để kiểm tra nhiều giá trị của cùng 1 biến
```
switch (biến) {
    case giá_trị_1:
        // Khối lệnh khi biến = giá_trị_1;
        break;
    case giá_trị_2:
        // Khối lệnh khi biến = giá_trị_2;
        break;
    default:
        // Khối lệnh khi không trùng giá trị nào;
}

```


### 1.4 Vòng lặp PHP:
* Vòng lặp for:   
Dùng khi biết trước số lần lặp   
```
for (khởi_tạo; điều_kiện; bước_lặp) {
    // Khối lệnh lặp;
}

```

* Vòng lặp while:   
Kiểm tra điều kiện trươc khi chạy, có thể không chạy vòng nào   
```
while (điều_kiện) {
    // Khối lệnh lặp;
}

```
* Vòng do...while:   
Chạy ít nhất một lần mới kiểm tra điều kiện   
```
do {
    // Khối lệnh lặp;
} while (điều_kiện);

```

* foreach:   
chuyên dụng để duyệt mảng/đối tượng, ngắn gọn và dễ đọc   
```
foreach (mảng as phần_tử) {
    // Khối lệnh với phần_tử;
}

```

### 1.5 Hàm trong PHP
* Cấu trúc trung của hàm:
```
function tên_hàm(tham_số_1, tham_số_2 = giá_trị_mặc_định, ...) {
    // Khối lệnh
    return giá_trị;
}

```
* Hàm có thể có hoặc không có tham số
* Có thể có giá trị trả về (return)
* Hỗ trợ tham số mặc định
* Giúp tái sử dụng code
### 1.6  Vai trò của PHP trong phát triển ứng dụng Web

* Xử lý logic phía server: đăng nhập, đăng ký, xác thực người dùng.
* Kết nối và thao tác CSDL: MySQL, PostgreSQL, Oracle…
* Tạo trang web động: nội dung hiển thị thay đổi theo dữ liệu.
* Tích hợp API, bảo mật: phân quyền, mã hóa.
* Hệ sinh thái mạnh: CMS (WordPress, Joomla, Drupal), framework (Laravel, Symfony, CodeIgniter).
# User Story 2: Laravel
* Laravel là một PHP Framework mã nguồn mở, mạnh mẽ và phổ biến nhất hiện nay, dùng để xây dựng ứng dụng web.
* Được phát triển theo mô hình MVC (Model – View – Controller).
* Laravel giúp lập trình viên viết code ngắn gọn, dễ hiểu, bảo trì tốt.

### 1. Thiết lập môi trường phát triển Laravel   
1.1 Yêu cầu hệ thống:   
* PHP ≥ 8.2
* Composer (trình quản lý package cho PHP)
* MySQL hoặc SQLite (nếu muốn kết nối database)   
1.2 Các bước cài đặt:
* Bước 1: Tao dự án Laravel   
chạy lệnh:   
```
 composer create-project --prefer-dist laravel/laravel bookManagement

```
* Bước 2: Di chuyển vào thư mục dự án vừa tạo:   
```
cd bookManagement

```
* Bước 3: Chạy server Laravel:
```
php artisan serve

```
### 2. Cấu trúc Laravel.   
* Sau khi hoàn tất cài đặt, ta sẽ có một Laravel framework    
![alt](https://github.com/Hoangthingoc216/web/blob/main/image/framework.png)  

### 3. Laravel Framework   
3.1 Giới thiệu Laravel Framework   
* Laravel là một framework PHP mã nguồn mở
* Laravel áp dụng mô hình MVC (Model – View – Controller), giúp tổ chức dự án rõ ràng, dễ bảo trì
* Là framework PHP hiện đại và phổ biến nhất hiện nay      
3.2 Kiến trúc chính của Laravel
* Model (Eloquent ORM): đại diện cho bảng trong DB
* View (Blade): hiển thị giao diện
* Route: định nghĩa URL trỏ đến controller hoặc closure
* Middleware: kiểm soát request (ví dụ: chỉ cho phép người đã login)


# Sprint Meeting
* 19 August 2025 : 1st Sprint Meeting 1
.....
* 26 August 2025: 2nd Sprint Meeting 2
.....
* 9 remember 2025: 3rt Sprint Meeting 3
.....
