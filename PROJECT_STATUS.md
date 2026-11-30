# Project Status — Huong-Dan / E2E-SYSTEM

**State:** C1–C5 hoàn tất. C6 · Embedded Systems & Firmware đang làm: **C6.1–C6.13 xong** (C6.5–C6.13: 2026-11-30, commit cục bộ, **chưa push**); C6.14–C6.16 còn là file khung.
**Updated:** 2026-11-30 (phiên 20)
**Last session:** claude-code (Opus 5.5), 2026-11-30 (phiên 20): viết **C6.5–C6.13** và sửa dẫn chiếu ở C6.5/C6.7/C6.8 (xem `git log`). Sự cố: Renode không có trần bộ nhớ, `stdin` ở cuối file → OOM toàn máy lúc 02:46Z; chỉ Renode bị giết. Đã tìm ra nguyên nhân, mọi lần chạy giờ có trần.

## NEXT ACTION

Viết **C6.14 · Inference trên thiết bị** (`.draft-C6.14/`, chưa tạo). Mười hai mục theo roadmap, Checkpoint là §13: **mô hình phát hiện bất thường trên MCU trong ngân sách RAM cho trước (ví dụ arena < 128 KB), đo latency p99 và năng lượng mỗi lần inference, và chứng minh độ chính xác trên eval set thu từ thiết bị thật** (phần cuối BLOCKED vì không có thiết bị: phải nói rõ, không thay bằng dữ liệu công khai rồi gọi là đạt). Trước khi lập kế hoạch: kiểm công cụ có sẵn (Python/numpy, TFLite Micro lấy được hay không, QEMU/Renode Cortex-M4/M33/M55), các lời hứa của leaf trước về C6.14 (giao diện có kiểm giới hạn giữa phần phức tạp và MCU an toàn: C6.8 §5), rồi ghi dự đoán trước mỗi lần chạy (`date -u`).
Sau đó: C6.15 (watchdog nhiều tầng, gồm chạy `stream_watchdog()` của C6.5 §8.5; WCET; độ trễ thức dậy C6.9 §2; đầu ra an toàn lúc bật nguồn C6.8 §6.1; jitter khi xóa flash C6.6 §1), C6.16 (PLC/DCS, mô hình thứ tư bên cạnh ba mô hình của C6.8), rồi **review toàn nhánh C6** (ghép lại từng leaf, chạy mọi bộ kiểm kèm đối chứng âm, soát nội dung dẫn chiếu kể cả C6.1–C6.4, số liệu nhất quán giữa các leaf, lời hứa đã thực hiện; chỉ xóa bản nháp khi người dùng đồng ý). **Hỏi trước khi push**; cần người dùng quyết định thêm: chạy CI của C6.12 trên GitHub.
<!-- /NEXT -->

## Completed

