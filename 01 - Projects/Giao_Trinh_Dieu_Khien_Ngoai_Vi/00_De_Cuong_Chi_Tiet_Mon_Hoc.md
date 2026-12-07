# ĐỀ CƯƠNG CHI TIẾT HỌC PHẦN: KỸ THUẬT ĐIỀU KHIỂN THIẾT BỊ NGOẠI VI
### *(Mẫu rà soát CTĐT 2026 — Đại học Đà Nẵng — Trường Đại học Sư phạm Kỹ thuật — Khoa Điện - Điện tử — Bộ môn Điện tử Viễn thông)*

---

## I. THÔNG TIN CHUNG VỀ HỌC PHẦN

| Mục | Thông tin chi tiết |
| :--- | :--- |
| **1. Mã học phần** | **`5505405`** |
| **Tên học phần (Tiếng Việt)** | **Kỹ thuật điều khiển thiết bị ngoại vi** |
| **Tên học phần (Tiếng Anh)** | *Peripheral Device Control* |
| **2. Số tín chỉ** | **3 tín chỉ** |
| **3. Phân bố thời gian** | **Tổng 45 tiết trên lớp** (`20 LT + 8 BT/Thảo luận + 11 Thực hành/Thí nghiệm + 6 Đồ án PBL`) và **90 tiết Tự học** |
| **4. Đơn vị phụ trách** | Bộ môn **Điện tử Viễn thông** — Khoa **Điện - Điện tử** |
| **5. Điều kiện tham gia** | - **Học phần tiên quyết:** Thực hành Vi điều khiển và Ứng dụng *(STM32F407 nền tảng đến UART cơ bản)*<br>- **Học phần học trước:** Kỹ thuật xung số |
| **6. Thuộc khối kiến thức** | Kiến thức Cơ sở ngành / Chuyên ngành |
| **7. Hình thức giảng dạy** | Trực tiếp kết hợp trực tuyến (Mô hình lớp học tích hợp Studio) |
| **Phần cứng mục tiêu** | Vi điều khiển 32-bit ARM Cortex-M4F (**STM32F407VGT6 / STM32F407VET6** @ 168 MHz) |

---

## II. MÔ TẢ TÓM TẮT HỌC PHẦN (MỤC 8)

Học phần **Kỹ thuật điều khiển thiết bị ngoại vi** cung cấp cho sinh viên nền tảng lý thuyết chuyên sâu và kỹ năng thực hành thiết kế, ghép nối và lập trình điều khiển hệ thống thiết bị ngoại vi hoàn chỉnh trên nền vi điều khiển 32-bit ARM Cortex-M4 (**STM32F407**). Học phần kế thừa trực tiếp từ môn Vi điều khiển cơ bản (đã học kiến trúc lõi, GPIO, Timer và UART cơ bản), đưa người học đi từ cơ sở lý thuyết mạch điện tử đến lập trình vận dụng và đo kiểm dạng sóng thực tế.

Nội dung học phần được xây dựng xuyên suốt theo dự án trục **Hệ thống Nhà Thông minh (Smart Home System)** bám sát chuẩn đào tạo ARM Education gồm **12 chương**: GPIO nâng cao và bộ tăng tốc Flash ART; truyền thông UART nâng cao (TTL/RS-232/RS-485); chuyển đổi tương tự – số ADC 12-bit, lọc số và quản lý thời gian không chặn; máy trạng thái hữu hạn (FSM), bàn phím ma trận $4\times 4$ và đồng hồ thời gian thực (RTC); mô-đun hóa phần mềm nhúng chuẩn MISRA-C.

Sinh viên làm chủ toàn diện các chuẩn bus giao tiếp vi mạch và cơ cấu chấp hành thực tế: hiển thị LCD 16×2 qua bus song song và $I^2C$ (PCF8574), chuẩn **1-Wire** với cảm biến nhiệt độ số chính xác cao **DS18B20**, chuẩn **SPI** tốc độ cao với màn hình đồ họa OLED SSD1306; điều khiển động cơ DC đảo chiều qua cầu 2 Relay cách ly quang và ngắt lồng nhau NVIC/EXTI; Timer nâng cao, băm xung PWM đổi màu LED RGB, vòng điều khiển kín hồi tiếp âm theo quang trở LDR và phát âm thanh thoại PCM qua mạch lọc thông thấp RC.

