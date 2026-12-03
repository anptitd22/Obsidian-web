### 1. Mục tiêu và Đối tượng triển khai

- **Mục tiêu**: Tối ưu hóa hệ điều hành và phần cứng cho hệ thống MinIO AIStor.
- **Môi trường nhắm tới**: Các cụm lưu trữ băng thông cao (high-bandwidth) sử dụng hạ tầng mạng **100G hoặc 400G** kết hợp với ổ lưu trữ **NVMe**.

---

### 2. Thiết lập nhanh bằng `tuned` (Quick Start with tuned)

MinIO cung cấp một profile `tuned` chuẩn (`/usr/lib/tuned/minio/tuned.conf`) để tự động áp dụng đồng bộ các thông số tối ưu cho CPU, bộ nhớ, tệp tin và mạng.

**Hai thiết lập mặc định làm thay đổi hành vi hệ thống cần đặc biệt lưu ý:**

- **Vô hiệu hóa IPv6 toàn máy chủ (`disable_ipv6 = 1`)**: Được cấu hình mặc định cho các mạng lưu trữ thuần IPv4. Nếu hạ tầng của bạn sử dụng IPv6, cần xóa bỏ 3 dòng cấu hình này trước khi áp dụng.
- **Vô hiệu hóa TCP SYN Cookies (`tcp_syncookies = 0`)**: Giảm tải chi phí thiết lập kết nối (connection overhead) nhưng loại bỏ khả năng bảo vệ chống tấn công SYN-flood. **Chỉ áp dụng trên mạng nội bộ chuyên dụng hoặc mạng lưu trữ tin cậy**; nếu máy chủ kết nối với mạng không tin cậy, bắt buộc phải bật lại SYN cookies.

---

### 3. Tối ưu hóa CPU & Bộ lập lịch (Scheduler / NUMA)

#### A. CPU

- **`governor = performance`**: Khóa tần số CPU ở mức tối đa, loại bỏ độ trễ do cơ chế co giãn xung nhịp tự động (powersave).
- **`force_latency = 1`** (microsecond): Ngăn CPU rơi vào các trạng thái ngủ sâu (deep C-states), giữ CPU luôn ở trạng thái C0/C1 để đánh thức tức thì.
- **`energy_perf_bias = performance`**: Chỉ thị cho phần cứng ưu tiên hiệu năng tối đa thay vì tiết kiệm điện năng.
- **`min_perf_pct = 100`**: Buộc driver Intel P-state luôn chạy ở mức 100% công suất.

#### B. Bộ lập lịch (Scheduler) & NUMA

- **`kernel.sched_migration_cost_ns = 5000000` (5ms)**: Tăng ngưỡng di chuyển tác vụ giữa các CPU từ 0.5ms lên 5ms, giúp giảm hiện tượng xáo trộn bộ nhớ đệm (cache thrashing) trên các kiến trúc NUMA.
- **`kernel.numa_balancing = 1`**: Cho phép nhân Linux tự động di chuyển các trang bộ nhớ về gần CPU đang truy cập chúng nhất.
- **`kernel.hung_task_timeout_secs = 85`**: Tăng thời gian chờ tác vụ treo lên 85s để tránh các cảnh báo giả trong các đợt tải I/O NVMe cực nặng.

---

### 4. Tối ưu hóa Bộ nhớ (Memory) & Hệ thống tệp XFS

#### A. Bộ nhớ (RAM)

- **`transparent_hugepage = madvise`**: Chỉ cho phép dùng Transparent Hugepages (THP) khi ứng dụng yêu cầu rõ ràng; tránh việc đặt `always` vì dễ gây khựng/nghẽn hệ thống (compaction stalls).
- **`transparent_hugepage/defrag = defer+madvise`**: Hoãn việc gom cụm bộ nhớ THP để quá trình cấp phát RAM không bị gián đoạn.
- **`transparent_hugepage/khugepaged/max_ptes_none = 0`**: Ngăn tiến trình khugepaged tự động phình to bộ nhớ.
- **`vm.swappiness = 0`**: Tuyệt đối không sử dụng bộ nhớ hoán đổi (swap), đảm bảo máy chủ MinIO AIStor chạy hoàn toàn trên RAM.
- **`vm.vfs_cache_pressure = 50`**: Giữ lại các bộ nhớ đệm inode/dentry lâu hơn, giảm thiểu việc phải đọc lại metadata của XFS từ đĩa.
- **`vm.dirty_background_ratio = 3`** & **`vm.dirty_ratio = 10`**: Bắt đầu ghi nền dữ liệu bẩn xuống đĩa ngay từ khi đạt 3% RAM và buộc ghi đồng bộ ở 10% RAM để tránh việc dữ liệu dồn ứ gây ra các đợt ghi đột biến.
- **`vm.max_map_count = 524288`**: Cho phép MinIO AIStor ánh xạ bộ nhớ (memory-map) số lượng lớn tệp tin đồng thời.

#### B. Hệ thống tệp (XFS)

