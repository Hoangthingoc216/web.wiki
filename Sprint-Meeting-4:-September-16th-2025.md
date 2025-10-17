Người dùng học từ vựng tiếng anh

# User Story 8: Database (Model(class)) 
## WHat it is (Miêu tả)(kn)  
* Model:  
Model là một class, kiểu của một đối tượng.
Đối tượng được miêu tả thông qua các biến thành viên và các phương thức hoạt động.   
Model giúp tương tác với DB thông qua Eloquent ORM mà không cần viết SQL trực tiếp.
ví dụ: Người dùng, tài khoản, 

  
## Code: Tạo Model
```
class User extends Authenticatable
{

    protected $fillable = [
        'name',
        'email',
        'password',
        'avatar',
        'bio',
        'learning_goal',
    ];

```
## review
![alt](https://raw.githubusercontent.com/Hoangthingoc216/web/refs/heads/main/image/view_login.png)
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

# User Story 10: Eloquent + ORM

## WHat it is (Miêu tả)  

Eloquent là ORM (Object Relational Mapper) của Laravel.  
ORM giúp thao tác DB như thao tác với object thay vì viết SQL thủ công.

## Thực hiện ORM = code (SD key generate, migrate, db:feed)


1. Key - generate 

```
@nglthu ➜ /workspaces/freedomApp/myFreedom (main) $ php artisan key:generate
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9000 (through xdebug.client_host/xdebug.client_port).

   INFO  Application key set successfully. 

```

2. Migrate

```
@nglthu ➜ /workspaces/freedomApp/myFreedom (main) $ php artisan migrate
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9000 (through xdebug.client_host/xdebug.client_port).

   INFO  Running migrations.  

  2025_09_16_100904_create__nguoidung_table ............................................................................................ 6.19ms DONE

```

3. Db:seed

Luu giu data (code) vao table _nguoidung (HeQTCSDL)
seeder/Databaseseeder.php
```
Nguoidung::create(
            [
                'MaNguoiDung' => 'm01',
                'Hovaten'=>'Ban Ngoc',
                'Diachi'=>'3 Pham Ngoc Thach, Dong Da, Hanoi',
            ],

        );
```
@nglthu ➜ /workspaces/freedomApp/myFreedom (main) $ php artisan db:seed
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9000 (through xdebug.client_host/xdebug.client_port).

   INFO  Seeding database.  


## Tổng Kết (Demo, review: chụp ảnh màn hình)