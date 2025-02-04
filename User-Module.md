# Model

```mermaid
erDiagram
  User{
    string id
    string name
    UserEmail email
    UserStatus status
  }
  User ||--o{ UserStatus : has

  UserEmail {
    string address
    EmailStatus status
    EmailVerification[] verifications
  }
  User ||--|| UserEmail : has
  UserEmail ||--o{ EmailStatus : has

  EmailVerification {
    string email
    string token
    Date expiresAt
  }
  EmailVerification ||--o| UserEmail : has

  UserAuthentication {
    string userId
    string hashedPassword
    PasswordReset[] resets
  }
  User |o--|| UserAuthentication : has

  PasswordReset {
    string token
    Date expiresAt
  }
  PasswordReset ||--o{ UserAuthentication : has

  Session {
    string id
    string userId
    Date expiresAt
  }
  Session ||..o{ User : references

  Invitation {
    string id
    string userId
    string token
    Date expiresAt
  }
  Invitation ||..o{ User : references
```