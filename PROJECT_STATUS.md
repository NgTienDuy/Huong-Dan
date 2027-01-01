# Project Status — Huong-Dan / E2E-SYSTEM

**State:** Đang viết lại C1–C6 cho người chưa biết lập trình, có cái chung và cái riêng, có hình SVG (yêu cầu 2026-12-09, 12-15, 12-17). Xong: C1.1, C1.2, C1.3-Go, C1.3-Rust, C1.4, C1.5, C1.6, C1.7, C1.8, C1.9, C1.10, C1.11, C1.12, C1.13 (hết C1), C2.1–C2.13 (hết C2), C3.1–C3.14 (hết C3), C4.1–C4.11, C6.2. Tiếp theo: xem NEXT ACTION. Yêu cầu 2026-12-22: sau mỗi leaf commit và **push** luôn; hình ưu tiên lấy hình có sẵn trên mạng (giấy phép cho dùng lại, ghi nguồn), không có mới tự vẽ.
**Updated:** 2027-01-01 (phiên 34)
**Last session:** claude-code (Opus 5.6), 2027-01-01 (phiên 34): soát và hoàn tất C4.5 mà phiên 33 để dở chưa commit, rồi viết lại C4.7, C4.8, C4.9, C4.10 và C4.11 (sáu mục ngay dưới NEXT ACTION). Phiên 33 (2026-12-31): viết lại C4.1 (tiếp từ nháp của phiên 32, đứt vì mất kết nối), C4.2, C4.3 và C4.4 (bốn mục ngay dưới NEXT ACTION). Phiên 31: rà soát toàn bộ C1–C3 (mục ngay dưới NEXT ACTION), không đụng C4. Phiên 30 (2026-12-24): viết lại C3.6, C3.7, C3.8, C3.9, C3.10, C3.11, C3.12, C3.13, C3.14. Phiên 29 (2026-12-23): C1.8–C1.13, C2.2–C2.13, C3.1–C3.5. Người dùng yêu cầu làm liên tục từ C1.8 tới C6.15. **Nháp của C1–C3 đã xóa ngày 2026-12-24 theo yêu cầu của người dùng**; chỉ còn `.draft-C4.6`, `.draft-C6.2` và bộ công cụ `E2E-SYSTEM/.draft-tools/` (đều không commit; cách dùng ở `README.md` trong đó).

## NEXT ACTION

1. **Viết lại C4.12** (`C4.12-LinuxAsAPlatform.md`, Linux như một nền tảng). Đọc `E2E-SYSTEM/.draft-tools/README.md`, bản cũ của C4.12, lấy C4.11 và C4.10 mới làm mẫu. Trước khi đổi số mục, tìm các bài trích C4.12 (C4.13 trích §8, §9). `export SCR=…` trước mọi công cụ.
2. Sau đó lần lượt C4.13 … C6.15, rồi C6.16 (trừ C2.1, C4.6, C6.2 đã xong). Mỗi leaf một commit rồi **push**. Số mục đổi thì sửa dẫn chiếu ở các leaf khác bằng `python3 .draft-tools/doi_muc.py C1.x "cũ=mới …" --ghi` (chạy ở E2E-SYSTEM/) và đọc lại từng câu có trích số liệu.
3. Bài học C4.6: mã C cũ chưa từng được commit (phải viết lại thí nghiệm); gcc xóa mảng static không ghi và lệnh ghi vào biến static không đọc (kiểm bằng `nm`/`objdump`); TSan tùy thứ tự xen kẽ (quét 20 lần, có luồng đến muộn); tránh trùng tên file out/; gcc 13 dịch rào seq_cst thành `lock orq`, không phải `mfence`. C4.6: thí nghiệm strace không khôi phục được vì không có strace/gdb.

## Tiến độ C4.11 (phiên 34): XONG

- 176 KB, 11 chương (0–10) + Phụ lục A–D + Tổng kết, 7 hình có sẵn (Commons, tài liệu Docker, gVisor). 45 file dựng lại giống hệt từ chữ; chạy lại cái hộp của chương 10, `thoat`, `loc`, `dong_anh.sh`, `giu.sh` từ bản dựng lại: khớp bài. check.py 0 lỗi, mọi liên kết ngoài trả 200.
- Giữ nghĩa của các mục được trích (§1, §1.1, §1.4, §1.7, §2, §2.4, §5.1, §7.3, §7.5). Đã sửa số trích ở C4.12 (khởi động tiến trình 0,61 ms) và C4.13 (+31…64 ns). Giả lập chip khác ở §7.6; Windows và chip nhỏ ở §9.2, §9.3.
- Mã C cũ chưa từng được commit, nên viết lại hết: `hop.c` (container 80 dòng), `may_ao.c` (máy ảo KVM 90 dòng), `hop_win.c` (Job Object), `may_con.h` (máy tưởng tượng cho Uno và ESP32).
- Phát hiện mới: bị giết vì trang bẩn là cuộc đua, phải đếm trên 10 lần (`memory.high` hoặc ghi thẳng thì 0/10); nhân khách rút gọn làm cả Firecracker lẫn QEMU `microvm` nhanh gấp 2,5–3 lần (câu hỏi mở của bản cũ đã có lời giải); `date -s` của busybox thất bại mà trả mã 0.
- Chưa kiểm: gVisor và Kata không đo; ESP32 chỉ dịch; Uno là mô phỏng; không có máy Linux không ảo hóa (máy ảo KVM ở đây là máy ảo lồng nhau). Nháp ở `.draft-C4.11/` (không commit); kết quả máy chủ ở kho riêng `c3-arm-lab`, thư mục `c411b/`.

## Tiến độ C4.10 (phiên 34): XONG

- 169 KB, 12 chương (0–11) + Phụ lục A–D + Tổng kết, 7 hình có sẵn (Commons, tài liệu Zephyr). 31 file dựng lại giống hệt từ chữ, check.py 0 lỗi, mọi liên kết ngoài trả 200. Chạy lại ba thí nghiệm từ bản dựng lại: kết quả giống hệt.
- Giữ nguyên số chương 0–11 và các mục con được trích; các máy khác ở §9.8 (Uno), §9.9 (ESP32), §9.10 (Windows); chó canh ở §10.4.
- Chip mô phỏng nay là `mps2-an386` (Cortex-M4) trong QEMU, không phải STM32F405: bộ đếm STM32 của QEMU 8.2.2 tính sai hẹn lặp lại. Vì vậy số MCU lệch nhẹ so với bản cũ (Cortex-M3); đã sửa số trích ở C6.6, C6.7, C6.8.
- Sửa một câu **sai** ở C6.6 (hai chỗ) và C6.7: vùng canh MPU 32 byte *không* bắt được tràn nhảy qua; chỉ `PSPLIM` bắt được.
- Hai bẫy của chính phép thử, giữ lại trong bài hoặc trong mã: kẻ quấy rối thức theo nhịp thì khớp nhịp với việc đo và lỗi biến mất (§11.3); kiểm tràn phải bật cho cả nhân, không chỉ trong file thử.
- Chưa kiểm: ESP32 chỉ dịch; Uno là mô phỏng; Zephyr chỉ đọc mã nguồn; `PREEMPT_RT` không đo được trên máy thuê. Chưa giải thích chắc vì sao FIFO lúc máy rảnh kém đều hơn lúc máy bận (§8.4 ghi là phỏng đoán). Nháp ở `.draft-C4.10/` (không commit); kết quả máy chủ ở kho `c3-arm-lab`, thư mục `c410b/`.

## Tiến độ C4.9 (phiên 34): XONG

- 158 KB, 12 chương (0–11) + Phụ lục A–D + Tổng kết, 4 hình có sẵn từ Commons. 26 file dựng lại giống hệt từ chữ, mã C dịch không cảnh báo, check.py 0 lỗi, mọi liên kết mở được.
- Số mục 1–8 giữ nguyên chủ đề (C4.11 trích §3–§4, C4.12 trích §7–§8: còn đúng); §9 là chọn kênh và cách soi, §10 nay là hai máy chủ, Windows, Uno, STM32 + FreeRTOS, ESP32; checkpoint sang **§11**.
- `kenh.c` viết lại (bản cũ chưa từng được commit). Người nhận nay cộng **mọi** byte ở mọi kênh; bản cũ chỉ xem byte đầu, nên số cũ của bộ nhớ chung (42–50 GB/s) cao quá: nay 27 GB/s với miếng 64 KiB.
- Hai lỗi của chính mã mới, được giữ lại làm bài học: cờ "có người ngủ" bị người gọi xóa nên thỉnh thoảng treo (laptop 3/20, Arm 4/20, AMD 0/20; bản sửa 0/40); trạm của checkpoint chết vì khách gửi xong bỏ đi (`BrokenPipeError`), đã sửa và thêm vào bài thử.
- Chưa giải thích được: trên máy AMD, socket Unix loại dòng ở hai CPU nhanh hơn ở một CPU (5,86 so với 6,94 µs).
- Chưa kiểm: ESP32 chỉ dịch, chưa chạy; Uno và STM32 là mô phỏng. Nháp ở `.draft-C4.9/` (không commit); kết quả máy chủ ở kho riêng `c3-arm-lab`, thư mục `c49/`.

## Tiến độ C4.8 (phiên 34): XONG

- 148 KB, 11 chương (0–10) + Phụ lục A–D + Tổng kết, 3 hình có sẵn từ Commons (một phim GIF). 24 file dựng lại giống hệt từ chữ, mã C dịch không cảnh báo, check.py 0 lỗi. Liên kết: bốn DOI của ACM trả 403 cho `curl`, đã đối chiếu tên bài, năm, số tạp chí qua Crossref; EWD123 không mở được từ đây nên chỉ ghi tên, không để liên kết.
- Số mục 1–8 giữ nguyên chủ đề (§3.4 nay là cơ sở dữ liệu hủy một bên, Banker sang §3.5); §9 nay là Arm, Windows, Uno, STM32 + FreeRTOS, ESP32; checkpoint sang **§10**. C4.9 trích §4.2: còn đúng.
- Đo lại hết ngày 2027-01-01. Phát hiện mới: (1) cách khóa nhanh nhất đảo ngược giữa các máy, chỉ "lấy theo thứ tự" không nơi nào tệ hẳn; (2) mutex glibc bỏ đói thật trên Arm (Neoverse-V3: giữa 1,9 ms, p99 28 ms; laptop 1,4 µs và 0,33 ms); (3) trên FreeRTOS, đợi có hạn cố định làm một việc thua 39 trên 39; (4) bản in `goroutineleak` của Go 1.27 không đánh dấu hai goroutine bế tắc vì khóa là biến toàn cục.
- Chưa kiểm: ESP32 chỉ dịch, chưa chạy; Uno và STM32 là mô phỏng. Lý do `thu` (thử rồi lùi) nhanh trên laptop và chậm trên máy 2 CPU chỉ là giả thuyết, bài ghi rõ "lý do hợp lý".
- Nháp ở `.draft-C4.8/` (không commit); kết quả máy chủ ở kho riêng `c3-arm-lab`, thư mục `c48/`.

## Tiến độ C4.7 (phiên 34): XONG

- 176 KB, 13 chương (0–12) + Phụ lục A–D + Tổng kết, 5 hình có sẵn từ Commons (một hình dịch chữ sang tiếng Việt). 18 file dựng lại giống hệt từ chữ, dịch không cảnh báo. check.py chỉ còn hai báo nhầm đã biết (mục của C4.5). Mọi liên kết ngoài mở được; `queue.acm.org` trả 403 cho `curl` nên chưa kiểm được trang ấy.
- Số mục 1–10 giữ nguyên chủ đề; §11 nay là Windows, Uno, STM32 + FreeRTOS, ESP32; checkpoint sang **§12**. Đã sửa câu trích ở C4.8, C4.9, C4.13.
- Đo lại hết ngày 2027-01-01. Một món 1 KiB nay là 1056 byte (bản cũ 1088). Phát hiện mới: trên nhân 7.0 của máy chủ (`PREEMPT_LAZY`, HZ 1000), giữ CPU thức bằng vòng quay `SCHED_IDLE` làm luồng được gọi trễ tới 1 ms, ngược hẳn với laptop (§4.4). Cơ chế khớp mã nguồn và số đo, nhưng không bật tắt được để chứng minh trực tiếp.
- Sau khi ghi output của chương 4–7, `day_chuyen.c` có thêm một chỗ kẹp giá trị giữa không vượt max; không dòng nào in trong bài bị ảnh hưởng.
- Chưa kiểm: ESP32 chỉ dịch, chưa chạy; Uno và STM32 là mô phỏng; không có máy Linux không ảo hóa.
- Nháp ở `.draft-C4.7/` (không commit); kết quả máy chủ ở kho riêng `c3-arm-lab`, thư mục `c47/` và `c47b/`.

## Tiến độ C4.5 (phiên 33–34): XONG

- 197 KB, 12 chương (0–11) + Phụ lục A–D + Tổng kết, 4 hình có sẵn (Commons, tài liệu libuv). 33 file dựng lại giống hệt từ chữ. check.py 0 lỗi, mọi liên kết trong và ngoài đều mở được.
- Số mục 1–9 giữ nguyên chủ đề; §10 nay là Windows, Uno, STM32, ESP32; checkpoint sang **§11** (bộ nhớ mỗi kết nối ở §11.4, so với mỗi khách một luồng ở §11.7). Đã sửa câu trích ở C4.7, C4.9, C4.10, C4.11, C4.13, C5.1, C5.15.
- Phiên 34 chạy lại chương trình dựng từ chữ trên laptop (kể cả tải 10 000 và 50 000 kết nối, bị giết ở nửa giới hạn) và lời giải bài 1–3: khớp bài. Đã sửa: "gần gấp đôi CPU" của mỗi khách một luồng chỉ đúng trên laptop (máy chủ thuê 1,2–1,3 lần); ở *N* = 64, 64 luồng đọc đĩa thắng một vòng `io_uring`; độ nới 1 ms là mức được phép, không phải mức ít nhất. Thêm `EINTR`, `epoll_pwait2`, `read_ahead_kb`, `mremap`, danh sách kiểm A.5.
- Uno (simavr), STM32F405 (QEMU) và Windows: output ghi ngày 31/12/2026 từ đúng các file trong bài. Phiên 34 (2027-01-01): chạy lại Uno và STM32, output giống hệt bản ghi; dịch lại ESP32 bằng PlatformIO (`espressif32`, Arduino) thành công, `CONFIG_LWIP_MAX_SOCKETS` = 16 và `CONFIG_LWIP_TCP_WND_DEFAULT` = 5760 đúng như trong bài. Windows không chạy lại ở phiên 34.
- Còn mở: hai mức tốc độ của một vòng `io_uring` ở *N* = 64 (ổ đĩa nằm bên Windows, không nhìn vào được).
- Nháp ở `.draft-C4.5/` (không commit); kết quả máy chủ ở kho riêng `c3-arm-lab`, thư mục `c45/`, hai lượt chạy ngày 31/12/2026.