Ở phần nâng cao, học phần trang bị kỹ thuật lưu trữ dữ liệu trên thẻ nhớ MicroSD bằng hệ thống tập tin **FatFS (FAT32)** kết hợp quản lý mã nguồn bằng **Git**; truyền thông không dây **Bluetooth Low Energy (BLE)** với Smartphone; xây dựng **Máy chủ Web nhúng (Embedded Web Server)** qua Wi-Fi **ESP8266**; và tích hợp toàn diện sản phẩm đồ án Capstone kèm kỹ năng đo kiểm bằng Logic Analyzer và Oscilloscope.

---

## III. MỤC TIÊU HỌC PHẦN (MỤC 9)

- **Kiến thức:**
  - Trang bị kiến thức chuyên sâu về nguyên lý phần cứng, sơ đồ mạch nguyên lý (Schematic) và kỹ thuật ghép nối thiết bị ngoại vi trên vi điều khiển ARM Cortex-M4 (STM32F407).
  - Hiểu rõ bản chất vật lý, thanh ghi điều khiển và giản đồ thời gian của các khối ngoại vi: ADC 12-bit, Timer/PWM, ngắt NVIC/EXTI, RTC, UART/RS-232/RS-485, $I^2C$, 1-Wire, SPI, FatFS, BLE và Wi-Fi TCP/HTTP.
  - Nắm vững tư duy thiết kế phần mềm nhúng hiện đại: lập trình không chặn (Non-blocking), máy trạng thái hữu hạn (FSM), mô-đun hóa chuẩn công nghiệp (MISRA-C) và quy trình phát triển dự án V-Model.
- **Kỹ năng:**
  - Tính toán linh kiện và thiết kế mạch giao tiếp ngoại vi an toàn (trở hạn dòng, trở kéo lên $R_p$, đệm transistor, cách ly quang Optocoupler, diode dập xung ngược, mạch lọc RC, nguồn đa tầng).
  - Lập trình thành thạo driver và tích hợp hệ thống đa ngoại vi trên STM32CubeIDE (STM32 HAL và thao tác thanh ghi), quản lý phiên bản mã nguồn bằng Git.
  - Sử dụng thành thạo thiết bị đo kiểm (Oscilloscope, Logic Analyzer) để bắt và giải mã dạng sóng truyền thông thực tế, chẩn đoán và khắc phục sự cố phần cứng/phần mềm.
  - Làm việc nhóm hiệu quả, tra cứu Datasheet/Reference Manual và bảo vệ đồ án sản phẩm nhúng hoàn chỉnh.
- **Mức tự chủ và trách nhiệm:**
  - Có ý thức tự học, tự nghiên cứu, cập nhật công nghệ vi điều khiển và giao tiếp ngoại vi công nghiệp mới.
  - Tuân thủ nghiêm ngặt quy định an toàn điện áp (3.3V/5V/12V), kỷ luật phòng thí nghiệm và đạo đức kỹ thuật.
  - Có tinh thần hợp tác, chủ động và chịu trách nhiệm cá nhân trong thực hiện đồ án nhóm.

---

## IV. CHUẨN ĐẦU RA HỌC PHẦN (CLO) & MA TRẬN PLO (MỤC 10 & 11)

