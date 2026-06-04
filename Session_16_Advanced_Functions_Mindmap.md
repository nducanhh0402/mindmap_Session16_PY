# 🧠 MINDMAP: SESSION 16 - CÁC HÀM NÂNG CAO (LÝ THUYẾT)

## 📌 1. CÁC HÀM XỬ LÝ CHUỖI (STRING FUNCTIONS)
Chuỗi (String) trong Python là bất biến (immutable), do đó các hàm biến đổi chuỗi đều trả về một chuỗi mới chứ không thay đổi chuỗi gốc.

* ### 🛠️ Nhóm biến đổi chữ hoa / chữ thường
    * **`upper()`**
        * *Chức năng:* Chuyển đổi toàn bộ ký tự trong chuỗi thành chữ hoa.
        * *Ví dụ:* `"python".upper()` $ightarrow$ `"PYTHON"`
    * **`lower()`**
        * *Chức năng:* Chuyển đổi toàn bộ ký tự trong chuỗi thành chữ thường.
        * *Ví dụ:* `"PyThOn".lower()` $ightarrow$ `"python"`
    * **`capitalize()`**
        * *Chức năng:* Viết hoa ký tự đầu tiên của toàn bộ chuỗi và chuyển tất cả ký tự còn lại thành chữ thường.
        * *Ví dụ:* `"hello WORLD".capitalize()` $ightarrow$ `"Hello world"`
    * **`title()`**
        * *Chức năng:* Viết hoa ký tự đầu tiên của mỗi từ trong chuỗi (sau khoảng trắng hoặc ký tự đặc biệt).
        * *Ví dụ:* `"hoc python nang cao".title()` $ightarrow$ `"Hoc Python Nang Cao"`
    * **`swapcase()`**
        * *Chức năng:* Đảo ngược kiểu chữ: chữ thường thành chữ hoa và ngược lại.
        * *Ví dụ:* `"PyThOn".swapcase()` $ightarrow$ `"pYtHoN"`

* ### ✂️ Nhóm cắt, tách và nối chuỗi
    * **`split(separator, maxsplit)`**
        * *Chức năng:* Tách chuỗi thành một danh sách (List) các chuỗi con dựa trên ký tự phân tách (`separator`). Nếu không truyền, mặc định là khoảng trắng.
        * *Ví dụ:* `"A-B-C".split("-")` $ightarrow$ `['A', 'B', 'C']`
    * **`join(iterable)`**
        * *Chức năng:* Nối các phần tử của một danh sách (hoặc cấu trúc lặp như tuple, set) thành một chuỗi duy nhất thông qua một chuỗi liên kết.
        * *Ví dụ:* `"-".join(['A', 'B', 'C'])` $ightarrow$ `"A-B-C"`
    * **`strip(chars)`**
        * *Chức năng:* Loại bỏ khoảng trắng thừa (hoặc các ký tự chỉ định trong `chars`) ở cả hai đầu của chuỗi.
        * *Ví dụ:* `"  hello  ".strip()` $ightarrow$ `"hello"`
    * **`lstrip()` / `rstrip()`**
        * *Chức năng:* Loại bỏ khoảng trắng thừa (hoặc ký tự chỉ định) chỉ ở phía bên trái (`lstrip`) hoặc bên phải (`rstrip`).
        * *Ví dụ:* `"  hi".lstrip()` $ightarrow$ `"hi"`

* ### 🔍 Nhóm tìm kiếm và thay thế
    * **`find(sub, start, end)`**
        * *Chức năng:* Tìm kiếm vị trí (chỉ số - index) xuất hiện đầu tiên của chuỗi con `sub`. Trả về `-1` nếu không tìm thấy.
        * *Ví dụ:* `"abcdef".find("c")` $ightarrow$ `2`
    * **`index(sub, start, end)`**
        * *Chức năng:* Tương tự như `find()`, nhưng sẽ ném ra lỗi ngoại lệ `ValueError` nếu không tìm thấy chuỗi con.
    * **`replace(old, new, count)`**
        * *Chức năng:* Tìm kiếm và thay thế tất cả (hoặc một số lượng `count` chỉ định) chuỗi `old` bằng chuỗi `new`.
        * *Ví dụ:* `"apple".replace("p", "m")` $ightarrow$ `"ammle"`
    * **`count(sub, start, end)`**
        * *Chức năng:* Đếm số lần xuất hiện không chồng chéo của chuỗi con `sub` trong chuỗi mẹ.
        * *Ví dụ:* `"banana".count("an")` $ightarrow$ `2`