## Tiến độ C4.4 (phiên 33): XONG

- 175 KB, 13 chương (0–12) + Phụ lục A–D + Tổng kết, 5 hình có sẵn trên Commons. 23 file dựng lại giống hệt từ chữ và dịch được (gcc, mingw, avr-gcc, PlatformIO). Mọi liên kết ngoài trả 200. check.py báo 1 "lỗi tham chiếu mục 0.5": đó là mục của C1.1, không phải lỗi.
- Số mục 1–10 giữ nguyên chủ đề; bảng khối ghi mỗi `fsync` nay ở **§3.4**, "file lộ dữ liệu cũ" ở **§4.4**; §11 là Windows, Uno, STM32, ESP32; checkpoint sang **§12**. Sửa một câu trích ở C4.5 (`write()` trong container đứng tới vài giây).
- Hai câu hỏi mở của bản cũ đã có lời giải: giấc ngủ 200 ms là `MAX_PAUSE` trong `mm/page-writeback.c`; `fsync` báo lỗi mãi là do `dm-flakey` từ chối cả lệnh FLUSH rỗng.
- Chưa kiểm: LittleFS thật chưa chạy (dùng mô hình tự viết); không có ổ SSD, thẻ SD hay nguồn điện thật; ESP32 chỉ dịch. Còn mở: vì sao một máy chủ Intel giữ được 4 hay 8 MiB khi rút điện ở giây 10 mà máy AMD thì không.
- Nháp ở `.draft-C4.4/` (không commit); kết quả máy chủ ở kho riêng `c3-arm-lab`, thư mục `c44/`.

## Tiến độ C4.3 (phiên 33): XONG

- 187 KB, 14 chương (0–13) + Phụ lục A–D + Tổng kết, 5 hình có sẵn trên Commons (dịch nhãn). 25 file dựng lại giống hệt từ chữ và dịch được. Mọi liên kết ngoài trả 200. check.py báo 2 "lỗi tham chiếu mục 2.6": đó là mục của C4.1, không phải lỗi.
- Số mục 1–11 giữ nguyên. Quy tắc đo chuyển từ §0.1 sang **§0.3**; checkpoint sang **§13**; §12 là Windows, Uno, STM32 (MPU, tự làm một lỗi trang), ESP32 (bảng trang 64 KiB cho flash). Đã sửa câu trích ở C4.4, C4.7, C4.11.
- Khác bản cũ, đã nói rõ trong bài: bị giết ở đúng trần và hàng xóm ồn ào là **cuộc đua**, kết cục đổi theo bộ thu hồi, đời CPU và lần chạy; `swappiness` không có tác dụng khi còn nhiều file sạch; trang to không xin được khi RAM vụn; số lỗi trang của file đổi theo phiên bản nhân.
- Chưa kiểm: ESP32 chỉ dịch, chưa chạy; STM32 và Uno là mô phỏng; không có máy Linux không ảo hóa. Còn mở: laptop đang ở `overcommit_memory` = 1 mà không rõ ai đặt.
- Nháp ở `.draft-C4.3/` (không commit); kết quả máy chủ ở kho riêng `c3-arm-lab`, thư mục `c43b/`.

## Tiến độ C4.2 (phiên 33): XONG

- 12 chương (0–11) + Phụ lục A–D + Tổng kết, 4 hình có sẵn trên Commons (hai hình dịch nhãn). 19 file dựng lại giống hệt từ chữ; các chương trình tính được chạy lại cho đúng output đã in. check.py 0 lỗi, mọi liên kết ngoài trả 200.
- Số mục 1–9 giữ nguyên. Ba quy tắc đo chuyển từ §0.1 sang **§0.3**; checkpoint từ §10 sang **§11**; §10 nay là Windows, Uno, STM32 + FreeRTOS, ESP32. Đã sửa câu trích ở C4.3, C4.4, C4.5, C4.8 (câu "nice 19 không bao giờ lên CPU" là sai), C4.11.
- Đo lại hết ngày 31/12/2026. Runner nay chạy Linux 7.0, 2 CPU. Khác bản cũ: ngưỡng nhận của `SCHED_DEADLINE` còn 85 % vì có thêm `ext_server` (tắt đi thì về 90 %); cái đuôi một nhịp lúc thức dậy nay có cả trên runner và mất khi xin lượt 0,1 ms; ba luồng trên hai CPU không còn kẹt ở 25/25/50; `nice` chỉ dừng ở ranh giới nhóm khi bộ điều khiển `cpu` được bật.
- Chưa kiểm: ESP32 chỉ dịch, chưa chạy; STM32 và Uno là mô phỏng; Windows chỉ là cỡ; không có máy Linux không ảo hóa. Còn mở: hơn hai ngắt cho mỗi lần thức dậy (§9.1), lượt 100 ms bị vụn còn chừng 30 ms (§2.5).
- Nháp ở `.draft-C4.2/` (không commit); `tools/fr.sh` dịch và chạy FreeRTOS trong QEMU.

## Tiến độ C4.1 (phiên 32–33): XONG

- 207 KB, 11 chương (0–10) + Phụ lục A–D + Tổng kết, 6 hình có sẵn trên Commons (một hình dịch nhãn). 45 file dựng lại giống hệt từ chữ. check.py 0 lỗi, mọi liên kết trong và ngoài đều mở được.
- Số mục của chương 1–8 giữ nguyên vì nhiều bài khác nhắc tới. Quy tắc đo chuyển từ §0.1 sang **§10.2**; đã sửa dẫn chiếu ở C4.2, C4.3, C4.4. Sửa thêm câu trích ở C4.7, C4.9, C4.11, C5.13.
- Mới: chương 9 (Windows chạy thật; Uno tự đổi ngăn xếp, đếm đúng 181 nhịp bằng simavr; Cortex-M4 PendSV trong QEMU; ESP32 dịch bằng PlatformIO và đọc mã máy); mã thật của nhân Linux và FreeRTOS đặt cạnh mã của bài; 12 bài tập có lời giải. Lời giải bài 8 có khe hở thật, bài 9 tìm và chữa nó (đã thử bằng cách chèn trễ nửa giây).
- Đo lại trên laptop ngày 30–31/12/2026. Số của N2 và EPYC, phép đo AVX và phép đo TLB giữ từ 12/10/2026, có ghi ngày.
- Chưa kiểm: bo STM32 và ESP32 thật, Linux trên máy không ảo hóa. Thời gian đo trên Windows chỉ là cỡ.
- Nháp còn ở `.draft-C4.1/` (không commit); `tools/ghi7.sh` ghi được phiên gõ `^C`, `^Z`, `fg`, đóng cửa sổ.

## Rà soát C1–C3 (phiên 31): XONG

- **Đọc từng câu cả 41 bài**, tính lại phép tính trong câu bằng máy, lời giải bài tập thì kiểm tay theo mẫu, so câu văn với output in trong bài, so số liệu trích giữa các bài.
- **Đã sửa ở 23 bài, 48 chỗ.** Nhóm chính: số trong câu không khớp output (C1.1, C1.2, C2.6, C2.11, C2.13, C3.5, C3.9, C3.13); dẫn chiếu trỏ nhầm mục (C1.1 bốn chỗ, C3.4, C3.6, C3.12); câu nói quá (C1.1 `auto` và `static`, C1.8, C2.3, C2.7, C3.4, C3.5, C3.12 NaN); bảng rào ARM64 "đọc rồi ghi" ở C3.7 (`dmb ishst` không đủ); cách giải thích skid ở C3.14. Thêm câu giải thích ở C1.3-Rust, C1.11, C2.5, C2.11, C2.13, C3.6.
- **C2.1 trước đây không có hình nào**: thêm bốn hình từ Wikimedia Commons (`img/C2.1/`).
- Máy soát: 2 596 dẫn chiếu trong và giữa các bài, không gãy; 554 phép tính; 496 liên kết ngoài, một cái chết (bài của McIlroy ở C2.7) đã thay bằng bản lưu; dẫn chiếu nằm trong khối mã; các ý trong `roadmap.md` đều có mặt trong bài tương ứng.
- **Chạy lại chương trình từ chữ trong bài**: 34 trên 41 bài. Những chỗ khác bản in còn lại là do thiếu công cụ, thiếu dữ liệu hoặc máy đang bận. Không chạy lại: C1.1, C1.2, C1.3-Go, C1.3-Rust, C1.11, C2.1, C3.9 (thiếu `rustc`, `go`, GPU…; các bài này đã dựng lại từ chữ lúc viết).
- `aba.c` (C2.13) ra số rất khác nhau giữa các lần chạy, có lần 0: bài đã ghi rõ. simavr 1.6 tính mỗi byte SPI 100 µs cố định (C2.11 mục 9.2): bài đã ghi rõ.
- Công cụ mới trong `.draft-tools/`: `dan_chieu.py`, `phep_tinh.py`, `so_trich.py`, `chay_lai.py`, `muc_trong_ma.py`.

## Rà lại C1–C3 (phiên 30)

- Cả 41 bài: rào code, mục lục, liên kết tệp, mọi hình có trong git; 286 dẫn chiếu mục giữa các bài đều có đích; quét chỗ markdown vỡ.
- Đã sửa: bảng tài nguyên bị dồn một dòng và hai liên kết hỏng ở chân ba tệp `C1.0`, `C2.0`, `C3.0-INDEX.md`; một chỗ in đậm vỡ ở C2.1. **Các `INDEX.md` của nhánh khác còn cùng lỗi** (`../README.md`, `../00-META/…`, bảng dồn dòng).
- Các mục "Tiến độ" bên dưới có nhắc đường dẫn trong `.draft-C1.*` … `.draft-C3.*`: những đường dẫn ấy không còn.

## Tiến độ C3.14 (phiên 30): XONG

- 10 chương (0–9) + Phụ lục A–D + Tổng kết, 2 hình có sẵn (bảng đồng hồ ô tô; sơ đồ nguồn sự kiện của Brendan Gregg). 20 file dựng lại giống hệt từ chữ. Ba dòng "LỖI tham chiếu" của check.py (8.8, 9.7, 7.6) là mục của C3.5, C3.4, C3.13, đã kiểm là có. Giữ §0.3, §1, §3.5, §7.1, A.4.
- Đo lại hết trên GitHub Actions (kho riêng `c3-arm-lab`, ba lượt): Neoverse-N2, nay runner chỉ còn 2 vCPU, Linux 7.0.
- Mới: Timer1 của Uno; trả lời câu treo của C3.5 §8.5 (trên N2: số lần sai bằng nhau, khác đường đi); chia lượt bộ đếm sai tới +98 % khi nhịp trùng nhịp việc (bản cũ nói "≤ 4 %"); cùng một vòng lặp đặt ở chỗ khác thì đoán sai gấp 3–9 lần (6/6 lượt, hai thứ tự, chưa biết cơ chế).
- `getppid` nay 690 nhịp (Linux 7.0); A.4 giữ cả số 596 của lần đo cũ vì C4.1 trích. Xem lại khi viết C4.1.
- Vụ hai cụm thời gian của C3.4 §9.7 và số "ghi vắt dòng" giữ từ lần đo 9/10/2026, có ghi ngày.
- Chưa kiểm: STM32F4, ESP32, Raspberry Pi, top-down của Intel.

## Tiến độ C3.13 (phiên 30): XONG

- 10 chương (0–9) + Phụ lục A–D + Tổng kết, 3 hình (2 hình có sẵn, 1 đồ thị vẽ từ số đo). 7 file dựng lại giống hệt từ chữ và đều dịch được. Giữ §0.1, §1.1–§1.3, §2, §2.3, §3, §6, §7, §7.6, §8, §8.6.
- **Các bảng điện là số đo 8–9/10/2026 của bản cũ** (lúc máy rảnh). Ngày viết lại máy đang bận nên không đo lại được; bài ghi rõ ngày. `tai.c` là bản gọn, đọc được, của chương trình cũ; muốn đo lại thì chạy nó lúc máy rảnh.
- Đo lại hôm nay: đồng hồ WSL (§7.6), gộp trang (40 phút không thấy gộp, lần tháng 10 thì có), các phép tính trên giấy.
- C4.2 trích "0,8–2,3 GHz" cho lúc lõi vừa thức; C3.13 nay in 1,45–2,32 GHz ở hai lần đo tiêu biểu. Kiểm khi viết lại C4.2.
- Chưa kiểm: Raspberry Pi, INA219, đồng hồ ổ cắm (không có).

## Tiến độ C3.12 (phiên 30): XONG

