# Roles 
1. `ADMIN`: Role used for admin users. With this role, you can acces any endpoints. 
2. `USER`: Default role given to all users.  

# User Service Authentication and Authorization Documentation

## Summary of Authentication and Authorization Policies

1. **Endpoints Without Authentication**:
   - `/auth/register`
   - `/auth/login`
   - `/auth/refresh`
   - `/auth/reset-password`
   - `/user` (create user)

2. **Endpoints With Specific Authorization**:
   - `/user/{id}` (Get User by ID)
   - `/user/{id}/profile` (Update/Patch Profile)
   - `/user/{userId}/badge` (Assign Badge)
   - `/user/{userId}/friend-requests/{requestId}` (Accept/Decline Friend Request)
   - `/user/{userId}/friend-requests` (View Friend Requests)

---

## Security Configuration Summary

The `SecurityConfig` class defines the global security policies for the User Service:
- **Endpoints with Public Access**:
  - `/auth/register`
  - `/auth/login`
  - `/auth/refresh`
  - `/auth/reset-password`
  - `/swagger-ui.html`, `/api-docs`, `/swagger-ui/**`, `/webjars/**`
- **All Other Endpoints**: Require authentication.

Additionally:
- CSRF protection is disabled.
- JWT-based authentication is used, with a custom Keycloak JWT Authentication Converter.

---

## AuthController Endpoints

### 1. Register User
- **Request Type**: `POST`
- **Endpoint**: `/auth/register`
- **Authentication Required**: No
- **Authorization Required**: No
- **Description**: Allows users to register by creating a new account.

---

### 2. Login User
- **Request Type**: `POST`
- **Endpoint**: `/auth/login`
- **Authentication Required**: No
- **Authorization Required**: No
- **Description**: Authenticates a user and provides access and refresh tokens.

---

### 3. Refresh Access Token
- **Request Type**: `POST`
- **Endpoint**: `/auth/refresh`
- **Authentication Required**: No
- **Authorization Required**: No
- **Description**: Generates a new access token using a valid refresh token.

---

### 4. Send Verification Email
- **Request Type**: `PUT`
- **Endpoint**: `/auth/send-verification-email`
- **Authentication Required**: Yes
- **Authorization Required**: No
- **Description**: Sends a verification email to a user's registered email address.

---

### 5. Send Password Reset Email
- **Request Type**: `PUT`
- **Endpoint**: `/auth/reset-password`
- **Authentication Required**: No
- **Authorization Required**: No
- **Description**: Sends an email containing a temporary token for resetting the user's password.

---

## UserController Endpoints

### 1. Retrieve User by ID
- **Request Type**: `GET`
- **Endpoint**: `/user/{id}`
- **Authentication Required**: Yes
- **Authorization Required**:
  - The requesting user must:
    - Be the user themselves (`#id == authentication.name`), or
    - Have the role `ROLE_ADMIN`.
- **Description**: Fetches user details by their unique identifier.

---

### 2. Create User
- **Request Type**: `POST`
- **Endpoint**: `/user`
- **Authentication Required**: No
- **Authorization Required**: No
- **Description**: Creates a new user resource in the database.

---

### 3. Update Profile
- **Request Type**: `PUT`
- **Endpoint**: `/user/{id}/profile`
- **Authentication Required**: Yes
- **Authorization Required**:
  - The requesting user must:
    - Be the user themselves (`#id == authentication.name`), or
    - Have the role `ROLE_ADMIN`.
- **Description**: Updates the profile of a specified user.

---

### 4. Patch Profile
- **Request Type**: `PATCH`
- **Endpoint**: `/user/{id}/profile`
- **Authentication Required**: Yes
- **Authorization Required**:
  - The requesting user must:
    - Be the user themselves (`#id == authentication.name`), or
    - Have the role `ROLE_ADMIN`.
- **Description**: Partially updates the profile of a specified user.

---