| Nhánh | Kết quả | Kiểm chứng |
|---|---|---|
| C1 | ✅ trước 2026-09-24 (người dùng viết; trừ C1.0-INDEX.md) | — |
| C2 (C2.1–C2.13) | ✅ 2026-09-26 | mọi output chạy thật; doccheck 13/13 file 0 lỗi |
| C3 (C3.1–C3.14) | ✅ 2026-10-09 | doccheck 14/14 file 0/0; blockcheck C3.7–C3.14: 2.834 dòng, 0 lệch, trước khi xóa nháp |
| C4 (C4.1–C4.13) | ✅ 2026-11-10 | doccheck 13/13 leaf 0/0; blockcheck 611 khối ✅, 7.838 dòng, 0 lệch; 361 dẫn chiếu `C4.N §X`, 0 sai; trước khi xóa nháp |
| C5 (C5.1–C5.16) | ✅ 2026-11-27 | doccheck 16/16 leaf 0/0; blockcheck 428 khối ✅, 7.491 dòng, 0 lệch; 342 dẫn chiếu, 0 sai, chủ đề đích khớp (đối chứng âm 2/2); CRLF 16/16; 473 dự đoán chấm nghiêm: 292 ✓ 141 ½ 40 ✗; trước khi xóa nháp |
| C6.1 | ✅ 2026-11-28 | doccheck 0/0; blockcheck 83 khối ✅, 1.330 dòng, 0 lệch (đối chứng âm bắt được); xrefcheck 31 dẫn chiếu, 0 sai; errscan 12 điểm, đều là nội dung hợp lệ |
| C6.2 | ✅ 2026-11-28 | doccheck 0/0; blockcheck 69 khối ✅, 999 dòng, 0 lệch (đối chứng âm bắt được); xrefcheck 33 dẫn chiếu, 0 sai, chủ đề khớp; errscan 17 điểm, đều là nội dung hợp lệ (đối chứng âm 17→18); prosenums 35 số suy ra, đã soát; CRLF |
| C6.3 | ✅ 2026-11-28 | doccheck 0/0; blockcheck 38 khối ✅, 855 dòng, 0 lệch (đối chứng âm bắt được); xrefcheck 34 dẫn chiếu, 0 sai, chủ đề khớp; errscan 57 điểm, đều là chữ trong đặc tả CAN và output cố ý (đối chứng âm bắt được); prosenums 42 số không nguyên văn, đã soát từng số (năm, phép tính dẫn xuất, số của leaf khác) |
| C6.4 | ✅ 2026-11-29 | doccheck 0/0; blockcheck 68 khối ✅, 989 dòng, 0 lệch (đối chứng âm: một chữ số sửa bị bắt); xrefcheck 21 dẫn chiếu, 0 sai, chủ đề khớp; errscan 53 điểm, đều là chữ "error" của đại lượng đo và `inf` cố ý (σ = 0); prosenums 22 số không nguyên văn, đã soát (năm, phép tính dẫn xuất, số của lần chạy superseded); CRLF 2040/2040 |
| C6.5 | ✅ 2026-11-30 | doccheck 0/0; blockcheck 39 khối ✅, 639 dòng, 0 lệch (đối chứng âm bắt được); xrefcheck 33 dẫn chiếu, 0 sai; prosenums 20 số không nguyên văn, đã soát; errscan 30 điểm, đều là nội dung hợp lệ; 25 dự đoán (✓8 ½9 ✗4, 4 không chấm); CRLF 1510/1510 |
| C6.6 | ✅ 2026-11-30 | doccheck 0/0; blockcheck 21 khối ✅, 171 dòng, 0 lệch (đối chứng âm bắt được); xrefcheck 25 dẫn chiếu, 0 sai (`C6.10 §9` trỏ vào file khung: §9 của C6.10 phải là quản lý phiên bản); prosenums 27 số không nguyên văn, đã soát (một số đếm sai đã sửa); errscan 14 điểm, đều hợp lệ; 16 dự đoán (✓7 ½8 ✗1); CRLF 889/889 |
| C6.7 | ✅ 2026-11-30 | doccheck 0/0; blockcheck 13 khối ✅, 151 dòng, 0 lệch (đối chứng âm bắt được); xrefcheck 44 dẫn chiếu, 0 sai; prosenums 41 số không nguyên văn (số của C4.10, làm tròn, năm), đã soát; errscan 2 điểm hợp lệ; 14 dự đoán (✓6 ½5 ✗2, 1 không chấm); CRLF 750/750 |
| C6.8 | ✅ 2026-11-30 | doccheck 0/0; blockcheck 6 khối ✅, 68 dòng, 0 lệch (đối chứng âm bắt được); xrefcheck 22 dẫn chiếu, 0 sai; prosenums 32 số không nguyên văn, đã soát; errscan 0; 5 dự đoán (✓2 ½2 ✗1); CRLF 473/473 |
| C6.9 | ✅ 2026-11-30 | doccheck 0/0; blockcheck 17 khối ✅, 154 dòng, 0 lệch (đối chứng âm bắt được); xrefcheck 12 dẫn chiếu, 0 sai, **chủ đề đã soát** (tìm ra 4 dẫn chiếu sai ở C6.5/C6.7/C6.8/C6.9, đã sửa); prosenums 12 số không nguyên văn, đã soát; errscan 0; 3 dự đoán (✓2 ½1); CRLF 675/675; đo dòng thật BLOCKED |
| C6.10 | ✅ 2026-11-30 | doccheck 0/0; blockcheck 18 khối ✅, 203 dòng, 0 lệch (đối chứng âm bắt được); xrefcheck 12 dẫn chiếu, 0 sai, **nội dung đã soát** (VTOR là C6.1 §5.6, không phải §6: đã sửa); prosenums 23 số không nguyên văn lúc soát, đã soát; errscan 1 (dòng trong trích dẫn MCUboot, không phải lỗi); 12 dự đoán (✓7 ½2 ✗1, 2 không chấm); CRLF 883/883; **0 vi phạm** qua 1200 trường hợp cắt một lần, 4000 lượt cắt hai lần (2966 có đủ hai lần cắt), 160 trạng thái rách; **7/7 lỗi cài sẵn bị bắt**; cắt điện trên bo thật BLOCKED |
| C6.11 | ✅ 2026-11-30 | doccheck 0/0; blockcheck 23 khối ✅, 215 dòng, 0 lệch (đối chứng âm bắt được); xrefcheck 13 dẫn chiếu, 0 sai, đã soát; prosenums 4 số không nguyên văn, đã soát; errscan 1 (chữ "error" trong bảng chấm, không phải lỗi); 12 dự đoán (✓7 ½5); CRLF 876/876; race chỉ có ở tốc độ đầy đủ, tìm bằng trace SWO: 381/381 trong cửa sổ, 0/9619 ngoài; ép ngắt 1000/1000 và 0/1000; phần cứng thật BLOCKED |
| C6.12 | ✅ 2026-11-30 | doccheck 0/0; blockcheck 10 khối ✅, 99 dòng, 0 lệch (đối chứng âm bắt được); xrefcheck 18 dẫn chiếu, 0 sai; prosenums 26 số không nguyên văn, đã soát; errscan 3 (lỗi cài sẵn trong output CI, đúng như dự định); 9 dự đoán (✓2 ½7); CRLF 731/731; độ phủ toàn firmware 77,9 % (`core/` 95,9 %); mutation 252/275, 23 mutant tương đương đã rà soát; log PC và Cortex-M0+ giống hệt (189 dòng); CI cục bộ 11/11 lượt đúng bước và đúng thông báo; **chạy trên GitHub BLOCKED, chờ người dùng cho phép push**; phần cứng thật BLOCKED |
| C6.13 | ✅ 2026-11-30 | doccheck 0/0; blockcheck 16 khối ✅, 116 dòng, 0 lệch (đối chứng âm bắt được); xrefcheck 11 dẫn chiếu, 0 sai; prosenums 12 số không nguyên văn, đã soát; errscan 4 (kết quả tấn công dự kiến và một nhãn disassembly); **keyscan 0 hit trong 40 file** (có đối chứng dương); 10 dự đoán (✓5 ½4 ✗1); CRLF 750/750; 8 loại ảnh xấu bị từ chối; glitch: gia cố 0/289 lỗi thoáng qua nhưng 3/68 lỗi bền vẫn thắng; **khóa debug và fuse thật BLOCKED: checkpoint chưa hoàn tất** |