- 235 KB, 14 chương (0–13) + Phụ lục A–D + Tổng kết, 9 hình (8 hình có sẵn trên Commons, 1 hình tự vẽ từ số đo). 59 file dựng lại giống hệt từ chữ. Một dòng "LỖI tham chiếu mục 10.7" của check.py là mục của C3.11, đã kiểm là có. Giữ §1–§12.
- Mã cũ không còn: viết lại hết. Chương 6, 11, 12 chấm trên ImageNetV2 (chừng một tiếng máy).
- MobileNetV3-Large int8: 62,3 → 23,6 %. Thủ phạm là tấm số ra của tích chập đầu (một thang 8 bit chung cho 16 kênh chênh nhau 240 lần): riêng nó làm còn 38,7 %, mỗi kênh một thang thì khỏi. Giữ ba nút đầu ở float32: 54,4 % với 3,3 % số phép tính.
- Mới: Uno đếm từng nhịp, Cortex-M trong QEMU, ESP32 dịch và đọc mã máy; AMD EPYC và ARM Neoverse N2 đo trên GitHub Actions; ảnh tối và mờ sương làm int8 kém thêm gấp năm.
- Bẫy gặp: `Pool` treo mãi khi bộ khởi tạo hỏng (XNNPACK từ chối file); quên trừ mốc khi đọc số int8; gcc xóa vòng đọc bộ nhớ khi `__asm__` thiếu `volatile`; lõi P gộp chuỗi `add $1`.
- Chưa kiểm: bo thật.

## Tiến độ C3.11 (phiên 30): XONG

- 217 KB, 13 chương (0–12) + Phụ lục A–D + Tổng kết, 9 hình mới có sẵn trên Commons, dùng lại 1 hình của C3.7 và 1 hình của C3.10. 39 file dựng lại giống hệt từ chữ. Ba dòng "LỖI tham chiếu" của check.py là mục của bài khác (C3.2 §8.8, C3.6 §13.4), đã kiểm là có.
- Số mục cũ giữ nguyên ở các chỗ bài khác nhắc tới (§1.5, §2.2–§2.5, §3.1–§3.6, §4.4, §5.1–§5.4, §6.4, §6.5, §7.1–§7.3, §10.4, §10.7 mục 5).
- Đo lại hết: Renode 1.17.1 (mô hình DMA vẫn phải vá ba chỗ), picorv32 và một bus AHB/APB nhỏ bằng Icarus, ngspice, mô hình kho Cortex-M7, GPU, bộ hẹn giờ Linux và Windows.
- Mới: Uno không có DMA (đếm từng nhịp bằng simavr), chương 11 so Uno / STM32G0 / STM32F4 / ESP32 (thanh ghi, HAL và CubeMX, `adc_continuous`), 13 bài tập có lời giải.
- Đã sửa số trích ở C6.2, C6.3, C6.5. C6.5 đo bằng Renode 1.17.0 của chính nó: để nguyên tới khi viết lại C6.5.
- `Sleep(1)` + `timeBeginPeriod(1)` trên Windows: hôm nay trễ 1,0 ms, lần đo 08/10/2026 là 7,8 ms (bị tiết kiệm điện). Bài ghi cả hai, C3.13 còn trích 7,8 ms.
- Chưa kiểm: bo thật; mã STM32F4, ESP32 và Cortex-M7 mới dịch được, chưa chạy.
- `python3.15` ở gốc kho và ở `E2E-SYSTEM/` là symlink do một phiên khác để lại (trỏ vào thư mục tạm của phiên đó): không commit, chưa xóa.

## Tiến độ C3.10 (phiên 30): XONG

- 190 KB, 12 chương (0–11) + Phụ lục A–D, 11 hình (đều có sẵn trên Commons, 2 hình dịch nhãn). 32 file dựng lại giống hệt từ chữ; check.py 0 lỗi; mọi số "làm tay" và lời giải tính được đã tính lại bằng máy.
- Số mục cũ giữ nguyên ở các chỗ bài khác nhắc tới (§1.1–§1.3, §3.2, §4.1, §5.1–§5.4, §6.2, §7.3, §8, §10.3, §10.7).
- Mới: đọc chương trình Ethos-U55 từng thanh ghi, ô thang 10 byte, cả mạng bằng C số nguyên khớp TFLite từng điểm trên PC, Cortex-M4/M55 (QEMU), Arduino Uno (simavr, 470 byte RAM), dịch cho ESP32; mảng tâm thu bằng Python; 12 bài tập có lời giải.
- Điện của CPU đo khi laptop **chạy pin** (6 luồng lặp lại tốt giữa hai lần đo, 1 luồng dao động nhiều); bảng điện GPU và độ trễ đo lúc cắm điện. Bài ghi rõ. Muốn cùng điều kiện thì cắm điện rồi chạy lại `dien_cpu` và `dien_mang` trong `.draft-C3.10` (nhớ `export SCR=`).
- Đã sửa số trích ở C3.11, C3.12, C3.13. C3.13 còn dùng 194 và 2 982 µJ của lần đo cũ (bài mới có nhắc là lần đo trước) và 70,6 nhịp mỗi phép trên Uno (bài mới đo 26): sửa khi viết lại C3.13.
- Chưa kiểm: NPU thật, bo ESP32 và STM32 thật. Trang NXP, Nordic, MLCommons chặn `curl` (404/403), đường dẫn lấy từ kết quả tìm kiếm.

## Tiến độ C3.9 (phiên 30): XONG

- 142 KB, 14 chương (0–13) + Phụ lục A–D, 10 hình (8 hình có sẵn trên Commons, 2 hình tự vẽ). 23 file dựng lại giống hệt từ chữ. Ba dòng "LỖI tham chiếu" của check.py là mục của bài khác (C3.1 §6.3, C3.6 §3.5, C3.8 §9.5), đã kiểm là có.
- Số mục cũ giữ nguyên ở các chỗ bài khác nhắc tới (§0.3, §1.2–§1.4, §2.3, §3.1, §6.1, §7, §8.2, §8.3, §9.1, §9.2, §11).
- Mã .cu cũ không còn: viết lại hết, đo lại trên RTX 4060 Laptop với CUDA 13.3. Bộ lọc 16 × 128: 1,05 → 11,6 nghìn tỉ phép mỗi giây, từng bit như nhau.
- Lỗi của bản cũ đã sửa: "vùng hằng / `ULDC` chậm" và "mở hết vòng lặp chậm 7 lần" là do cách xếp hệ số (cách nhau 512 byte), không phải do vùng hằng; tổng dồn nhanh gấp 15 một luồng CPU, không phải 73.
- Mới: `warp.py` (mặt nạ, thùng 32 byte, ngăn, bộ phát lệnh, không cần GPU), cộng vòng tròn, mã máy AMD, chương 12 máy nhỏ (DMA2D của STM32F429 từng thanh ghi, chạy trong Renode), bài tập có lời giải.
- Đã sửa số trích ở C3.10, C3.11, C3.12.
- Chưa kiểm: bộ đếm GPU (`ncu` bị từ chối quyền), AMD (chỉ dịch), Jetson, Raspberry Pi, ESP32-P4, board STM32 thật, nhiều GPU; chưa giải thích được vì sao khoảng cách 576 byte đỡ hơn 512 và 640.

## Tiến độ C3.8 (phiên 30): XONG

- 155 KB, 11 chương (0–10) + Phụ lục A–D, 11 hình (8 hình có sẵn trên Commons, 3 hình tự vẽ). 22 file dựng lại giống hệt từ chữ. Ba dòng "LỖI tham chiếu" của check.py là mục của C3.6 (§11.2, §12.2, §12), đã kiểm là có.
- Số mục cũ giữ nguyên ở các chỗ bài khác nhắc tới (§1.4, §3.1–§3.6, §4.2, §5.3, §6.1–§6.4, §7.2, §8); §6.5 cũ gộp vào §6.1, danh sách kiểm C.1 cũ nay ở cuối Phụ lục C.
- Đo lại trên i7, Neoverse N2, EPYC 7763 (run55 của kho riêng c3-arm-lab). Bộ lọc 128 hệ số: 196 → 12,2 nhịp mỗi đầu ra (16 lần, 65 % trần), nghẽn ở việc nạp số.
- Mới: hằng số vòng lặp làm gcc vectơ hóa vòng ngoài (7,3 lần, không đổi thứ tự cộng); chương 9 vi điều khiển (SWAR, Uno, `smlad` của Cortex-M4 trả lời C3.6 §12.9, Helium, ESP32 và S3).
- Đã sửa số trích ở C3.14 (§5.3) và dẫn chiếu sai ở C6.8 (TLB là C3.6).
- Chưa kiểm: board thật (Cortex-M4 tính theo bảng của Arm, ESP32 theo số Espressif công bố); AVX-512 (không máy nào có).

## Tiến độ C3.7 (phiên 30): XONG

- 167 KB, 10 chương (0–9) + Phụ lục A–D, 11 hình (9 hình có sẵn trên Commons, 2 hình tự vẽ). 17 file dựng lại giống hệt từ chữ, dịch và chạy được. Ba dòng "LỖI tham chiếu" của check.py là mục của bài khác (C2.13 §0.4, C3.6 §9.2, §13.4), đã kiểm là có.
- Số mục cũ giữ nguyên ở các chỗ bài khác nhắc tới (§0.3, §1.7, §2.4, §2.8, §3.1, §3.6, §4.4, §5.7); §7.7 cũ (bỏ từng rào) nay ở §7.5.
- Mô hình `thu_tu.py` (SC, x86, ARM) đối chiếu herd7 7.59: 93 ô, 0 lệch. Đo trên Neoverse N2 và EPYC của GitHub (run52–run54 của kho riêng c3-arm-lab; máy riêng tư nay chỉ có 2 vCPU nên không đo lại được IRIW).
- Lỗi của bản cũ đã sửa: `swpal` vứt kết quả vào `wzr` thì mất phần acquire.
- Mới: mô phỏng MSI/MESI/MOESI/MESIF, chương 8 vi điều khiển (Uno, STM32F4, Cortex-M7, ESP32), bài tập có lời giải kiểm bằng mô hình.
- Đã sửa số trích ở C2.13, C3.4, C4.6. Hình của C3.6 và C3.7 phóng to (trước hiện chỉ rộng 300 px).
- Chưa kiểm: board thật; phần STM32 và ESP32 chỉ dịch và đọc mã máy.

## Tiến độ C3.6 (phiên 30): XONG

- 180 KB, 15 chương (0–14) + Phụ lục A–D, 17 hình có sẵn trên Commons (9 SVG đã dịch nhãn). check.py 0 lỗi, 34 file dựng lại giống hệt, các chương trình C và ba bản Windows dịch được từ mã trong bài. Chương 0–12 giữ số mục cũ, trừ §9.4 (một người ghi, nhiều người đọc) nay là §9.3 và nhận xét về xung nhịp của §9.3 nay ở §10.4.
- Mọi phép đo làm lại trên i7 (WSL và Windows). Bộ lọc FIR: 840 → 88 ms (9,5 lần), 70 % trần; số trượt cachegrind khớp phép tính tay.
- Mới: chương 13 vi điều khiển (Uno đo bằng simavr; CCM của STM32F4; kho, MPU, `RASR` từng bit của Cortex-M7, so với macro CMSIS; kho flash của ESP32).
- Đã sửa số trích ở C3.7, C3.8, C3.9, C3.13, C3.14, C4.3, C4.7, C4.9.
- Chưa kiểm: board thật; bộ đếm phần cứng (WSL không có PMU).

## Tiến độ C3.5 (phiên 29): XONG

- 210 KB, 11 chương (0–10) + Phụ lục A–D, 8 hình có sẵn trên Commons (7 SVG đã dịch nhãn, 1 ảnh chụp mặt chip Raptor Lake). check.py 0 lỗi, 47 file dựng lại giống hệt. Số mục cũ giữ nguyên (§0.3–§8.9).
- CPU `rv5` viết lại gọn hơn: 76/76 vết trùng mô hình mẫu, mô hình mẫu đối chiếu QEMU; 5 lỗi cài sẵn; định luật sắt với đường dài nhất đo bằng yosys.
- Đo lại trên i7: đoán sai 21–30 nhịp, RAS 16 ô, ROB 512 (256 khi luồng kia thức), IPC CoreMark 2,65, SMT 0,77 lần ở 1 MB.
- Mới: chương 9 vi điều khiển (Uno đo bằng simavr, Cortex-M4 theo bảng ARM, ESP32 `loop`, nhịp chờ flash của STM32F4, bộ đếm nhịp từng chip); quy tắc P × m > Δ.
- Đã sửa số trích ở C3.8, C3.14, C4.1, C4.10.
- Chưa kiểm: board thật; `perf stat` (WSL không có PMU).

## Tiến độ C3.4 (phiên 29): XONG

- 254 KB, 12 chương (0–11) + Phụ lục A–D, 8 hình có sẵn trên Commons (4 SVG đã dịch nhãn sang tiếng Việt). check.py 0 lỗi, 65 file dựng lại giống hệt. Số mục cũ giữ nguyên (§1–§9.10).
- Mọi phép đo làm lại: CoreMark trên 8 tập lệnh, bộ giải mã RISC-V so với objdump, khung ngắt và lỗi Cortex-M trên QEMU, split lock, LL/SC có ngắt chen, `x/10` thử hết 2³² số.
- Mới: Uno (nhịp từng lệnh, hợp ngữ `naked`, đọc rách biến 16 bit 1 938 lần), ESP32 (cửa sổ thanh ghi, `loop`), bảng sáu quy ước gọi hàm.
- Đã sửa số trích ở C3.5, C3.8, C3.14.
- Chưa kiểm: board thật; mã ESP32 chỉ dịch và đọc.

## Tiến độ C3.3 (phiên 29): XONG

- 149 KB, 10 chương (0–9) + Phụ lục A–D, 8 hình có sẵn trên Commons. check.py 0 lỗi, 37 file dựng lại giống hệt. Số mục cũ giữ nguyên (§1–§8.8).
- CPU gọn hơn bản cũ (1 177 NAND thay vì 1 270, bỏ bộ chọn `inc` luôn bằng 1); đường dài nhất vẫn 72 / 102 / 111 tầng. 6/6 bảng thử chính thức của bài 5, chạy bằng trình thông dịch `.tst` tự viết.
- Bộ dịch trùng bản chính thức (7/7), CRC-16 = 0x31C3 trên máy cổng NAND. Chứng minh bằng SAT; 3 CPU hỏng lọt cả bốn bảng chính thức (như bản cũ); 2 446 lỗi kẹt, bảng chính thức bắt 88,7 %.
- Mới: thêm lệnh dịch phải của riêng mình (§7.5), ghi thẳng PORTB/PINB trên Uno, bảng địa chỉ Uno/STM32F4/ESP32.
- Chưa kiểm: board thật; bộ công cụ Java (máy này không có Java) chỉ nhắc lại kết quả của bản trước.

