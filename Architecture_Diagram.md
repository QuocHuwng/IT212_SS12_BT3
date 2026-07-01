# Sơ đồ kiến trúc hệ thống đăng ký tài khoản (Architecture Diagram)

Dưới đây là sơ đồ mô tả luồng đi của dữ liệu từ Client qua các layer trong ứng dụng Spring Boot xuống tới Database.

```mermaid
sequenceDiagram
    participant Client as 📱 Mobile App (Client)
    participant Controller as 🌐 AccountController
    participant DTO as 📦 AccountRequestDTO (Validation)
    participant Service as ⚙️ AccountService
    participant AML as 🛡️ AML System / Core
    participant Repository as 🗄️ AccountRepository
    participant DB as 💽 Database

    Client->>Controller: POST /api/v1/accounts/register<br/>(fullName, phone, email, citizenId)
    Controller->>DTO: Validate dữ liệu đầu vào (Bean Validation)
    
    alt Dữ liệu không hợp lệ
        DTO-->>Controller: Lỗi Validation (VD: sai số CCCD)
        Controller-->>Client: 400 Bad Request
    else Dữ liệu hợp lệ
        Controller->>Service: Gọi hàm registerAccount(requestDTO)
        
        Service->>Repository: findByCitizenId() (Kiểm tra trùng lặp)
        
        alt Đã tồn tại
            Repository-->>Service: Trả về tài khoản cũ
            Service-->>Controller: Throw Exception (Đã tồn tại)
            Controller-->>Client: 409 Conflict
        else Chưa tồn tại
            Service->>AML: Kiểm tra Blacklist & Gọi Core cấp số TK
            AML-->>Service: Trả về số tài khoản mới
            
            Service->>Service: Map DTO -> Entity (Account)
            Service->>Service: Sinh dữ liệu mặc định (Trạng thái PENDING/ACTIVE)
            
            Service->>Repository: save(accountEntity)
            Repository->>DB: INSERT INTO accounts ...
            DB-->>Repository: Success
            Repository-->>Service: Trả về Account Entity (kèm ID)
            
            Service->>Service: Map Entity -> Response DTO
            Service-->>Controller: Trả về AccountResponseDTO
            Controller-->>Client: 201 Created (accountId, accountNumber, status)
        end
    end
```
