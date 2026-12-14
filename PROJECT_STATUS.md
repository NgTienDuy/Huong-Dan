# Project Status — Huong-Dan / E2E-SYSTEM

**State:** Người dùng đã duyệt phong cách mới (2026-12-14). C6.2 sâu tới thanh ghi (6aaa292); C2.1 đã bù kiến thức mất (55de277); C4.6 đã bù kiến thức mất (commit "docs(C4): restore measured knowledge lost in the C4.6 rewrite"). Tiếp: viết lại 83 leaf còn lại.
**Updated:** 2026-12-14 (phiên 23)
**Last session:** claude-code (Opus 5.5), 2026-12-14 (phiên 23): C6.2 thêm độ sâu thanh ghi (6aaa292): §0.7 số nhị phân và phép toán bit; §1.5 cổng từng bit; §1.7 dòng lái, sườn, đường truyền (mô hình lattice `duong_truyen.py` thay ngspice); §4.6–4.10 Timer1/0/2, bộ chia, CLKPR; §5.6 PWM thanh ghi + so sánh 3 chip; §6.7 input capture; §8.7–8.8 thanh ghi ngắt, bảng vector; Bài 9–14 (lời giải chạy thử); Phụ lục F bản đồ thanh ghi. simavr: thêm 3 chỗ khác chip (TCNT1 ghi khi dừng bị bỏ, SBI ghi cả byte, CLKPR không mô phỏng). Nháp vẫn ở `.draft-C2.1/`, `.draft-C4.6/`, `.draft-C6.2/`, `E2E-SYSTEM/.draft-tools/` (chưa commit, chưa push).

## NEXT ACTION

1. Viết lại 83 leaf còn lại (C1–C6), mỗi leaf một commit, theo "Quy ước viết leaf" bên dưới; mỗi leaf audit với `git show aa20a83:<file>` để không mất kiến thức (C2.1, C4.6 đã làm: runner `.draft-*/chay_bo_sung.sh`). C4.6: thí nghiệm strace (hiệu ứng người quan sát) không khôi phục được vì không có strace/gdb. Nhắc người dùng: các commit chỉ ở máy, chưa push.
2. C6.3, C6.4 dùng slide PHY3625 05–09 làm mức sàn độ sâu. Bài học C4.6: mã C cũ chưa từng được commit (phải viết lại thí nghiệm); gcc xóa mảng static không ghi và lệnh ghi vào biến static không đọc (kiểm bằng `nm`/`objdump`); TSan tùy thứ tự xen kẽ (quét 20 lần, có luồng đến muộn); tránh trùng tên file out/; gcc 13 dịch rào seq_cst thành `lock orq`, không phải `mfence`.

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
