# Hướng dẫn cài đặt VDLapTrinh R1 lên loa Phicomm R1

Tài liệu này hướng dẫn cách tải và cài đặt file APK **VDLapTrinh R1** (`vn.dbrobot.r1`) từ GitHub Releases lên loa **Harman Phicomm R1** qua mạng Wi-Fi (ADB cổng `5555`).

---

## 1. Chuẩn bị

- Máy tính **macOS / Linux** (hoặc Windows có cài sẵn `adb` từ Android Platform-Tools).
- Máy tính và loa Phicomm R1 đang kết nối **cùng một mạng Wi-Fi**.
- Biết địa chỉ IP của loa (xem trong trang quản lý Router Wi-Fi, ví dụ `192.168.1.11`).

*(Nếu máy Mac chưa có `adb`, cài nhanh bằng Homebrew: `brew install android-platform-tools`).*

---

## 2. Các bước cài đặt (Terminal macOS / Linux)

Thay `<IP_LOA>` bằng địa chỉ IP thực tế của loa (ví dụ `192.168.1.11`).

### Bước 1: Tải file APK từ GitHub
```bash
curl -fL -o /tmp/VDLapTrinh-R1-v1.5.43.apk "https://github.com/vdlaptrinh/esp_web_flasher/releases/download/v1.5.43/VDLapTrinh-R1-v1.5.43.apk"
```

### Bước 2: Kết nối ADB và đẩy file lên loa
```bash
adb connect <IP_LOA>:5555
adb -s <IP_LOA>:5555 push /tmp/VDLapTrinh-R1-v1.5.43.apk /data/local/tmp/rc.apk
```

### Bước 3: Cài đặt chạy nền trên loa
> **Lưu ý:** Trên Phicomm R1 qua Wi-Fi 2.4GHz, chạy trực tiếp `adb shell pm install` thường bị ngắt kết nối (`error: closed`) và Android 5.1 trên loa không có lệnh `nohup`. Vì vậy cần dùng `trap '' HUP` để chạy nền:

```bash
adb -s <IP_LOA>:5555 shell "trap '' HUP; ( pm install -r /data/local/tmp/rc.apk; echo DONE ) > /data/local/tmp/inst.log 2>&1 &"
```

### Bước 4: Kiểm tra kết quả cài đặt
Đợi khoảng **1–2 phút**, sau đó chạy:
```bash
adb -s <IP_LOA>:5555 shell "cat /data/local/tmp/inst.log"
```
- Nếu chưa thấy chữ `DONE`, đợi thêm ~30 giây rồi chạy lại lệnh `cat` trên.
- Khi thấy **`Success`** và **`DONE`** là đã cài xong.

### Bước 5: Dọn file tạm và khởi động lại ứng dụng
```bash
adb -s <IP_LOA>:5555 shell "rm -f /data/local/tmp/rc.apk /data/local/tmp/inst.log /sdcard/control.html; am force-stop vn.dbrobot.r1; am start -n vn.dbrobot.r1/info.dourok.voicebot.MainActivity"
```

---

## 3. Tắt app trợ lý cũ (chỉ cần làm nếu là loa mới cài lần đầu)

Nếu loa trước đó đã cài **AI Box Plus** hoặc **Xiaozhi gốc** (`info.dourok.voicebot`), app cũ sẽ giữ micro liên tục khiến VDLapTrinh không nghe được lệnh. Chạy lệnh sau để tắt app cũ (không xoá dữ liệu):

```bash
adb -s <IP_LOA>:5555 shell "trap '' HUP; ( pm disable-user info.dourok.voicebot; am force-stop info.dourok.voicebot; am force-stop vn.dbrobot.r1; am start -n vn.dbrobot.r1/info.dourok.voicebot.MainActivity; echo DONE ) > /data/local/tmp/inst.log 2>&1 &"
```

Đợi ~10 giây rồi kiểm tra tiến trình đang chạy (chỉ còn `vn.dbrobot.r1` là đạt):
```bash
adb -s <IP_LOA>:5555 shell "ps | grep -E 'voice|robot'"
```

---

## 4. Kiểm tra và sử dụng

Sau khi cài xong khoảng 4 giây, mở trình duyệt trên điện thoại hoặc máy tính và truy cập:
```
http://<IP_LOA>:8088
```
*(Lưu ý dùng `http://`, không dùng `https://`).*

---

## 5. Xử lý lỗi thường gặp

| Hiện tượng / Lỗi | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `error: closed` khi chạy `pm install` | Kết nối ADB qua Wi-Fi bị ngắt khi chờ | Dùng cách chạy nền `trap '' HUP` ở Bước 3 |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | Bản cũ trên loa ký bằng keystore khác | Gỡ bản cũ trước: `adb -s <IP_LOA>:5555 shell "trap '' HUP; ( pm uninstall vn.dbrobot.r1; echo DONE ) > /data/local/tmp/inst.log 2>&1 &"` rồi cài lại |
| Mở `:8088` vẫn thấy giao diện cũ | Còn sót file cache `/sdcard/control.html` | Chạy `adb -s <IP_LOA>:5555 shell rm -f /sdcard/control.html` và tải lại trang |
| Loa không nhận giọng nói dù app đang chạy | App trợ lý cũ (`info.dourok.voicebot`) đang chiếm mic | Chạy lệnh ở Mục 3 để tắt app cũ |
