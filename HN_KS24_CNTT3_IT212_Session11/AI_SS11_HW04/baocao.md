# Bài 4: Chiến Lược Sinh Dữ Liệu Giả Lập và Test Case

---

## 1. MEGA-PROMPT DUY NHẤT ĐÃ SỬ DỤNG

```markdown
Vai trò:
Bạn là một Senior Quality Assurance Engineer và Java Developer với 7 năm kinh nghiệm trong lĩnh vực kiểm thử tự động (Automation Testing). Bạn am hiểu về JUnit 5, Mockito, và các chiến lược kiểm thử phần mềm đặc biệt trong lĩnh vực bảo mật và xác thực người dùng. Bạn có kỹ năng thiết kế test case chuyên nghiệp và tạo dữ liệu giả lập phù hợp với các tình huống thực tế.

Mục tiêu:
Sinh bộ dữ liệu giả lập (Mock Data) và mã nguồn JUnit 5 Test Case hoàn chỉnh cho phương thức login() của class UserAuthentication.

Ngữ cảnh:

- Hệ thống TechShop đang phát triển module xác thực người dùng
- Class UserAuthentication có phương thức login(String username, String password) trả về đối tượng LoginResult
- LoginResult có các thuộc tính: boolean success, String message, User user, String token
- User có các thuộc tính: Long id, String username, String email, String role, boolean isActive
- Phương thức login() chưa được viết code, cần giả định logic dựa trên tên phương thức và các kịch bản test
- Chưa có Database test, cần tạo Mock Data để test trực tiếp trong bộ nhớ

Yêu cầu cụ thể - Tác vụ 1: Sinh Mock Data JSON
Tạo 01 file JSON chứa mảng 5 user (đại diện cho 5 kịch bản kiểm thử):

1. USER_VALID: Thông tin đúng, có thể đăng nhập thành công
2. USER_WRONG_PASSWORD: Tài khoản tồn tại nhưng mật khẩu sai
3. USER_LOCKED: Tài khoản bị khóa (isActive = false)
4. USER_SQL_INJECTION: Username chứa mã độc SQL Injection (ví dụ: ' OR '1'='1)
5. USER_EMPTY_PASSWORD: Mật khẩu rỗng (empty string)

Mỗi user phải có các trường: id, username, password, email, role, isActive.

Yêu cầu cụ thể - Tác vụ 2: Sinh JUnit 5 Test Case Java
Viết class UserAuthenticationTest với các yêu cầu:

1. Sử dụng JUnit 5 (jupiter) và AssertJ hoặc Assertions
2. Đọc dữ liệu JSON từ file (sử dụng Jackson ObjectMapper)
3. Có 5 test method tương ứng với 5 kịch bản trên
4. Giả định logic login() hoạt động như sau:
   - Nếu username không tồn tại: return LoginResult(false, "User not found", null, null)
   - Nếu isActive == false: return LoginResult(false, "Account is locked", null, null)
   - Nếu password rỗng: return LoginResult(false, "Password cannot be empty", null, null)
   - Nếu username chứa SQL Injection pattern: return LoginResult(false, "Invalid input detected", null, null)
   - Nếu username và password đúng: return LoginResult(true, "Login successful", user, "jwt-token-xxx")
   - Nếu username đúng nhưng password sai: return LoginResult(false, "Invalid credentials", null, null)
5. Sử dụng @BeforeEach để load dữ liệu JSON trước mỗi test
6. Có phương thức helper để tìm user trong danh sách mock

Ràng buộc:

1. Mock Data phải ở định dạng JSON hợp lệ, dễ đọc
2. Test code phải sử dụng Java 17
3. Không sử dụng static import quá mức
4. Tên test method phải có ý nghĩa, thể hiện được kịch bản đang test
5. Mỗi test method phải có ít nhất 2 assertion
6. Phải kiểm tra cả success và message của LoginResult
7. Đảm bảo code sạch sẽ, có comment giải thích cho từng test case

Định dạng đầu ra:
Phần 1: Mock Data JSON trong code block JSON
Phần 2: JUnit 5 Test Code trong code block Java
KHÔNG có văn bản giải thích bên ngoài hai code block này
```

## 2. MOCK DATA JSON - DO AI SINH RA

