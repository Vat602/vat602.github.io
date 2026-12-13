# SE186BatSaver 1.1.0~beta4

Dành cho iPhone SE thế hệ 2, iOS 18.6.x, Dopamine rootless và PreferenceLoader. Chưa kiểm thử trên máy thật. Chưa có số đo cho thấy máy dùng được lâu hơn. Gói giới hạn phiên bản firmware, không tự kiểm tra model.

## Mở menu

Trang chính có công tắc tổng và bốn mục **Kết nối**, **Lịch ngủ**, **Bảo vệ** và **Daemon nền**. Mục **Daemon nền** có 20 công tắc riêng. Nếu đã bật một nhóm ở beta 2, các mục cũ trong nhóm nhận lại lựa chọn đó cho đến khi bạn chỉnh từng mục. Bốn mục mới ở beta 4 mặc định tắt.

Khi nâng cấp, đóng hẳn ứng dụng Cài đặt, làm mới nguồn trong Sileo, cài beta 4 và respring.

## Cài và gỡ

1. Nếu đang dùng 1.0.0, bật sáng màn hình, kiểm tra Wi-Fi, Bluetooth và dữ liệu di động trong Cài đặt trước khi nâng cấp. Script gỡ do bản cũ cung cấp có thể xóa bản lưu và bật lại các daemon bạn từng tắt. Nếu trước đây bạn đã tự thay đổi launchd, hãy đối chiếu danh sách đó sau khi nâng cấp. Bản 1.0.0 không lưu lịch sử để khôi phục chính xác.
2. Thêm [vat_602](https://vat602.github.io/) vào Sileo, tìm **SE186BatSaver (Beta)**, cài và respring. Trong Cài đặt, mở **Tiết kiệm pin SE 2020**. Bản mới dùng công tắc chính riêng, mặc định tắt. Kiểm tra các lựa chọn cũ trước khi bật. Chỉ thử một mục mỗi lần.
3. Mặc định chờ 60 giây sau khi tắt màn hình. Lịch ngủ tùy chọn bỏ qua thời gian chờ từ 23 giờ đến 7 giờ. Ngoài khung này, quy tắc tắt màn hình vẫn hoạt động. Nếu bật đồng bộ, sau mỗi 30 phút nghỉ trong khung giờ ngủ, tweak thử khôi phục kết nối đã ngắt trong 60 giây. iOS có thể hoãn bộ hẹn giờ khi máy ngủ sâu.
4. Tắt công tắc chính, chờ vài giây và kiểm tra kết nối trước khi gỡ. Respring sau khi gỡ. Lệnh khẩn cấp dưới đây chạy bằng root, yêu cầu SpringBoard ngừng hoạt động của tweak tới lần respring tiếp theo và thử phục hồi các mức ưu tiên. Nếu SpringBoard không phản hồi, hãy bật lại kết nối bằng tay. Khởi động lại máy để xóa mức ưu tiên tạm thời còn sót.

```sh
/var/jb/usr/libexec/se186batsaverd --restore-all
```

**Lưu ý khi dùng** — Tắt cả Wi-Fi và dữ liệu di động có thể làm trễ thông báo, mất cuộc gọi Internet và gián đoạn chia sẻ mạng. Tắt Bluetooth có thể ngắt đồng hồ, thiết bị y tế hoặc phụ kiện. Đừng bật các mục này nếu cần kết nối liên tục. Bảo vệ khi sạc được cập nhật theo sự kiện. Kiểm tra nhạc, Bluetooth và hotspot diễn ra trước lúc ngắt, có thể bỏ sót phiên mới. Khi gặp điều kiện bảo vệ, tweak bỏ lượt đó cho đến sự kiện tiếp theo. API riêng có thể bị chặn hoặc đổi hành vi.

## Đo trên máy

Chạy từ terminal trên iPhone bằng root. Hai lệnh này chỉ đọc. Lệnh đầu liệt kê nhãn và đường dẫn tìm được. Lệnh sau lấy hai mẫu cách nhau 300 giây và sắp xếp theo bộ đếm CPU giảm dần.

```sh
/var/jb/usr/libexec/se186batsaverd --audit
/var/jb/usr/libexec/se186batsaverd --sample 300 | sort -k3,3nr | head -25
```

| Mã | Nhóm | Tiến trình đủ điều kiện nếu khớp đường dẫn |
|---|---|---|
| 0 | Chỉ quan sát | Các dịch vụ khác đọc được trong LaunchDaemons |
| 1 | Ảnh và video | mediaanalysisd, mediaanalysisd-service, photoanalysisd, photosfaced |
| 2 | Tìm kiếm và gợi ý | spotlightknowledged, parsecd, siriinferenced, com.apple.spotlight.IndexAgent |
| 4 | Thống kê | ecosystemanalyticsd, memoryanalyticsd, wifianalyticsd, rtcreportingd |
| 8 | Đồng bộ dữ liệu ngữ cảnh | biomesyncd |
| 16 | Chẩn đoán | signpost_reporter, hangreporter, diagnosticspushd |
| 32 | Dịch vụ ứng dụng | **tipsd**, **newsd**, **gamed**, **promotedcontentd** |

Tên in đậm là mục mới trong beta 4. Đường dẫn khớp với dữ liệu so sánh iOS 18.5 và iOS 18.6 beta 1. Dữ liệu của bản beta xác nhận đường dẫn có trong firmware đối chiếu. Cần kiểm tra trên iPhone SE 2020 bản 22G86 để biết mục nào thực sự tồn tại và hoạt động. [Đối chiếu firmware của blacktop](https://github.com/blacktop/ipsw-diffs/blob/main/iOS/18_5_22F76__vs_18_6_22G5054d/README.md)

`photosfaced` và IndexAgent có thể ảnh hưởng thời gian phân tích khuôn mặt hoặc cập nhật kết quả tìm kiếm. Hãy giữ `biomesyncd` ở mức mặc định nếu bạn cần đồng bộ dữ liệu ngữ cảnh. Với thống kê và chẩn đoán, chỉ nên thử nếu các mẫu ghi nhận hoạt động lặp lại khi máy nghỉ. Âm thanh, trợ năng, quản lý nguồn, modem và thông báo nằm ngoài danh sách can thiệp.

Chỉ chọn tiến trình khi thấy hoạt động lặp lại. Helper thử nâng giá trị nice từ 0–14 lên 15 cho tiến trình đang chạy, lưu mức cũ và đối chiếu PID, đường dẫn, thời điểm khởi chạy khi hoàn tác. Tiến trình khởi động sau lúc quét được bỏ qua. iOS có thể từ chối thay đổi hoặc ưu tiên QoS riêng. Tìm chuỗi `SE186BatSaver` trong nhật ký hệ thống để xem kết quả. Hạ ưu tiên có thể làm tác vụ kéo dài. Đừng suy ra mức tiết kiệm pin từ nice.

`cpu_raw_delta` là chênh lệch tổng hai bộ đếm thời gian CPU của tiến trình. `interrupt_delta` và `idle_delta` là chênh lệch hai bộ đếm đánh thức do hệ thống báo. Chỉ so sánh các mẫu cùng thời lượng trên cùng máy. Phép đo bỏ qua tiến trình đã thoát, thay PID, không có đường dẫn phù hợp hoặc không đọc được. Không quy đổi trực tiếp sang phần trăm pin. Đặt máy ở cùng vị trí, cùng sóng, tắt sạc và giữ các điều kiện khác tương đương. So sánh ít nhất ba cặp đêm xen kẽ bật và tắt riêng một tiến trình. Ghi % pin mỗi giờ, nhiệt độ, thông báo bị trễ và hoạt động bù sau khi mở màn hình. Nếu kết quả nhỏ hơn dao động giữa các đêm hoặc tính năng bị ảnh hưởng, để mục đó tắt.

## Tra danh sách 82 nhãn

Chạy lệnh sau trên iPhone để đối chiếu chính xác 82 nhãn được yêu cầu với trường `Label` trong các plist hệ thống.

```sh
/var/jb/usr/libexec/se186batsaverd --audit-requested
```

- `matches-priority-option` nghĩa là đường dẫn trong plist trùng một lựa chọn hạ ưu tiên hiện có.
- `observe-only` nghĩa là tìm thấy nhãn trong plist và đường dẫn đó không có công tắc.
- `not-found-in-scanned-plists` nghĩa là chưa thấy nhãn trong hai thư mục được quét. Dịch vụ có thể dùng nhãn khác hoặc đăng ký theo cơ chế khác. Kết quả quét không cho biết tiến trình đang chạy hay mức dùng pin.

Các nhóm OTA, crash và nhật ký hệ thống, Pin và Nhiệt, trợ năng, Sức khỏe, Ví, VPN, phụ kiện, iCloud, sao lưu và xóa máy được tra theo nhãn. Beta 4 chỉ thêm công tắc trong nhóm **Dịch vụ ứng dụng**. Các công tắc tác động theo đường dẫn tiến trình, nên nhãn của một mục trong bảng tra có thể khác tên hiển thị trong giao diện.

## Cấu hình nâng cao

Miền tùy chọn `com.antigravity.se186batsaver`. Các trường số gồm `graceSeconds` (0–3600), `sleepStart` và `sleepEnd` (0–1439 phút từ nửa đêm), `pulseMinutes` (5–720) và `pulseSeconds` (từ 15 đến ngắn hơn chu kỳ ít nhất 5 giây). Hai mốc giống nhau nghĩa là không có khung giờ ngủ. Nếu sửa ngoài giao diện, cập nhật CFPreferences của người dùng mobile rồi respring. Đừng xóa tệp `se186bs-radio-v2.plist` khi còn chờ khôi phục.