## Tiến độ C3.2 (phiên 29): XONG

- 137 KB, 11 chương (0–10) + Phụ lục A–D, 14 hình có sẵn trên Commons. check.py 0 lỗi, 23 file dựng lại giống hệt. Số mục cũ giữ nguyên (§1–§8).
- Công cụ viết lại từ đầu, khớp số cũ: bài 3 của nand2tetris 8/8 (RAM16K 2 179 003 NAND), bảng lệch nhịp, khoảng cấm, 1/256 lọt CRC. Bộ đọc khung: 200 000 khung, 0 lệch với đặc tả, sáu đột biến; chạy trên Cortex-M3 (QEMU) kể cả lỗi xóa cờ sau khi đọc.
- Số mới thay số cũ: lật bit trạng thái một-nóng do công cụ đổi chết hẳn 160/1 920 (đúng các lần bit nóng bị lật), bản cũ ghi 97 % với một mạch UART khác.
- Mới: nút nhấn chống rung trên Uno, Timer1, bảng so sánh Uno/STM32F4/ESP32.
- Chưa kiểm: board thật; STM32/ESP32 đọc từ tài liệu.

## Tiến độ C3.1 (phiên 29): XONG

- 102 KB, 10 chương (0–9) + Phụ lục A–D, 10 hình có sẵn trên Commons. check.py 0 lỗi, mọi file dựng lại giống hệt, link ngoài sống. Số mục cũ giữ nguyên (§1–§7).
- Công cụ viết lại từ đầu và cho lại đúng các số cũ: 653 NAND sâu 56, 21/21 khối khớp đáp án chính thức, 1 120/1 308 lỗi kẹt, SAT 4 578 biến. Bộ tìm số NAND ít nhất nay loại mạch trùng thứ tự: chứng minh "bộ cộng đầy đủ cần 9" trong 0,5 giây thay vì 5 phút 49 giây.
- Bộ cộng chọn nhớ dựng gọn hơn bản cũ (64 bit: 1 396 cổng, 42 tầng). C3.4 cập nhật chia ~15 nhịp.
- Mới: ngưỡng VIH/VIL và lỗi nối 3,3 V sang 74HC 5 V, LUT, chương 8 (Uno: cờ SREG, đèn 7 đoạn ba cách; STM32F4; ESP32; CCL của ATmega4809).
- Chưa kiểm: board thật; STM32/ESP32/ATmega4809 đọc từ tài liệu.

## Tiến độ C2.13 (phiên 29): XONG

- 96 KB, 11 chương (0–10) + Phụ lục A–D, 4 hình có sẵn trên Commons. check.py 0 lỗi, mọi file dựng lại giống hệt, link ngoài sống. Số mục cũ giữ nguyên tới §8.5; "chạy trên ARM" nay là §8.6 (C3.7 đã sửa theo).
- Mới: năm từ C11 kể bằng "đèn báo hộp có hàng", ABA dựng tay, chồng có `free` theo hai quy ước, RCU thiếu hàng rào, năm bản cố tình sai có bảng "phép kiểm nào thấy", chương 9 (Uno đọc rách 16 bit và vòng đệm hàm ngắt; STM32F4; ESP32 hai lõi).
- C3.4 cập nhật số trích (3,85 / 0,23 ns); C4.8 trích nhầm C2.13 cho "đồ thị, tìm chu trình", sửa thành C2.5.
- Chưa kiểm: board thật; STM32/ESP32 đọc từ tài liệu; số trên ARM lấy từ C3.7.

## Tiến độ C2.12 (phiên 29): XONG

- 133 KB, 10 chương (0–9) + Phụ lục A–D, 6 hình có sẵn trên Commons. check.py 0 lỗi, 24 file dựng lại giống hệt, link ngoài sống, ASan + UBSan sạch cho các chương trình C. Số mục bài khác trích (§3.1, 3.2, 3.3, 5.2) giữ nguyên.
- Mới: mô tả "mẩu giấy", hàng đợi giảm dần từng bước, chương 8 (Uno: số giữa của 5 mẫu, trung bình mềm số nguyên, Welford, CUSUM có đếm nhịp; chó canh ADC của STM32F4; ESP32), bài tập có lời giải.
- Bộ lọc trung vị 5 mẫu làm các mẫu giống nhau (φ = 0,70), nên CUSUM ngưỡng 5 báo nhầm trung bình sau 68 mẫu thay vì hơn 1 000.
- Chưa kiểm: board thật; STM32/ESP32 đọc từ CMSIS và tài liệu ESP-IDF v5.3.

## Tiến độ C2.11 (phiên 29): XONG

- 117 KB, 11 chương (0–10) + Phụ lục A–D, 8 hình có sẵn trên Commons. check.py 0 lỗi, 19 file dựng lại giống hệt, link ngoài sống, ASan + UBSan sạch cho 13 chương trình C. Số mục bài khác trích (§1–§1.4, 3.2, 4.2, 6.1–6.3, 7–7.3, 8, 8.4) giữ nguyên nghĩa.
- Đổi dữ liệu: DIMACS `USA-road-d` không còn tải được, thay bằng `netherlands_osm` và `luxembourg_osm` ở sparse.tamu.edu (bộ DIMACS10). Kết quả: BFS ×2,9, Hilbert ×2,7.
- Đo lại hôm nay: L3 dùng được khoảng 8 MiB (hôm khác 5 MiB), RAM đọc tuần tự 18 GB/s. Đã sửa số trích ở C3.6 (§ mở đầu, 2.2, 2.5, 5.3, 7) và C2.12 §1.
- Mới: kho tí hon mô phỏng bằng Python, tính tay ngăn của địa chỉ và mô phỏng dồn ngăn, chương 9 (Uno không có kho, tự làm bộ nhớ đệm một khu cho thẻ SD, `FLASH->ACR` của STM32F4, PSRAM của ESP32), bài tập có lời giải.
- Chưa kiểm: board thật, thẻ SD thật; STM32/ESP32 đọc từ tài liệu và header.

## Tiến độ C2.10 (phiên 29): XONG

- 141 KB, 11 chương (0–10) + Phụ lục A–D, 5 hình có sẵn trên Commons. check.py 0 lỗi, 25 file dựng lại giống hệt, link ngoài sống, ASan + UBSan sạch cho 12 chương trình C. Số mục bài khác trích (§1.6, 3.2, 3.6, 4, 4.3, 5, 5.4, 6.1–6.4) giữ nguyên nghĩa; C2.12 đã sửa hai con số trích (701 MiB; sai số đuôi của t-digest).
- Dữ liệu tải lại 23/12/2026: pageviews và Tranco như cũ, StevenBlack/hosts bản 18/12/2026 (91 974 tên). Checkpoint cũ thành chương 8 "chặn tên miền xấu".
- Mới so với bản cũ: Bloom 32 ô và HyperLogLog 16 ô in ra để nhìn, đếm theo ngăn dạy trước t-digest, chương 9 cho Uno (thẻ bị khóa, đếm thẻ, p99 của `loop()`), bài tập có lời giải.
- Chưa kiểm: board thật, đầu đọc thẻ thật; bảng STM32F4/ESP32 đọc từ tài liệu và mã nguồn.

## Tiến độ C2.9 (phiên 29): XONG

- 83 KB, 9 chương (0–8) + Phụ lục A–D, 7 hình có sẵn trên Commons. check.py 0 lỗi, 9 file dựng lại giống hệt, link ngoài trả 200. §5.3 (C2.12 trích) giữ nguyên nghĩa; bảng 4.1 lấy số mới của C2.8.
- Số mới: "ít đụng nhất" không bị bắt lần nào trong 3 000 bài nhỏ nhưng sai ở bài 11 yêu cầu dựng tay; tham lam sai 40 % (số việc trễ), 27 % (phân công, đã loại lỗi phá hòa), 2 % (cắt cáp); mạng dựng riêng làm "chỗ đông nhất trước" sụp tới ×4,68; robot dùng chung bản đồ với C2.8.
- Mới so với bản cũ: Huffman làm tay, nén thông báo trong flash của Uno (841 byte còn 507, giải 24,5 µs mỗi chữ), hệ xu Anh cũ, bài tập có lời giải.
- Chưa kiểm: board thật; mục 7.2 đọc từ tài liệu.

## Tiến độ C2.8 (phiên 29): XONG

- 102 KB, 9 chương (0–8) + Phụ lục A–D, 8 hình, tất cả có sẵn trên Commons. check.py 0 lỗi, 16 file dựng lại giống hệt, link ngoài trả 200, ASan + UBSan sạch. Số mục bài khác trích (§1.1, 2.4, 5, 5.2, 6, 6.2, 8, 8.4, 8.5, 8.6) giữ nguyên nghĩa.
- Số mới, đã sửa câu trích ở C2.9: tham lam trên cây tệ hơn ở 548/2000 cây; "điểm gần nhất trước" dài hơn 3–25 %; chia dây chuyền bằng tay tệ hơn trung bình 3 %, tệ nhất 22 % (bản cũ chỉ đưa một ví dụ 15 %).
- Mới so với bản cũ: trả tiền lẻ làm tay, nhận cử chỉ bằng DTW trên Uno (2,7 ms, 84 byte), bảng chính sách pin nạp xuống Uno, Uno tự giải lại lịch pin trong 0,66 giây, bài tập có lời giải (đều so với thử hết).
- Lỗi đã bắt được: `pin.py` so tiền bằng số thực nên sai số làm tròn quyết định khi hòa; nay làm tròn tới 0,001 đ.
- Chưa kiểm: board thật; phần STM32F4, ESP32, CMSIS-DSP đọc từ mã nguồn và tính ra.

## Tiến độ C2.7 (phiên 29): XONG

- 10 chương (0–9) + Phụ lục A–D, 9 hình, tất cả có sẵn trên Commons. check.py 0 lỗi, 17 file dựng lại giống hệt. Số mục bài khác trích (§5.2, §6, §6.3, §6.4, §7) giữ nguyên nghĩa; "C2.7 §9.5" trong C2.8 đã đổi thành §7.4.
- Bài đo 10 GB cũ thay bằng 4 GB với 256 MB bộ nhớ (cùng công thức, chạy trong 20 giây). Tính trước 16 GB qua đĩa, đo 8,00 + 8,00 GB; trộn 4 đường: 24 GB, đo đúng. Lệnh `sort` ghi 12 GB vì đoạn chỉ bằng 1/3 bộ nhớ và mặc định trộn 16 file.
- Lỗi đã bắt được khi thử ca biên: `xep_ngoai.cpp` không ghi file kết quả khi dữ liệu gọn trong một đoạn. Đã sửa, so với lệnh `sort` ở 36 tổ hợp cỡ file và tham số.
- Phần mới: lọc nhiễu cảm biến bằng số đứng giữa và năm cách xếp trên Uno (mô phỏng). Chưa kiểm: board thật.

## Tiến độ C2.6 (phiên 29): XONG

- 141 KB, 9 chương (0–8) + Phụ lục A–D, 8 hình (9 file): 7 hình có sẵn trên Commons, 1 bản đồ do chương trình trong bài vẽ từ dữ liệu OpenStreetMap. check.py 0 lỗi, 24 file dựng lại giống hệt. Số mục bài khác trích (§1.2, 2.5, 4.1, 5.5, 6.2, 7.4) giữ nguyên nghĩa.
- Trang dữ liệu DIMACS (New York) đã đóng (404 mọi địa chỉ, 23-12-2026). Thay bằng đường phố Hà Nội từ OpenStreetMap: 141 604 điểm, 273 256 cung; bản tải nằm ở `$SCR/ny/`. C2.11 vẫn dùng `USA-road-d.E` của trang đó: khi viết lại C2.11 phải đổi dữ liệu.
- Số mới: Dijkstra 8 ms tới mọi điểm; A* sai 108/1000 khi độ dài bị cắt phần lẻ mét; xe điện sai 91 % số ô; điều phối tham lam +15–48 % và +18–34 % (đã sửa câu trích ở C2.9).
- Chưa kiểm: board thật.

## Tiến độ C2.5 (phiên 29): XONG

- 93 KB, 10 chương (0–9) + Phụ lục A–D, 11 hình có sẵn (13 file, Commons), không hình tự vẽ. check.py 0 lỗi, file dựng lại giống hệt. Số mục cũ mà bài khác trích (§1, 1.1, 1.2, 2, 2.4, 2.5, 3, 5.1, 5.2, 6, 6.3, 8, 8.4) giữ nguyên nghĩa.
- Đo lại: CSR 4,4 byte và 10,1 ns mỗi cạnh so với 32,8 byte và 72,4 ns; Kruskal dành 95 % thời gian để xếp cạnh; giao đại thiếu 13 %. Đã sửa câu trích trong C2.6, C2.7, C2.11.
- `mbuild.py` viết lại ngắn hơn; đối chiếu make (bỏ vòng, trả về 0), tsort, graphlib.
- Mới: BFS cho robot trên Uno trong 544 byte, bảy cây cầu, sơ đồ công việc dự án, bài tập có lời giải.
- Chưa kiểm: board thật.

## Tiến độ C2.4 (phiên 29): XONG