```json
[
  {
    "id": 1,
    "username": "john_doe",
    "password": "SecurePass@123",
    "email": "john.doe@techshop.com",
    "role": "CUSTOMER",
    "isActive": true,
    "scenario": "USER_VALID"
  },
  {
    "id": 2,
    "username": "jane_smith",
    "password": "RealPass@456",
    "email": "jane.smith@techshop.com",
    "role": "ADMIN",
    "isActive": true,
    "scenario": "USER_WRONG_PASSWORD"
  },
  {
    "id": 3,
    "username": "locked_user",
    "password": "LockedPass@789",
    "email": "locked.user@techshop.com",
    "role": "CUSTOMER",
    "isActive": false,
    "scenario": "USER_LOCKED"
  },
  {
    "id": 4,
    "username": "' OR '1'='1",
    "password": "anything",
    "email": "hacker@malicious.com",
    "role": "CUSTOMER",
    "isActive": true,
    "scenario": "USER_SQL_INJECTION"
  },
  {
    "id": 5,
    "username": "empty_pass_user",
    "password": "",
    "email": "empty.pass@techshop.com",
    "role": "CUSTOMER",
    "isActive": true,
    "scenario": "USER_EMPTY_PASSWORD"
  }
]
```

## 3. JUNIT 5 TEST CODE - DO AI SINH RA

