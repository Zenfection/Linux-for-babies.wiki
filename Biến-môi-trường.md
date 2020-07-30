# Biến môi trường

## 1. Sử dụng Terminal

Trước khi đọc tiếp, bạn hãy mở terminal. Tất cả Linux đều đi với Terminal mặc định.

Đây là một số cách mở Terminal:

- Nhấn giữ **&lt;mark&gt;&lt;u&gt;Ctrl+Alt+T&lt;/u&gt;&lt;/mark&gt;**
- nhấn click phải ở bất kỳ đâu (thự mục/desktop) và chọn **&lt;mark&gt;&lt;u&gt;Open Terminal&lt;/u&gt;&lt;/mark&gt;**
- Nhấn nút **&lt;mark&gt;&lt;u&gt;Super&lt;/u&gt;&lt;/mark&gt;** (nút Win trong Window) rồi tìm và mở **Terminal**

Bây giờ sau khi mở Terminal, hãy gõ:

```shell
echo &quot;Linus is the best!!!&quot;
```

Bạn sẽ thấy màn hình terminal trả về:

```textile
Linux is the best!!!
```

Bạn đã thực hiện xong dòng lệnh đầu tiên của Linux, thật tuyệt vời 🎉🎉

Với **&lt;mark&gt;&lt;u&gt;echo&lt;/u&gt;&lt;/mark&gt;**, bất kỳ chuỗi nào truyền vào sẽ được in ra trong **shell**

&gt; 💡Mặc dù dấu ngoặc kép (&quot;&quot;) không bắt buộc, nhưng tôi khuyết khích bạn dùng chúng. Nếu bạn bỏ nó, shell sẽ hiểu nhầm đó là câu lệnh thay vì văn bản

---

## 2.Biến

Hãy nghĩ rằng biến **(variable)** như 1 cái hộp

Chúng dùng để chứa thông tin. để dễ dàng nhận biết chúng, bạn đặt 1 nhãn tên lên chúng

```shell
best_app=&quot;Enki&quot;
```

&gt; 💡Không được thêm bất kỳ khoảng trắng nào xung quanh **&lt;mark&gt;=&lt;/mark&gt;**, nếu không bạn sẽ gặp lỗi **&lt;mark&gt;&lt;u&gt;&quot;Command not found&quot;&lt;/u&gt;&lt;/mark&gt;**.

