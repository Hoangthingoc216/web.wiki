# Product Backlog :
## User story 5: Route
### What it is
* route (định tuyến) là một cơ chế ánh xạ (mapping) giữa địa chỉ URL và các phương thức HTTP(s)(GET, POST, PUT, DELETE) và một bộ điều khiển (controller) trong ứng dụng.
 Vai trò và chức năng chính của Route:
* Ánh xạ URL tới bộ xử lý: 
* Xử lý các phương thức HTTP(s)'
*
### Code

```
Route::get('/users', [UserController::class, 'displayUser']);

```

### Review 

![alt](https://github.com/Hoangthingoc216/web/blob/main/image/ngoc.png)
## User story 6: Controller: 

### What it is
* Controller (bộ điều khiển) là thành phần trung gian trong mô hình MVC, chịu trách nhiệm nhận request từ Route, xử lý và tương tác với Model( data) và sau đó liên kết với View .
* Controller tiếp nhận và xử lý request từ Route ->lấy (ghi) dữ liệu từ Model -> gửi thông tin cần thiết qua View (giao diện) -> trả về response (HTML, CSS, JS) cho client.

### Code

```
class UserController extends Controller
{
    public function displayUser()
    {
        $users = User::all();
        return view('users.index', compact('users'));
    }

}

```

## User story 7: View: 

### What it is
*View (giao diện hiển thị) nơi hiển thị dữ liệu cho người dùng.
* View thường được xây dựng bằng HTML, CSS, JavaScript kết hợp với template engine (Blade – Laravel, Jinja2 – Flask, EJS – Express).
* 

### Code

```
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mindwords - Trang chủ</title>
</head>
<body>
    <h1>Chào mừng đến với Mindwords!</h1>
</body>
</html>
```

### View
![alt](
<img width="1050" height="958" alt="Screenshot 2025-10-11 133957" src="https://github.com/user-attachments/assets/dd9926c2-7337-4e8d-b466-a272583dbe9f" />)