* ### ❓ Nhóm kiểm tra định dạng (Trả về True / False)
    * **`startswith(prefix)`**
        * *Chức năng:* Kiểm tra xem chuỗi có bắt đầu bằng chuỗi `prefix` hay không.
    * **`endswith(suffix)`**
        * *Chức năng:* Kiểm tra xem chuỗi có kết thúc bằng chuỗi `suffix` hay không.
    * **`isalpha()`**
        * *Chức năng:* Trả về `True` nếu chuỗi chỉ chứa các ký tự chữ cái (A-Z, a-z) và có ít nhất một ký tự.
    * **`isdigit()`**
        * *Chức năng:* Trả về `True` nếu chuỗi chỉ chứa các ký tự số (0-9).
    * **`isalnum()`**
        * *Chức năng:* Trả về `True` nếu chuỗi chỉ chứa chữ cái và/hoặc chữ số, không chứa ký tự đặc biệt hay khoảng trắng.

---

## 📌 2. CÁC HÀM XỬ LÝ LIST (LIST FUNCTIONS & METHODS)
List trong Python là một cấu trúc dữ liệu có thể thay đổi (mutable), do đó các phương thức (methods) đa số sẽ tác động trực tiếp lên chính list gốc.

* ### ➕ Nhóm thêm phần tử
    * **`append(item)`**
        * *Chức năng:* Thêm một phần tử `item` vào vị trí cuối cùng của danh sách.
        * *Ví dụ:* `[1, 2].append(3)` $ightarrow$ `[1, 2, 3]`
    * **`insert(index, item)`**
        * *Chức năng:* Chèn phần tử `item` vào một vị trí `index` xác định. Các phần tử đứng sau sẽ bị đẩy lùi về sau.
        * *Ví dụ:* `['a', 'c'].insert(1, 'b')` $ightarrow$ `['a', 'b', 'c']`
    * **`extend(iterable)`**
        * *Chức năng:* Mở rộng list hiện tại bằng cách thêm lần lượt tất cả các phần tử của một cấu trúc lặp khác (`iterable` như list, tuple) vào cuối.
        * *Ví dụ:* `[1, 2].extend([3, 4])` $ightarrow$ `[1, 2, 3, 4]`

* ### ➖ Nhóm xóa phần tử
    * **`remove(item)`**
        * *Chức năng:* Xóa phần tử đầu tiên được tìm thấy có giá trị bằng `item`. Trả về lỗi `ValueError` nếu không tồn tại.
        * *Ví dụ:* `[1, 2, 1].remove(1)` $ightarrow$ `[2, 1]`
    * **`pop(index)`**
        * *Chức năng:* Xóa và trả về phần tử tại vị trí `index` chỉ định. Nếu không truyền `index`, mặc định sẽ xóa và trả về phần tử cuối cùng.
        * *Ví dụ:* `val = [10, 20].pop()` $ightarrow$ `val = 20`, list còn `[10]`
    * **`clear()`**
        * *Chức năng:* Xóa toàn bộ các phần tử trong danh sách, biến list thành list rỗng `[]`.

* ### 🔄 Nhóm sắp xếp và đảo ngược
    * **`sort(key, reverse)`**
        * *Chức năng:* Sắp xếp các phần tử trong list theo thứ tự tăng dần (mặc định) hoặc giảm dần (`reverse=True`). Thay đổi trực tiếp trên list gốc.
        * *Ví dụ:* `a = [3, 1, 2]; a.sort();` $ightarrow$ `a = [1, 2, 3]`
    * **`reverse()`**
        * *Chức năng:* Đảo ngược hoàn toàn thứ tự các phần tử hiện tại trong list (không phải là sắp xếp ngược, chỉ đơn thuần lật ngược danh sách).

* ### 📊 Nhóm thống kê và đo lường (Hàm tích hợp - Built-in Functions)
    * **`len(list)`**
        * *Chức năng:* Trả về số lượng phần tử (độ dài) của danh sách.
    * **`count(item)`**
        * *Chức năng:* Đếm số lần xuất hiện của phần tử có giá trị `item` trong list.
    * **`index(item)`**
        * *Chức năng:* Trả về chỉ số vị trí xuất hiện đầu tiên của `item`.
    * **`max(list)` / `min(list)`**
        * *Chức năng:* Tìm và trả về phần tử có giá trị lớn nhất / nhỏ nhất trong danh sách.
    * **`sum(list)`**
        * *Chức năng:* Tính tổng tất cả các phần tử số trong list.

---
*Gợi ý: Bạn có thể copy toàn bộ nội dung file `.md` này dán vào mục Import của phần mềm XMind hoặc GitMind để tự động dựng thành một sơ đồ tư duy trực quan dạng hình ảnh.*