## Quy ước viết leaf (giữ cho mọi nhánh)

- Ghi đè hoàn toàn file khung (bỏ front-matter YAML); không sửa `Cx.0-INDEX.md`. Mở đầu `# Cx.y · <tên> — \`Lv\``, khối `> Mục tiêu của tài liệu`
  + tiên quyết + điều kiện hoàn thành, `## Mục lục`. §0 (nguyên tắc, bộ công cụ, môi trường kiểm chứng, ký hiệu ✅ 🔬 ⚠️, những lần dụng cụ làm sai phép đo);
  mỗi sub-leaf của roadmap một mục; Checkpoint có lời giải + Tự chấm + Mở rộng; Phụ lục A–D; "Tổng kết: mười điều"; chân trang `*Môi trường đo: …*`.
- Mọi ✅ là output chạy thật, chép nguyên văn bằng công cụ ghép (`…` = dòng lược); dự đoán ghi vào `out/predictions.txt` (giờ từ `date -u`) TRƯỚC khi chạy,
  chấm nghiêm ở Phụ lục B.3 (đúng cơ chế nhưng sai con số là ½; dự đoán viết sau khi đã thấy output thì không chấm) bằng `out/grades.txt` + script đếm.
  Lần chạy hỏng giữ ở `out/superseded/` kèm README; không bao giờ để một lần chạy ghi đè output đã được trích.