### 1. Chuẩn đầu ra học phần (CLO) và chỉ báo PI thuộc PLO
| CLO | Mô tả Chuẩn đầu ra học phần | Mức năng lực | Chỉ số PI | Mức PLO |
| :---: | :--- | :---: | :---: | :---: |
| **CLO1** | Phân tích được cơ sở lý thuyết, cấu trúc thanh ghi và giản đồ thời gian của các chuẩn giao tiếp ngoại vi (UART/RS-485, $I^2C$, 1-Wire, SPI), khối ADC, Timer/PWM, ngắt NVIC/EXTI, lưu trữ FatFS và truyền thông không dây BLE/Wi-Fi trên STM32F407. | Kiến thức (Hiểu) | **PI1.2** | **PLO1 (I)** |
| **CLO2** | Tính toán linh kiện và thiết kế được sơ đồ mạch nguyên lý ghép nối ngoại vi an toàn (mạch lọc RC, đệm công suất, cách ly quang, cầu 2 Relay, mạch nguồn đa tầng) đáp ứng yêu cầu kỹ thuật của hệ thống nhúng. | Kỹ năng (Tự thực hiện) | **PI3.2** | **PLO3 (R)** |
| **CLO3** | Lập trình điều khiển, mô-đun hóa mã nguồn (FSM, Non-blocking, MISRA-C) và tích hợp vận hành hệ thống đa ngoại vi (LCD, OLED, DS18B20, động cơ DC, PWM Audio, thẻ nhớ SD, BLE, Web Server Wi-Fi) kèm đo kiểm tín hiệu thực tế. | Kỹ năng (Tự thực hiện) | **PI6.2** | **PLO6 (M,A)** |
| **CLO4** | Thu thập, đọc hiểu hiệu quả tài liệu kỹ thuật (Datasheet, STM32F407 Reference Manual), sử dụng công cụ quản lý mã nguồn Git và hợp tác nhóm để hoàn thiện, báo cáo đồ án học phần. | Kỹ năng (Tự thực hiện) | **PI9.1** | **PLO9 (R)** |

---

## V. CẤU TRÚC & LỊCH TRÌNH GIẢNG DẠY 15 TUẦN — 45 TIẾT (MỤC 12 & 13)

Học phần được tổ chức giảng dạy trong **15 tuần: 1 buổi/tuần, 3 tiết/buổi** theo mô hình lớp học tích hợp Studio (**Tổng 45 tiết trên lớp: 20 LT + 8 BT + 11 TH + 6 PBL** và **90 tiết tự học**).

