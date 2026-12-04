# Phân tích lỗi: chia lô đơn hàng cho kho

## 1. Kiểu dữ liệu của batch / 2; biểu thức chia đôi làm tròn lên
1.
Phép chia batch cho 2 trả về kiểu float
2.
Phép // là phép chia lấy phần nguyên

Biểu thức (batch + 1) // 2 dùng để chia đôi và làm tròn lên

Với 625 đơn, kết quả là 313 và 312, tổng vẫn bằng 625
## 2. Chạy tay 1.000 đơn, sức chứa 500
| Lượt | batch trước | Điều kiện batch >= capacity | batch sau |
    1       1000	    1000 >= 500                     500
    2	    500	        500 >= 500 	                    250

Tại vì ở lượt thứ hai, lô đã có đúng 500 đơn. Theo đề bài, lô bằng sức chứa thì không cần chia tiếp
Nhưng chương trình vẫn chia vì sử dụng dấu >=

Cách sửa điều kiện:
Thay:
while batch >= capacity:

Bằng:
while batch > capacity:

## 3. Vì sao capacity = 0 làm vòng lặp không dừng
Vì capacity = 0, điều kiện luôn đúng khi batch không âm
Nếu sử dụng phép /, giá trị giảm dần
| Lượt | batch |
 1        100
 2        50
 n        n

Nó tiến gần về 0 nhưng không bằng 0

Nếu dùng phép chia nguyên //, giá trị sẽ về 0, nhưng khi đó:
0 >= 0

vẫn đúng tại vì có dấu >=. Chương trình tiếp tục chia 0 cho 2 và nhận 0 mãi mãi

Kiểm tra cần thêm trước vòng lặp:
Cần phải kiểm tra capacity <= 0 trước vòng lặp và trả về None

## 4. Số lần chia đôi theo n
| n |         Số lần chia |
  1.000             1
  10.000            5
  100.000           8
  1.000.000         11

## 5. Vì sao là O(log n)
Trong bài, mỗi vòng lặp đều thực hiện thao tác chia đôi:
batch = (batch + 1) // 2

Chỉ cần 11 lần chia để đạt sức chứa 500

Vì vậy, độ phức tạp thời gian là:
O(log n)

Vì sao không cần ghi cơ số log?
Trong Big-O, logarit với các cơ số khác nhau chỉ khác nhau một hằng số nhân. Big-O bỏ qua hằng số nhân nên chỉ cần ghi O(log n)

## 6. Ước lượng với 8.000.000 đơn
Em ước lượng là cần 14 lần chia