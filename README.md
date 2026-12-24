# Trang gọi lính

Một trang HTML tĩnh. Trang gửi lệnh cho tool **GoiLinh.exe** qua MQTT, tool chuyển lệnh vào game trên cùng máy. Trang không nối thẳng vào game.

## Bật trang trên GitHub Pages

1. Vào **Settings → Pages** của repo.
2. Ở **Build and deployment**, chọn **Deploy from a branch**.
3. Chọn nhánh `main`, thư mục `/ (root)`, bấm **Save**.
4. Sau một hai phút, GitHub hiện địa chỉ trang ở đầu mục Pages.

Tài khoản GitHub miễn phí chỉ bật được Pages cho repo công khai (public).

## Dùng

1. Mở `GoiLinh.exe` trên máy chạy game. Tool hiện một mã 6 số.
2. Mở trang, nhập mã đó. Trang báo "Tool đang mở" là gọi lính được.

Không phải cấu hình gì thêm. Mặc định trang dùng máy chủ MQTT công cộng `broker.hivemq.com`. Ai biết mã đều gọi được lính và ép thắng được, nên đừng để mã hiện trên livestream. Lộ mã thì bấm **Đổi mã** trong tool.