### 5. Assign Badge
- **Request Type**: `POST`
- **Endpoint**: `/user/{userId}/badge`
- **Authentication Required**: Yes
- **Authorization Required**:
  - The badge giver (`giverId`) must:
    - Be the authenticated user (`#giverId == authentication.name`), or
    - Have the role `ROLE_ADMIN`.
- **Description**: Allows assigning a badge to a user.

---

### 6. Retrieve User Badges
- **Request Type**: `GET`
- **Endpoint**: `/user/{userId}/badge`
- **Authentication Required**: No
- **Authorization Required**: No
- **Description**: Retrieves all badges assigned to a user.

---

### 7. Send Friend Request
- **Request Type**: `POST`
- **Endpoint**: `/user/{userId}/friends/requests`
- **Authentication Required**: Yes
- **Authorization Required**: No
- **Description**: Allows a user to send a friend request to another user.

---

### 8. Accept or Decline Friend Request
- **Request Type**: `PUT`
- **Endpoint**: `/user/{userId}/friend-requests/{requestId}`
- **Authentication Required**: Yes
- **Authorization Required**:
  - The requesting user must:
    - Be the user themselves (`#userId == authentication.name`), or
    - Have the role `ROLE_ADMIN`.
- **Description**: Accepts or declines a friend request.

---

### 9. View Received Friend Requests
- **Request Type**: `GET`
- **Endpoint**: `/user/{userId}/friend-requests`
- **Authentication Required**: Yes
- **Authorization Required**:
  - The requesting user must:
    - Be the user themselves (`#userId == authentication.name`), or
    - Have the role `ROLE_ADMIN`.
- **Description**: Retrieves all friend requests received by a user.

# Event Service Authentication and Authorization Documentation

## Summary of Authentication and Authorization Policies

1. **Endpoints Without Authentication**:
   - `/event/{id}`

2. **Endpoints With Specific Authorization**:
   - `/event/{id}` (Update/Patch/Delete Event)


---

## Security Configuration Summary

The `SecurityConfig` class defines the global security policies for the Event Service:
- **Endpoints with Public Access**:
  - `/event/{id}`

- **All Other Endpoints**: Require authentication.

Additionally:
- CSRF protection is disabled.
- JWT-based authentication is used, with a custom Keycloak JWT Authentication Converter.

---

## EventController Endpoints

### 1. Retrieve Event  by ID
- **Request Type**: `GET`
- **Endpoint**: `/event/{id}`
- **Authentication Required**: No
- **Authorization Required**: No
- **Description**: Fetches event details by their unique identifier.

---

### 2. Create Event
- **Request Type**: `POST`
- **Endpoint**: `/event`
- **Authentication Required**: Yes
- **Authorization Required**: No
- **Description**: Creates a new event resource in the database.

---

### 3. Update Event
- **Request Type**: `PUT`
- **Endpoint**: `/event/{id}`
- **Authentication Required**: Yes
- **Authorization Required**:
  - The requesting user must:
    - Be the event creator (`@eventService.isCreator(#id, authentication.name)`), or
    - Have the role `ROLE_ADMIN`.
- **Description**: Updates a specified event.

---

### 4. Patch Event
- **Request Type**: `PATCH`
- **Endpoint**: `/event/{id}`
- **Authentication Required**: Yes
- **Authorization Required**:
  - The requesting user must:
    - Be the event creator (`@eventService.isCreator(#id, authentication.name)`), or
    - Have the role `ROLE_ADMIN`.
- **Description**: Partially updates a specified event.

---

### 5. Delete Event
- **Request Type**: `DELETE`
- **Endpoint**: `/event/{id}`
- **Authentication Required**: Yes
- **Authorization Required**:
    - Be the event creator (`@eventService.isCreator(#id, authentication.name)`), or
    - Have the role `ROLE_ADMIN`.
- **Description**: Deletes a specified event. 

---

### 6. Join Event
- **Request Type**: `Post`
- **Endpoint**: `/event/{id}/join`
- **Authentication Required**: yes
- **Authorization Required**: No
- **Description**: Join a specified event. 


