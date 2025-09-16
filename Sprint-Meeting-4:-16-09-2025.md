Người dùng học từ vựng tiếng anh

# User Story 8: Database (Model(class)) 
## WHat it is (Miêu tả)(kn)  
* Model:  
Model là 1 class, kiểu của một đối tượng.
Đối tượng được miêu tả thông qua các biến thành viên và các phương thức hoạt động.   
Model giúp bạn tương tác với DB thông qua Eloquent ORM mà không cần viết SQL trực tiếp.
ví dụ: Người dùng, tài khoản, 

  
## Code: Tạo Model_BTGK  
```
class Nguoidung extends Model
{
    
public $fillable=[
    'MaNguoiDung',
    'Hovaten', 
    'Diachi',
];
}

```
## Tổng Kết (Demo, review: chụp ảnh màn hình)

# User Story 9: Migration
## WHat it is (Miêu tả)
Migration là cách quản lý schema database bằng code trong Laravel.  
Giúp bạn dễ dàng chia sẻ cấu trúc DB giữa nhiều máy, rollback, hoặc cập nhật.


## Thực hiện migration = Code (chuyển đổi table sang code : sử dụng php artisan make:migration  ten_table)

```
@nglthu ➜ /workspaces/freedomApp/myFreedom (main) $ php artisan make:migration create_Nguoidung_table

Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9000 (through xdebug.client_host/xdebug.client_port).

   INFO  Migration [database/migrations/2025_09_16_100904_create__nguoidung_table.php] created successfully.  

 public function up(): void
    {
        Schema::create('_nguoidung', function (Blueprint $table) {
            $table->id();
            $table->timestamps();
            $table->string('MaNguoiDung');
            $table->string('Hovaten');
            $table->string('Diachi');

        });
    }

```


## Tổng Kết (Demo, review: chụp ảnh màn hình)

#User Story 10: Eloquen + ORM

## WHat it is (Miêu tả)  
Eloquent là ORM (Object Relational Mapper) của Laravel.  
ORM giúp thao tác DB như thao tác với object thay vì viết SQL thủ công.

## Thực hiện ORM = code (SD key generate, migrade, db:feed)


## Tổng Kết (Demo, review: chụp ảnh màn hình)