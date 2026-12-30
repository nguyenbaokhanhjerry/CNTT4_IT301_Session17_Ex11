# Phân tích và thiết kế: phân trang kết quả tìm chuyến

## 1. Input / Output

| Hàm          | Đầu vào (kiểu dữ liệu)                                                                                                                                                              | Trả về khi hợp lệ                                                                              | Trả về trong các bẫy                                                                                                                                                                                                                 |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `page_count` | `total`: số nguyên, tổng số chuyến. `size`: số nguyên, số chuyến mỗi trang.                                                                                                         | Trả về số nguyên là tổng số trang. Ví dụ 7 chuyến, mỗi trang 3 chuyến thì trả về 3.            | Khi `total = 0` thì trả về 0. Hàm sử dụng phép chia lấy nguyên, không dùng số thực.                                                                                                                                                  |
| `get_page`   | `trips`: list các tuple `(mã, giờ khởi hành, giá, số ghế trống)`. `criterion`: chuỗi tiêu chí. `page`: số nguyên, trang cần lấy, bắt đầu từ 1. `size`: số nguyên, kích thước trang. | Trả về list các chuỗi thông tin chuyến. Số thứ tự được tính theo toàn bộ danh sách đã sắp xếp. | `size` ngoài 1 đến 50: trả về `['Kích thước trang phải từ 1 đến 50']`. Tiêu chí sai: trả về một dòng `Tiêu chí không hợp lệ: ...`. List rỗng: trả về `['Không có chuyến']`. Trang không hợp lệ: trả về một dòng có số trang thực tế. |

## 2. Công thức số trang và vị trí

Công thức số trang:

- Nếu `total = 0` thì số trang bằng 0
- Nếu `total > 0` thì số trang bằng `(total + size - 1) // size`

Công thức này dùng chia lấy nguyên nên không cần số thực

Vị trí lấy dữ liệu của trang `page`:

- Vị trí đầu: `start = (page - 1) * size`
- Vị trí cuối: `end = page * size`
- Lấy các phần tử từ `start` đến trước `end` bằng `sorted_trips[start:end]`

Kiểm tra với kích thước trang là 3:

| Số chuyến | Cách tính        | Số trang |
| --------: | ---------------- | -------: |
|         0 | Không có chuyến  |        0 |
|         1 | (1 + 3 - 1) // 3 |        1 |
|         3 | (3 + 3 - 1) // 3 |        1 |
|         4 | (4 + 3 - 1) // 3 |        2 |
|         7 | (7 + 3 - 1) // 3 |        3 |

Với 7 chuyến và mỗi trang 3 chuyến, trang 1 lấy vị trí 0 đến 2, trang 2 lấy vị trí 3 đến 5, trang 3 lấy vị trí 6 đến 8. Do danh sách chỉ có 7 chuyến nên trang cuối chỉ có một chuyến, số thứ tự là 7

## 3. Giải thuật get_page và lưu đồ

Các bước thực hiện:

B1. Kiểm tra kích thước trang. Nếu nhỏ hơn 1 hoặc lớn hơn 50 thì trả về thông báo kích thước trang

B2. Chuẩn hóa tiêu chí bằng hàm `normalize`, tức là bỏ khoảng trắng ở hai đầu và chuyển thành chữ thường

B3. Kiểm tra tiêu chí có trong `KEYS` hay không. Nếu không có thì trả về thông báo tiêu chí không hợp lệ

B4. Kiểm tra danh sách chuyến có rỗng không. Nếu rỗng thì trả về `Không có chuyến`

B5. Tính số trang bằng `page_count`. Nếu `page` nhỏ hơn 1 hoặc lớn hơn số trang thì trả về thông báo trang không tồn tại

B6. Dùng `sorted(trips, key=KEYS[criterion])` để sắp xếp. `sorted` tạo list mới và giữ nguyên thứ tự ban đầu của các chuyến có cùng khóa

B7. Tính `start`, `end` rồi lấy phần dữ liệu của trang cần xem

B8. Duyệt các chuyến trong trang và tạo chuỗi kết quả. Số thứ tự bắt đầu từ `start + 1` để số thứ tự không bị quay lại từ 1 ở trang mới

Lưu đồ:

```text
Bắt đầu
   |
Kiểm tra size hợp lệ?
   | Sai -> Trả thông báo size
   | Đúng
Chuẩn hóa và kiểm tra criterion?
   | Sai -> Trả thông báo criterion
   | Đúng
Danh sách rỗng?
   | Có -> Trả Không có chuyến
   | Không
Tính số trang, kiểm tra page?
   | Sai -> Trả thông báo trang
   | Đúng
Dùng sorted với key trong KEYS
   |
Tính start, end và lấy trang
   |
Tạo các dòng kết quả
   |
Kết thúc
```

## 4. Vì sao cần cách xếp ổn định

Sắp xếp ổn định có nghĩa là những phần tử có cùng giá trị dùng để sắp xếp vẫn giữ thứ tự ban đầu của chúng

Ví dụ có ba chuyến A, B, C cùng giá và mỗi trang có 2 chuyến. Thứ tự mở bán ban đầu là A, B, C. Nếu thuật toán sắp xếp không ổn định cho thứ tự khác nhau giữa hai lần gọi, lần lấy trang 1 có thể nhận A, B. Lần gọi lại để lấy trang 2 có thể sắp xếp thành A, C, B, nên trang 2 nhận B. Khi ghép hai trang sẽ có A, B, B; chuyến B bị lặp và chuyến C bị mất

Dùng `sorted` với `key` giúp giữ thứ tự mở bán của các chuyến có cùng giá trị sắp xếp. Vì vậy khi gọi lại hàm để lấy trang khác, các chuyến bằng nhau vẫn ở đúng thứ tự và không bị lặp hoặc mất

## 5. Bộ dữ liệu thử

| Đầu vào                                                               | Kết quả mong đợi                                                                   | Kết quả chạy thật                                                            |
| --------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `page_count` với total lần lượt là 0, 1, 3, 4, 7 và size = 3          | `0, 1, 1, 2, 3`                                                                    | `0, 1, 1, 2, 3`                                                              |
| 7 chuyến, tiêu chí `giá tăng`, trang 1, size 3                        | FT101, FT103, FT112                                                                | FT101, FT103, FT112                                                          |
| 7 chuyến, tiêu chí `giá tăng`, trang 3, size 3                        | `7. FT102 07:00 310 nghìn, 20 ghế`                                                 | `7. FT102 07:00 310 nghìn, 20 ghế`                                           |
| Tiêu chí `Nhiều ghế trống`, trang 1, size 4                           | FT102, FT101, FT108, FT110                                                         | FT102, FT101, FT108, FT110                                                   |
| 7 chuyến, tiêu chí `giá tăng`, trang 4, size 3                        | `Trang 4 không tồn tại (có 3 trang)`                                               | `Trang 4 không tồn tại (có 3 trang)`                                         |
| List rỗng, tiêu chí `rẻ`, size 5                                      | `Tiêu chí không hợp lệ: rẻ`                                                        | `Tiêu chí không hợp lệ: rẻ`                                                  |
| List rỗng, tiêu chí `giờ sớm`, size 5                                 | `Không có chuyến`                                                                  | `Không có chuyến`                                                            |
| 41 chuyến, lấy liên tiếp tất cả trang với tiêu chí `giá tăng`, size 6 | Mỗi mã chuyến xuất hiện đúng một lần, đúng thứ tự tăng giá; list ban đầu không đổi | Test chạy đạt, các mã chuyến không bị lặp hoặc mất và list ban đầu không đổi |
| 10.000 chuyến, lấy 100 trang, tiêu chí `giờ sớm`, size 50             | Thời gian chạy dưới 3 giây                                                         | Test chạy đạt, thời gian dưới 3 giây                                         |

Kết quả kiểm tra bằng lệnh `pytest -q`: 6 test passed

## 6. Độ phức tạp

Gọi `n` là số chuyến và `s` là kích thước trang

Trong một lần gọi `get_page`, bước sắp xếp bằng `sorted` có độ phức tạp khoảng `O(n log n)`. Việc lấy trang và tạo chuỗi kết quả mất khoảng `O(s)`. Vì vậy tổng độ phức tạp một lần gọi là `O(n log n + s)`

Nếu khách đọc liên tiếp `p` trang và mỗi lần đều gọi lại `get_page` trên toàn bộ danh sách, tổng chi phí là `O(p * (n log n + s))`

Có thể giảm thời gian bằng cách sắp xếp một lần rồi lưu lại danh sách đã sắp xếp trong phiên tìm kiếm. Khi khách chuyển trang, hệ thống chỉ cần lấy phần tử theo vị trí trang, không phải sắp xếp lại toàn bộ danh sách