- Tiếng Việt, code/identifier tiếng Anh; leaf CRLF. Nháp ở `<nhánh>/.draft-Cx.y/` (không commit), xóa khi xong nhánh.
- C6: `assemble.py` tự chèn `…` khi regex chọn các dòng không liền nhau; trích datasheet bằng `src/dsq.sh` (đầu đề ghi dòng + trang PDF) vào `out/ds_quotes/`, mã nguồn trình mô phỏng vào `out/src_quotes/`; `errscan.py` (traceback, `key=` rỗng, tiêu đề không nội dung) có đối chứng âm.
- Bộ công cụ (dựng lại mỗi nhánh trong `<nhánh>/.draft-tools/`): `assemble.py` (ghép `doc/NN-*.md`, `{{out:FILE[:A-B|:/RE/][:cut=N]}}`, regex không chứa `:`,
  `<!--TOC-->`, ghi CRLF); `doccheck.py` (cấu trúc, anchor, mọi §, chân trang); `blockcheck.py` (mỗi dòng khối ✅ có trong một file `out/`, theo thứ tự, ranh giới `…`);
  `prosenums.py` (số trong văn xuôi không có nguyên văn trong `out/`; **loại trừ file tự viết** grades/predictions/README; bỏ pcap); `xrefcheck.py` (dẫn chiếu
  `Cx.y §N` có thật — § nhiều chữ số — và in tiêu đề đích để soát chủ đề); một phép quét khối ✅ tìm traceback, lỗi, mục có tiêu đề mà rỗng, giá trị rỗng.
  Mỗi bộ kiểm phải bắt được một lỗi cài sẵn trước khi tin "0 lỗi". Khối ✅ khớp file chưa phải bằng chứng — phải đọc nó.
- Không đăng lời giải `.hdl` của nand2tetris (repo public); che MAC, hostname, tên VPN trong output.

## Môi trường (chỉ những gì leaf sau cần)

- [i7] i7-13650HX lai P/E, WSL2 (Linux 6.18, `CONFIG_HZ=250`), không root, không PMU; Windows counters qua interop (`powershell.exe Get-Counter`). Máy chủ dùng chung
  (game, Edge, tác vụ nền): in tải máy cạnh mọi số đo, so sánh xen kẽ A/B.
- Không sudo: `apt download <gói>` + `dpkg -x` vào scratchpad (qemu, cross gcc ARM/RISC-V, valgrind, mosquitto, nft, iperf3, tshark…). Việc nặng chạy trong
  `systemd-run --user --scope` (cgroup riêng). Scratchpad mất giữa các phiên: giữ một `setup_env.sh` trong nháp dựng lại mọi thứ.
- **Đồng hồ WSL**: `CLOCK_MONOTONIC` (đồng hồ của mọi bộ hẹn giờ kernel, netem, `sleep`, asyncio) lệch giờ thật −1,3 % tới +10 %, đổi theo giây và theo lần khởi động
  (`adjtimex` `tick`); `CLOCK_REALTIME` bị kéo lùi ~1,3 s mỗi ~32 s. Đo khoảng bằng `CLOCK_MONOTONIC_RAW`; thời gian chờ của kernel/thư viện tính bằng giây kernel.
- Phòng lab mạng không root (C5): `unshare --user --map-root-user --net --mount --pid --fork`, tmpfs trên `/run` cho `ip netns`; veth, bridge, vxlan, netem, nft, vcan.
  tcpdump cần `-Z root --immediate-mode -B 65536` và ghi pcap vào tmpfs (đọc dòng `dropped`); TCP giữa namespace đi bằng siêu gói GSO (tắt TSO/GSO/GRO khi kích thước
  khung quan trọng); `nstat` cần `NSTAT_HISTORY` riêng; `fwd` là từ khóa nft; mosquitto/nginx/HAProxy chạy được trong userns (`user root`).
