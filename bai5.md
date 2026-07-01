# Bài 5: Bài Tập Sáng Tạo - Xây Dựng Workflow Tích Hợp

# 1. Thiết kế luồng (What & Why)

## Input

Hệ thống nhận các dữ liệu sau:

- orderAmount (double): Giá trị đơn hàng.
- isWeekend (boolean): Đơn hàng có phát sinh vào Thứ 7 hoặc Chủ Nhật hay không.
- isVip (boolean): Khách hàng có thuộc hạng VIP hay không.

---

## Output

- loyaltyPoints (int): Tổng số điểm thưởng sau khi áp dụng toàn bộ quy tắc nghiệp vụ.

---

## Business Rule

- Cứ mỗi **100.000 VNĐ** được **1 điểm**.
- Nếu mua hàng vào **Thứ 7 hoặc Chủ Nhật** thì **nhân đôi số điểm**.
- Nếu khách hàng là **VIP** thì cộng thêm **20% điểm** sau khi đã áp dụng các ưu đãi khác.
- Nếu giá trị đơn hàng nhỏ hơn 0 thì ném `IllegalArgumentException`.

---

## Luồng xử lý

```text
          +----------------------+
          | Nhập thông tin đơn hàng |
          +----------+-----------+
                     |
                     v
       amount < 0 ?
          |
      +---+----+
      |        |
    Yes       No
      |        |
Throw Exception
               |
               v
    Tính điểm cơ bản
    amount / 100000
               |
               v
     Có phải cuối tuần?
               |
      +--------+--------+
      |                 |
     Yes               No
      |                 |
   Nhân đôi điểm        |
      |                 |
      +--------+--------+
               |
               v
      Khách hàng VIP?
               |
      +--------+--------+
      |                 |
     Yes               No
      |                 |
 +20% điểm             |
      |                 |
      +--------+--------+
               |
               v
        Trả về điểm thưởng
```

---

# 2. Mega Prompt

```text
Đóng vai AI Solution Architect và Senior Java Developer.

Nhiệm vụ:
Thiết kế tính năng Loyalty Points cho hệ thống TechShop.

Business Rule:

- Cứ 100.000 VNĐ được 1 điểm.
- Nếu mua vào cuối tuần (Saturday hoặc Sunday) thì nhân đôi điểm.
- Sau khi áp dụng ưu đãi cuối tuần, nếu khách hàng là VIP thì cộng thêm 20% số điểm.
- Nếu giá trị đơn hàng âm thì ném IllegalArgumentException.

Yêu cầu:

1. Phân tích nghiệp vụ.
2. Viết class LoyaltyPointCalculator bằng Java 17.
3. Viết Javadoc đầy đủ cho class và method.
4. Áp dụng Clean Code.
5. Viết Unit Test bằng JUnit 5.
6. Bao phủ đầy đủ các trường hợp:
   - Đơn hàng bình thường.
   - Đơn hàng cuối tuần.
   - Khách VIP.
   - Cuối tuần + VIP.
   - Đơn hàng bằng 0.
   - Đơn hàng âm.
   - Giá trị không chia hết cho 100.000.
7. Giải thích ngắn gọn các test case.

Định dạng đầu ra:

- Giải thích.
- Code Java.
- Unit Test.
- Không giải thích ngoài yêu cầu.
```

---

# 3. Text Log cuộc hội thoại

**User**

```
(Paste Mega Prompt ở trên)
```

**ChatGPT**

```
(Tại đây dán toàn bộ câu trả lời thực tế của ChatGPT sau khi chạy Prompt.)
```

---

# 4. Kết luận

Workflow trên sử dụng đầy đủ cấu trúc Prompt 5 thành phần:

- **Role:** AI Solution Architect, Senior Java Developer.
- **Task:** Phân tích nghiệp vụ, sinh mã nguồn, Javadoc và Unit Test.
- **Context:** Tính năng Loyalty Points của TechShop.
- **Constraint:** Java 17, Clean Code, JUnit 5, xử lý đầy đủ Edge Cases.
- **Output Format:** Phân tích, mã nguồn và Unit Test.

Nhờ đó AI có thể tạo ra mã nguồn đạt chuẩn production, có tài liệu đầy đủ và bộ kiểm thử bao phủ các trường hợp thông thường cũng như các tình huống ngoại lệ.