- **`fs.xfs.xfssyncd_centisecs = 72000`**: Kéo dài chu kỳ của tiến trình đồng bộ XFS daemon lên **12 phút**, do MinIO AIStor tự quản lý các lệnh gọi `fsync` của chính nó.

---

### 5. Tối ưu hóa Mạng (Network & TCP)

#### A. Kích thước TCP Buffer (Bandwidth-Delay Product - BDP)

- **Công thức**: Băng thông mạng TCP bị giới hạn bởi `window_size / RTT`.
- Ở tốc độ 400 Gbps với độ trễ RTT 0.1ms, một luồng đơn cần khoảng 5 MB bộ đệm. Cấu hình mức tối đa **64 MB** nhằm tạo khoảng dự phòng (headroom) cho các tuyến mạng xa hơn và nhiều luồng truyền tải đồng thời:
    - `net.core.wmem_max = 67108864` (64 MB)
    - `net.core.rmem_max = 67108864` (64 MB)
    - `net.ipv4.tcp_rmem = "4096 1048576 67108864"`
    - `net.ipv4.tcp_wmem = "4096 1048576 67108864"`
    - `net.ipv4.tcp_mem = "8388608 12582912 16777216"` (đảm bảo nhân Linux không bóp nghẽn tổng dung lượng TCP trước khi chạm ngưỡng từng socket).
- _Lưu ý_: Không bao giờ hạ mức tối đa của TCP buffer xuống dưới 4 MB trên mạng 100G trở lên.

#### B. Giảm độ trễ & Quản lý hàng đợi kết nối

- **`net.core.busy_read = 50`** & **`net.core.busy_poll = 50`**: Thăm dò liên tục (busy-poll) trong 50µs trước khi đưa CPU vào trạng thái ngủ, giúp giảm độ trễ tối đa.
- **`net.ipv4.tcp_timestamps = 1`**: Giữ nguyên timestamp để ước tính RTT chính xác và phục hồi tắc nghẽn theo thuật toán CUBIC.
- **`net.ipv4.tcp_slow_start_after_idle = 0`**: Giữ cửa sổ tắc nghẽn (cwnd) luôn ấm sau các quãng nghỉ ngắn, ngăn hiện tượng sụt giảm thông lượng.
- **`net.core.netdev_max_backlog = 250000`**: Tăng kích thước hàng đợi gói tin đầu vào, chống rớt gói ở tốc độ 400G.
- **`net.core.somaxconn = 65535`**: Nâng độ sâu hàng đợi lắng nghe kết nối (`listen()`).
- **`net.ipv4.tcp_tw_reuse = 1`**: Cho phép tái sử dụng các socket ở trạng thái `TIME_WAIT` cho các kết nối ra ngoài.
- **`net.ipv4.ip_local_port_range = 1024 65535`**: Mở rộng dải cổng tạm thời (ephemeral ports) lên ~64K cổng.
- **`net.ipv4.tcp_fin_timeout = 15`**: Thu hồi các kết nối `FIN_WAIT2` sau 15 giây (thay vì 60s mặc định).

---

### 6. Cấu hình Card Mạng (NIC) & Thiết bị chuyển mạch (Switch)

#### A. Cấu hình NIC (Card mạng máy chủ)

- **Jumbo Frames (MTU 9000)**:
    - Khung 1500-byte tiêu chuẩn ở tốc độ 400 Gbps tạo ra ~33 triệu gói tin/giây (pps).
    - Nâng lên **MTU 9000** giảm tải xuống còn ~5.5 triệu pps, **giảm tới 6 lần tải ngắt (interrupt) và chi phí CPU**.
- **Tắt Flow Control (Pause Frames)**:
    - Chạy lệnh `ethtool -A <NIC> rx off tx off`.
    - _Lý do_: Pause frames gây ra hiện tượng nghẽn đầu hàng (Head-of-Line blocking) — khi một luồng bị nghẽn, switch sẽ dừng toàn bộ lưu lượng qua cổng đó. Giao thức TCP đã tự quản lý luồng tắc nghẽn riêng lẻ, nên pause frame là dư thừa và gây hại cho lưu trữ TCP.
- **Tăng tối đa Ring Buffers**: Thiết lập `rx 8192 tx 8192` (bằng lệnh `ethtool -G`) để tránh tràn hàng đợi ở tốc độ 100G/400G.
- **Card Mellanox/NVIDIA ConnectX**: Tắt cả 2 cờ riêng tư (`dropless_rq off` và `rx_cqe_compress off`) để tránh gây khựng nội bộ và giảm tải CPU giải nén CQE.
- **NUMA & IRQ Affinity**: Ghim (pin) các ngắt IRQ của NIC vào đúng NUMA node gắn gần khe PCIe của nó để tránh chi phí độ trễ khi truyền gói tin qua lại giữa các socket CPU.
- **LRO / GRO**: Bật **Large Receive Offload (LRO)** (`ethtool -K <NIC> lro on`) để gộp các phân đoạn TCP trước khi chuyển lên kernel (nếu phần cứng không hỗ trợ, đảm bảo bật GRO).
- **Thuật toán kiểm soát tắc nghẽn**: Sử dụng **CUBIC** (mặc định của Linux); tránh dùng BBR vì chu kỳ dò băng thông của BBR dễ gây dao động thông lượng khi có nhiều luồng cùng chia sẻ đường truyền.

