# BÀI 2: Thực hành Gỡ lỗi từ Stack Trace

## 1. Prompt gỡ lỗi (Debugging Prompt)

````text
Bạn hãy đóng vai trò là một Java Debugger chuyên nghiệp có kinh nghiệm xử lý lỗi JDBC và cơ sở dữ liệu quan hệ.

Tôi gặp lỗi khi lưu giao dịch vào cơ sở dữ liệu H2. Dưới đây là mã nguồn và Stack Trace thực tế.

[Mã nguồn]

```java
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {

        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";

        PreparedStatement ps = connection.prepareStatement(sql);

        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);

        ps.executeUpdate();
    }
}
````

[Stack Trace]

```text
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException:
Referential integrity constraint violation:
"CONSTRAINT_FOREIGN_KEY_USER:
PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID)
REFERENCES PUBLIC.USERS(ID) (99)"

INSERT INTO transactions
(id, user_id, amount)
VALUES (?, ?, ?)

at TransactionRepository.saveTransaction(TransactionRepository.java:13)
at Main.main(Main.java:10)
```

Yêu cầu:

1. Giải thích ý nghĩa của Stack Trace.
2. Chỉ ra nguyên nhân gốc rễ (Root Cause).
3. Giải thích vì sao lỗi Foreign Key xảy ra.
4. Refactor lại phương thức saveTransaction().
5. Trước khi INSERT phải kiểm tra xem userId có tồn tại trong bảng Users hay không.
6. Nếu userId không tồn tại thì ném ra UserNotFoundException thay vì để CSDL ném DataIntegrityViolationException.
7. Sử dụng PreparedStatement.
8. Giữ nguyên Java chuẩn JDBC.
9. Trả lời bằng:

   * Phân tích nguyên nhân lỗi.
   * Mã nguồn Java hoàn chỉnh.

````

---

# 2. Minh chứng chạy thực tế

## Prompt gửi AI

```text
(Toàn bộ Prompt ở phần trên)
````

---

## Phản hồi của AI

### Phân tích nguyên nhân lỗi

```text
Lỗi không nằm ở câu lệnh INSERT mà nằm ở dữ liệu đầu vào.

Stack Trace cho biết:

JdbcSQLIntegrityConstraintViolationException

Đây là lỗi vi phạm ràng buộc toàn vẹn dữ liệu (Integrity Constraint).

Bảng transactions có khóa ngoại:

user_id

tham chiếu đến

users(id)

Giá trị userId = 99 không tồn tại trong bảng Users.

Do đó cơ sở dữ liệu từ chối thao tác INSERT để đảm bảo tính toàn vẹn dữ liệu.

Root Cause:

Ứng dụng không kiểm tra sự tồn tại của userId trước khi thực hiện INSERT.

Thay vì để Database phát hiện lỗi, tầng Repository nên chủ động kiểm tra và ném ngoại lệ nghiệp vụ UserNotFoundException.
```

---

## UserNotFoundException.java

```java
public class UserNotFoundException extends Exception {

    public UserNotFoundException(Long userId) {
        super("User not found with id: " + userId);
    }
}
```

---

## TransactionRepository.java (đã sửa)

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

public class TransactionRepository {

    private Connection connection;

    public void saveTransaction(
            String transactionId,
            Long userId,
            double amount) throws Exception {

        if (!userExists(userId)) {
            throw new UserNotFoundException(userId);
        }

        String sql =
                "INSERT INTO transactions(id, user_id, amount) VALUES (?, ?, ?)";

        try (PreparedStatement ps =
                     connection.prepareStatement(sql)) {

            ps.setString(1, transactionId);
            ps.setLong(2, userId);
            ps.setDouble(3, amount);

            ps.executeUpdate();
        }
    }

    private boolean userExists(Long userId) throws Exception {

        String sql =
                "SELECT COUNT(*) FROM users WHERE id = ?";

        try (PreparedStatement ps =
                     connection.prepareStatement(sql)) {

            ps.setLong(1, userId);

            try (ResultSet rs = ps.executeQuery()) {

                if (rs.next()) {
                    return rs.getInt(1) > 0;
                }

                return false;
            }
        }
    }
}
```

---

## Kết quả sau khi sửa

* Phân tích đúng nguyên nhân từ Stack Trace.
* Xác định Root Cause là **userId không tồn tại trong bảng `users`**, gây vi phạm **Foreign Key Constraint**.
* Bổ sung phương thức `userExists()` để kiểm tra dữ liệu trước khi thực hiện `INSERT`.
* Nếu người dùng không tồn tại sẽ ném **UserNotFoundException**, giúp xử lý lỗi ở tầng nghiệp vụ thay vì để cơ sở dữ liệu làm sập chương trình.
* Sử dụng `PreparedStatement` và `try-with-resources` để đảm bảo an toàn tài nguyên và tuân thủ chuẩn JDBC.
