# Lab 2: Timer Interrupt & LED Scanning

## 1. Giới thiệu tổng quan
[cite_start]Nội dung bài lab tập trung vào việc cấu hình và sử dụng **Timer Interrupt** trên vi điều khiển STM32F103C6 để thực hiện các tác vụ điều khiển thời gian thực[cite: 42, 204]. [cite_start]Trọng tâm là kỹ thuật quét LED (LED Scanning) và xây dựng hệ thống **Software Timer** để tối ưu hóa hiệu suất hệ thống[cite: 43, 407].

## 2. Cấu hình hệ thống (Configuration)
Hệ thống được thiết lập để tạo ra ngắt định kỳ mỗi $10ms$ nhằm phục vụ việc quét LED và đếm thời gian

* **Vi điều khiển:** STM32F103C6.
* **Clock Source:** Internal Clock 8MHz.
* **Timer 2 Settings:** 
    * **Prescaler (PSC):** $7999$ (chia tần số xuống còn $1000Hz$).
    * **Counter Period (ARR):** $9$ (chia tiếp cho 10 để đạt tần số ngắt $100Hz$).
* **Công thức tính chu kỳ ngắt:** 
$$T_{interrupt} = \frac{(PSC + 1) \cdot (ARR + 1)}{f_{clk}} = \frac{8000 \cdot 10}{8.000.000} = 0.01s = 10ms$$

## 3. Danh sách các bài tập (Exercises)

| Bài tập | Nội dung chính | Mô tả kỹ thuật |
| :--- | :--- | :--- |
| **Ex 1 & 2** | Quét 2 và 4 LED 7 đoạn  | Sử dụng transistor PNP để điều khiển chân Anode chung. |
| **Ex 3** | Hàm `update7SEG`  | Quản lý buffer dữ liệu LED thông qua mảng `led_buffer`. |
| **Ex 4** | Cấu hình tần số quét 1Hz  | Điều chỉnh chu kỳ gọi hàm cập nhật LED để đạt tốc độ 1Hz cho cả bộ 4 LED. |
| **Ex 5** | Đồng hồ số (Digital Clock)  | Xử lý logic Giờ:Phút:Giây và cập nhật buffer hiển thị . |
| **Ex 6** | Software Timer Framework  | Tạo các biến `timer_counter` và `timer_flag` để thay thế `HAL_Delay` . |
| **Ex 7 & 8** | Tối ưu hóa Interrupt Service Routine (ISR)  | Đưa các logic xử lý phức tạp ra khỏi hàm ngắt, chỉ để lại việc đếm timer trong ISR. |
| **Ex 9** | LED Matrix 8x8  | Sử dụng ULN2803 để điều khiển dòng điện cho các cột của ma trận LED. |
| **Ex 10** | LED Matrix Animation  | Thực hiện hiệu ứng dịch chuyển ký tự (chữ chạy) trên ma trận LED. |

## 4. Kiến thức quan trọng rút ra
1. **LED Scanning:** Tận dụng hiện tượng lưu ảnh của mắt để hiển thị nhiều LED bằng ít chân vi điều khiển hơn. Tần số quét lý tưởng thực tế nên là $50Hz$.
2. **Non-blocking Code:** Việc sử dụng **Software Timer** giúp hệ thống không bị "treo" như khi dùng hàm `HAL_Delay`, cho phép xử lý đa nhiệm hiệu quả hơn.
3. **Interrupt Efficiency:** Giữ cho hàm ngắt (ISR) ngắn gọn là yếu tố then chốt để tránh lỗi ngắt chồng nhau (nested interrupt) gây sập hệ thống.

---
