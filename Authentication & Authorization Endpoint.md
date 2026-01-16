1️⃣ Authentication & Authorization
Endpoint

POST /api/auth/register

curl command
curl -X POST http://157.90.81.209:3080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "username": "johndoe",
    "email": "john.doe@example.com",
    "password": "Password123!",
    "confirm_password": "Password123!"
  }'

Explanation

Registers a new user account. On success, returns a JWT token and possibly user info. Returns 409 if email or username already exists.

Endpoint

POST /api/auth/login

curl command
curl -X POST http://157.90.81.209:3080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john.doe@example.com",
    "password": "Password123!"
  }'

Explanation

Authenticates a user with email and password. Returns a JWT token. If 2FA is enabled, login may require OTP verification afterward.

Endpoint

POST /api/auth/refresh

curl command
curl -X POST http://157.90.81.209:3080/api/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{
    "refreshToken": "REFRESH_TOKEN_HERE"
  }'

Explanation

Generates a new JWT access token using a refresh token. Returns 401 if the refresh token is invalid or expired.

Endpoint

POST /api/auth/logout

curl command
curl -X POST http://157.90.81.209:3080/api/auth/logout \
  -H "Authorization: Bearer JWT_TOKEN_HERE"

Explanation

Logs the user out and invalidates the session or refresh token. Usually returns 204 No Content.

2️⃣ Two-Factor Authentication (2FA)
Endpoint

POST /api/auth/2fa/setup

curl command
curl -X POST http://157.90.81.209:3080/api/auth/2fa/setup \
  -H "Authorization: Bearer JWT_TOKEN_HERE"

Explanation

Initiates 2FA setup. Returns provisioning data such as a QR code URL or secret key.

Endpoint

POST /api/auth/2fa/enable

curl command
curl -X POST http://157.90.81.209:3080/api/auth/2fa/enable \
  -H "Authorization: Bearer JWT_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "otp": "OTP_CODE_123456"
  }'

Explanation

Enables 2FA after the user scans the QR code and provides a valid OTP.

Endpoint

POST /api/auth/2fa/disable

curl command
curl -X POST http://157.90.81.209:3080/api/auth/2fa/disable \
  -H "Authorization: Bearer JWT_TOKEN_HERE"

Explanation

Disables 2FA on the account. Requires authentication.

Endpoint

POST /api/auth/2fa/verify

curl command
curl -X POST http://157.90.81.209:3080/api/auth/2fa/verify \
  -H "Content-Type: application/json" \
  -d '{
    "otp": "OTP_CODE_123456"
  }'

Explanation

Verifies a 2FA OTP during login. On success, typically returns a JWT token.

3️⃣ Password Reset & Email Verification
Endpoint

POST /api/auth/requestPasswordReset

curl command
curl -X POST http://157.90.81.209:3080/api/auth/requestPasswordReset \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john.doe@example.com"
  }'

Explanation

Requests a password reset email. Always returns 200 to prevent email enumeration.

Endpoint

POST /api/auth/resetPassword

curl command
curl -X POST http://157.90.81.209:3080/api/auth/resetPassword \
  -H "Content-Type: application/json" \
  -d '{
    "token": "RESET_TOKEN_HERE",
    "newPassword": "NewPassword123!"
  }'

Explanation

Resets the user’s password using the token sent via email.

Endpoint

POST /api/user/verify

curl command
curl -X POST http://157.90.81.209:3080/api/user/verify \
  -H "Content-Type: application/json" \
  -d '{
    "token": "VERIFY_TOKEN_HERE"
  }'

Explanation

Verifies the user’s email address using the verification token.

Endpoint

POST /api/user/verify/resend

curl command
curl -X POST http://157.90.81.209:3080/api/user/verify/resend \
  -H "Authorization: Bearer JWT_TOKEN_HERE"

Explanation

Resends the email verification link to the user’s registered email.

4️⃣ OAuth Social Login
Endpoint

GET /api/auth/google

curl command
curl -X GET http://157.90.81.209:3080/api/auth/google

Explanation

Redirects the user to Google’s OAuth consent screen. Used from a browser, not typically from curl in production.

Endpoint

GET /api/auth/facebook

curl command
curl -X GET http://157.90.81.209:3080/api/auth/facebook

Explanation

Redirects the user to Facebook’s OAuth consent screen.