![Ảnh chụp Màn hình 20200719 lúc 161529png](https://raw.githubusercontent.com/Zenfection/Image/master/2020/07/19-16-15-36-A%CC%89nh%20chu%CC%A3p%20Ma%CC%80n%20hi%CC%80nh%202020-07-19%20lu%CC%81c%2016.15.29.png)

Để in biến đó, bạn xem dưới đây:

```shell
Best_OS=&quot;PopOS&quot;
echo $Best_OS
#PopOS
```

&gt; 💡Bạn cần thêm ký hiệu **$** trước tên biến mà bạn cần lấy giá trị

---

## 3.Biến môi trường

Biến môi trường **(Environment variable)** là một biến có sẵn cho tất cả quá trình đang chạy trong **shell**.

&gt; 💡Bạn có thể nghĩ rằng biến môi trường giống với [**biến toàn cục**](https://vi.wikipedia.org/wiki/Biến_toàn_cục) **(global variables)**.

Linux chứa rất nhiều **biến môi trường** mặc định.

&gt; 💡Biến môi trường luôn luôn đặt tên với chữ IN HOA, phân biệt chúng với các biến thông thường **(regular variables)**

**Ví dụ**: **&lt;mark&gt;&lt;u&gt;HOME&lt;/u&gt;&lt;/mark&gt;** là một biến môi trường giữ thư mục home của user

Sử dụng lệnh **&lt;mark&gt;&lt;u&gt;env&lt;/u&gt;&lt;/mark&gt;** để xem danh sách tất cả biến môi trường hiện tại

![Ảnh chụp Màn hình 20200719 lúc 163043png](https://raw.githubusercontent.com/Zenfection/Image/master/2020/07/19-16-30-48-A%CC%89nh%20chu%CC%A3p%20Ma%CC%80n%20hi%CC%80nh%202020-07-19%20lu%CC%81c%2016.30.43.png)

Nếu bạn biết tên của biến bạn đang tìm kiếm, hãy sử dụng lệnh **&lt;mark&gt;&lt;u&gt;echo&lt;/u&gt;&lt;/mark&gt;** để xuất nó ra

---

## 4.Biến môi trường chung

Trong Linux (hoặc một số hệ điều hành nhân **Unix** khác như **MacOS**), có những biến môi trường chung gồm:

- &lt;mark&gt;**&lt;u&gt;HOME&lt;/u&gt;**&lt;/mark&gt; , nó chứa thư mục home của người dùng **(user)** hiện tại. Đó là cấp cao nhất của tất cả thư mục khác
- &lt;mark&gt;&lt;u&gt;**PATH**&lt;/u&gt;&lt;/mark&gt; , nó chứa tất cả danh sách của thư mục nơi tìm kiếm các dòng lệnh, Khi người dùng gõ &lt;u&gt;**&lt;mark&gt;echo&lt;/mark&gt;**&lt;/u&gt; chương trình sẽ gọi là lệnh trong thư mục **&lt;u&gt;&lt;mark&gt;PATH&lt;/mark&gt;&lt;/u&gt;** và thực thi nó
- **&lt;u&gt;&lt;mark&gt;PWD&lt;/mark&gt;&lt;/u&gt;**, viết tắt của **Present Working Directory** và giữ đường dẫn hiện tại bạn đang ở. Nó luôn luôn gọi là &quot;thư mục làm việc&quot; **(Working Directory)**
- **&lt;u&gt;&lt;mark&gt;EDITOR&lt;/mark&gt;&lt;/u&gt;**, nó chỉ định trình chỉnh sửa văn bản **(text editor)** mặc định
- **&lt;u&gt;&lt;mark&gt;LANG&lt;/mark&gt;&lt;/u&gt;** , nó chỉ định ngôn ngữ người dùng và các giá trị khác...

---

## 5. Cá nhân hoá môi trường của bạn

Nó khả thi cho mỗi người dùng tuỳ biến môi trường **&lt;mark&gt;&lt;u&gt;bash&lt;/u&gt;&lt;/mark&gt;** của họ bằng file &lt;mark&gt;**&lt;u&gt;.bashrc&lt;/u&gt;** &lt;/mark&gt;trong thư mục **home**.

Nếu file đó tồn tại, một trong những điều mà **bash** làm khi đã load và thực thi từng dòng lệnh file trên terminal

### Tuỳ biến chung:

- **Thay đổi terminal** mặc định bằng cách thay đổi màu và bổ sung thông tin
- **Sử dụng** &lt;u&gt;biệt hiệu&lt;/u&gt; **(alias)** để tạo các thao tác ngắn gọn cho các lệnh chung
- **Thay đổi hệ thống** mặc định, luôn luôn bằng cách thay đổi các biến môi trường như **&lt;mark&gt;&lt;u&gt;PATH&lt;/u&gt;&lt;/mark&gt;** và **&lt;mark&gt;&lt;u&gt;EDITOR&lt;/u&gt;&lt;/mark&gt;**

&gt; 💡Khi bạn tìm tòi làm thế nào để tuỳ biến shell của bạn, bạn nên thường xem thêm cả **&lt;mark&gt;&lt;u&gt;.bashrc&lt;/u&gt;&lt;/mark&gt;** và &lt;mark&gt;**&lt;u&gt;.bash_profile&lt;/u&gt;**&lt;/mark&gt;. Hầu hết các hệ thống đều thiết lập sao cho có sự khác nhau giữa 2 tệp này và bạn cũng có thể chỉnh sửa nó hoặc là 1 hiệu ứng khác giống vậy.

| [Bài trước đó](https://github.com/Zenfection/Linux/blob/master/1.Giới%20thiệu.md) | [Bài tiếp theo](https://github.com/Zenfection/Linux/blob/master/3.Vận%20dụng%20biến%20môi%20trường.md) |
| --- | --- |