# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ

dòng prices.sort(reverse=True) làm thay đổi thứ tự niêm yết 
Viết lại:
def top_prices(prices, k):
    ranked = sorted(prices, reverse=True)
    return ranked[:k]

## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)
Thì ranked sẽ nhận giá trị None vì .sort() sửa danh sách tạm thời , không trả về danh sách mới

## 3. Bản sao trong average_price
copy = prices[:] tạo một danh sách mới chứa 100.000 tham chiếu phần tử khi gian hàng có 100.000 sản phẩm 
Hàm chỉ dùng để đọc và tính giá total nên không cần bản sao
Bộ nhớ phụ trước khi sửa là O(n); sau khi sửa là O(1)

## 4. ZeroDivisionError và cách sửa
hàm báo lỗi vì không thể dùng 0 chia cho n, chỉ cần thêm câu điều kiện if total = 0 lên trước và trả về giá trị None, nếu không phải 0 thì else

## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết

discounted = prices không tạo list mới vì cả hai tên cùng tham chiếu một list giống nhau, lệnh discounted[i] ghi giá đã giảm vào list đó, làm thay đổi giá niêm yết.

## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)

tính giá sau giảm lần lượt rồi đưa trực tiếp vào min, không lưu cả danh sách giá sau giảm. Chỉ cần giữ giá hiện tại và giá nhỏ nhất, nên bộ nhớ phụ là O(1)

## 7. Bảng độ phức tạp sau khi sửa

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `top_prices` | O(n log n) | O(n) |
| `average_price` | O(n) | O(1) |
| `cheapest_after_discount` | O(n) | O(1) |