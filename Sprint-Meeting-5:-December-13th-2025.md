# User Story 11
## CRUD
* CRUD là viết tắt của 4 thao tác cơ bản khi làm việc với dữ liệu trong ứng dụng web hoặc cơ sở dữ liệu: Create, Read, Update, Delete
### Create
* Mục tiêu: thêm một bản ghi mới vào cơ sở dữ liệu.
* Phương thức giao tiếp (HTTP method): POST
* CSRF: @CSRF Form ( bảo vệ form khỏi tấn công)
```
 User::create([
            'name' => $request->name,
            'email' => $request->email,
            'password' => bcrypt($request->password),
        ]);
```
### Read: cup: All()
* Mục tiêu: lấy dữ liệu ra để hiển thị (view).
* Phương thức giao tiếp (HTTP method): GET
```
public function displayUser()
    {
        $users = User::all();
        return view('users.index', compact('users'));
    }
```
### Update
* Mục tiêu: Cho phép người dùng chỉnh sửa thông tin (ví dụ: tên, email, vai trò, điểm, v.v.) của một bản ghi đã tồn tại trong database.
* Phương thức giao tiếp (HTTP method): PUT
* Form Blade: có @csrf và @method('PUT')
* userValidate: Kiểm tra dữ liệu hopej lệ trước khi cập nhâtl
```
public function update(ProfileUpdateRequest $request): RedirectResponse
    {
        $request->user()->fill($request->validated());

        if ($request->user()->isDirty('email')) {
            $request->user()->email_verified_at = null;
        }

        $request->user()->save();

        return Redirect::route('profile.edit')->with('status', 'profile-updated');
    }
```
### Delete
* Mục tiêu: Xoá một bản ghi người dùng trong cơ sở dữ liệu.

* Phương thức giao tiếp (HTTP Method): DELETE
* Form Blade: Có @csrf và @method('DELETE')
```
public function destroy(Request $request): RedirectResponse
    {
        $request->validateWithBag('userDeletion', [
            'password' => ['required', 'current_password'],
        ]);

        $user = $request->user();

        Auth::logout();

        $user->delete();

        $request->session()->invalidate();
        $request->session()->regenerateToken();

        return Redirect::to('/');
    }
```
# User Story 12:
## Authentication: Xác thực người dùng
### Breeze
* Cung cấp hệ thống đăng ký, đăng nhập, đăng xuất cơ bản và an toàn, dùng để xác thực người dùng trước khi truy cập vào các trang bảo mật của hệ thống

* câu lệnh cài breeze:
```
php artisan breeze:install
```
![alt](https://github.com/Hoangthingoc216/web/blob/main/image/breeze%20install.jpg)
* giao diện mặc định của Breeze:
![alt](https://github.com/Hoangthingoc216/web/blob/main/image/viewbreeze.jpg)
### An toàn sesion
### CRUD -> vatication: Hệ thống xác thực
* Hệ thống xác thực thường đi kèm CRUD (Create – Read – Update – Delete) người dùng.
Mỗi hành động cần kiểm tra dữ liệu (validation) ở frontend và backend để đảm bảo an toàn.

* front end Validation (ns chưa hợp lệ, email chưa hợp lệ)  
Kiểm tra ngay trong trình duyệt, giúp người dùng biết lỗi trước khi gửi lên server.
```
function togglePassword() {
    const passwordInput = document.getElementById('password');
    const toggleIcon = document.querySelector('#togglePassword i');
    if (passwordInput.type === 'password') {
        passwordInput.type = 'text';
        toggleIcon.classList.replace('fa-eye', 'fa-eye-slash');
    } else {
        passwordInput.type = 'password';
        toggleIcon.classList.replace('fa-eye-slash', 'fa-eye');
    }
}

document.querySelector('form').addEventListener('submit', () => {
    const button = document.getElementById('loginButton');
    button.disabled = true;
    button.innerHTML = '<span>Đang xử lý...</span><i class="fas fa-spinner fa-spin"></i>';
});
```

* Backend Valtdation (username đã tồn tại)  
Laravel kiểm tra dữ liệu trong LoginController hoặc Auth\AuthenticatedSessionController.
Nếu sai (email hoặc mật khẩu), dữ liệu vừa tạo sẽ không được gửi và báo lỗi
```
{{-- Error Messages --}}
@if ($errors->any())
    <div class="alert alert-error">
        <i class="fas fa-exclamation-circle"></i>
        <span>{{ $errors->first() }}</span>
    </div>
@endif

{{-- Success Messages --}}
@if (session('success'))
    <div class="alert alert-success">
        <i class="fas fa-check-circle"></i>
        <span>{{ session('success') }}</span>
    </div>
@endif

```
Có nghĩa là : form đã được gửi, server xử lý, rồi trả lỗi lại.    
Ví dụ: khi tạo mới tài khoản dữ liệu trước khi gửi đi sẽ được kiểm tra (Email có hợp lệ?, password ít nhất 8 ký tự,....

 