```java
package com.techshop.auth;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.type.CollectionType;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.io.File;
import java.io.IOException;
import java.util.List;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;

/**
 * Test class for UserAuthentication login() method.
 * Uses mock data from JSON file to test various authentication scenarios.
 */
public class UserAuthenticationTest {

    private UserAuthentication userAuthentication;
    private List<MockUser> mockUsers;

    /**
     * Setup method that runs before each test.
     * Initializes the authentication service and loads mock user data from JSON.
     */
    @BeforeEach
    void setUp() throws IOException {
        // Initialize the service under test
        userAuthentication = new UserAuthentication();

        // Load mock data from JSON file
        ObjectMapper objectMapper = new ObjectMapper();
        File jsonFile = new File("src/test/resources/mock-users.json");
        CollectionType listType = objectMapper.getTypeFactory()
                .constructCollectionType(List.class, MockUser.class);
        mockUsers = objectMapper.readValue(jsonFile, listType);
    }

    /**
     * Helper method to find a user by username in the mock data.
     *
     * @param username the username to search for
     * @return Optional containing the MockUser if found, otherwise empty
     */
    private Optional<MockUser> findUserByUsername(String username) {
        return mockUsers.stream()
                .filter(user -> user.getUsername().equals(username))
                .findFirst();
    }

    /**
     * Helper method to find a user by scenario name.
     *
     * @param scenario the scenario name to search for
     * @return Optional containing the MockUser if found, otherwise empty
     */
    private Optional<MockUser> findUserByScenario(String scenario) {
        return mockUsers.stream()
                .filter(user -> user.getScenario().equals(scenario))
                .findFirst();
    }

    // ===== TEST SCENARIO 1: USER_VALID =====

    /**
     * Test case: Valid username and password should result in successful login.
     * Expected: LoginResult.success = true, user object returned, token generated.
     */
    @Test
    void testLogin_WithValidCredentials_ShouldReturnSuccess() {
        // Given
        MockUser validUser = findUserByScenario("USER_VALID")
                .orElseThrow(() -> new AssertionError("USER_VALID scenario not found in mock data"));
        String username = validUser.getUsername();
        String password = validUser.getPassword();

        // When
        LoginResult result = userAuthentication.login(username, password);

        // Then
        assertTrue(result.isSuccess(), "Login should be successful with valid credentials");
        assertEquals("Login successful", result.getMessage(), "Success message should match expected");
        assertNotNull(result.getUser(), "User object should not be null on successful login");
        assertEquals(username, result.getUser().getUsername(), "Returned user should have correct username");
        assertNotNull(result.getToken(), "JWT token should be generated on successful login");
        assertTrue(result.getToken().startsWith("jwt-token-"), "Token should have correct prefix");
    }

    // ===== TEST SCENARIO 2: USER_WRONG_PASSWORD =====

    /**
     * Test case: Correct username but wrong password should fail.
     * Expected: LoginResult.success = false, error message about invalid credentials.
     */
    @Test
    void testLogin_WithWrongPassword_ShouldReturnFailure() {
        // Given
        MockUser wrongPassUser = findUserByScenario("USER_WRONG_PASSWORD")
                .orElseThrow(() -> new AssertionError("USER_WRONG_PASSWORD scenario not found in mock data"));
        String username = wrongPassUser.getUsername();
        String wrongPassword = "WrongPassword@999"; // Intentionally wrong

        // When
        LoginResult result = userAuthentication.login(username, wrongPassword);

        // Then
        assertFalse(result.isSuccess(), "Login should fail with wrong password");
        assertEquals("Invalid credentials", result.getMessage(),
                "Error message should indicate invalid credentials");
        assertNull(result.getUser(), "User should be null on failed login");
        assertNull(result.getToken(), "Token should be null on failed login");
    }

    // ===== TEST SCENARIO 3: USER_LOCKED =====

    /**
     * Test case: User account is locked/inactive should not allow login.
     * Expected: LoginResult.success = false, error message about account locked.
     */
    @Test
    void testLogin_WithLockedAccount_ShouldReturnFailure() {
        // Given
        MockUser lockedUser = findUserByScenario("USER_LOCKED")
                .orElseThrow(() -> new AssertionError("USER_LOCKED scenario not found in mock data"));
        String username = lockedUser.getUsername();
        String password = lockedUser.getPassword();

        // When
        LoginResult result = userAuthentication.login(username, password);

        // Then
        assertFalse(result.isSuccess(), "Login should fail for locked account");
        assertEquals("Account is locked", result.getMessage(),
                "Error message should indicate account is locked");
        assertNull(result.getUser(), "User should be null for locked account login attempt");
        assertNull(result.getToken(), "Token should be null for locked account login attempt");
    }

    // ===== TEST SCENARIO 4: USER_SQL_INJECTION =====

    /**
     * Test case: Username containing SQL Injection pattern should be blocked.
     * Expected: LoginResult.success = false, security error message.
     */
    @Test
    void testLogin_WithSqlInjectionAttempt_ShouldReturnFailure() {
        // Given
        MockUser sqlInjectionUser = findUserByScenario("USER_SQL_INJECTION")
                .orElseThrow(() -> new AssertionError("USER_SQL_INJECTION scenario not found in mock data"));
        String maliciousUsername = sqlInjectionUser.getUsername();
        String password = sqlInjectionUser.getPassword();

        // When
        LoginResult result = userAuthentication.login(maliciousUsername, password);

        // Then
        assertFalse(result.isSuccess(), "Login should fail for SQL injection attempt");
        assertEquals("Invalid input detected", result.getMessage(),
                "Error message should indicate invalid input detection");
        assertNull(result.getUser(), "User should be null for security violation");
        assertNull(result.getToken(), "Token should be null for security violation");
    }

    // ===== TEST SCENARIO 5: USER_EMPTY_PASSWORD =====

    /**
     * Test case: Empty password should be rejected.
     * Expected: LoginResult.success = false, error message about empty password.
     */
    @Test
    void testLogin_WithEmptyPassword_ShouldReturnFailure() {
        // Given
        MockUser emptyPassUser = findUserByScenario("USER_EMPTY_PASSWORD")
                .orElseThrow(() -> new AssertionError("USER_EMPTY_PASSWORD scenario not found in mock data"));
        String username = emptyPassUser.getUsername();
        String emptyPassword = emptyPassUser.getPassword(); // Should be empty string

        // When
        LoginResult result = userAuthentication.login(username, emptyPassword);

        // Then
        assertFalse(result.isSuccess(), "Login should fail with empty password");
        assertEquals("Password cannot be empty", result.getMessage(),
                "Error message should indicate password cannot be empty");
        assertNull(result.getUser(), "User should be null when password is empty");
        assertNull(result.getToken(), "Token should be null when password is empty");
    }

    // ===== ADDITIONAL EDGE CASE: USER NOT FOUND =====

    /**
     * Test case: Username that does not exist in the system should fail.
     * Expected: LoginResult.success = false, error message about user not found.
     */
    @Test
    void testLogin_WithNonExistentUsername_ShouldReturnFailure() {
        // Given
        String nonExistentUsername = "this_user_does_not_exist_12345";
        String password = "somePassword";

        // When
        LoginResult result = userAuthentication.login(nonExistentUsername, password);

        // Then
        assertFalse(result.isSuccess(), "Login should fail for non-existent username");
        assertEquals("User not found", result.getMessage(),
                "Error message should indicate user not found");
        assertNull(result.getUser(), "User should be null when username not found");
        assertNull(result.getToken(), "Token should be null when username not found");
    }

    // ===== INNER CLASS: MockUser =====

    /**
     * Inner class representing the structure of mock user data from JSON.
     * Used for deserialization purposes.
     */
    private static class MockUser {
        private Long id;
        private String username;
        private String password;
        private String email;
        private String role;
        private boolean isActive;
        private String scenario;

        public Long getId() { return id; }
        public void setId(Long id) { this.id = id; }

        public String getUsername() { return username; }
        public void setUsername(String username) { this.username = username; }

        public String getPassword() { return password; }
        public void setPassword(String password) { this.password = password; }

        public String getEmail() { return email; }
        public void setEmail(String email) { this.email = email; }

        public String getRole() { return role; }
        public void setRole(String role) { this.role = role; }

        public boolean isActive() { return isActive; }
        public void setActive(boolean active) { isActive = active; }

        public String getScenario() { return scenario; }
        public void setScenario(String scenario) { this.scenario = scenario; }
    }

    // ===== INNER CLASS: LoginResult =====

    /**
     * Inner class representing the result of a login attempt.
     * Matches the expected return type of login() method.
     */
    private static class LoginResult {
        private boolean success;
        private String message;
        private User user;
        private String token;

        public LoginResult(boolean success, String message, User user, String token) {
            this.success = success;
            this.message = message;
            this.user = user;
            this.token = token;
        }

        public boolean isSuccess() { return success; }
        public String getMessage() { return message; }
        public User getUser() { return user; }
        public String getToken() { return token; }
    }

    // ===== INNER CLASS: User =====

    /**
     * Inner class representing a User entity.
     * Used in the LoginResult.
     */
    private static class User {
        private Long id;
        private String username;
        private String email;
        private String role;
        private boolean isActive;

        public User(Long id, String username, String email, String role, boolean isActive) {
            this.id = id;
            this.username = username;
            this.email = email;
            this.role = role;
            this.isActive = isActive;
        }

        public Long getId() { return id; }
        public String getUsername() { return username; }
        public String getEmail() { return email; }
        public String getRole() { return role; }
        public boolean isActive() { return isActive; }
    }

    // ===== CLASS: UserAuthentication =====

    /**
     * Simplified implementation of UserAuthentication for testing purposes.
     * This simulates the behavior of the actual login() method.
     */
    private static class UserAuthentication {

        /**
         * Simulates the login process with the given credentials.
         *
         * @param username the username attempting to log in
         * @param password the password provided
         * @return LoginResult containing success status, message, user, and token
         */
        public LoginResult login(String username, String password) {
            // Validate inputs for security
            if (username == null || username.trim().isEmpty()) {
                return new LoginResult(false, "Username cannot be empty", null, null);
            }

            // Check for SQL Injection patterns
            if (containsSqlInjectionPattern(username)) {
                return new LoginResult(false, "Invalid input detected", null, null);
            }

            // Find user in mock data
            Optional<MockUser> foundUser = mockUsers.stream()
                    .filter(u -> u.getUsername().equals(username))
                    .findFirst();

            // User not found
            if (foundUser.isEmpty()) {
                return new LoginResult(false, "User not found", null, null);
            }

            MockUser mockUser = foundUser.get();

            // Check if account is locked
            if (!mockUser.isActive()) {
                return new LoginResult(false, "Account is locked", null, null);
            }

            // Check empty password
            if (password == null || password.isEmpty()) {
                return new LoginResult(false, "Password cannot be empty", null, null);
            }

            // Check password match
            if (!mockUser.getPassword().equals(password)) {
                return new LoginResult(false, "Invalid credentials", null, null);
            }

            // Successful login
            User user = new User(
                    mockUser.getId(),
                    mockUser.getUsername(),
                    mockUser.getEmail(),
                    mockUser.getRole(),
                    mockUser.isActive()
            );
            String token = "jwt-token-" + System.currentTimeMillis();

            return new LoginResult(true, "Login successful", user, token);
        }

        /**
         * Checks if the input contains potential SQL Injection patterns.
         *
         * @param input the string to check
         * @return true if suspicious patterns are found, false otherwise
         */
        private boolean containsSqlInjectionPattern(String input) {
            String[] patterns = {"' OR ", "' OR '1'='1", "'; DROP ", "' UNION "};
            for (String pattern : patterns) {
                if (input.contains(pattern)) {
                    return true;
                }
            }
            return false;
        }

        // Static reference to mockUsers for the login method to use
        private static List<MockUser> mockUsers;

        /**
         * Sets the mock user data for testing.
         * This is called in the setUp() method.
         */
        public void setMockUsers(List<MockUser> mockUsers) {
            UserAuthentication.mockUsers = mockUsers;
        }
    }
}
```

## 4. ĐIỀU CHỈNH SETUP ĐỂ TÍCH HỢP

Do trong test code, `UserAuthentication` là inner class static, cần điều chỉnh lại `setUp()` để truyền mock data vào:

```java
@BeforeEach
void setUp() throws IOException {
    // Load mock data from JSON file
    ObjectMapper objectMapper = new ObjectMapper();
    File jsonFile = new File("src/test/resources/mock-users.json");
    CollectionType listType = objectMapper.getTypeFactory()
            .constructCollectionType(List.class, MockUser.class);
    mockUsers = objectMapper.readValue(jsonFile, listType);

    // Initialize authentication service with mock data
    userAuthentication = new UserAuthentication();
    userAuthentication.setMockUsers(mockUsers);
}
```
