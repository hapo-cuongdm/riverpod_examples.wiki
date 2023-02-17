- là 1 cách để thay đổi state, đơn giản hơn StateNotifierProvider, được thiết kế để tránh việc viết StateNotifier class cho những trường hợp đơn giản
- Các loại StateProvider: enum, String, boolean, số
- Không sử dụng khi:
  + state cần validate logic
  + state là 1 object phức tạp (custom class, list map, . . .)
  + logic để thay đổi state phức tạp hơn count++
- Update state dựa vào giá trị trước:
- có thể dùng hàm update
