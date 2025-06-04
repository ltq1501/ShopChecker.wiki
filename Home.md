### Hướng dẫn 3 bước tìm cookie riot account
- Nếu bạn muốn đăng nhập mà không gửi mật khẩu, vì bạn đăng nhập bằng Google/Facebook/Apple hoặc đơn giản là bạn không muốn mạo hiểm, bạn có thể đăng nhập bằng cookie của mình, vì đó là tất cả các bot cần tìm kiếm cửa hàng hàng ngày của bạn.

- Cookies cũng sử dụng một luồng auth thay thế, vì vậy nếu /đăng nhập không hoạt động vì một số lý do, hãy thử xem nếu /cookie hoạt động thay thế.

- Điều đó đang được nói, cookie của bạn vẫn có thể được sử dụng để đăng nhập vào tài khoản của bạn giống như mật khẩu của bạn, cả trong trò chơi và trên trang web, và theo một số cách, chúng không an toàn vì chúng bỏ qua 2FA.

**## How to get your Riot cookies:**
Có thể lấy từ **Chrome, Edge, Opera**,... nhưng không hoạt động với Firefox, bởi vì nó không hiển thị toàn bộ cookie của bạn nếu chúng quá dài.

**Bước 1**, truy cập [account.riotgames.com](https://account.riotgames.com/) và đảm bảo bạn đã đăng nhập. Ngoài ra, hãy chắc chắn rằng bạn đã đánh dấu hãy nhớ tôi khi bạn đăng nhập, nếu không nó sẽ đăng nhập và bạn sẽ bị out khỏi bot sau 24h!

**Bước 2**, mở một tab mới và truy cập link: [https://auth.riotgames.com/](https://auth.riotgames.com/)

**Bước 3**, Chọn Inspect hoặc `F12`, vào mục `Network`, nhấn `F5` để reload lại và bạn sẽ thấy **auth.riotgames.com** hiện ra
![image](https://github.com/user-attachments/assets/629f9169-e6a5-43de-b353-76458acf1990)

Trong cửa sổ mới xuất hiện, cuộn tất cả các đoạn xuống đoạn được gọi là `Request Headers` và tìm tiêu đề `cookie`.
![image](https://github.com/user-attachments/assets/146464e3-e03c-411a-8c80-e820b32b2ea3)

Và đó là 3 bước tìm cookie của bạn, sau đó bạn có thể sử dụng chúng với lệnh /cookie.