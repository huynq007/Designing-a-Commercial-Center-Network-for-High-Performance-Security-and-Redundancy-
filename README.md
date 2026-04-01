# Designing-a-Commercial-Center-Network-for-High-Performance-Security-and-Redundancy-
<img width="1779" height="915" alt="image" src="https://github.com/user-attachments/assets/87077b56-5eb8-4e8e-b8ad-72af21cd30b7" />

# Thiết Kế Hệ Thống Mạng Trung Tâm Thương Mại Đảm Bảo Hiệu Năng, Bảo Mật Và Tính Dự Phòng Cao

## Giới thiệu dự án
Dự án này mô phỏng và thiết kế một kiến trúc mạng doanh nghiệp quy mô lớn áp dụng cho Trung tâm Thương mại. Bài toán đặt ra là xây dựng một hạ tầng mạng có khả năng đáp ứng đồng thời nhiều loại lưu lượng có yêu cầu khắt khe khác biệt: hệ thống thanh toán (yêu cầu độ trễ thấp, bảo mật cao), Camera an ninh (yêu cầu băng thông lớn), hệ thống quản lý tòa nhà, và mạng WiFi phục vụ hàng ngàn khách hàng vãng lai.

## Kiến trúc hệ thống
Hệ thống được thiết kế dựa trên mô hình mạng phân lớp 3 tầng tiêu chuẩn:
* **Lớp Core (Lõi):** Chuyển mạch tốc độ cao, định tuyến động OSPF.
* **Lớp Distribution (Phân phối):** Xử lý định tuyến Inter-VLAN, kiểm soát chính sách mạng và cung cấp Gateway dự phòng.
* **Lớp Access (Truy cập):** Kết nối thiết bị đầu cuối, áp dụng các kỹ thuật bảo mật an toàn ở lớp 2.
* **Lớp Biên & DMZ:** Sử dụng Tường lửa thế hệ mới để thiết lập vành đai bảo mật, tạo vùng đệm cô lập cho các dịch vụ Web công cộng.

## Công nghệ & Giao thức áp dụng
* **Routing & Switching:** Định tuyến động OSPF Area 0, VLAN & Inter-VLAN Routing, giao thức chống lặp Spanning Tree.
* **Tính Sẵn sàng cao (HA):** Gateway dự phòng, gộp đường truyền LACP EtherChannel, Tường lửa chạy cơ chế Active-Passive.
* **Bảo mật (Security):** Chính sách tường lửa, Source/Destination NAT, Split DNS, phân vùng cô lập mạng khách hoàn toàn khỏi mạng nội bộ.
* **Máy chủ & Dịch vụ (Server/Services):** Windows Server (AD DS, DHCP Relay, DNS, NPS/Radius), Ubuntu Server (Nginx Load Balancer, MariaDB, FTP, Syslog).

## Tính năng nổi bật
* **Triệt tiêu điểm chết đơn:** Hệ thống có khả năng chịu lỗi ở mọi phân lớp. Thời gian hội tụ sau khi đứt cáp hoặc sập thiết bị gần như ngay lập tức.
* **Tối ưu băng thông:** Ứng dụng kỹ thuật gộp đường truyền giúp tăng cường thông lượng đường trục lên gấp 4 lần, giải quyết triệt để bài toán nghẽn mạng.
* **Quản trị tập trung:** Tích hợp nền tảng quản lý định danh người dùng và Group Policy, kết hợp ghi nhận log sự kiện mạng theo thời gian thực.

## Môi trường triển khai
* **Nền tảng mô phỏng:** EVE-NG kết hợp phần mềm ảo hóa máy chủ.
* **Thiết bị:** Switch L2/L3, Firewall Next-Gen, Windows Server, Ubuntu Server.
