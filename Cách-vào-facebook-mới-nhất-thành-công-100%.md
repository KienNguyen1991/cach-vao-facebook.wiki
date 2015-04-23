## [cách vào facebook](http://blogchiasekienthuc.com/cach-vao-facebook/) thứ 1: Đổi DNS để vào Facebook.
Cách làm như sau: Bạn mở hộp thoại RUN bằng cách nhấn tổ hợp phím (Windows + R)
windows+r
Xuất hiện hộp thoại Run bạn đánh dòng lệnh ncpa.cpl sau đó nhấn “OK” để truy cập tới “Network Connectinons ”
network connections
Lúc này sẽ xuất hiện một cửa sổ mới (Local Area Connection Properties). Bạn tìm đến dòng internet Protocol (TCP/IPv4) sau đó làm theo hướng dẫn như trong hình sau:
internet Protocol TCP-IPv4
Bạn có thể sử dụng 1 trong 2 dãy DNS sau để điền vào.
8 – 8 – 8 – 8
8 – 8 – 4 – 4
Hoặc
208 – 67 – 222 – 222
208 – 67 – 220 – 220
OK. Xong cách 1 – lướt Facebook vi vu rồi. ^^

## Cách thứ 2: Sửa file host để vào facebook.
Bạn cũng truy cập vào hộp thoại RUN như hướng dẫn bên trên sau đó copy đường dẫn này vào rồi nhấn OK để truy cập vào host.

Đường dẫn: C:\Windows\System32\Drivers\etc

Sau khi nhấn 2 lần vào file host > Tiếp tục nhấn 2 lần vào Notepad để mở file host sau đó bạn chèn thêm đoạn sau vào host:
173.252.110.27 facebook.com
69.171.247.29 www.facebook.com
173.252.100.27 login.facebook.com
66.220.152.19 upload.facebook.com
66.220.152.19 graph.facebook.com
173.252.100.27 pixel.facebook.com
173.252.112.23 apps.facebook.com

Sau đó nhấn “Ctrl + S” để lưu lại hoặc nhấn vào dấu “X” sau đó nhấn yes để đồng ý lưu lại.
sửa file host
Lưu ý: File host có thể sẽ thay đổi nếu nhà mạng fix, các bạn vào lại trang này mình sẽ cập nhật liên tục các host mới nhất tại đây.
OK. Xong!

## Cách vào thứ 3 – Cài trình duyệt Coccoc  để truy cập facebook.
Coccoc là trình duyệt của Việt Nam, cũng tương tự như trình duyệt Google Chrome của Google. Mình thấy phần mềm này cũng khá hay đã tích hơp sẵn để bạn có thể truy cập Facebook mà không cần chỉnh sửa bất cứ thứ gì. Ngoài ra nó còn tích hợp thêm phần mềm IDM để tăng tốc download và bộ gõ Tiếng Việt.

## Cách thứ 4 - Sử dụng DNS Jumper
Xem hướng dẫn [cách vào facebook khi bị chặn](http://blogchiasekienthuc.com/cach-vao-facebook/phan-mem-dns-jumper.html)

## Cách thứ 5 - Sử dụng Ultrasurf
Xem chi tiết [cách sử dụng ultrasurf](http://blogchiasekienthuc.com/cach-vao-facebook/ultrasurf-vao-facebook-khi-bi-chan.html)

Nguồn: http://blogchiasekienthuc.com/
