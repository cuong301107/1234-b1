# Phân tích lỗi: chồng thùng hàng trên kệ

## 1. Chạy tay kịch bản với mã hiện tại

| Thao tác | _items sau thao tác | Trả về |
|---|---|---|
| push TH01 | ['TH01'] | Không |
| push TH02 | ['TH01', 'TH02'] | Không |
| push TH03 | ['TH01', 'TH02', 'TH03'] | Không |
| peek | ['TH01', 'TH02', 'TH03'] | TH01 |
| pop | ['TH02', 'TH03'] | TH01 |
| pop | ['TH03'] | TH02 |
| pop | [] | TH03 |
| peek trên chồng rỗng | [] | IndexError("ngăn xếp rỗng") sau khi sửa |

Mã hiện tại coi TH01 ở đầu list là đỉnh, nhưng thùng được thêm sau nên phải nằm ở cuối list mới là đỉnh
Sau khi sửa, đỉnh là TH03 và pop ra TH03 trước

## 2. Đỉnh ở đầu hay cuối list; push và pop

Mã hiện tại đặt đỉnh ở đầu list, vì peek và pop(0) đều truy cập chỉ số 0
Sau khi sửa, đỉnh ở cuối list
push dùng append và pop dùng pop() cùng làm việc ở cuối list
Hai thao tác cùng đầu không dịch tham chiếu và tạo đúng LIFO, khi đẩy phần tử sau cùng thì phần tử đó nằm trên cùng và được lấy ra trước

## 3. Số tham chiếu dịch; Big-O trước và sau khi sửa

Với chồng n thùng, pop(0) cũ dịch n - 1 tham chiếu
Lấy hết n thùng tốn khoảng (n - 1) + (n - 2) + ... + 1 = n(n - 1)/2 lần dịch, nên pop(0) là O(n), lấy hết là O(n²)
Sau khi pop ở cuối, mỗi pop trung bình O(1), lấy hết n thùng là O(n)

## 4. peek trên chồng rỗng

peek cũ truy cập self._items[0] mà không kiểm tra rỗng, nên Python báo list index out of range
Sau khi sửa, peek kiểm tra is_empty trước rồi nêu IndexError("ngăn xếp rỗng")

## 5. Các thứ tự lấy ra có thể với 3 thùng

Với ba thùng và được phép push, pop xen kẽ, năm thứ tự lấy ra là TH01 TH02 TH03, TH01 TH03 TH02, TH02 TH01 TH03, TH02 TH03 TH01 và TH03 TH02 TH01
Thứ tự TH01 TH02 TH03 xảy ra được bằng cách push TH01, pop TH01, push TH02, pop TH02, push TH03, pop TH03
Trong kịch bản yêu cầu chỉ push cả ba rồi lấy hết, thứ tự bắt buộc là TH03 TH02 TH01

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi |
|---|---|
| Chồng rỗng | peek và pop đều nêu IndexError("ngăn xếp rỗng"), size bằng 0 |
| Một thùng TH01 | push TH01; peek TH01; pop TH01; is_empty True |
| Push sau khi đã pop | push TH01 TH02, pop TH02, push TH09, peek TH09, pop TH09 |
| Peek hai lần liên tiếp | peek TH02 cả hai lần và size vẫn bằng 2 |

## 7. Cài bằng chuỗi nút

Nếu đổi sang chuỗi nút, đỉnh nên đặt ở head
Đỉnh ở head giúp push và pop đều chạm nút đầu rồi cập nhật liên kết trong O(1), không cần duyệt tới tail
Máy quét không phải sửa giao diện hay đặc tả của push, pop, peek, is_empty và size
Nội dung cài bên trong các phương thức push, pop và peek phải bám theo head mới
