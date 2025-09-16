Người dùng sẽ đăng nhập bằng tk và sử dụng các tính năng

# User Story 8: Database (Model(class)) 
## WHat it is (Miêu tả)(kn)  
* Model:  
Model là 1 class, kiểu của một đối tượng.
Đối tượng đucợ miêu tả thông qua các biến thành viên và các phương thức haotj động.  
trong Laravel là class PHP đại diện cho 1 bảng trong cơ sở dữ liệu.  
Model giúp bạn tương tác với DB thông qua Eloquent ORM mà không cần viết SQL trực tiếp.
ví dụ: Người dùng, tài khoản, 

  
* Code: Tạo Model_BTGK  
```
class Nguoidung{
$fillable=['MaNguoiDung','Hovaten', 'Diachi',];

```
* Tổng Kết (Demo, review: chụp ảnh màn hình)

# User Story 9: Migration
* WHat it is (Miêu tả)
What it is (Miêu tả)
Migration là cách quản lý schema database bằng code trong Laravel.  
Giúp bạn dễ dàng chia sẻ cấu trúc DB giữa nhiều máy, rollback, hoặc cập nhật.
* Thực hiện migration = Code (chuyển đổi table sang code : sử dụng phpartion migration)
* Tổng Kết (Demo, review: chụp ảnh màn hình)

#User Story 10: Eloquen + ORM
* WHat it is (Miêu tả)  
Eloquent là ORM (Object Relational Mapper) của Laravel.  
ORM giúp thao tác DB như thao tác với object thay vì viết SQL thủ công.
* Thực hiện ORM = code (SD key generate, migrade, db:feed)
* Tổng Kết (Demo, review: chụp ảnh màn hình)