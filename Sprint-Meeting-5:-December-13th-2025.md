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
![alt](https://github.com/Hoangthingoc216/web/blob/main/image/viewbreeze.jpg)
### An toàn sesion
### CRUD -> vatication
* [user] Validation   
front end Validation (ns chua hợp lệ, email chưa hợp lệ)   
Backend Valtdation (username đã tồn tại)
