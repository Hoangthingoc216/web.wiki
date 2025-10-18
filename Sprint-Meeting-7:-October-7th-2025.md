# User Story14: Phát triên Resfful API trong Laravel
* Miêu tả (What is it?)   
Restful API là một kiểu thiết kế API tuân theo nguyên tắc REST (Representational State Transfer).   
Cho phép giao tiếp giữa client và server thông qua các phương thức HTTP:
GET – Lấy dữ liệu   
POST – Tạo mới dữ liệu   
PUT/PATCH – Cập nhật dữ liệu   
DELETE – Xóa dữ liệu     
Mục tiêu: Xây dựng một API hoàn chỉnh cho ứng dụng, giúp frontend (hoặc ứng dụng bên ngoài) có thể kết nối, truy xuất, và thao tác dữ liệu một cách dễ dàng thông qua các endpoint chuẩn RESTful.

* Code
```
<?php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\Api\UserController;

Route::get('/users', [UserController::class, 'index']);
Route::get('/users/{id}', [UserController::class, 'show']);
Route::post('/users', [UserController::class, 'store']);
Route::put('/users/{id}', [UserController::class, 'update']);
Route::delete('/users/{id}', [UserController::class, 'destroy']);
```

* Demo (Screenshot)
# User Story 15: API Controller
* Miêu tả (What is it?)   
API Controller trong Laravel là một loại controller chuyên dùng để xử lý các yêu cầu từ API.   
API Controller chịu trách nhiệm nhận request từ client, gọi đến model/service, và trả về response dạng JSON phù hợp.   


* Code
```
public function index()
    {
        $users = User::all();
        return response()->json($users);
    }

```
* Demo (Screenshot)