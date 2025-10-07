## Writeup All Challenge Unstructed Data
Đầu tiên nói đến <b>Unstructed Data</b> tức là là một dữ liệu không đáng tin cậy khi người dùng nhập vào 1 giá trị bất kì với các tham số không được lọc kĩ đầu vào. Và với LAB này chúng ta cần tìm các trường dữ liệu đầu vào với các trường <b>Unstructed Data</b> không validate và nhập giá trị <b>vsl</b> để hoàn thành 

## Case 1. Unstructed Data Ở Cookie
Ở đây người dùng chỉ cần nhập tham số <b>Name: vsl và Value: vsl</b> như bên dưới<br>
![alt text](image.png)
Sau đó quay lại trang chủ refesh lại trang là hoàn thành với unstructed data cookie <br>
![alt text](image-1.png)
## Case 2. Unstructed Data ở HTTP-REFERER
Ở đây bạn chỉ cần nhập tiêu đề <b>Referer: vsl</b> như bên dưới <br>
![alt text](image-2.png)
Sẽ hoàn thành Case2:<br>
![alt text](image-3.png)
## Case 3. Unstructed Data ở HTTP-USER-AGENT
Cách làm cũng như Case 2 chỉ cần nhập <b>User-Agent: vsl</b><br>
![alt text](image-4.png)
Hoàn thành được Case3.<br>
![alt text](image-5.png)
## Case 4. Unstructed Data ở hidden_get_param
Ở đây chúng ta cần nhập param với phương thức GET <b>?vsl=vsl</b> như bên dưới : <br>
![alt text](image-6.png)
Sẽ hoàn thành Case 4 <br>
![alt text](image-7.png)
## Case 5.Unstructed Data ở post_get_param
Ở đây chúng ta cần nhập phương thức POST với body <b>vsl=vsl</b> chúng ta sẽ hoàn thành Case 5.
![alt text](image-8.png)
## Case 6. Unstructed Data ở hidden_header
Ở đây chỉ cần nhập header <b>vsl:vsl</b> như bên dưới: sẽ hoàn thành case 6 <br>
![alt text](image-9.png) 
## Case 7. Unstructed Data ở hidden_method
Ở đây bạn chỉ cần thay phương thức GET thành phương thức phổ biến như <b>POST, HEAD, OPTIONS</b> thì trong đó phương thức OPTIONS sẽ là phù hợp của case này <br>
![alt text](image-10.png)
## Case 8. Unstructed Data ở untrusted_get_param_register_email
Ở trên trang chủ chúng ta có chức năng register bằng cách đó chung ta nhập email: vsl@gmail.com sẽ hoàn thành case này <br>
![alt text](image-12.png)
## Case 9. Unstructed Data ở untrusted_get_param_register_display
Ở trên trang chủ chúng ta có chức năng register bằng cách đó chung ta nhập tên hiển thị: vsl sẽ hoàn thành case này tương tự như email <br>
## Case 10. Unstructed Data ở untrusted_post_param_signup_username
Ở đây chúng ta đăng kí với username: vsl chúng ta sẽ hoàn thành key này <br>
![alt text](image-13.png)
## Case 11. Unstructed Data ở untrusted_post_param_signup_password
Ở đây chúng ta đăng kí với password: vsl chúng ta sẽ hoàn thành key này <br>
![alt text](image-14.png)
## Case 12. Unstructed Data ở untrusted_post_param_login_username
Ở đây chúng ta đăng nhập với username: vsl đã đăng kí sẽ hoàn thành key <br>
![alt text](image-15.png)
## Case 13. Unstructed Data ở untrusted_post_param_login_password
Ở đây chúng ta đăng nhập với password: vsl đã đăng kí sẽ hoàn thành key <br>
![alt text](image-16.png)
## Case 14. Unstructed Data ở untrusted_file_content
Ở đây ở phần profile của trang chủ có phần upload file bằng cách đó chúng ta sẽ gửi lên 1 file chứa nội dung vsl sẽ hoàn thành key này. <br>
![alt text](image-17.png)
## Case 15. Unstructed Data ở untrusted_content_disposition_header_filename
Ở đây ở phần profile của trang chủ có phần upload file bằng cách đó chúng ta sẽ gửi lên 1 file thay vì chứa nội dung vsl chúng ta sẽ đổi tên file thành vsl hoặc có thể sửa đổi tên file trong burpsuite: như dưới sẽ hoàn thành key này: <br>
![alt text](image-18.png)
## Case 16. Unstructed Data ở untrusted_content_type_header
Ở đây chúng ta chỉ cần nhập phần header với loại nội dung với tiêu đề <b>Content-Type: vsl</b> sẽ hoàn thành key này <br>
![alt text](image-19.png)
## Case 17. Unstructed Data ở hidden_path
Ở đây chúng ta cần tìm đường dẫn ẩn bạn chỉ cần <b>GET /vsl.php</b> sẽ hoàn thành key này.

## Tổng Kết
Sau khi hoàn thành đủ 17 Case trên sẽ show ra FLAG ở trang chủ cho chúng ta.
![alt text](image-20.png)

## Kết luận
Với những điều ở trên cần rút ra không bao giờ tin bất kì dữ liệu đầu vào nào, cần validate kĩ khi xuất output.
