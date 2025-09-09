# Product Backlog :
## User story 5: Route: 

### What it is

* route (_hay còn gọi là định tuyến_) là một cơ chế ánh xạ (mapping) giữa địa chỉ URL và các phương thức HTTP(s)(GET, POST, PUT, DELETE) và một bộ điều khiển (controller) trong ứng dụng.
 Vai trò và chức năng chính của Route:
* Ánh xạ URL tới bộ xử lý: 
* Xử lý các phương thức HTTP(s)'
*
### Code

```
Route::get('book', 'App\Http\Controllers\BookController@displayBook');
```

### Review 

![alt](https://github.com/Hoangthingoc216/web/blob/main/image/ngoc.png)
## User story 6: Controller: 

### What it is
* Controller (bộ điều khiển) là thành phần trung gian trong mô hình MVC, chịu trách nhiệm nhận request từ Route, xử lý và tương tác với Model( data) và sau đó liên kết với View .
* Controller tiếp nhận và xử lý request từ Route ->lấy (ghi) dữ liệu từ Model -> gửi thông tin cần thiết qua View (giao diện) -> trả về response (HTML, CSS, JS) cho client.

### Code

```
class BookController extends Controller
{
    public function displayBook(){

        $bookName = "Lap trinh Web";
        return(view('Book', compact('bookName')));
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


<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Book Management </title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-sRIl4kxILFvY47J16cr9ZwB07vP4J8+LH7qKQnuqkuIAvNWLzeN8tE5YBujZqJLB" crossorigin="anonymous">
  </head>
  <body>
    <h1>Hello, world!</h1>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js" integrity="sha384-FKyoEForCGlyvwx9Hj09JcYn3nv7wiPVlz7YYwJrWVcXK/BmnVDxM+D2scQbITxI" crossorigin="anonymous"></script>
  
<div>
   {{$bookName}}
</div>


</body>
</html>


```