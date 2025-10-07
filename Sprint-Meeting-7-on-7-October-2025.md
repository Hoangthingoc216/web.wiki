# User Story14: Phát triên Resfful API trong Laravel
* Miêu tả (What is it?)   
Restful API là một kiểu thiết kế API tuân theo nguyên tắc REST (Representational State Transfer).   
Cho phép giao tiếp giữa client và server thông qua các phương thức HTTP (GET, POST, PUT, DELETE).   
Mục tiêu: xây dựng một API hoàn chỉnh cho ứng dụng giúp frontend hoặc ứng dụng khác có thể kết nối và sử dụng dữ liệu một cách dễ dàng.

* Code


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