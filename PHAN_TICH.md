# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

Chạy tay mã hiện tại trên [75, 99, 99, 129, 149] (len = 5, chỉ số hợp lệ 0..4, có 4 cặp kề nhau):

| k | Cặp | Kết quả so sánh |
|---|---|---|
| 0 | (75, 99) | 75 >= 99 là False (count = 0) |
| 1 | (99, 99) | 99 >= 99 là True (count = 1, đếm sai vì hai giá bằng nhau) |
| 2 | (99, 129) | 99 >= 129 là False (count = 1) |
| 3 | (129, 149) | 129 >= 149 là False (count = 1) |
| 4 | (149, prices[5]) | IndexError: list index out of range (chương trình dừng) |

Lỗi sập chương trình xảy ra tại k = 4 vì vòng lặp for k in range(len(prices)): đi tới k = 4 và đọc prices[5], vượt quá chỉ số cuối cùng là 4.

## 2. Lỗi với giá bằng nhau

- Nếu chỉ sửa phạm vi vòng lặp từ range(len(prices)) thành range(len(prices) - 1) mà giữ nguyên phép so sánh cũ, list [75, 99, 99, 129, 149] đếm được 1 cặp lệch (cặp (99, 99) ở k = 1).
- Vì bad = 1 khác 4 và khác 0 nhưng thỏa bad <= 2, hàm choose_algorithm gợi ý sai thành "Gần xếp xong: Insertion sort" thay vì "Đã xếp: không cần xếp".
- Dòng gây ra lỗi này là dòng 5: if prices[k] >= prices[k + 1]: (dùng >= thay vì >, khiến cặp giá bằng nhau bị tính nhầm là sai thứ tự).

## 3. Lỗi với list một phần tử

- Với list [120], sau khi sửa phạm vi vòng lặp thì bad = 0, còn len(prices) - 1 = 1 - 1 = 0.
- Trong choose_algorithm, nhánh if bad == len(prices) - 1: (dòng 13) đứng trước nhánh if bad == 0: (dòng 15). Hai điều kiện cùng đúng tại giá trị 0 nên chương trình rẽ vào nhánh đầu tiên và trả về "Xếp ngược: đảo list".
- Cách sửa mà không thêm trường hợp riêng cho list một phần tử: đổi chỗ hai nhánh if đầu tiên, xét if bad == 0: trước rồi mới xét if bad == len(prices) - 1:. Khi đó cả list rỗng [] (bad = 0, len - 1 = -1) lẫn list một phần tử [120] (bad = 0, len - 1 = 0) đều khớp nhánh bad == 0 và trả về "Đã xếp: không cần xếp".

## 4. Danh sách lỗi và dữ liệu làm lộ

Có tổng cộng 3 lỗi:

| Lỗi | Dòng | Dữ liệu làm lộ |
|---|---|---|
| Lệch biên vòng lặp trong count_out_of_order, gây IndexError khi đọc prices[k + 1] | Dòng 4: for k in range(len(prices)): (sửa thành range(len(prices) - 1)) | [120] (list 1 phần tử: k = 0 đã đọc prices[1]; list rỗng [] có range(0) rỗng nên không vào vòng lặp) |
| Dùng >= thay vì > nên đếm nhầm cặp giá bằng nhau là lệch thứ tự | Dòng 5: if prices[k] >= prices[k + 1]: (sửa thành >) | [20, 20] (đếm ra 1 thay vì 0; nếu chỉ còn lỗi này thì gợi ý sai thành "Xếp ngược: đảo list", còn với [75, 99, 99, 129, 149] gợi ý sai thành "Gần xếp xong: Insertion sort") |
| Đặt nhánh kiểm tra xếp ngược trước nhánh kiểm tra đã xếp trong choose_algorithm | Dòng 13–16: if bad == len(prices) - 1: đặt trước if bad == 0: | [120] (bad = 0 trùng len(prices) - 1 = 0 nên trả về "Xếp ngược: đảo list" thay vì "Đã xếp: không cần xếp") |

## 5. List xếp ngược

- Một list xếp ngược hoàn toàn (giảm chặt) gồm n phần tử (n >= 1) có đúng n - 1 cặp kề nhau sai thứ tự (riêng list rỗng [] có 0 cặp).
- Chỉ cần đảo list (đổi chỗ đối xứng từ hai đầu vào giữa) vì tốn 0 phép so sánh giữa các phần tử và chỉ cần n // 2 lần hoán đổi, độ phức tạp O(n). Với n = 1.000 chỉ cần 500 lần đổi chỗ.
- Bubble sort (kể cả có cờ dừng sớm) trên list xếp ngược không dừng sớm ở lượt nào, phải chạy đủ n * (n - 1) / 2 phép so sánh và cùng số lần hoán đổi, độ phức tạp O(n^2). Với n = 1.000, Bubble sort tốn 1.000 * 999 / 2 = 499.500 phép so sánh (và 499.500 lần đổi chỗ — gấp 999 lần số lần đổi chỗ của đảo list).