#### B. Cấu hình Switch

- **Switch MTU**: Cấu hình MTU trên switch từ **9100 trở lên** để hỗ trợ trọn vẹn MTU 9000 từ host.
- **Định tuyến đa hàng đợi**: Giữ các ánh xạ TC-to-queue hoạt động để không bị dồn toàn bộ lưu lượng vào 1 hàng đợi duy nhất.
- **Buffer & Flow Control**: Với mạng TCP thông thường, **tắt PFC và Flow Control**, sử dụng profile bộ đệm mất mát mặc định ("lossy" buffer profile). _(Lưu ý: Nếu hạ tầng sử dụng RoCE/RDMA giữa các node thì cấu hình ngược lại: bắt buộc phải bật PFC và dùng lossless buffer)_.

#### C. Theo dõi kết nối (Connection Tracking - `nf_conntrack`)

- Trên máy chủ lưu trữ chuyên dụng, **tắt bỏ hoàn toàn module `nf_conntrack`** (đưa vào blacklist) để loại bỏ chi phí kiểm soát trạng thái gói tin.
- Nếu bắt buộc phải dùng tường lửa, cần nâng `nf_conntrack_max = 800000` và giảm timeout của `established` xuống 300s, `time_wait` xuống 20s.

---

### 7. Thiết lập Bootloader (Yêu cầu Khởi động lại máy)

Áp dụng vào tham số dòng lệnh kernel (`cmdline`):

- **`skew_tick=1`**: Làm lệch pha các ngắt timer giữa các CPU, tránh hiện tượng giật cục do các CPU cùng thức dậy đồng thời (thundering-herd).
- **`intel_iommu=off`** (hoặc `amd_iommu=off`) & **`iommu=pt`**: Tắt IOMMU để loại bỏ chi phí dịch địa chỉ DMA trên từng tác vụ truyền dữ liệu của NVMe và NIC trên máy chủ bare-metal.
    - ⚠️ **CẢNH BÁO QUAN TRỌNG VỀ GPU-DIRECT RDMA**: Tuyệt đối **không tắt IOMMU** nếu máy chủ phục vụ tính năng S3 over RDMA nạp thẳng vào bộ nhớ GPU. Máy chủ cần DMA ngang hàng (peer-to-peer) giữa GPU và NIC; nếu tắt IOMMU, việc chuyển dữ liệu vào GPU sẽ bị lỗi `IBV_WC_REM_OP_ERR`.

---

### 8. Các Biến Cấu hình Cốt lõi của Ứng dụng MinIO AIStor

- **`MINIO_MAX_IDLE_CONNS_PER_HOST`**: Điều chỉnh số lượng kết nối HTTP rảnh và đang hoạt động giữa các node nội bộ (internode) để tăng/giảm mức độ đồng thời.
- **`MINIO_API_ODIRECT`**: Mặc định là `on` (bỏ qua page cache của hệ điều hành cho cả tác vụ ĐỌC và GHI).
    - Có thể đặt thành `read` hoặc `write`.
    - **Không bao giờ được đặt `off` trong môi trường Production** vì sẽ khiến kernel page cache phình to không giới hạn, gây cạn kiệt bộ nhớ (OOM).
- **`MINIO_API_THREAD_PRESSURE_CHECK`**: Giám sát số lượng thread hệ điều hành so với giới hạn kernel; tự động trả về lỗi `HTTP 429` tại các endpoint kiểm tra sức khỏe nếu áp lực thread vượt ngưỡng an toàn.

---

### 9. Các lệnh Kiểm tra & Xác thực sau khi Tối ưu (Validation)

Sau khi áp dụng và khởi động lại máy, chạy các lệnh kiểm tra nhanh:

```
# 1. Kiểm tra CPU governor đã ở mức performance chưa:
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor

# 2. Kiểm tra trạng thái IOMMU:
dmesg | grep -i iommu

# 3. Kiểm tra thông số TCP buffer tối đa:
sysctl net.core.rmem_max net.core.wmem_max

# 4. Kiểm tra Transparent Hugepage:
cat /sys/kernel/mm/transparent_hugepage/enabled

# 5. Kiểm tra Flow Control (phải hiển thị RX/TX là off):
ethtool -a $NIC | grep -E 'RX:|TX:'

# 6. Kiểm tra Ring Buffer (Current phải đạt mức tối đa):
ethtool -g $NIC | grep -A4 'Current'

# 7. Kiểm tra hiện tượng rớt gói tin trên NIC (kết quả nên bằng 0):
ethtool -S $NIC | grep -E 'rx_discards_phy|rx_out_of_buffer|tx_pause_ctrl_phy'
```