- 93 KB, 9 chương (0–8) + Phụ lục A–D, 6 hình có sẵn (8 file, Commons), không hình tự vẽ. check.py 0 lỗi, file dựng lại giống hệt. Số mục cũ mà bài khác trích (§1, 1.4, 3.2, 5.3, 6, 6.2, 6.4) giữ nguyên nghĩa.
- Đo lại: đống ghép cặp chậm gấp 1,6–2,6 lần đống trong mảng; 4 con + giảm khóa nhanh hơn xóa lười 11–28 % (đã sửa câu trích trong C2.6); bánh xe hẹn giờ 24 ns so với đống 133 ns ở một triệu hẹn.
- Bộ lập lịch đồ chơi: ba bộ việc mới (tải 0,7162 / 0,9734 / 1,0288), ba phép kiểm đều qua, ASan + UBSan sạch.
- Mới: hẹn giờ trên Uno chạy đúng khi `millis()` quay vòng, ví dụ RM/EDF ba việc làm tay, đảo ưu tiên trên Mars Pathfinder, bảng bánh xe nhiều tầng của Linux 6.12, bài tập có lời giải.
- Chưa kiểm: board thật.

## Tiến độ C2.3 (phiên 29): XONG

- 106 KB, 10 chương (0–9) + Phụ lục A–D, 12 hình có sẵn (Commons), không hình tự vẽ. check.py 0 lỗi, 21 file dựng lại giống hệt, link ngoài trả 200. Số chương giữ như bản cũ (§3.4, 3.5, 5, 6, 6.2 bài khác trích vẫn đúng); chương 9 mới là bài tập.
- Đo lại: SQLite 100 triệu dòng 4 mức, 957 trang trong; trang đọc mỗi câu hỏi bằng đúng số mức; cây B trong RAM 76 ns so với `std::set` 1500 ns ở 10 triệu khóa; AVL đặt trên đĩa đọc gấp 4,6–8,3 lần cây B, gói theo cây con thì phình 39 lần.
- Mới so với bản cũ: thêm/xóa/xoay/tách nút làm tay, cây thực đơn trong flash của Uno (154 byte, trạng thái 1 byte), JSON lồng 100 000 mức, bài tập có lời giải.
- Cơ sở dữ liệu thử (1,8 GB) nằm ở scratchpad `db23/`, tạo lại bằng `vidu/tao_db.py`.
- Chưa kiểm: board thật; đĩa quay (10 ms chỉ là cỡ chung).

## Tiến độ C2.2 (phiên 29): XONG

- 160 KB, 11 chương (0–10) + Phụ lục A–D, 11 hình có sẵn (Commons), không hình tự vẽ. check.py 0 lỗi, 39 file dựng lại giống hệt, mọi link ngoài trả 200.
- Mới so với bản cũ: bộ đệm vòng của `HardwareSerial` (63 ký tự), `% 64` có dấu và không dấu trên AVR, chuyển bảng từng chút (524 288 nút xuống 12), tra 32 lệnh trên Uno bằng hàm băm hoàn hảo (180 nhịp, 0 byte RAM), làm hỏng một dấu so sánh thì bài thử bắt ở bước 71, `sscanf` O(n²) đo thật.
- Kết quả đổi: cuckoo một khóa mỗi ngăn kẹt ở 50 % (bản cũ 41 % vì giới hạn số lần đẩy thấp); định tuyến: bảng băm theo độ dài nhanh hơn cây với địa chỉ đã biết (30 và 67 ns), chậm hơn chút với địa chỉ lạ (71 và 60 ns). Đã sửa câu trích ở C2.3 §5 và C2.10.
- Mã nguồn bảng băm nay là `bang.h` (bản cũ `oaht.h`), viết lại từ đầu.
- Chưa kiểm: board thật; phần STM32, ESP32 ở mục 1.5 dựa vào tài liệu; không có `perf` để đếm đoán sai nhánh.

## Tiến độ C1.13 (phiên 29): XONG

- 97 KB, 9 chương (0–8) + Phụ lục A–D, 3 hình có sẵn (Commons). check.py 0 lỗi, 37 file dựng lại giống hệt, mọi link ngoài trả 200. Số liệu METR, Anthropic, PNAS đối chiếu lại với trang gốc; thêm nghiên cứu tên gói bịa (USENIX Security 2025).
- Mới so với bản cũ: máy đoán chữ tí hon tự chạy (83 % tên hàm bịa), softmax tính tay, khung agent với mô hình giả, chương 4 về vi điều khiển (hàm trung bình ADC sai 512/1024 mức trên Uno, đọc xé 70 lần trong 993 613), bài checkpoint thứ mười (`millis()` quay vòng).
- **simavr 1.6 của Ubuntu có lỗi:** `sbrc/sbrs/cpse/sbic/sbis` nhảy qua `adiw` có hằng số mà 4 bit cuối là 12–15 thì bỏ qua hai lệnh. Bản nguồn hiện nay đã sửa. Dùng `simavr_moi`, `qemu_avr` và `quet_adiw.py` trong `.draft-tools/` (hai lệnh đầu trỏ tới bản dựng trong scratchpad, mất thì dựng lại). Đã quét 24 file ELF còn trong scratchpad: không bài cũ nào dính; các ELF của C6 chưa quét.
- Chưa kiểm: board thật; mã STM32 chỉ dịch.

## Tiến độ C1.12 (phiên 29): XONG

- 185 KB, 13 chương (0–12) + Phụ lục A–D, 4 hình có sẵn. check.py 0 lỗi, 55 file dựng lại giống hệt, dựng lại chuỗi 14 commit chỉ từ chữ của bài: 12 test xanh.
- Ví dụ xuyên suốt: cửa hàng 7 file, thêm MoMo sửa 8 file; quên từng chỗ thì 4/7 cách qua hết mypy và test. Tái cấu trúc 12 bước, thêm ZaloPay 2 file. Giá: 116 → 192 dòng.
- Kết quả mới so với bản cũ: so hai bản bằng 3000 yêu cầu ngẫu nhiên thấy 256 chỗ khác dù test xanh (đơn trùng mã bị ghi đè); lỗi thiếu `commit()` của sqlite; thêm trường số điện thoại đắt hơn sau khi sửa (4 file so với 3); hoàn vốn theo số dòng cần khoảng 16 lần thêm (bản cũ nói 2–3, sai).
- Vi điều khiển: `Print` của Arduino, máy trạng thái, lõi báo nóng chạy trên PC và Uno mô phỏng; bản STM32 chỉ dịch, chưa chạy.
- Đổi số mục mà C1.13 trích: §8.5 → §8.6, §12.6 → §12.2, §12.8 → §12.4 (đã sửa trong C1.13).

## Tiến độ C1.11 (phiên 29): XONG

- 145 KB, 11 chương (0–10) + Phụ lục A–D, 4 hình có sẵn. check.py 0 lỗi, 16 file dựng lại giống hệt, link ngoài mở được (devguide.python.org trả 429 cho máy kiểm).
- Hai cuộc điều tra: A (chương 3) `millis()` của Arduino không bao giờ là 42, tính trước cả 10 chỗ nhảy, khớp simavr; bản 2007 rơi về 0 sau 9,54 giờ. B (chương 4–9) điều kiện dọn thế hệ 2 của CPython 3.12.3: công thức 701 × (12k + 1), lệch đúng 5 object ở 4 cỡ; đổi `/ 4` thành `/ 2` và dựng lại thì khớp; xóa hẳn điều kiện thì `test_gc` vẫn qua (47 bài) nhưng tạo 4 triệu object chậm từ 1,08 lên 4,35 giây.
- Sửa nhận định sai của bản cũ: tài liệu `gc` có nhắc thế hệ thứ ba "phức tạp hơn"; `--grep='4074'` ra 23 commit, trong đó CÓ commit đúng; kho ở v3.12.3 có 119 079 commit; 3.14.0–3.14.4 không có điều kiện này.
- Bài tập có lời giải chạy thật: `delay(1)`/`HAL_Delay(1)`/`vTaskDelay(1)` (nhân FreeRTOS thật trên Linux), `digitalRead` tắt PWM, `list_resize`.
- Công cụ mới: `.draft-tools/lien_ket.py` kiểm liên kết tương đối và số mục `[Cx.y §N](file)`. Còn 18 liên kết hỏng có từ trước trong các file `Cx.0-INDEX.md` (`../README.md`, `../00-META/…` không có trong kho).
- Chưa kiểm: đo trên board thật, `HAL_Delay` trên STM32, ESP-IDF chỉ đọc mã.

## Tiến độ C1.10 (phiên 29): XONG

- 131 KB, 11 chương (0–10) + Phụ lục A–D, 10 hình có sẵn (8 hình của sách Pro Git CC BY-NC-SA 3.0, GitHub Docs CC BY 4.0, git-flow của Driessen CC BY-SA 4.0), không hình nào tự vẽ. 6 bài tập có lời giải. check.py 0 lỗi, 16 file dựng lại giống hệt, 28 khối "Lệnh dựng kho thử" chép từ bài chạy được hết. Giữ số mục cũ; mục mới: 0.5–0.7, 1.8 (`mini_git.py`, tạo commit cùng mã với git thật), 1.9, 2.6, 2.7, 3.4, 8.5, 9.6 (kho cho vi điều khiển).
- Checkpoint A: 621 commit, 11 lần thử, có `skip` thật ở commit 310; không có mã 125 thì kết tội nhầm commit 155. Checkpoint B: 10 thành 3 commit, mã tree trước và sau giống nhau.
- Bộ chạy `tools/lenh.sh` dùng HOME riêng, ngày giờ cố định nên mã commit lặp lại được; chỉ thị `{{chuanbi:TÊN}}` in phần dựng kho từ file `.lenh`.
- Chưa kiểm: file CI trên GitHub, Git LFS, gitleaks, STM32CubeMX, ESP-IDF (dựa vào tài liệu của hãng).

## Tiến độ C1.9 (phiên 29): XONG

- 178 KB, 13 chương (0–12) + Phụ lục A–D, 8 hình (7 hình có sẵn: Hải quân Hoa Kỳ, ebpf.io và OpenTelemetry CC BY 4.0, bcc và ESP-IDF Apache 2.0; 1 flame graph tự đo). 6 bài tập có lời giải, Checkpoint `kho.c` (bán quá số hàng, năm cách sửa). check.py 0 lỗi, 45 file dựng lại từ chữ giống hệt `vidu/`. Giữ số mục cũ; chỉ một câu trích số ở C1.13 đổi.
- Số chính: thu nhỏ đầu vào 2000 dòng còn 2 dòng sau 31 lần chạy; `strace -c` chậm 47 lần, bpftrace dưới 2 lần; kho: một luồng 0/30, tám luồng 30/30, một lõi 7/200; `usleep` còn 2/30; nguyên tử từng phép thì TSan 0 cảnh báo mà hỏng 30/30; khóa và CAS 0/300.
- eBPF và bộ đếm phần cứng chạy trên máy ảo GitHub Actions; STM32F405 là QEMU, ATmega328P là simavr.
- Chưa kiểm: OpenOCD, SWD, JTAG, SWO, RTT, ESP32 trên mạch thật; `rr` (máy ảo không có bộ đếm), py-spy, delve, async-profiler chỉ mô tả; `runqlat`, `tcpconnect`, `execsnoop` chỉ nhắc tên.
- Bài học: thu nhỏ đầu vào mà chỉ so loại lỗi thì trượt sang lỗi khác; bisect không có mã thoát 125 kết tội commit đang làm dở; số ghi trong chú thích hình phải đọc lại từ hình (đã viết nhầm 60 triệu thay vì 44 triệu).

## Tiến độ C1.8 (phiên 29): XONG

