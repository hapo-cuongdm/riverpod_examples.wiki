- tạo ra 1 cách để thay đổi state, đơn giản hơn StateNotifierProvider, được thiết kế để tránh việc viết StateNotifier class cho những trường hợp đơn giản.
- StateProvider sinh ra để cho phép thay đổi các biến đơn giản bởi UI.
- Các loại state của StateProvider: enum (ex: loại filter), String (ex: dữ liệu raw của text field), boolean(ex: checkbox), số (ex: số phân trang hoặc form field age)
- Không sử dụng khi:
  + state cần validate logic
  + state là 1 object phức tạp (custom class, list map, . . .)
  + logic để thay đổi state phức tạp hơn count++
- Với các trường hợp nâng cao hơn, cần sử dụng StateNotifierProvider
- Update state dựa vào giá trị trước: có thể dùng hàm update