| Tuần | Nội dung chi tiết (Ánh xạ 12 Chương Giáo trình STM32F407 / ARM) | Số tiết (LT-BT-TH-PBL) | Hoạt động thực hành & Đo kiểm | CLO |
| :---: | :--- | :---: | :--- | :---: |
| **1** | **Chương 1:** Tổng quan hệ thống nhúng & Dự án trục Smart Home (Cortex-M4 168 MHz, RCC, GPIO Push-Pull/Open-Drain, mạch LED/nút, IDR/BSRR, Flash ART, Code 1.1–1.5) | `2-0-1-0` | Lab 01: Lắp mạch Gas/Nhiệt/LED, đo độ trễ $\Delta t$ bằng Oscilloscope | CLO1, CLO2 |
| **2** | **Chương 2:** Truyền thông nối tiếp UART nâng cao & Giao tiếp PC (NRZ 8N1, Oversampling 16x, `USART_BRR` APB1 42 MHz, cờ lỗi PE/FE/NE/ORE, TTL/RS-232/RS-485, Ex 2.1–2.5) | `1-1-1-0` | Lab 02: Command Parser `USART2`, giải mã khung UART bằng PulseView | CLO1, CLO3 |
| **3** | **Chương 3:** Quản lý thời gian không chặn & Đo tín hiệu tương tự ADC (SAR ADC 12-bit, LM35, MQ-2, lọc RC Anti-aliasing, Moving Average N=8, `HAL_GetTick()`, Buzzer Ex 3.1–3.5) | `1-1-1-0` | Lab 03: Lọc RC + lọc số ADC1, đo sóng trước/sau lọc RC | CLO1, CLO2, CLO3 |
| **4** | **Chương 4:** Máy trạng thái hữu hạn (FSM), Bàn phím ma trận $4\times 4$ & RTC (Moore/Mealy, quét ma trận `PE7..PE14`, chống Ghosting, LSE 32.768 kHz, BCD, `VBAT`, Ex 4.1–4.4) | `1-1-1-0` | Lab 04: FSM 4 trạng thái PIN + RTC Timestamp, bắt xung quét phím | CLO1, CLO2, CLO3 |
| **5** | **Chương 5:** Mô-đun hóa mã nguồn phần mềm nhúng chuẩn công nghiệp (Kiến trúc 4 tầng, vòng đời GCC, Header Guards, `static`/`extern`, RAM Map, MISRA-C:2012, 6 mô-đun Smart Home) | `1-1-1-0` | Lab 05: Refactor 6 cặp `.h/.c`, Clean `main.c`, build 0 Warnings | CLO3, CLO4 |
| **6** | **Chương 6 (P1):** Màn hình LCD 16×2 qua Bus song song 4-bit & Bus $I^2C$ (HD44780, chuẩn $I^2C$ Open-Drain, tính $R_p = 4.7\text{k}\Omega$, ACK/NACK, PCF8574 `0x27`, gỡ kẹt bus, Ex 6.1–6.3) | `2-0-1-0` | Lab 06: Driver `i2c_lcd.c`, giải mã gói `0x27 + ACK` trên LA | CLO1, CLO2, CLO3 |
| **7** | **Chương 6 (P2):** Chuẩn giao tiếp 1-Wire & Cảm biến nhiệt độ số DS18B20 (Bus 1 dây DQ + $4.7\text{k}\Omega$, định thời $\mu s$ DWT, Reset 480 $\mu s$/Presence 120 $\mu s$, ROM 64-bit, `PB12`) | `2-0-1-0` | Lab 07: Driver DS18B20 12-bit, bắt xung Reset/Presence Oscilloscope | CLO1, CLO2, CLO3 |
| **8** | **Chương 6 (P3):** Chuẩn giao tiếp đồng bộ SPI & Màn hình đồ họa OLED SSD1306 (SPI 4 dây, CPOL/CPHA, Frame Buffer 1024B, đồ thị nhiệt độ, so sánh 4 bus vi mạch, Ex 6.4–6.5) | `1-1-1-0` | Lab 08: OLED SPI1 10.5 Mbps, vẽ đồ thị DS18B20, đo Frame Latency | CLO1, CLO2, CLO3 |
| **9** | **Chương 7:** Điều khiển động cơ DC bằng Relay & Cơ chế ngắt NVIC/EXTI (Back-EMF, Diode Flyback, Opto PC817, cầu 2 Relay SPDT, NVIC Stacking 12 clk, `volatile`, EXTI4/EXTI5, Ex 7.1–7.4) | `2-0-1-0` | Lab 09: Cầu Relay + PIR `PC4` + Dừng khẩn `PC5` Prio 0, đo Latency | CLO1, CLO2, CLO3 |
| **10** | **Chương 8 (P1):** Khối Timer nâng cao, Băm xung PWM & Hồi tiếp âm (`TIM4` 84 MHz, tính `PSC/ARR/CCR`, hiệu suất PWM, trở LED RGB độc lập, cầu LDR `PA4`, vòng kín P, Ex 8.1–8.5) | `1-1-1-0` | Lab 10: Bù sáng tự động RGB theo LDR, đo Duty Cycle Oscilloscope | CLO1, CLO2, CLO3 |
| **11** | **Chương 8 (P2):** Phát âm thanh thoại bằng PWM tốc độ cao & Mạch lọc RC (Nyquist 8 kHz, PCM Flash, sóng mang `TIM1` 100 kHz `PE9`, ngắt `TIM6` 125 $\mu s$, lọc RC + tụ chặn 10 $\mu F$, Ex 8.6) | `1-1-1-0` | Lab 11: Phát giọng nói/còi ra loa, đối chiếu 2 kênh trước/sau lọc RC | CLO2, CLO3 |
| **12** | **Chương 9:** Lưu trữ tệp tin Thẻ nhớ SD (FatFS) & Quản lý kho Git (`SPI2` SD <400 kHz $\to$ 10.5 MHz, FAT32, FatFS ghi nối `alarm_log.csv`, Git CLI & `.gitignore`, Ex 9.1–9.4) | `2-0-0-1` | Lab 12 (PBL): Ghi/đọc `alarm_log.csv` trên Excel, tạo repo Git nhóm | CLO1, CLO3, CLO4 |
| **13** | **Chương 10:** Truyền thông không dây Bluetooth Low Energy (BLE) (2.4 GHz 40 kênh, GAP/GATT/UUID, Duty Cycling, HC-08 `USART3`, lệnh AT, ngắt RX, Ex 10.1–10.4) | `2-0-0-1` | Lab 13 (PBL): Đóng mở cổng & gửi Telemetry qua BLE Smartphone App | CLO1, CLO3, CLO4 |
| **14** | **Chương 11:** Máy chủ Web nhúng (Embedded Web Server) qua Wi-Fi & HTTP (TCP/IP, 3-Way Handshake, HTTP GET/200 OK, nguồn RF 300 mA AMS1117, ESP8266 `USART6`, HTML Dashboard, Ex 11.1–11.4) | `1-1-0-1` | Lab 14 (PBL): Web Server cổng 80 điều khiển đèn qua Chrome LAN | CLO1, CLO2, CLO3, CLO4 |
| **15** | **Chương 12:** Tích hợp hệ thống nhúng Capstone Project & Nghiệm thu đồ án (V-Model 10 bước, Power Budget 3 tầng nguồn, Master Pinout 10 ngoại vi, Ma trận TC-01..10, Ex 12.1–12.10) | `0-0-0-3` | Lab 15 (PBL): Bảo vệ đồ án nhóm, đo sóng trực tiếp trước Hội đồng | CLO2, CLO3, CLO4 |
| **Tổng** | **15 tuần — 12 Chương giáo trình + 15 Bài Lab Studio** | **`45` (`20-8-11-6`)** | **Tự học: `90` tiết** | **CLO1–CLO4** |