- 152 KB, 11 chương (0–10) + Phụ lục A–D, 8 hình đều lấy từ nguồn có sẵn (blog V8 CC BY 3.0, blog Tokio MIT, tài liệu CPython PSF), không hình nào tự vẽ. 7 bài tập có lời giải, Checkpoint `dich_vu.py` (sáu tình trạng, chế độ bí mật). check.py 0 lỗi, 43 file dựng lại từ chữ giống hệt `vidu/`; `kiem.py` 18/18 đúng.
- Sửa hai điều sai của bản cũ: (1) "đa hình chậm 1,8 lần" là do so các kiểu khác nhau, đo lại có đối chứng thì chênh 1,5 lần ở đọc thuộc tính; (2) "GC làm CPU 100 %, p99 thấp" là do đo kiểu gửi xong mới gửi tiếp (coordinated omission), đo theo đồng hồ thì p99 tăng còn CPU thấp.
- Python 3.14.0–3.14.4 có bộ dọn rác kiểu mới, từ 3.14.5 quay lại kiểu cũ (*What's New in Python 3.15*).
- Chưa kiểm: Java, FreeRTOS, tokio, serverless chỉ mô tả; MicroPython chạy bản Linux, chưa thử trên chip.

## Thay hình tự vẽ ở C1 (phiên 28): XONG phần có hình khớp

- Thay 24/49 hình ở C1.1 (8/12), C1.2 (5/12), C1.3-Go (5/12), C1.3-Rust (6/13). Chú thích ghi tác giả, nguồn, giấy phép; các câu trong bài nhắc tới hình đã sửa theo. check.py 0 lỗi.
- Còn tự vẽ: 25 hình ở bốn leaf đó, và 21 hình ở C1.4–C1.7. Đã tìm mà không có hình khớp: struct có đệm, vtable, tên và object của Python, liên kết tĩnh/động, trục kiểu tĩnh/động. Chưa tìm riêng cho: tra thuộc tính, generator, wheel, channel, middleware. Hình số đo và hình Checkpoint thì giữ.
- ⚠️ Nháp `.draft-C1.1` … `.draft-C1.3-Rust` còn chú thích và hình cũ: **đừng ráp lại leaf từ nháp**, sửa thẳng file leaf.
- Nguồn dùng được: Wikimedia Commons (nhóm "C programming"), The Rust Programming Language (`src/img`, MIT/Apache), Rust blog, go.dev (CC BY 4.0), Tokio blog (MIT), tài liệu Python (PSF), bài báo Nature truy cập mở (CC BY 4.0).
- Bài học: Commons trả 429 với bản gốc; thông báo lỗi bảo dùng thumbnail cỡ chuẩn (960px, 500px), mỗi 45 giây một ảnh thì không bị từ chối. Xem kỹ hình trước khi dùng: `Nested call stack.png` ghi sai địa chỉ quay về nên bị loại.

## Tiến độ C1.7 (phiên 27): XONG

- 158 KB, 12 chương (0–11) + Phụ lục A–D, 7 hình (3 hình từ Wikimedia Commons có ghi tác giả và giấy phép, 4 hình tự vẽ bằng `hinh/ve.py`), 6 bài tập có lời giải, Checkpoint `bon_may` (một chương trình cho x86-64, ARM64, STM32F405, ATmega328P, linker script tự viết). check.py 0 lỗi. 47 file dựng lại **chỉ từ chữ trong bài** giống hệt `vidu/`; checkpoint chạy lại từ các file đó đạt hết.
- Chương trình tự viết để dạy cơ chế: `mini_make.py` (31 dòng), `mini_ld.py` (70 dòng, ghép được chương trình chạy thật).
- Số chính: LTO 206 xuống 30 ms; `-Os` chậm hơn `-O0` ở một việc (136 so với 115 µs) vì dùng lệnh `div`; firmware 632 byte; bốn phép phá mã đều bị `kiem.py` bắt.
- Dẫn chiếu: giữ số chương cũ; chỉ C1.10 đổi (§2.2 → §2.3).
- Chưa kiểm: board thật (chỉ mô phỏng); PlatformIO, ESP-IDF, STM32CubeIDE, Meson, Bazel, diffoscope, Docker chỉ mô tả; `Dockerfile` là mẫu.
- Bài học: QEMU nạp ELF thì đặt sẵn `.data` vào RAM và RAM toàn số 0, che lỗi linker script; phải nạp `.bin` và đổ rác vào RAM. `make -s` truyền cờ im lặng qua `MAKEFLAGS`, làm một bài kiểm "không dịch gì" luôn đạt. Đồng hồ WSL nhảy lùi làm `make` dựng sai. Trích output theo số dòng phải đọc lại khối đã ghép (lệch một dòng ở mục 6.2, 6.3).

## Tiến độ C1.6 (phiên 27): XONG

- 183 KB, 12 chương (0–11) + Phụ lục A–D, 9 hình (3 ảnh từ Wikimedia Commons có ghi tác giả và giấy phép, 6 hình tự vẽ bằng `hinh/ve.py`), 6 bài tập có lời giải, Checkpoint `don_hang` (dịch vụ đặt hàng, năm phụ thuộc, bộ tiêm lỗi). check.py 0 lỗi. 48 file dựng lại **chỉ từ chữ trong bài** giống hệt `vidu/`.
- Số chính: bão thử lại 500 khách, đỉnh 500 so với 72 yêu cầu mỗi nửa giây; cầu dao 500 xuống 9 lần chạm; cầu dao kẹt 101 so với 476 lần tốt; Checkpoint 25/25 ca, ba phép phá mã cho 5, 3 và 2 ca sai.
- Dẫn chiếu: C1.12 (§2.6 → §2.7, §10.3 → §10.2), C1.9 (§9.5 → §9.4), số liệu trích ở C1.8 và C1.13 đã sửa theo phép đo mới.
- Chưa kiểm: vi điều khiển chỉ mô phỏng; cỡ mã khi bật ngoại lệ C++ trên ARM chưa đo (thiếu thư viện, gói tải 463 MB), bài chỉ liệt kê hàm phải liên kết thêm; bảng `Wire`, HAL, ESP-IDF lấy từ mã nguồn của hãng, chưa chạy trên bo.
- Bài học: 22 ca xanh vẫn sót lỗi thật (câu trả lời rác từ cổng trả tiền bị coi là "hỏng hẳn" trong khi tiền đã trừ); lộ ra khi soát danh sách ca với danh sách kiểu hỏng (chậm, chết, nói không, trả rác). Sơ đồ có sẵn trên mạng phải khớp với mã trong bài, không khớp thì tự vẽ.

## Tiến độ C1.5 (phiên 27): XONG

- 203 KB, 13 chương (0–12) + Phụ lục A–D, 9 hình (3 hình từ Wikimedia Commons có ghi tác giả và giấy phép, 6 hình tự vẽ bằng `hinh/ve.py`), 7 bài tập có lời giải (6 bài có chương trình đã chạy, bài 1 làm trên giấy), Checkpoint `kho` viết bằng Rust, C, C++, Python. check.py 0 lỗi. 108 file dựng lại **chỉ từ chữ trong bài** giống hệt `vidu/`.
- Ngôn ngữ: C (bốn nền), C++, Python + mypy 2.5, TypeScript 7.1, Go 1.27, Rust 1.100. `source tools/env.sh` dựng lại công cụ.
- Số chính (`vidu/kho/cham.sh`, tám cách dùng sai bị chặn trước khi chạy): C 6, C++ 6, Python + mypy 5, Rust 8. Bốn bản viết ra file giống nhau từng byte.
- Dẫn chiếu: chỉ C1.13 đổi số mục (§10.3 → §12.6); hai câu ở C1.12 và một câu ở C1.13 trỏ tới ví dụ cũ đã sửa.
- Chưa kiểm: chân GPIO bằng kiểu C++ mới dịch và soi mã máy, chưa nạp bo; `clang-tidy` và `exhaustive` (Go) chỉ nhắc tới, chưa chạy.
- Bài học: một câu giải thích `qsort` nói "trên Uno thì đúng" trong khi output cho thấy sai, chỉ phát hiện khi đọc từng khối output cạnh lời văn; Commons tải chậm nên chạy nền sớm.

## Tiến độ C1.4 (phiên 27): XONG

- 200 KB, 11 chương (0–10) + Phụ lục A–D, 14 hình (9 hình từ Wikimedia Commons có ghi tác giả và giấy phép, 5 hình tự vẽ), 8 bài tập có lời giải đã chạy, Checkpoint hai phần. check.py 0 lỗi. Dẫn chiếu ở C1.7, C1.8, C1.9, C1.11, C2.2, C4.3, C6.6 đã đổi sang số mục mới; vài câu trích số liệu cũ đã sửa.
- Nền: Linux x86-64 và Windows chạy thật; STM32F405 trong QEMU; ATmega328P trong simavr. 58 file dựng lại **chỉ từ chữ trong bài** giống hệt bản đã chạy (`tools/dung_het.py`).
- Số chính: Uno, đo 142 byte ngăn xếp, cận trên 142; Cortex-M4 đo 200, cận trên 204.
- Chưa kiểm: chip thật (chỉ mô phỏng); cache dữ liệu và DMA của vi điều khiển lớn chỉ mô tả.
- Bài học: `open(p,'w').write(open(p).read()…)` làm rỗng file trước khi đọc (mất ba file nháp, dựng lại từ nhật ký phiên): đọc vào biến trước, rồi mới mở để ghi. Wikimedia trả 429 khi tải nhanh: tải chậm, dùng thumbnail cỡ chuẩn, không né. SVG trong suốt không đọc được ở giao diện tối: thêm nền trắng và ghi rõ trong chú thích.

## Tiến độ C1.3-Rust (phiên 26): XONG, commit 30daaf7

- 308 KB, 17 chương (0–16) + Phụ lục A–D, 13 hình, 5 bài tập có lời giải đã chạy, Checkpoint `rollupd` (cùng đề với bản Go). check.py 0 lỗi. Dẫn chiếu ở C1.4, C1.5, C1.6, C1.8, C1.9 đã đổi sang số mục mới; ba khẳng định cũ ở đó được sửa (giá của `dyn`, panic qua biên `extern "C"` giờ là abort, ảnh hưởng của GC tới đuôi).
- Nền: Rust 1.100.1 (Linux, Windows chạy thật; ARM64 bằng qemu; Cortex-M3 bằng qemu; Uno bằng simavr). `source tools/env.sh` dựng lại công cụ.
- Mọi file (127) dựng lại **chỉ từ chữ trong bài** bằng `tools/dung_het.py`: 0 file khác `vidu/`; 14 ví dụ cố ý sai không dịch, các file còn lại dịch được; test của `tram` (6), `rollupd` (7) và `nhung/chung` (4) đạt, fmt và clippy sạch, độ phủ 98,8 % và 100 %.
- Số chính: 64 kết nối, 10 sự kiện: Rust 275 623, Go 136 233, Python 16 965 và 7 451 request/giây; 1000 sự kiện, một kết nối: p50 0,156, 0,552, 0,509 ms.
- Chưa kiểm: Rust trên chip thật (chỉ mô phỏng); PyO3/maturin, criterion, perf, flamegraph, cargo-audit, cargo-deny, cargo-geiger (chỉ mô tả).
- Bài học: chạy lại output thì phải so lại số trong văn xuôi (manh.txt lệch 55 → 58 µs, chỉ phát hiện khi đọc lại); mọi lệnh có `$SCR` phải `export` trước, vì `$SCR` rỗng biến thành đường dẫn `/`; đề bài "hãy sửa lỗi" phải được dịch thử để chắc là nó lỗi thật (bản đầu dùng `max()` rồi `push(*x)` lại dịch được).
- Còn trong `%TEMP%` của Windows: `c13rs`, `c13rswin` (bộ Rust Windows), `c11env.bat`, `c11asm*`, `c11msvc`, `c12py` (rỗng).

## Tiến độ C1.3-Go (phiên 26): XONG, commit 861faa0

- 247 KB, 17 chương (0–16) + Phụ lục A–D, 12 hình, 5 bài tập có lời giải đã chạy, Checkpoint `rollupd`. check.py 0 lỗi. 4 dẫn chiếu ở C4.1 đổi sang số mục mới; liên kết hỏng `C1.3-Go-or-Rust.md` trong C1.0-INDEX đã sửa.
- Nền: Go 1.27.5 (Linux, Windows chạy thật, ARM64 bằng qemu), TinyGo 0.45.0 (Uno bằng simavr, Cortex-M3 bằng qemu; Pico, ESP32, STM32F401 chỉ dịch). `source tools/env.sh` dựng lại công cụ.
- `rollupd` dựng lại **chỉ từ chữ trong bài** (`tools/dung_tu_bai.py`) giống hệt bản đã test: `go vet` và `-race` sạch, độ phủ 93 % và 94 %.
- Số chính (`tools/do_rollupd.sh`, chạy lần lượt): một kết nối 1000 sự kiện Go 0,600 ms, Python 0,613 ms; 64 kết nối 81 620 so với 18 015 request/giây. JSON 1.27: 345 µs, bản cũ 553 µs, `json.loads` 243 µs.
- Chưa kiểm: `staticcheck`, `govulncheck` (lệnh tải và chạy `staticcheck@latest` bị chế độ tự động chặn, không làm lại cách khác; bài chỉ mô tả hai công cụ này); `Dockerfile` hai giai đoạn (bài ghi rõ là mẫu chưa chạy).
- Bài học: giải nén zip lớn vào ổ C bằng Python qua WSL mất 5 phút, bằng `tar.exe` của Windows mất hơn 1 phút; `if` phụ thuộc dữ liệu làm Go chậm 3,5 lần so với C, viết thành phép tính thì ngang; hồ sơ `goroutineleak` có thể bỏ sót khi giá trị gửi là biến của closure.
- Còn trong `%TEMP%` của Windows: thư mục rỗng `c13go`.

## Tiến độ C1.2 (phiên 26): XONG

- 251 KB, 18 chương (0–17) + Phụ lục A–I, 12 hình, 9 bài tập, Checkpoint `rollup` (24 test). check.py 0 lỗi. 55 dẫn chiếu ở 12 leaf khác đã đổi sang số mục mới; C1.4, C1.5, C1.8, C1.12 có vài câu sửa nội dung cho khớp.
- Nền: CPython 3.12.3 (Linux), 3.14.6 (Windows), 3.14.6 và bản không GIL 3.14t (Linux, tải bằng `uv`), PyPy 7.3.15, MicroPython 1.22.1. `source tools/env.sh` dựng lại; chạy lại tất cả trừ phép đo: `tools/chay_het.sh` (khoảng một phút); so sánh: `python3 tools/so_out.py CŨ MỚI`.
- Gói `rollup` dựng lại **chỉ từ chữ trong bài** (`tools/dung_tu_bai.py`) giống hệt `vidu/rollup` đã test: ruff sạch, `mypy --strict` sạch, 24 test đạt, độ phủ 97,05 %.
- Bài học: `ru_maxrss` của tiến trình con thừa hưởng từ tiến trình cha (`/bin/true` cũng báo 11 MB), phải đọc `VmHWM` từ bên trong; `st.binary()` của Hypothesis không tìm ra lỗi SLIP trong 100 lần, phải trộn byte đặc biệt; `uv venv` không ghim `--python` thì tự chọn bản mới nhất; đo thời gian Python Windows qua WSL dao động 39–60 ns nên không đăng.
- Còn trong `%TEMP%` của Windows: thư mục rỗng `c12py`.

## Tiến độ C1.1 (phiên 25–26): XONG, commit 9204a59

- 547 KB, 18 chương + Phụ lục A–I, 12 hình, 9 bài tập, Checkpoint chạy trên bốn nền. check.py 0 lỗi (249 tham chiếu). 195 lệnh ví dụ chạy lại hai lần liên tiếp, không lệnh nào lỗi; khác nhau chỉ ở địa chỉ và số đo. 156 file C lấy ngược ra từ bài: 149 dịch được, 7 file còn lại cố ý sai hoặc cần header của chip/MSVC. 106 dẫn chiếu ở 16 leaf khác đã đổi sang số mục mới.
- Bốn nền: gcc 13.3 (+ clang 18), MSVC 19.51 (`tools/msvc.sh`, `tools/msvc_lenh.sh`), STM32F405 trong `qemu-system-arm -M netduinoplus2` (`tools/cm4/`), ATmega328P trong simavr (`tools/avr_run.c`). `source tools/env.sh` dựng lại công cụ từ `tools/debs/`.
- Chạy lại tất cả: `python3 tools/tao_viec.py > viec.txt; bash chay_het.sh` (khoảng 35 giây, 5 việc cùng lúc); so với lần trước: `tools/so_out.py CŨ MỚI`.
- Công cụ chung mới trong `E2E-SYSTEM/.draft-tools/`: `prosenums.py` (số trong lời văn không có trong output của cùng chương), `doi_muc.py` (đổi số mục ở các leaf khác).
- Bài học: hai việc chạy cùng lúc không được dùng chung thư mục tạm (asm4.sh từng mất một khối vì vậy); khối trích theo số dòng (`{{out:…:A-B}}`) phải soát lại mép sau mỗi lần chạy lại; một file out/ có thể bị ghi đè bởi lệnh khác tên nên phải đối chiếu lời giải thích với khối.
- Còn trong `%TEMP%` của Windows do các công cụ này tạo: `c11env.bat`, `c11asm*`, `c11msvc`.

## Tiến độ C6.2 chung + riêng (phiên 24)

- Công cụ (trong `.draft-C6.2/tools/`): PlatformIO 6.2.0 trong venv ở scratchpad (`PLATFORMIO_CORE_DIR=$SCR/pio-core`, tắt telemetry); arm-none-eabi-gcc 13.2.1 (`apt download` + `dpkg -x` vào `$SCR/arm`); Renode 1.17.0 portable (sha256 4ba7c68b…5a5f, như C6.5) ở `$SCR/renode`. `tools/stm32/`: CMSIS ST v2.6.12 + CMSIS_6 v6.4.0, HAL/LL v1.8.6 (chỉ để trích), `khoi_dong.c`, `stm32f407.ld`, `in.h` (in qua USART2), `C62Lab.cs` (máy đo sườn chân + nguồn kích thích + dấu MARK ở 0x5FFF0000), `plat.repl` (timer và SysTick 16 MHz; nối lại PA0 vào EXTI), `build.sh`, `run.sh`. Runner `chay_stm32.sh` → `out/stm32/` (12 file). Tài liệu ARM DUI 0553B (Cortex-M4 Generic User Guide) ở `tools/docs/arm_dui0553.*`.
- Ví dụ STM32F4 đã chạy (`vidu_stm32/`): nhay_den, gpio_thanh_ghi, exti_nut (đếm 17/36/60/73/93 và 2/4/6/8/10, **giống hệt Uno**), tim2_ngat, systick_kiem, pwm_tim4, capture_tim2 (8000 nhịp = 2000 Hz), encoder_tim3 (−20 bước, như Uno), uu_tien (chen 792/4000, chờ 0 vs tối đa 200 µs), vung_gang (mất 634/100 000; sửa bằng PRIMASK: 0).
- **Renode 1.17.0 khác chip** (ghi vào bảng mô phỏng của C6.2): R1 SysTick chu kỳ = LOAD thay vì LOAD+1 (999,938 ms/1000 ngắt); R2 timer chu kỳ = ARR thay vì ARR+1 (TIM2 999 µs; PWM 799 nhịp); R3 `stm32f4.repl` thay đường PA0→EXTI0 bằng PA0→timer (EXTI không chạy; đã nối lại trong plat.repl); R4 OTYPER là tag, PUPDR không có tác dụng lên mức đọc; R5 tần số timer cố định trong repl (10 MHz), không theo RCC; R6 không có SYSCFG; R7 encoder: không quay vòng ở 0/ARR (Renode sập "Value cannot be larger than limit"), DIR luôn 0, kênh vào bỏ qua mức chân khi còn là đầu ra; R8 CPU 16 MIPS cố định, không đếm chu kỳ; R9 OCxPE là tag (không lưu, đọc ra 0: CCMR1 = 0x0060 thay vì 0x0068), CCRx mới có hiệu lực ngay; R10 ICxF chỉ lưu, không lọc; R11 PSC có hiệu lực ngay, không đợi sự kiện cập nhật (STM32_Timer.cs dòng 349). Macro `__LL_TIM_CALC_DEADTIME` trả về 0 (không dead-time) khi dead-time vượt khoảng mã hóa: kiểm bằng `tools/stm32/kiem_macro.sh` (dịch macro thật, đọc .rodata), khớp bản Python.
- ESP32: PlatformIO espressif32 9.0.0 = arduino-esp32 4.0.0 trên ESP-IDF v6.1.1; blink với `LED_BUILTIN` **không dịch được** cho `esp32dev` (board không định nghĩa LED_BUILTIN). Chạy QEMU của Espressif (esp-develop-9.2.2-20261109) **bị bộ kiểm quyền từ chối** ("Undermining Oversight") → ESP32 chỉ dịch thật, hành vi tính từ TRM, ghi rõ "chưa chạy". Không thử lại theo đường khác.
- ESP32 xong phần dịch: `chay_esp32.sh` → `out/esp32/` (6 ví dụ SUCCESS; "một sketch, ba board" trong `vidu_pio/`: uno 924 B, nucleo_f411re 9956 B, esp32dev FAILED `LED_BUILTIN`, sửa bằng `#ifndef` thì 259997 B; `nm` thấy ngắt IRAM 0x40080f7c vs flash 0x400d1ac0; objdump `loop()` thấy `memw` + `s32i` vào 0x3ff44008). Thử `memw`: gcc Xtensa mặc định chèn memw trước truy cập volatile (2 lệnh), `-mno-serialize-volatile` thì 0; `-Q --help=target` in sai trạng thái mặc định, đừng tin nó.
- Trích dẫn mới: `trich_moi.sh` → 30 file `out/trich/{st,esp,arm}_*.txt` (nguồn chép vào `tools/src_ngoai/{stm32duino,arduino-esp32,esp-idf,platformio}/`). Bỏ khung bit vỡ chữ của PDF, giữ dòng số bit + Reset. pdftotext mất dấu trừ ở bảng Absolute Maximum ESP32 (−0,3 V, −40 °C).
- Đã viết vào `doc/01-dau.md`: mở đầu (câu hỏi chung, 3 chip, "Cách đọc" chung → AVR → STM32F4 → ESP32 → so sánh), §0.2 ba chip (nguồn: board JSON PlatformIO, CMSIS, DS ESP32), §0.3 Arduino IDE cho 3 board (boards.txt, URL gói, cách nạp: bootloader/ST-LINK SWD/ROM + GPIO0), §0.4 Renode + ESP32 chưa chạy, §0.5–0.6 tổng quát hóa, §0.7 thanh ghi 32 bit, §0.8 lớp phần mềm (digitalWrite 3 chip, loopTask), §0.9 bộ công cụ + "một sketch ba board" + bảng phân vùng + đổi phiên bản ledcWrite 2^r, §1.7 thêm cột STM32F4, §1.8 mô hình 8 câu hỏi, §1.9 STM32F4 GPIO, §1.10 ESP32 IO_MUX/ma trận/memw, §1.11 bảng so sánh.
- Đã viết thêm (phiên 24, sau lần nén ngữ cảnh): §4.11 TIMx STM32F4 + §4.12 TIMG ESP32 + §4.13 so sánh; §5.6 thêm STM32F4 vào pwm_ba_chip, §5.7 PWM TIM4 + dead-time (macro LL kiểm bằng tools/stm32/kiem_macro.sh: DT > 6 µs ở 168 MHz → macro trả 0, im lặng), §5.8 LEDC (công thức TRM 28.2), §5.9 so sánh; §6.8 capture TIM2 32 bit + IC1F/IC1PSC + PWM input mode, §6.9 MCPWM capture (ví dụ mới mcpwm_chup.cpp, dịch OK), §6.10 so sánh; §7.5 encoder TIM3 + R7 tái hiện có chủ ý (out/stm32/encoder_tu0.txt: "Value cannot be larger than limit"), §7.6 PCNT + vidu/pcnt_mo_phong.py (mô hình luật đếm + 2 đối chứng âm), §7.7 so sánh; §8.9 EXTI/SYSCFG/NVIC/bảng vector/__DSB, §8.10 ma trận ngắt + mức ngắt + IRAM (phát hiện: arduino-esp32 4.0.0 KHÔNG bật CONFIG_ARDUINO_ISR_IRAM → dịch vụ ngắt GPIO không IRAM-safe, __onPinInterrupt ở flash 0x400f3340, gpio_intr_service ở IRAM 0x40081094), §8.11 so sánh. Renode R9 OCxPE tag, R10 ICxF không lọc, R11 PSC hiệu lực ngay; cần thêm R12 không mô hình bộ đệm ghi vào §13.0. Sau đó (cùng phiên): §10.5–10.6 ưu tiên (PRIGROUP, tail-chain, BASEPRI; mô hình uu_tien_mo_hinh.py khớp Renode 804/792, 20,3 = 20,3 µs), §11.6–11.8 vùng găng (PRIMASK; spinlock ESP32), Bài 15–21, §13.0 bảng R1–R12 (R12 tái hiện: xóa cờ EXTI ở cuối hàm ngắt vẫn đếm 17/36/60/73/93 vì Renode không có bộ đệm ghi), Phụ lục A–F, tóm tắt 15 điều; assemble + check.py 0 lỗi; commit 38b7394.
## Góp ý của người dùng 2026-12-15

- C6.2 hiện bám quá sát Arduino Uno / ATmega328P. Khóa PHY3625 chỉ là **ví dụ về độ sâu tối thiểu**, không phải phạm vi. Ngoài ATmega328P còn ESP32, STM32, …; ngoài Arduino IDE còn PlatformIO, …
- Yêu cầu: kiến thức phải có **cả cái chung và cái riêng**.
- Cách tôi áp dụng (tự quyết, ghi ở "Quyết định 2026-12-15"): mỗi chủ đề mở bằng mô hình chung (mọi vi điều khiển đều có gì, bảng so sánh nhiều chip), rồi đi tới từng thanh ghi của ba chip: ATmega328P (AVR 8 bit, Uno), STM32F4 (ARM Cortex-M, phổ biến nhất trong công nghiệp; ghi chỗ khác của STM32F1), ESP32 (Xtensa hai lõi, người dùng có DevKit). Bộ công cụ: Arduino IDE/arduino-cli, PlatformIO, SDK của hãng (ESP-IDF, STM32Cube HAL/LL, CMSIS), thanh ghi trần với gcc + make.

## Quyết định 2026-12-15

- Bộ chip "cái riêng" của C6: ATmega328P + STM32F4 (chọn F4 vì kiểu GPIO MODER/OTYPER/OSPEEDR/PUPDR/AFR dùng chung cho F0/F3/F4/F7/G0/G4/L4/H7; F1 khác thì ghi chú) + ESP32 (bản gốc, như DevKit của người dùng; ghi chú ESP32-S3/C3 khi khác). Chip khác (RP2040, nRF52, PIC) chỉ xuất hiện trong bảng so sánh nếu có tài liệu tải được. Đổi lại: chọn chip khác thì thay các mục "trên STM32"/"trên ESP32".
- Chạy thử: AVR trên simavr (như cũ); STM32F4 trên Renode (`stm32f4_discovery`, STM32F407); ESP32 trên chip thật nếu người dùng cắm DevKit, hoặc trình mô phỏng QEMU của Espressif nếu chạy được; không chạy được thì ghi rõ "chưa chạy trong tài liệu này" và không bịa output.
- Tài liệu ST bị chặn tải tự động: dùng repo GitHub chính thức của ST (CMSIS device header, mã HAL) để trích tên và vị trí bit; nếu người dùng tải RM/datasheet bằng tay thì trích từ đó.
- Quy tắc chung + riêng áp dụng cho mọi nhánh (ví dụ C4: Linux, Windows, RTOS; C5: nhiều hệ điều hành và thư viện).

## Góp ý của người dùng 2026-12-14

- Phong cách dễ hiểu của 3 leaf mẫu là đúng hướng, **áp dụng cho mọi file khác**.
- C2.1, C4.6: tạm chưa có ý kiến về nội dung.
- C6.2: viết tốt nhưng **chưa đủ độ chuyên môn**. Mọi file phải kỹ **ít nhất** bằng slide PHY3625 (`/mnt/d/Projects/EEI-HUS/PHY3625`, nói kỹ tới từng thanh ghi), có thể hơn. (Đã làm cho C6.2 ở phiên 23.)
- Người dùng không đọc được bản cũ nên không biết bản mới có làm mất kiến thức quan trọng không: nếu mất thì bổ sung lại, giảng giải dễ hiểu hơn.

## Quyết định 2026-12-09 (người dùng)

Người dùng đọc C1–C6 và nhận xét: mọi file **quá khó đọc**, đi từ cơ bản lên rất nhanh rồi gần như chỉ còn kiến thức chuyên sâu; code và các lần chạy thử không giúp áp dụng, đọc không hiểu ("chỉ AI đọc hiểu"). Kiến thức sâu vẫn là mục đích, nhưng **không được bỏ qua khái niệm nền**; đoạn code hay lần chạy nào không làm người đọc hiểu thêm (chỉ để AI tự kiểm) thì **không ghi**. Độ dài không giới hạn. Áp dụng cho **mọi leaf đã viết (cả C1) và mọi leaf sau này**.

- Người đọc mục tiêu: **chưa biết lập trình** (chỉ biết dùng máy tính). Mọi khái niệm giải thích từ số 0.
- Code: thân bài chỉ giữ ví dụ **người đọc tự chạy lại được**, càng ít code càng tốt (ưu tiên lời và hình vẽ); thí nghiệm sâu dời xuống cuối, và chỉ giữ những cái giúp hiểu bản chất.
- Làm **3 leaf mẫu khác loại** trước (C2.1 lập trình, C4.6 hệ điều hành, C6.2 nhúng), người dùng duyệt rồi mới làm hàng loạt.
- Bỏ: dự đoán và chấm điểm, khảo sát môi trường, đối chứng âm, lần chạy hỏng, bảng công cụ nội bộ, dẫn chiếu kiểu "C4.1 §8.6" thay cho lời giải thích. Giữ: output nào hiện ra phải là output thật; khẳng định phải có nguồn.
- Thuật ngữ: giữ tên tiếng Anh, lần đầu xuất hiện thì giải thích bằng tiếng Việt.
- Quy tắc cũ "C1 là của người dùng, không đụng" **bị bỏ cho việc viết lại này** (người dùng xác nhận gồm cả C1). `90-PROJECTS/`, `99-TAI-LIEU-CHUNG/` vẫn không đụng.
<!-- /NEXT -->

## Completed

| Nhánh | Kết quả | Kiểm chứng cuối (trước khi xóa nháp) |
|---|---|---|
| C1 | ✅ trước 2026-09-24 (người dùng viết; trừ C1.0-INDEX.md) | — |
| C2 (C2.1–C2.13) | ✅ 2026-09-26 | doccheck 13/13, 0 lỗi |
| C3 (C3.1–C3.14) | ✅ 2026-10-09 | doccheck 14/14; blockcheck 2.834 dòng (C3.7–C3.14), 0 lệch |
| C4 (C4.1–C4.13) | ✅ 2026-11-10 | doccheck 13/13; 611 khối ✅, 7.838 dòng, 0 lệch; 361 dẫn chiếu, 0 sai |
| C5 (C5.1–C5.16) | ✅ 2026-11-27; review lần 2: 2026-12-01 | doccheck 16/16; 428 khối ✅, 7.491 dòng, 0 lệch (2026-11-27); review lần 2: mục "Last verification" |
| C6 (C6.1–C6.16) | ✅ 2026-12-01 | 16/16 leaf ghép lại trùng từng byte; doccheck 16/16, 0/0; 476 khối ✅, 6.414 dòng, 0 lệch; 431 dẫn chiếu, 0 sai; CRLF 16/16; keyscan 74 file, 0 hit |

**Phần phải có phần cứng thật vẫn BLOCKED** (ghi ở B.4 và Checkpoint của từng leaf): C5.16 (thiết bị công nghiệp thật), C6.9 (đo dòng), C6.10 (cắt điện trên bo), C6.11 (probe thật), C6.13 (khóa debug, fuse), C6.14 (dữ liệu thiết bị thật, năng lượng), C6.15 (tranh chấp bus DMA, thời gian trên chip), C6.16 (PLC thật).

## Quy ước viết leaf (mọi nhánh) — phong cách đã duyệt 2026-12-14

Mẫu chuẩn: C2.1 (a8afea8), C4.6 (2f0e4b5), C6.2 (6aaa292).

- Mở đầu `# Cx.y · <tên> — \`Lv\``, khối trích dẫn: "Tài liệu này trả lời một câu hỏi", "Bạn cần biết trước" (thường: không cần biết lập trình), "Đọc xong, bạn sẽ" (gạch đầu dòng), "Cách đọc"; `## Mục lục`; §0 chuẩn bị (ký hiệu, công cụ, cách đọc code, từ dùng suốt tài liệu); thân bài đi từ khái niệm nền lên; `## N. Thí nghiệm đi sâu` ở cuối; bài tập có lời giải trong `<details>`; Checkpoint; Phụ lục (bảng tra, triệu chứng → nguyên nhân, danh sách kiểm, từ điển Anh – Việt, đọc thêm, …); "Tóm tắt"; chân trang môi trường.
- Mục có thể chạy lại ghi "(tự chạy)", mục sâu hơn ghi "(đi sâu)". Mỗi khái niệm giải thích từ số 0; thuật ngữ tiếng Anh giải thích bằng tiếng Việt lần đầu.
- **Cái chung và cái riêng** (2026-12-15): mỗi chủ đề có mô hình chung không phụ thuộc hãng (kèm bảng so sánh), rồi chi tiết tới từng thanh ghi/trường của nhiều nền thật (C6: ATmega328P, STM32F4, ESP32) và nhiều bộ công cụ (Arduino IDE, PlatformIO, SDK của hãng). Không viết leaf chỉ về một board.
- **Độ sâu tối thiểu**: bằng slide PHY3625 (từng thanh ghi, từng bit, bảng chế độ, quy trình từng bước, công thức kèm ví dụ số). Với nhánh không phải nhúng: mức tương đương (từng bước của thuật toán, từng trường của cấu trúc dữ liệu, từng system call, từng trường của gói tin), kèm ví dụ số cụ thể.
- Khi viết lại một leaf: so với bản cũ (`git show aa20a83:<file>`), không làm mất kiến thức quan trọng; viết lại bằng lời dễ hiểu.
- Output hiện ra phải là output thật (ghép bằng `assemble.py` từ `out/`); khẳng định về chuẩn, chip hay phần mềm phải có nguồn (đoạn trích datasheet hay mã nguồn); số suy ra phải tính lại; mô phỏng khác chip ở đâu phải ghi rõ chip làm gì.
- Tiếng Việt, code và identifier tiếng Anh; leaf dùng CRLF. Nháp ở `<nhánh>/.draft-Cx.y/`, không commit; chỉ xóa khi người dùng cho phép.
- Repo public: che MAC, hostname, SSID, tên VPN; không đăng lời giải `.hdl` của nand2tetris; không bao giờ commit hay in khóa.

## Bộ công cụ (dựng lại trong `<nhánh>/.draft-tools/`)

- `assemble.py`: ghép `doc/NN-*.md`, `{{out:FILE[:A-B|:/RE/][:cut=N]}}`, `{{src:…}}`, `<!--TOC-->`; mỗi chỉ thị một dòng riêng, không thụt lề; regex không chứa `:` (dùng `\x3a`); chèn `…` giữa các dòng không liền nhau; ghi CRLF.
- `doccheck.py` (tiêu đề, mục lục, anchor, § trong leaf, bảng, hàng rào, chân trang, CRLF); `blockcheck.py` (mỗi dòng khối ✅ nằm đúng thứ tự trong một file `out/`); `errscan.py` (traceback, từ báo lỗi, giá trị rỗng); `prosenums.py` (số trong văn xuôi không có trong `out/`, **loại trừ** file tự viết như grades/predictions/README).
- Kiểm dẫn chiếu: `Cx.y §N` phải tồn tại, kể cả mọi § trong chuỗi ("§2, §3 và §7"), và **nội dung** của mục đích phải đúng.
- Review một nhánh, kể cả khi nháp đã xóa: (1) số trong văn xuôi không có trong khối ✅ của **chính leaf đó** (khớp cả con số, không khớp chuỗi con), rồi đối chiếu với chuẩn; (2) tính lại mọi phép tính; (3) số ở mở đầu và tổng kết phải có trong thân bài; (4) so RFC với https://www.rfc-editor.org/rfc-index.txt ("Obsoleted by"); (5) đếm từng mục nhỏ của roadmap; (6) leaf viết sau có mâu thuẫn với leaf cũ không.

## Môi trường

- [i7] i7-13650HX lai P/E, WSL2 (Linux 6.18, `CONFIG_HZ=250`), không root, không PMU; máy dùng chung với người dùng (game, hmi-scada `iedsim`/`hmikit`): in tải máy cạnh số đo, không đụng vào tiến trình của họ. GPU RTX 4060, `ncu` bị chặn.
- Không sudo: `apt download <gói>` + `dpkg -x` vào scratchpad; scratchpad mất giữa các phiên nên giữ `setup_env.sh` trong nháp. Việc nặng: `systemd-run --user --scope -q -p TasksMax=400 -p MemoryMax=3G -p MemorySwapMax=0 …`.
- **Máy ảo WSL có thể đóng băng** khi laptop ngủ (phiên 21: ~40 phút; C5.14: 68 phút): phép thử theo giờ phải in thời điểm thật, so hai đồng hồ, và tự đánh dấu khi bị trễ (C5.9 §5.3).
- **Đồng hồ WSL**: `CLOCK_MONOTONIC` (bộ hẹn giờ của kernel, netem, `sleep`, asyncio) lệch −1,3 % tới +10 % và thay đổi; `CLOCK_REALTIME` bị kéo lùi ~1,3 s mỗi ~32 s. Đo bằng `CLOCK_MONOTONIC_RAW`.
- Phòng lab mạng không root: `unshare --user --map-root-user --net --mount --pid --fork`, tmpfs trên `/run`; tcpdump cần `-Z root --immediate-mode -B 65536` (đọc dòng `dropped`), ghi pcap vào tmpfs; GSO làm sai kích thước khung; `nstat` cần `NSTAT_HISTORY` riêng; `fwd` là từ khóa nft. Không sửa script đang chạy.
- Root, ARM và x86 thật: runner GitHub qua repo private `NgTienDuy/c3-arm-lab` (chỉ cho phép đo; commit bằng địa chỉ noreply). CPU và đám mây đổi giữa các lượt: in `lscpu`. Mã nguồn kernel: `gh api -H "Accept: application/vnd.github.raw" repos/torvalds/linux/contents/PATH?ref=v6.18`.
- Tài liệu hãng: TI, Espressif, Adafruit, NXP và onlinedocs.microchip.com tải được; ST, Nordic, SiLabs, u-blox và www.microchip.com chặn tải tự động: **không vượt rào** (kể cả đổi User-Agent). `pdftotext` làm mất dấu trừ trong PDF của Espressif. TRM Cortex-M3 (ARM DDI 0337I) có bản sao ở web.eecs.umich.edu.
- Bộ kiểm quyền từng từ chối biên dịch hoặc chạy mã tải về (LittleFS, libiec61850, lib60870-C, bộ công cụ Go), nhưng FreeRTOS V11 tự build thì chạy được. Bị từ chối thì báo người dùng, không tìm đường khác.

**Bẫy của trình mô phỏng (chi tiết ở §0.5 của các leaf C6):**

- **QEMU 8.2.2**: `-icount` + `sleep=off` thì không dùng `wfi` khi đo thời gian, và luôn chạy với `timeout -k 5 N`. `lm3s6965evb`: nuốt lỗi bus, có 8 bit ưu tiên, ADC sai nhiều chỗ → đối chứng bằng `mps2-an385`. `mps2-an505`: `__sg_start/__sg_end` phải nằm ngoài `.gnu.sgstubs`. Single-step mặc định tắt ngắt và timer.
- **Renode 1.17**: stdin là FIFO mở đọc/ghi (với `/dev/null`, RAM tăng ~45 MiB/s); đếm trong `logFile`, không trên console; trả mã 0 cả khi script lỗi; `macro reset` phải đặt lại `VectorTableOffset`; `TEIE`/`PL` của DMA chỉ là tag; không có DMAMUX và ITM.
- **simavr 1.6**: thời gian vào ngắt, PWM, TWI/SPI/USART, ADC, SLEEP, WDIE và EEPE khác datasheet (bảng lỗi ở C6.1–C6.4 và C6.9). **ngspice**: phần tử T tạo gai số học, hãy đọc ở đoạn phẳng. **sigrok 0.5.3**: decoder `i2c` và `can` có chỗ sai, hãy đối chiếu với sườn thô.

## Known problems

- Git: Windows dùng `autocrlf=true`, WSL thì không → mọi file hiện "modified". Dùng `git -c core.autocrlf=true status` và `… add <file>`; chỉ commit file mình viết.
- C1, `90-PROJECTS/`, `99-TAI-LIEU-CHUNG/` là của người dùng: không đụng.
- `pkill -f <mẫu>` có thể giết chính shell: tìm theo PID. TSan cần `setarch $(uname -m) -R`. Chương trình cố ý sập phải gọi `prctl(PR_SET_DUMPABLE, 0)`.

## Việc chờ người dùng quyết

- **Đo trao đổi khóa hậu lượng tử** (C5.9 §2.3 đang ghi "tính, không đo"): cần cho phép tải bộ công cụ Go chính thức (có kiểm SHA-256) và chạy chương trình đo tự viết; phiên 21 bị bộ kiểm quyền từ chối.
- **Biên dịch mã tải về**: LittleFS v2.11.3 (C4.4 §10 đang dùng mô hình), libiec61850 v1.6.2.1 và lib60870-C v2.4.1 (C5.16 §4.4 chưa đo MMS).
- **Chạy CI của C6.12 trên GitHub**: đã chạy cục bộ 11/11 lượt, chưa chạy trên GitHub.
- Báo lỗi cho dự án QEMU: khóa GPIOLOCK của `pl061.c` (C6.1 §10.2), và `wfi` với `sleep=off` (C6.15 B.4). Chưa gửi.
- Thư mục `%LOCALAPPDATA%\Temp\wsl-crashes` của Windows có ~5,7 GiB crash dump (ngoài dự án, không tự xóa).

## Blockers

- Không có thiết bị nào nối vào máy (có ESP32 DevKit và Arduino Uno), không có PLC hay bộ điều khiển dự phòng. Mở khóa: nối thiết bị qua USB (`usbipd` cho WSL).

## Last verification

- **2026-12-01, C5, review lần 2** (nháp đã xóa từ 2026-11-27, nên không chạy lại được blockcheck cho khối cũ): doccheck 16/16, 0 lỗi; mọi dẫn chiếu `Cx.y §N`, kể cả trong chuỗi, 0 sai (đối chứng âm bắt được); 51 phép tính trong văn xuôi đều đúng; 107 RFC có thật, và 6 RFC đã bị thay thế được kiểm từng chỗ; 718 đoạn có số không nằm trong khối ✅ của leaf đã được đọc hết, nhưng **chỉ những chỗ nghi ngờ mới được tra nguồn gốc**; mọi sub-leaf của roadmap đều có mục riêng; số trong phần mở đầu và tổng kết khớp thân bài. **Không đọc lại từng câu của cả nhánh**: đã đọc tổng kết của C5.1–C5.8 và C5.10–C5.16 (của C5.9 khi sửa), khoảng một phần ba C5.1, và một số mục chọn lọc của C5.3–C5.5, C5.8, C5.9, C5.13, C5.16. Đã sửa 11 leaf: C5.1–C5.7 và C5.9–C5.12 (gồm C5.9 thêm §2.3 về trao đổi khóa lai, và thí nghiệm mới về OCSP stapling ở §5.3: 5 khối ✅ mới, 40 dòng, 0 lệch, đối chứng âm bắt được; 7 dự đoán: 2 ✓, 2 ½, 3 không kiểm được).
- **2026-12-01, C6** (trước khi xóa nháp): kết quả ở bảng trên; đối chứng âm của blockcheck và keyscan đều bắt được; mọi mô phỏng của C6.16 chạy lại cho kết quả giống hệt.
