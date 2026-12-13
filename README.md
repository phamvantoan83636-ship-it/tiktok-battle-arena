# Đại Chiến Live

Prototype game chiến đấu hai phe chạy trực tiếp trên trình duyệt, không cần cài package.

## Chạy game

Mở `index.html`, hoặc chạy server tĩnh trong thư mục này:

```bash
python3 -m http.server 4173
```

Sau đó mở `http://localhost:4173`. Dùng nút chọn phe và các nút quà để thử tiếp viện; quân tự chiến đấu và thành bị trừ máu khi bị đột kích.

## Nhận sự kiện quà

Game có thể nhận JSON qua WebSocket. Nhập địa chỉ bridge trong mục **Kết nối sự kiện live**, sau đó bridge gửi một object hoặc mảng object theo dạng:

```json
{"type":"gift","team":"blue","username":"viewer","giftName":"Rose","coins":1,"repeatCount":1}
```

`team` có thể là `blue` hoặc `red`; bỏ qua trường này thì quà vào phe đang chọn. Quà Rose, Galaxy và Lion có cấu hình sẵn; quà khác được quy đổi năng lượng dựa trên `coins`.

Prototype chỉ cung cấp phía game và giao thức bridge WebSocket. Nó **chưa kết nối TikTok trực tiếp**; cần một bridge riêng lấy sự kiện từ nguồn live hợp lệ rồi chuyển thành JSON trên. Không cần gửi token hoặc thông tin đăng nhập TikTok cho trang game.