- Root, ARM/x86 thật: runner GitHub qua repo riêng `NgTienDuy/c3-arm-lab` (private; commit với tác giả `Luca <215770720+NgTienDuy@users.noreply.github.com>`;
  `gh run list` và tải các lượt đã xong trước khi lập kế hoạch). Runner x86 đổi đám mây/CPU giữa các lần (AWS/Azure, EPYC/Xeon) — in `sys_vendor`, `lscpu` ở dòng đầu;
  cài gói apt mỗi gói một lệnh. Mã nguồn kernel: `gh api -H "Accept: application/vnd.github.raw" repos/torvalds/linux/contents/PATH?ref=v6.18` (raw.githubusercontent bị giới hạn).
- Bộ phân loại an toàn từ chối biên dịch mã nguồn tải về trong phiên (LittleFS, libiec61850, lib60870-C); FreeRTOS V11 tự build chạy trong QEMU thì được.
  Datasheet: TI, Espressif, Adafruit tải được; Nordic, SiLabs, u-blox chặn.
- GPU RTX 4060 Laptop, CUDA 13.3 redist; `ncu` bị chặn quyền bộ đếm.

- **C6 (2026-11-28):** `.draft-tools/debs/` chứa mọi `.deb` (gcc-arm-none-eabi 13.2.1, qemu-system-arm 8.2.2, gdb-multiarch 15.1, gcc-avr 7.3.0, avr-libc 2.0.0, simavr/libsimavr 1.6, sigrok-cli 0.7.2, poppler 24.02.0 + thư viện phụ); `setup_env.sh` giải nén vào scratchpad. Tài liệu hãng trong `.draft-tools/docs/` (+ `txt/` = pdftotext): TI SPMS144I, SPMZ860, SPMZ092, SPMZ637, TM4C123+SPMZ849; Microchip DS40002061B (errata DS80000855C chỉ lấy được từ onlinedocs.microchip.com, `docs/mcerr/`; www.microchip.com trả Access Denied); Espressif ESP32 DS v5.3, TRM v5.9, errata v3.1, WROOM-32E v2.1. **ST chặn tải tự động — không vượt rào** (bộ phân loại an toàn từ chối đổi User-Agent). `pdftotext` mất dấu trừ trong PDF của Espressif (font CID Adobe-GB1) → kiểm số âm bằng pdfminer.six (venv scratchpad).
- **simavr 1.6 trong C6.2** (bảng §0.5 của leaf): vào ngắt 0 chu kỳ (DS 4); 2 lệnh sau SEI/RETI (DS 1); không bộ đồng bộ PIN; pull-up nội đè driver ngoài mỗi lần ghi PORT/DDR (→ không bật pull-up nội trong bài, kích thích tự giữ mức nghỉ = dòng `1 1`); sự kiện timer/capture ở cuối lệnh đang chạy (hạt 0–3 chu kỳ); mode 8/9/14/15 = loại `pwm`, ghi OCR bị bỏ qua; mode 1–3/10/11 không có; OCR=TOP → mức thấp; mode 5–7 không đệm kép + so giá trị cũ sau byte cao; không ICNC1; ghi 1 vào EIFR/PCIFR đặt cờ. ngspice: spinit cần sửa đường dẫn code model (setup_env.sh làm).
- **C6.3 (bus)**: simavr 1.6 không có tầng chân cho TWI/SPI/USART; SPI 1608 chu kỳ/byte cố định; không mode-fault SS; khung UART luôn 11 bit, UDRE = TXC ở cuối khung; FIFO nhận 64 byte. Harness C6.3 có `-B` (bus I²C mức chân) và `-U` (bơm byte UART). sigrok 0.5.3: `i2c` ở `FIND ADDRESS` chỉ chờ SCL lên (bỏ qua START/STOP), `can` `is_valid_crc` = True. ngspice: phần tử T (không tổn hao) tạo gai số học vài ns ở mỗi lần sóng tới — đọc giữa đoạn phẳng, không dùng max/min. Tài liệu: analog.com không trả lời (DS18B20 lấy bản Adafruit), modbus.org 403, TI/NXP tải được.
- **C6.4 (ADC)**: simavr 1.6 tính kết quả lúc đọc ADCL (cả kênh lẫn điện áp), `(v*1023)/vref` (gain +0,98 LSB), chỉ chạy tự do (kích Timer1: 0 chuyển đổi, cảnh báo bị mức log 1 giấu), ADIF ghi 1 không xóa, khoảng chạy tự do 1665 thay vì 1664, bắt đầu ngay khi ghi ADSC (không theo xung ADC). Harness C6.4 `-a` đặt đầu vào ở thời điểm S/H của datasheet (`grid=`, `adcclk=1`, lỗi Table 29-15). QEMU lm3s6965 ADC: chỉ EMn = 5 (timer), 2 mẫu mỗi lần hết hạn, giá trị 0x200–0x207, FIFO 16, EMPTY hỏng sau khi đầy (Q1–Q6 trong C6.4 §0.5).
- **Renode 1.17.0 (phiên 20)**: tarball ở `.draft-tools/dl/renode/`, giải nén vào scratchpad. **Bắt buộc**: `stdin` là FIFO mở đọc/ghi (`mkfifo f; exec 9<>f; renode … <&9`); với `/dev/null` RSS tăng ~45 MiB mỗi giây thật (A/B ở C6.5 §10.5). **Mọi lần chạy nặng**: `systemd-run --user --scope -q -p TasksMax=400 -p MemoryMax=3G -p MemorySwapMax=0 …`. `emulation SetGlobalAdvanceImmediately true` (FAST) ≈ 3,5 lần thời gian thực ở quantum 10 µs, không đổi kết quả; quantum 1 µs…1 ms cho cùng mọi bộ đếm. Log Renode: đếm trong file `logFile`, không trên console (luồng khác cắt dòng). Không có DMAMUX; `TEIE`/`PL` của DMA là tag; `cpu AddHook ĐỊA_CHỈ "python"` gọi được `self.Bus.WriteDoubleWord(0xE000E200, …)` để ép ngắt và đọc `self.SP.RawValue`. Snapshot `Load` bị từ chối ("incompatible") trong lần thử có mô hình C# nạp bằng `include` (chưa rõ nguyên nhân).
- **QEMU 8.2.2 (phiên 20)**: luôn `timeout -k 5 N` — khi khách dừng với `-icount …,sleep=off`, QEMU treo và **phớt lờ SIGTERM** (`virt` + Linux: bỏ `sleep=off` là thoát sạch). Gói Debian armhf (kernel 6.1 armmp, busybox-static) đã kiểm SHA-256 ở `.draft-tools/dl/deblinux/`. **Chờ việc nền**: dùng lệnh nền tự kết thúc (`until … ; do sleep 5; done`) để được báo một lần, không lặp `sleep` ở tiền cảnh (bị chặn, và không được né bằng nhiều lần ngủ ngắn). Runner Renode mới (`.draft-C6.8/src/renode/run68.sh`): gửi sẵn `quit`, báo lỗi khi script hỏng (Renode trả mã 0 kể cả khi lỗi), từ chối ELF không có — dùng bản này cho các leaf sau. Console của Renode mất dòng: trace dùng `CreateFileBackend` (`run67f.sh`).
- **simavr 1.6 (C6.9)**: lệnh SLEEP và **đoạn ngủ đầu tiên** chạy trong cùng một `avr_run` — đếm giấc ngủ trong callback `avr->sleep` (`cycle += 1 + n`), không từ trạng thái trước bước; xóa **WDIE sau mọi** ngắt watchdog, kể cả WDE = 0 (bật lại trong ISR); **EEPE bị xóa ngay**, nên ghi EEPROM tốn 0 ms (chip: 3,3 ms). Harness: `.draft-C6.9/src/avr/pwr.c`. ⚠️ **Dẫn chiếu phải được kiểm nội dung, không chỉ tiêu đề**: xrefcheck chỉ biết mục có tồn tại.
- **Harness cắt điện (C6.10)**: lập bảng "lỗi cài sẵn × kịch bản bắt được" — kịch bản nào không có lỗi nào làm nó thất bại thì kết quả 0 của nó chưa chứng minh gì (nhờ bảng này mới thêm `BUG=7`). Đếm **trạng thái khác nhau**, không đếm lượt chạy: cắt *trước*/*sau* là xác định nên lặp 20 lần vẫn là một; điểm cắt thứ hai có thể rơi sau khi vòng đời kết thúc. Bit rách của mô hình là ổn định; flash thật thì không (C6.6 §8.4). **Renode**: sau SYSRESETREQ cần `macro reset` đặt lại `VectorTableOffset`, không nạp lại flash. Firmware `-ffreestanding` vẫn cần `memset`/`memcpy`. Khóa thử `.draft-C6.10/build/keys/` không bao giờ được commit hay in ra.
- **Debug (C6.11)**: QEMU step mặc định (`sstep=0x7`) tắt ngắt và timer; `0x1` làm vòng chính bị bỏ đói. OpenOCD `maskisr auto` chạy ngắt đang chờ **trước** mỗi step: đọc tài liệu trước khi khẳng định. Renode không có ITM (dùng mô hình Python `itm.py`; hook ép ngắt phải bắn **một lần mỗi vòng**, nếu không sẽ livelock). QEMU mps2-an385: `0x01010000–0x1FFFFFFF` "RESERVED" nhận mọi lần ghi, không fault. `addr2line` không có địa chỉ sẽ chờ stdin. Renode in ký tự CR: **lấy số dòng theo cách `assemble.py` tách dòng, không theo `grep -n`**. Sửa mã nguồn sau khi ghi kết quả thì phải so mã máy dựng lại với ELF đã dùng.
- **Kiến trúc/CI (C6.12)**: cổng có `cmd | tail` mà thiếu `set -o pipefail` thì luôn xanh; `stackmax.py --limit` của C6.6 không trả mã lỗi (bản trong C6.12 đã sửa). Mỗi lỗi cài sẵn phải kiểm **cả thông báo**, không chỉ bước dừng. M0+ chỉ trừ SP tối đa 508 byte bằng một lệnh: khung lớn hơn thì `stackmax.py` từ chối đưa cận. Độ phủ phải dùng một định nghĩa dòng (gcov) cho cả hai phía; `arm-none-eabi-gcov` đọc được `.gcno` mà không cần chạy. Mutation test dùng sanitizer và bắt đầu từ bộ nhớ bẩn (`0xA5`); **không chạy việc nặng cùng lúc** (mutant chạy chậm quá 2 s bị tính là bị bắt). Đọc section của ELF theo bảng section, đừng tin offset của `objcopy -O binary`. Ghi lại các bản ghi cũ khi thêm test hoặc đổi linker script.
- **Bảo mật (C6.13)**: script tấn công phải **dừng khi thiếu file** (một `cp` thất bại từng khiến phép thử chạy trên OTP có khóa ngẫu nhiên); phép thử làm lộ khóa chỉ dùng khóa canary công khai, kiểm bằng `grep -a`; chạy `keyscan.py` trước khi xuất bản. QEMU `mps2-an505`: ký hiệu `__sg_start/__sg_end` phải đặt **ngoài** `.gnu.sgstubs` (`ADDR`/`SIZEOF`), section đó ở địa chỉ cố định; gdbstub theo trạng thái bảo mật hiện tại; không đặt `SFARVALID`; `-device loader` nạp lại file ở mỗi lần reset nên OTP được lưu qua semihosting. Glitch: kiểm **phủ mọi byte mã** (biểu thức objdump từng bỏ sót lệnh 16 bit và đếm nhầm `.word`); tách lỗi bền và lỗi thoáng qua. ⚠️ Không dùng `rm` có ký tự đại diện trong lệnh ghép: bộ kiểm an toàn chặn (đừng tìm cách vượt qua).
- **C6.6**: `src/stackmax.py` (cận stack từ disassembly của ELF Cortex-M0+), `tablecheck.py`, `run66.sh` + `directed.plan` (hook) dùng lại được cho C6.7/C6.15. FreeRTOS V11.3.1 đã tải về `.draft-tools/dl/freertos/` (sha256 `da9c9567…`).
- **QEMU lm3s6965evb**: `ignore_memory_transaction_failures` (lỗi bus bị nuốt → dùng `mps2-an385` làm đối chứng), 8 bit ưu tiên (chip 3), RCC = 200/(SYSDIV+1), không gate RCGCn, CCR.STKALIGN bật sẵn (chip: 0), CPUID r0p1 (chip r1p1), GPIOLOCK so với 0x0ACCE551; 64 IRQ (chip 38). `-icount shift=3` = 8 ns/lệnh; SysTick đếm SYSCLK của model → đo được tần số firmware cấu hình. **simavr 1.6**: không CLKPR, không FOC, PRR không dừng timer, OC1A bị xóa mỗi lần tràn ở Normal mode, điện áp analog là mV nguyên (ngưỡng 1,1 V thành 1099,5 mV); SRAM giữ qua reset; WDRF→WDE đúng.

## Known problems

- Git: Windows `autocrlf=true`, WSL thì không → mọi file hiện "modified". Xem thật: `git -c core.autocrlf=true status`; add: `git -c core.autocrlf=true add <file>`.
- Thay đổi C1, `90-PROJECTS/`, `99-TAI-LIEU-CHUNG/` là của người dùng — không đụng, chỉ commit file mình viết.
- `pkill -f <mẫu>` có thể giết chính shell; tìm theo PID. WSL có tiến trình hmi-scada của người dùng (iedsim, hmikit) — không đụng.
- TSan trên kernel WSL này cần `setarch $(uname -m) -R`. Chương trình cố ý sập phải gọi `prctl(PR_SET_DUMPABLE, 0)` (core_pattern của WSL là pipe).

## Việc cần báo người dùng (chưa làm, cần họ quyết)

- Thư mục crash dump của WSL phía Windows (`%LOCALAPPDATA%\Temp\wsl-crashes`) giữ ~5,7 GiB file `.dmp` từ các phiên trước. Nằm ngoài dự án → không tự xóa.
- Mã nguồn tải về không biên dịch được: LittleFS v2.11.3 (C4.4 §10 dùng mô hình `mpsim.py`, ghi ở §11.8 mục 3 và B.4), libiec61850 v1.6.2.1 và lib60870-C v2.4.1
  (C5.16 §4.4 không đo MMS; B.4 mục 2). Nếu người dùng cho phép, tải lại, chạy thật và thay phần mô hình.

- QEMU `hw/gpio/pl061.c` so khóa GPIOLOCK với `0xacce551` (datasheet TI: 0x1ACC.E551), vẫn còn ở master ngày 2026-11-28 — có thể báo cho dự án QEMU; chưa gửi (hành động ra ngoài cần người dùng quyết). Bằng chứng: `C6.1` §10.2.

## Blockers

- Không có vi điều khiển nối vào máy (ESP32 DevKit, Arduino Uno có nhưng chưa nối), không SBC chạy Linux: phần cứng thật để ở "Mở rộng" và B.4 của các leaf
  (C5.3, C5.8, C5.9, C5.14; Checkpoint "thiết bị thật" của C5.16 BLOCKED). Mở khóa: người dùng nối thiết bị (USB → `usbipd` cho WSL).

## Last verification

- 2026-11-27, C5, trước khi xóa nháp: mỗi leaf ghép lại từ `.draft-C5.N/` trùng từng byte với file đã viết; `doccheck` 16/16 leaf 0 lỗi 0 cảnh báo; `blockcheck`
  60/29/15/14/18/25/18/17/18/28/23/40/32/31/22/38 khối ✅ (C5.1…C5.16), tổng 428 khối, 7.491 dòng, 0 lệch (đối chứng âm: một chữ số sửa trong khối ✅ bị bắt);
  `xrefcheck` 342 dẫn chiếu, 0 sai, 0 treo (đối chứng âm 2/2), tiêu đề đích của cả 342 đã soát chủ đề; CRLF 16/16 leaf, 0 dòng LF trần.
- 2026-11-10, C4: doccheck 13/13 leaf 0/0; blockcheck 611 khối ✅, 7.838 dòng, 0 lệch; 361 dẫn chiếu, 0 sai; trước khi xóa nháp.
