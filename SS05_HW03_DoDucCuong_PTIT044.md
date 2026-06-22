## **1\. Phân tích các lỗ hổng nghiêm trọng của mã nguồn ban đầu**

**Đoạn code của lập trình viên tập sự tiềm ẩn những rủi ro cực kỳ lớn có thể gây thất thoát tài sản hoặc treo hệ thống:**

* **Vấn đề Giao dịch (Transaction \- Thiếu tính ACID): Hoàn toàn không có annotation @Transactional. Nếu hệ thống thực hiện trừ tiền tài khoản from thành công, nhưng trong quá trình cộng tiền cho tài khoản to hoặc khi gọi accountRepository.save(to) gặp sự cố (mất điện, sập mạng, lỗi DB), dữ liệu sẽ không được rollback. Tiền của khách hàng biến mất vô điều kiện.**  
* **Thiếu Validation dữ liệu đầu vào:**  
  * **Sử dụng .orElse(null) mà không kiểm tra dữ liệu sau đó. Nếu một trong hai id không tồn tại, dòng code tiếp theo from.getBalance() sẽ ném ra lỗi NullPointerException (NPE) làm sập luồng xử lý.**  
  * **Không kiểm tra số tiền amount đầu vào. Kẻ xấu có thể truyền số tiền âm (amount \= \-1000000), biến hàm chuyển tiền thành hàm "rút trộm tiền" từ tài khoản khác sang tài khoản mình.**  
  * **Không kiểm tra điều kiện số dư: Nếu số dư tài khoản from nhỏ hơn amount, tài khoản vẫn bị trừ vô tội vạ dẫn đến số dư bị âm vượt mức cho phép.**  
* **Sử dụng sai kiểu dữ liệu tài chính: Dùng kiểu dữ liệu double cho số tiền (amount, balance). Hệ số dấu phẩy động (Floating-point) trong Java chắc chắn sẽ gây ra sai số làm tròn sau nhiều giao dịch (Ví dụ: $0.1 \+ 0.2 \= 0.30000000000000004$).**  
* **Thiếu cơ chế Bắt Exception & Logging: \* Hàm trả về kiểu void và hoàn toàn im lặng khi lỗi xảy ra. Client gọi API sẽ nhận được phản hồi mơ hồ.**  
  * **Hệ thống không ghi lại bất kỳ dấu vết (Log) nào về thời gian, người gửi, người nhận hay số tiền để phục vụ mục đích tra soát (Audit Trail) khi xảy ra khiếu nại.**

## **2\. Thiết kế chuỗi Prompt Cải tiến đầu ra (3 Vòng liên tiếp)**

### **Vòng 1 (Robustness \- Tăng độ mạnh mẽ và chống chịu lỗi)**

**Prompt Vòng 1:**

**"Hãy đóng vai trò là một Senior Backend Engineer. Hãy rà soát và tối ưu lại hàm transfer trong lớp AccountService dưới đây để tăng tính Robustness (chống chịu lỗi).**

**Yêu cầu cụ thể:**

1. **Chuyển đổi kiểu dữ liệu của amount và balance từ double sang BigDecimal để đảm bảo độ chính xác tài chính.**  
2. **Thực hiện Validation nghiêm ngặt đầu vào: Kiểm tra null cho hai tài khoản, kiểm tra nếu số tiền truyền vào nhỏ hơn hoặc bằng 0, kiểm tra nếu số dư tài khoản nguồn không đủ để thực hiện giao dịch.**  
3. **Thay vì trả về null hoặc để crash, hãy ném ra các Ngoại lệ tùy chỉnh (Custom Exception) rõ ràng như: AccountNotFoundException, InvalidAmountException, InsufficientBalanceException.**  
   **Chỉ tập trung vào xử lý logic nghiệp vụ và ngoại lệ ở bước này, chưa cần thêm annotation framework."**

### **Vòng 2 (Maintainability/Clean Code \- Quản lý giao dịch và Log)**

**Prompt Vòng 2:**

**"Dựa trên mã nguồn đã cải tiến ở Vòng 1, hãy tiếp tục nâng cấp lớp AccountService đạt chuẩn Clean Code và có tính Maintainability cao thông qua việc tích hợp framework.**

**Yêu cầu cụ thể:**

1. **Thêm annotation @Transactional(rollbackFor \= Exception.class) của Spring Framework để quản lý giao dịch, đảm bảo tính nguyên tử (Atomicity), hễ có bất kỳ Exception nào xảy ra là phải rollback toàn bộ.**  
2. **Áp dụng các annotation của thư viện Lombok như @RequiredArgsConstructor để inject repository thay cho việc gán thủ công.**  
3. **Tích hợp @Slf4j để thực hiện ghi nhận log chuyên nghiệp: Log thông tin khi bắt đầu nhận yêu cầu giao dịch (INFO), log chi tiết khi giao dịch thành công (INFO), và log chi tiết kèm thông tin tài khoản khi xảy ra lỗi/ngoại lệ (ERROR)."**

