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


## Thực hiện migration băng· Code (chuyển đổi table sang code : sử dụng php artisan make:migration  ten_table)

```
@hoangthingoc216 ➜ /workspaces/WEB/Mindwords (main) $ php artisan make:migration create_users_table
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through xdebug.client_host/xdebug.client_port).

   INFO  Migration [database/migrations/2025_10_17_195651_create_users_table.php] created successfully.  
``` 
 public function up(): void
    {
        Schema::create('users', function (Blueprint $table) {
            $table->id();

            // Thông tin cơ bản
            $table->string('name');
            $table->string('email')->unique();
            $table->timestamp('email_verified_at')->nullable();
            $table->string('password');
            $table->rememberToken();

            // Thông tin bổ sung (khớp với Seeder)
            $table->string('avatar')->nullable();
            $table->string('role')->default('user');
            $table->text('bio')->nullable();
            $table->string('learning_goal')->nullable();
            $table->integer('points')->default(0);
            $table->integer('streak_days')->default(0);

            $table->timestamps();
        });
    }

```


##review   
@hoangthingoc216 ➜ /workspaces/WEB/Mindwords (main) $ php artisan serve   
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through    xdebug.client_host/xdebug.client_port).   

   INFO  Server running on [http://127.0.0.1:8000].     
   
  Press Ctrl+C to stop the server   

  Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through    xdebug.client_host/xdebug.client_port).   
  2025-10-17 20:01:34 / ................................. ~ 500.95ms   
  Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through    xdebug.client_host/xdebug.client_port).   
  2025-10-17 20:01:34 /favicon.ico ........................ ~ 0.78ms   

# User Story 10: Eloquent + ORM

## WHat it is (Miêu tả)  

Eloquent là ORM (Object Relational Mapper) của Laravel.  
ORM giúp thao tác DB như thao tác với object thay vì viết SQL thủ công.

## Thực hiện ORM = code (SD key generate, migrate, db:feed)


1. Key - generate 


```
@hoangthingoc216 ➜ /workspaces/WEB/Mindwords (main) $ php artisan key:generate
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through xdebug.client_host/xdebug.client_port).

   INFO  Application key set successfully. 
```

2. Migrate

```
@hoangthingoc216 ➜ /workspaces/WEB/Mindwords (main) $ php artisan migrate:fresh
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through xdebug.client_host/xdebug.client_port).

  Dropping all tables ................................ 7.22ms DONE

   INFO  Preparing database.  

  Creating migration table .......................... 30.95ms DONE

   INFO  Running migrations.  

  0001_01_01_000001_create_cache_table .............. 16.06ms DONE
  0001_01_01_000002_create_jobs_table ............... 20.49ms DONE
  2025_10_17_195651_create_users_table ............... 4.01ms DONE


```

3. Db:seed

Lưu giữ data (code) vào table _user
seeder/Databaseseeder.php
```
public function run(): void
    {
        User::create([
            'name' => 'Thi Ngoc',
            'email' => 'thingoc@example.com',
            'password' => bcrypt('password'),
            'avatar' => null,
            'role' => 'user',
            'bio' => 'Hello, I am Thi Ngoc.',
            'learning_goal' => 'Learn words every day',
            'points' => 0,
            'streak_days' => 0,
        ]);
    }
```
@hoangthingoc216 ➜ /workspaces/WEB/Mindwords (main) $ php artisan migrate:fresh --seed
Xdebug: [Step Debug] Could not connect to debugging client. Tried: localhost:9003 (through xdebug.client_host/xdebug.client_port).

  Dropping all tables ................................ 4.91ms DONE

   INFO  Preparing database.  

  Creating migration table ........................... 8.26ms DONE

   INFO  Running migrations.  

  0001_01_01_000001_create_cache_table .............. 10.84ms DONE
  0001_01_01_000002_create_jobs_table ............... 22.40ms DONE
  2025_10_17_195651_create_users_table .............. 12.10ms DONE


   INFO  Seeding database. 
```

## review   
Thông tin người dùng   
Tên: Thi Ngoc   
Email: thingoc@example.com   
Vai trò: user   
Điểm: 0   
