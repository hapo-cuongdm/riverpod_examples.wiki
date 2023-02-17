- Tạo ra value
- Sử dụng khi:
  + expose giá trị vào provider khác (như repository, httpclient)
  + là 1 cách để test hoặc widgets để ghi đè giá trị
  + Provider caching dữ liệu:
  + Provider caching synchronous toán tử khi kết hợp với ref.watch, VD: filter list todo
  + giảm rebuild provider, widget mà không phải sử dụng select
  + kể cả khi Provider được tính toán lại (đặc biệt khi sử dụng ref.watch), nó sẽ không update widget/provider lắng nghe nó trừ phi giá trị thay đổi.