### **Vòng 3 (Context-specific Tuning \- Chuẩn hóa đầu ra và Viết Unit Test)**

**Prompt Vòng 3:**

**"Đây là bước gọt giũa cuối cùng để đưa code lên môi trường Production. Hãy tối ưu cấu trúc phản hồi và chuẩn bị kịch bản kiểm thử tự động.**

**Yêu cầu cụ thể:**

1. **Thay vì để hàm kiểu void, hãy thiết kế và trả về một đối tượng chứa kết quả giao dịch tên là TransactionResult (chứa các trường: transactionId dạng String UUID, status dạng Enum, message, và timestamp).**  
2. **Viết một lớp kiểm thử JUnit 5 (kết hợp Mockito) để test riêng cho kịch bản: Chuyển tiền thất bại do tài khoản nguồn không đủ số dư (InsufficientBalanceException). Đảm bảo mock đầy đủ hành vi của accountRepository và sử dụng assertThrows để bắt ngoại lệ."**

## **3\. Mã nguồn Java và Test Case JUnit hoàn chỉnh sau 3 vòng tối ưu**

**Dưới đây là toàn bộ mã nguồn hoàn chỉnh, cấu trúc chặt chẽ đáp ứng trọn vẹn yêu cầu từ chuỗi prompt cải tiến trên:**

### **3.1. Các lớp Exception tùy chỉnh và Đối tượng đầu ra**

**Java**

**package com.bank.exception;**

**public class AccountNotFoundException extends RuntimeException {**

    **public AccountNotFoundException(String message) { super(message); }**

**}**

**public class InvalidAmountException extends RuntimeException {**

    **public InvalidAmountException(String message) { super(message); }**

**}**

**public class InsufficientBalanceException extends RuntimeException {**

    **public InsufficientBalanceException(String message) { super(message); }**

**}**

**Java**

**package com.bank.dto;**

**import java.time.LocalDateTime;**

**public record TransactionResult(**

    **String transactionId,**

    **TransactionStatus status,**

    **String message,**

    **LocalDateTime timestamp**

**) {**

    **public enum TransactionStatus { SUCCESS, FAILED }**

**}**

### **3.2. Lớp Account Entity và Lớp AccountService hoàn chỉnh**

**Java**

**package com.bank.entity;**

**import java.math.BigDecimal;**

**import lombok.Data;**

**@Data**

**public class Account {**

    **private Long id;**

    **private String accountNumber;**

    **private BigDecimal balance;**

    **public void debit(BigDecimal amount) {**

        **this.balance \= this.balance.subtract(amount);**

    **}**

    **public void credit(BigDecimal amount) {**

        **this.balance \= this.balance.add(amount);**

    **}**

**}**

**Java**

**package com.bank.service;**

**import com.bank.entity.Account;**

**import com.bank.dto.TransactionResult;**

**import com.bank.dto.TransactionResult.TransactionStatus;**

**import com.bank.exception.\*;**

**import com.bank.repository.AccountRepository;**

**import lombok.RequiredArgsConstructor;**

**import lombok.extern.slf4j.Slf4j;**

**import org.springframework.stereotype.Service;**

**import org.springframework.transaction.annotation.Transactional;**

**import java.math.BigDecimal;**

**import java.time.LocalDateTime;**

**import java.util.UUID;**

**@Service**

**@RequiredArgsConstructor**

**@Slf4j**

