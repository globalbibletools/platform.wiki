# Model

```mermaid
erDiagram
  User{
    string id
    string name
    UserEmail email
    EmailVerifcation emailVerification
    UserStatus status
    Password password
    PasswordReset[] passwordResets
    Invitation[] invitation
  }
  User ||--o{ UserStatus : has

  UserEmail {
    string address
    EmailStatus status
  }
  User ||--|| UserEmail : has
  UserEmail ||--o{ EmailStatus : has

  EmailVerification {
    string email
    string token
    Date expiresAt
  }
  EmailVerification ||--o| User : has

  Password {
    string hash
  }
  User |o--|| Password : has

  PasswordReset {
    string token
    Date expiresAt
  }
  PasswordReset ||--o{ User : has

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
  Invitation ||--o{ User : has
```

# Use Cases

* `InviteUser`
* `LogIn`
* `ProcessEmailRejection`
* `ResetPassword`
* `StartPasswordReset`
* `UpdateProfile`
* `VerifyEmail`