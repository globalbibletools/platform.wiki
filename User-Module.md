# User Module

## Use Cases

* `AcceptInvite` - Takes a token and the users basic profile to complete their account setup
* `ChangeUserRoles` - Changes a user's system roles
* `DisableUser` - Disables the user so they can no longer log in or accept their invite
* `InviteUser` - Sends an email to a new user to invite the create an account
* `LogIn` - Verifies a user's password to log them into the system
* `ProcessEmailRejection` - Processes a bounce or a complaint of an email
* `ResetPassword` - Completes the reset password process with a new password
* `StartPasswordReset` - Sends an email to start the password reset
* `UpdateProfile` - Updates the users profile information, starts the email verification process if changed
* `VerifyEmail` - Uses a token to verify ownership over an email address waiting to be changed.

## Domain Model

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
  User }o--o{ SystemRole : has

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

## Database Model

```mermaid
erDiagram
  reset_password_token{
    ~uuid~ user_id
    ~text~ token
    ~bigint~ expires
  }

  session{
    ~text~ id
    ~uuid~ user_id
    ~timestamp(3) without time zone~ expires_at
  }

  users{
    ~uuid~ id
    ~text~ name
    ~email_status~ email_status
    ~text~ email
    ~text~ hashed_password
    ~user_status~ status
  }

  user_email_verification{
    ~uuid~ user_id
    ~text~ email
    ~text~ token
    ~bigint~ expires
  }

  user_invitation{
    ~uuid~ user_id
    ~text~ token
    ~bigint~ expires
  }

  user_system_role{
    ~uuid~ user_id
    ~system_role~ role
  }

  session }|..|| users : session_user_id_fkey
  user_email_verification }|..|| users : user_email_verification_user_id_fkey
  user_invitation }|..|| users : user_invitation_user_id_fkey
  user_system_role }|..|| users : user_system_role_user_id_fkey
  reset_password_token }|..|| users : reset_password_token_user_id_fkey
```

## Coupling concerns
* Disabling a user has side effects in other modules. Those should be decoupled through an event system, so that the users module is not responsible for executing those side effects.
* Currently has responsibility for handling email complaints and bounces. The block list from those events should be handled by a notifications module, while email verification (for ownership purposes) should still belong to the users module since it involves changing the user's profile.
* Currently has responsibility for maintaining a user's system roles. That could be transferred to the access control domain. At present those domains are going to be coupled since one writes the data and the other reads it.