**public class AccountService {**

    **private final AccountRepository accountRepository;**

    **/\*\***

     **\* Thực hiện chuyển tiền bất đồng bộ/đồng bộ an toàn giữa 2 tài khoản ngân hàng.**

     **\* Đảm bảo tính nguyên tử tuyệt đối (ACID) nhờ Spring Transaction.**

     **\*/**

    **@Transactional(rollbackFor \= Exception.class)**

    **public TransactionResult transfer(Long fromAccountId, Long toAccountId, BigDecimal amount) {**

        **String txId \= UUID.randomUUID().toString();**

        **log.info("\[TX: {}\] Bắt đầu yêu cầu chuyển tiền: Từ ID {} sang ID {} với số tiền: {}", txId, fromAccountId, toAccountId, amount);**

        **// 1\. Validation số tiền giao dịch**

        **if (amount \== null || amount.compareTo(BigDecimal.ZERO) \<= 0\) {**

            **log.error("\[TX: {}\] Giao dịch thất bại: Số tiền không hợp lệ ({})", txId, amount);**

            **throw new InvalidAmountException("Số tiền chuyển khoản phải lớn hơn 0.");**

        **}**

        **// 2\. Kiểm tra sự tồn tại của các tài khoản**

        **Account fromAccount \= accountRepository.findById(fromAccountId)**

                **.orElseThrow(() \-\> {**

                    **log.error("\[TX: {}\] Giao dịch thất bại: Không tìm thấy tài khoản nguồn ID: {}", txId, fromAccountId);**

                    **return new AccountNotFoundException("Không tìm thấy tài khoản nguồn.");**

                **});**

        **Account toAccount \= accountRepository.findById(toAccountId)**

                **.orElseThrow(() \-\> {**

                    **log.error("\[TX: {}\] Giao dịch thất bại: Không tìm thấy tài khoản đích ID: {}", txId, toAccountId);**

                    **return new AccountNotFoundException("Không tìm thấy tài khoản đích.");**

                **});**

        **// 3\. Kiểm tra điều kiện số dư tài khoản nguồn**

        **if (fromAccount.getBalance().compareTo(amount) \< 0\) {**

            **log.error("\[TX: {}\] Giao dịch thất bại: Tài khoản \[{}\] không đủ số dư. Hiện có: {}, Yêu cầu trừ: {}",** 

                    **txId, fromAccount.getAccountNumber(), fromAccount.getBalance(), amount);**

            **throw new InsufficientBalanceException("Số dư tài khoản không đủ để thực hiện giao dịch.");**

        **}**

        **// 4\. Thực hiện hạch toán trừ/cộng tiền trong bộ nhớ**

        **fromAccount.debit(amount);**

        **toAccount.credit(amount);**

        **// 5\. Cập nhật dữ liệu xuống cơ sở dữ liệu**

        **accountRepository.save(fromAccount);**

        **accountRepository.save(toAccount);**

        **log.info("\[TX: {}\] Giao dịch thành công hoàn toàn. Tài khoản {} đã chuyển {} cho tài khoản {}",** 

                **txId, fromAccount.getAccountNumber(), amount, toAccount.getAccountNumber());**

        **return new TransactionResult(txId, TransactionStatus.SUCCESS, "Giao dịch chuyển tiền thành công.", LocalDateTime.now());**

    **}**

**}**

### **3.3. JUnit 5 Test Case cho kịch bản lỗi số dư**

**Java**

**package com.bank.service;**

**import com.bank.entity.Account;**

**import com.bank.exception.InsufficientBalanceException;**

**import com.bank.repository.AccountRepository;**

**import org.junit.jupiter.api.BeforeEach;**

**import org.junit.jupiter.api.DisplayName;**

**import org.junit.jupiter.api.Test;**

**import org.junit.jupiter.api.extension.ExtendWith;**

**import org.mockito.InjectMocks;**

**import org.mockito.Mock;**

**import org.mockito.junit.jupiter.MockitoExtension;**

**import java.math.BigDecimal;**

**import java.util.Optional;**

**import static org.junit.jupiter.api.Assertions.assertThrows;**

**import static org.junit.jupiter.api.Assertions.assertEquals;**

**import static org.mockito.Mockito.\*;**

**@ExtendWith(MockitoExtension.class)**

**class AccountServiceTest {**

    **@Mock**

    **private AccountRepository accountRepository;**

    **@InjectMocks**

    **private AccountService accountService;**

    **private Account fromAccount;**

    **private Account toAccount;**

    **@BeforeEach**

    **void setUp() {**

        **fromAccount \= new Account();**

        **fromAccount.setId(1L);**

        **fromAccount.setAccountNumber("111100001");**

        **fromAccount.setBalance(new BigDecimal("500000")); // Tài khoản nguồn chỉ có 500,000 VND**

        **toAccount \= new Account();**

        **toAccount.setId(2L);**

        **toAccount.setAccountNumber("222200002");**

        **toAccount.setBalance(new BigDecimal("1000000"));**

    **}**

    **@Test**

    **@DisplayName("Ném ngoại lệ InsufficientBalanceException khi tài khoản nguồn không đủ tiền")**

    **void transfer\_ShouldThrowInsufficientBalanceException\_WhenBalanceIsLow() {**

        **// Given (Thiết lập giả định)**

        **Long fromId \= 1L;**

        **Long toId \= 2L;**

        **BigDecimal transferAmount \= new BigDecimal("600000"); // Yêu cầu chuyển 600,000 VND (Vượt quá 500,000)**

        **when(accountRepository.findById(fromId)).thenReturn(Optional.of(fromAccount));**

        **when(accountRepository.findById(toId)).thenReturn(Optional.of(toAccount));**

        **// When & Then (Hành động và Kiểm chứng)**

        **InsufficientBalanceException exception \= assertThrows(InsufficientBalanceException.class, () \-\> {**

            **accountService.transfer(fromId, toId, transferAmount);**

        **});**

        **// Kiểm tra xem message của Exception có đúng mong đợi hay không**

        **assertEquals("Số dư tài khoản không đủ để thực hiện giao dịch.", exception.getMessage());**

        **// Đảm bảo rằng hàm save tuyệt đối chưa bao giờ được gọi đến để đảm bảo tính toàn vẹn dữ liệu**

        **verify(accountRepository, never()).save(any(Account.class));**

    **}**

**}**

