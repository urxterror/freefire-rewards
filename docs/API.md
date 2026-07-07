# API Documentation

## Base URL
```
http://localhost:5000/api
```

## Authentication Routes

### Register User
- **Endpoint:** `POST /auth/register`
- **Body:**
  ```json
  {
    "username": "string",
    "email": "string",
    "password": "string",
    "freeFireUID": "string"
  }
  ```
- **Response:** User ID and success message

### Login User
- **Endpoint:** `POST /auth/login`
- **Body:**
  ```json
  {
    "username": "string",
    "password": "string",
    "captchaToken": "string"
  }
  ```
- **Response:** JWT Token and user info

### Get User Profile
- **Endpoint:** `GET /auth/profile`
- **Headers:** `Authorization: Bearer {token}`
- **Response:** User profile data

## Rewards Routes

### Get User's Rewards
- **Endpoint:** `GET /rewards/my-rewards`
- **Headers:** `Authorization: Bearer {token}`
- **Response:** Array of rewards

### Claim Reward
- **Endpoint:** `POST /rewards/claim`
- **Headers:** `Authorization: Bearer {token}`
- **Response:** Reward details

## Admin Routes

### Admin Login
- **Endpoint:** `POST /admin/login`
- **Body:**
  ```json
  {
    "username": "string",
    "password": "string"
  }
  ```
- **Response:** Admin JWT Token

### Get All Users
- **Endpoint:** `GET /admin/users`
- **Headers:** `x-admin-token: {adminToken}`
- **Response:** Array of all users with login info

### Get Specific User
- **Endpoint:** `GET /admin/users/:userId`
- **Headers:** `x-admin-token: {adminToken}`
- **Response:** User details

### Get All Rewards
- **Endpoint:** `GET /admin/rewards`
- **Headers:** `x-admin-token: {adminToken}`
- **Response:** Array of all rewards

### Get User's Rewards
- **Endpoint:** `GET /admin/rewards/:userId`
- **Headers:** `x-admin-token: {adminToken}`
- **Response:** User's rewards

### Get Statistics
- **Endpoint:** `GET /admin/stats`
- **Headers:** `x-admin-token: {adminToken}`
- **Response:** Platform statistics
  ```json
  {
    "totalUsers": "number",
    "totalRewardsClaimed": "number",
    "totalRewardsAmount": "number",
    "timestamp": "date"
  }
  ```

## Error Responses

All error responses follow this format:
```json
{
  "message": "Error description",
  "error": "error details"
}
```

Common Status Codes:
- `200` - Success
- `201` - Created
- `400` - Bad Request
- `401` - Unauthorized
- `404` - Not Found
- `500` - Server Error