## 6. Chi phí đo trước

- count_out_of_order duyệt qua đúng n - 1 cặp kề nhau nên tốn n - 1 phép so sánh (với n >= 1; list rỗng tốn 0 phép so sánh), độ phức tạp thời gian O(n) và bộ nhớ phụ O(1).
- Trên list gần xếp xong như [75, 129, 99, 149, 199] (n = 5, 1 cặp kề lệch), riêng Insertion sort chỉ tốn 5 phép so sánh (1 + 2 + 1 + 1) và 1 lần dịch; việc đo trước tốn thêm 4 phép so sánh (n - 1), tức tăng gần gấp đôi từ cỡ n lên cỡ 2n nhưng vẫn giữ bậc tuyến tính O(n).
- Với dữ liệu thực tế lớn chưa biết trước trạng thái, việc đo trước vẫn rất đáng: chi phí chỉ là một lượt duyệt tuyến tính rẻ, đổi lại tránh xếp lại list đã xếp, đảo trực tiếp list xếp ngược (O(n) thay vì O(n^2)) và chuyển list xáo trộn sang sorted() (O(n log n) thay vì Insertion sort O(n^2)). Ngược lại, nếu đã biết chắc list nhỏ và gần xếp xong thì gọi thẳng Insertion sort sẽ đỡ tốn thêm n - 1 phép so sánh đo trước.

## 7. Một cặp lệch mà vẫn tốn nhiều

- Ví dụ theo gợi ý (phần tử nhỏ nhất đứng cuối) với n = 6: [20, 30, 40, 50, 60, 10].
  - Trong 5 cặp kề nhau chỉ có duy nhất 1 cặp sai thứ tự là (60, 10), nên count_out_of_order trả về 1 ("Gần xếp xong: Insertion sort").
  - Khi chạy Insertion sort (đếm phép so sánh phần tử mảng với key):
    - i = 1 (key = 30): 1 phép so sánh (20 > 30 sai), 0 dịch.
    - i = 2 (key = 40): 1 phép so sánh (30 > 40 sai), 0 dịch.
    - i = 3 (key = 50): 1 phép so sánh (40 > 50 sai), 0 dịch.
    - i = 4 (key = 60): 1 phép so sánh (50 > 60 sai), 0 dịch.
    - i = 5 (key = 10): 5 phép so sánh (60, 50, 40, 30, 20 đều lớn hơn 10), 5 lần dịch.
  - Tổng cộng: 1 + 1 + 1 + 1 + 5 = 9 phép so sánh và 5 lần dịch (tổng quát 2n - 3 phép so sánh). So sánh nhanh với list lệch 1 cặp nằm kề [10, 30, 20, 40, 50, 60] chỉ tốn 6 phép so sánh và 1 lần dịch.
- Mở rộng thêm: ngay cả một list khác cũng chỉ có 1 cặp lệch là [40, 50, 60, 10, 20, 30] (hai nửa đã xếp nhưng ghép ngược nhau, chỉ gãy tại (60, 10)) còn khiến Insertion sort tốn tới 1 + 1 + 3 + 4 + 4 = 13 phép so sánh và 9 lần dịch. Điều này cho thấy số cặp kề lệch chỉ là thước đo nhanh, chưa phản ánh hết quãng đường phần tử phải dịch chuyển.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Rỗng: [] | 0 \| Đã xếp: không cần xếp | 0 \| Đã xếp: không cần xếp |
| Một phần tử: [120] | 0 \| Đã xếp: không cần xếp | 0 \| Đã xếp: không cần xếp |
| Hai phần tử bằng nhau: [20, 20] | 0 \| Đã xếp: không cần xếp | 0 \| Đã xếp: không cần xếp |
| Hai phần tử giảm dần: [20, 10] | 1 \| Xếp ngược: đảo list | 1 \| Xếp ngược: đảo list |
| Có giá trùng đã xếp: [75, 99, 99, 129, 149] | 0 \| Đã xếp: không cần xếp | 0 \| Đã xếp: không cần xếp |
| Xáo trộn: [259, 99, 389, 149, 459, 129] | 3 \| Xáo trộn: sorted() | 3 \| Xáo trộn: sorted() |

(Ghi chú thêm: bộ xáo trộn [9, 1, 8, 2, 7, 3] trong test_chon_cach_xep.py cũng trả về 3 \| Xáo trộn: sorted().)