---

## VI. KẾ HOẠCH ĐÁNH GIÁ & TÀI LIỆU HỌC TẬP (MỤC 15 & 16)

### 1. Kế hoạch đánh giá học phần (Theo mẫu ĐH SPKT - ĐHĐN)
| Thành phần đánh giá | Bài đánh giá | CLO | Thời điểm | Phương pháp | Tiêu chí | Trọng số |
| :--- | :--- | :---: | :---: | :--- | :---: | :---: |
| **Đánh giá quá trình** | Bài tập cá nhân (tính toán mạch & thực hành buổi học) | CLO1 | Cuối các buổi học | Đánh giá bài tập | Tiêu chí 1 | **20%** |
| **Đồ án học phần (PBL)** | Sản phẩm hệ thống nhúng tích hợp đa ngoại vi STM32F407 | CLO2, CLO3, CLO4 | Tuần 15 | Báo cáo & vận hành sản phẩm | Tiêu chí 2 | **30%** |
| **Đánh giá cuối kỳ** | Bài thi kết thúc học phần | CLO1, CLO2, CLO3 | Tuần thi | Bài thi tự luận / trắc nghiệm | Theo đề thi | **50%** |

### 2. Tài liệu học tập
- **Sách, giáo trình chính:**
  1. Giáo trình: *Kỹ thuật điều khiển thiết bị ngoại vi trên nền STM32F407 (12 Chương & 15 Bài thí nghiệm Thực hành)*, Bộ môn Điện tử Viễn thông, Khoa Điện - Điện tử, Trường Đại học Sư phạm Kỹ thuật - ĐHĐN, 2026.
  2. Ariel Lutenberg, Pablo Gomez, Eric Pernia, *A Beginner's Guide to Designing Embedded System Applications on Arm Cortex-M Microcontrollers*, Arm Education Media, 2022.
  3. Nguyễn Văn Minh Trí, *Ghép nối & Điều khiển thiết bị ngoại vi*, NXB Khoa học và Kỹ thuật, 2008.
- **Tài liệu tham khảo:**
  4. STMicroelectronics, *RM0090 Reference Manual (STM32F407)* & *STM32F407VGT6 Datasheet*.
  5. Bài giảng: *Kỹ thuật Thực hành Vi điều khiển và Ứng dụng*; *Kỹ thuật Vi điều khiển*, Trường Đại học Sư phạm Kỹ thuật - ĐHĐN.

### 3. Tệp Word chính thức nộp Khoa / Bộ môn
- [5505405 LT Điều khiển thiết bị ngoại vi.docx](file:///d:/tam/stm32f4/GNNV/5505405%20LT%20%C4%90i%E1%BB%81u%20khi%E1%BB%83n%20thi%E1%BA%BFt%20b%E1%BB%8B%20ngo%E1%BA%A1i%20vi.docx)
