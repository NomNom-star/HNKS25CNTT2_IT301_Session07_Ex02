# Phân tích lỗi: danh sách phát Zing MP3

## 1. Danh sách sau từng lệnh add_last (mã hiện tại)

Trong mã cũ, `add_last()` chỉ nối node mới vào `self.tail.next` nhưng không cập nhật `self.tail`.

| Sau lệnh | Các node có thể đi tới từ `head` | `tail` đang trỏ tới |
|---|---|---|
| `add_last("ZM001")` | `head -> ZM001 -> None` | `ZM001` |
| `add_last("ZM002")` | `head -> ZM001 -> ZM002 -> None` | `ZM001` |
| `add_last("ZM003")` | `head -> ZM001 -> ZM003 -> None` | `ZM001` |

Sau lệnh thứ hai, `tail` vẫn trỏ tới node `ZM001`, không phải node `ZM002`.

## 2. Vì sao ZM002 biến mất?

Sau khi thêm `ZM002`, node `ZM001.next` trỏ tới `ZM002`, nhưng `tail` vẫn trỏ tới `ZM001`.

Khi thêm `ZM003`, câu lệnh `self.tail.next = node` thực chất gán lại `ZM001.next = ZM003`. Liên kết từ `ZM001` tới `ZM002` bị ghi đè.

Vì vậy, `ZM002` không còn được node nào trong danh sách trỏ tới và không thể đi tới từ `head`. Node này bị tách khỏi danh sách.

## 3. Dòng lệnh cần thêm trong add_last, và thêm ở nhánh nào

Trong nhánh `else` (danh sách không rỗng), sau câu lệnh:

```python
self.tail.next = node
```

cần thêm:

```python
self.tail = node
```

Như vậy, `tail` luôn được cập nhật để trỏ tới node cuối cùng vừa thêm.

## 4. head và tail của morning sau add_first("ZM010")

Ban đầu danh sách `morning` rỗng nên `head = None`, `tail = None`, `size = 0`.

Sau `morning.add_first("ZM010")` theo mã cũ:

```text
head
 |
ZM010 -> None

tail = None
size = 0
```

`head` trỏ tới node `ZM010`, nhưng `tail` vẫn là `None`.

## 5. Vì sao self.tail.next = node báo AttributeError?

Khi gọi `morning.add_last("ZM011")`, điều kiện `self.head is None` là sai vì `head` đang trỏ tới `ZM010`. Chương trình đi vào nhánh `else`.

Tuy nhiên, `self.tail` vẫn là `None`, nên câu lệnh `self.tail.next = node` tương đương với `None.next = node`. Python không thể truy cập thuộc tính `next` của `None`, do đó phát sinh:

```text
AttributeError: 'NoneType' object has no attribute 'next'
```

## 6. add_first cần làm thêm gì khi danh sách đang rỗng?

Sau khi tạo node và gán `self.head = node`, cần kiểm tra danh sách có đang rỗng hay không. Nếu `self.tail is None` thì gán `self.tail = node`.

Node đầu tiên phải đồng thời là node đầu (`head`) và node cuối (`tail`).

## 7. Vì sao số bài là 3? Phương thức nào quên tăng size?

`add_last()` có `self.size += 1`, còn `add_first()` không có câu lệnh này.

Vì vậy, khi thêm `ZM000` bằng `add_first()`, số bài không tăng. Chương trình chỉ đếm được 3 thay vì 4.

Cần thêm `self.size += 1` vào `add_first()` để mọi thao tác thêm đều tăng số bài lên 1.

## 8. Sau khi sửa, hai thao tác còn là O(1) không? Vì sao?

Có. Cả `add_first()` và `add_last()` đều là O(1).

- `add_first()` chỉ tạo một node, cập nhật một vài con trỏ (`head`, có thể là `tail`) và tăng `size`.
- `add_last()` chỉ tạo một node, nối node đó vào `tail`, cập nhật `tail` và tăng `size`.

Các thao tác này không cần duyệt qua danh sách. Vì vậy, thời gian thực hiện không phụ thuộc vào số lượng bài hát.
