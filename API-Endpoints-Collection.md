
# **API Collection**

## **Base URL**
All API requests will be made to the following base URL:
```
http://your-domain.com/..
```

---

## **Endpoints**

### 1. **Public Routes**

#### **Test Page**
- **Endpoint**: `GET /api/test`
- **Description**: Unprotected route for testing purposes.
- **Request Headers**: None
- **Response**:
    ```json
    {
        "message": "Un-Protected Route ((Test page))"
    }
    ```

---

### 2. **Authentication Routes**

#### **Register**
- **Endpoint**: `POST  /api/auth/register`
- **Description**: Registers a new user and returns a token.
- **Request Headers**: None
- **Request Body**:
    ```json
    {
        "name": "John Doe",
        "email": "johndoe@example.com",
        "password": "password123",
        "password_confirmation": "password123",
        "role_id": "1",
        "phone_number": "1234567890"
    }
    ```
- **Response**:
    ```json
    {
        "user": {
            "id": 1,
            "name": "John Doe",
            "email": "johndoe@example.com",
            "role_id": "1",
            "phone_number": "1234567890"
        },
        "role": "admin",
        "token": "your_access_token_here"
    }
    ```

---

#### **Login**
- **Endpoint**: `POST /api/auth/login`
- **Description**: Logs in a user and returns a token.
- **Request Headers**: None
- **Request Body**:
    ```json
    {
        "email": "johndoe@example.com",
        "password": "password123"
    }
    ```
- **Response**:
    ```json
    {
        "user": {
            "id": 1,
            "name": "John Doe",
            "email": "johndoe@example.com",
            "role_id": "1"
        },
        "role": "admin",
        "token": "your_access_token_here"
    }
    ```

---

#### **Logout**
- **Endpoint**: `POST /api/logout`
- **Description**: Logs out the authenticated user and revokes the token.
- **Request Headers**:
    ```json
    {
        "Authorization": "Bearer your_access_token_here"
    }
    ```
- **Response**:
    ```json
    {
        "message": "Logged out successfully"
    }
    ```

---

### 3. **Protected Routes**

#### **Admin Routes**
- **Endpoint**: `GET /api/admin`
- **Description**: Access for admins only.
- **Request Headers**:
    ```json
    {
        "Authorization": "Bearer your_access_token_here"
    }
    ```
- **Response**:
    ```json
    {
        "message": "Hello Admin"
    }
    ```

---

#### **Vendor Routes**
- **Endpoint**: `GET /api/vendor`
- **Description**: Access for vendors only.
- **Request Headers**:
    ```json
    {
        "Authorization": "Bearer your_access_token_here"
    }
    ```
- **Response**:
    ```json
    {
        "message": "Hello Vendor"
    }
    ```

---

#### **Customer Routes**
- **Endpoint**: `GET /api/customer`
- **Description**: Access for customers only.
- **Request Headers**:
    ```json
    {
        "Authorization": "Bearer your_access_token_here"
    }
    ```
- **Response**:
    ```json
    {
        "message": "Hello Customer"
    }
    ```

---

### 4. **Order Routes**

#### **Place a New Order**
- **Endpoint**: `POST /api/orders`
- **Headers**:
    ```json
    {
        "Authorization": "Bearer <token>"
    }
    ```
- **Body (JSON)**:
    ```json
    {
        "shipping_address_id": 1,
        "billing_address_id": 1,
        "total_amount": 120.50,
        "shipping_amount": 10.00,
        "tax_amount": 5.00,
        "discount_amount": 2.50,
        "notes": "Please leave the package at the front door."
    }
    ```
- **Expected Response**:
    ```json
    {
        "id": 1,
        "order_number": "123e4567-e89b-12d3-a456-426614174000",
        "status": "pending",
        "total_amount": 120.50,
        "shipping_amount": 10.00,
        "tax_amount": 5.00,
        "discount_amount": 2.50,
        "payment_status": "pending",
        "payment_method": null,
        "notes": "Please leave the package at the front door.",
        "shipping_address_id": 1,
        "billing_address_id": 1,
        "created_at": "2024-11-27T10:00:00.000000Z",
        "updated_at": "2024-11-27T10:00:00.000000Z"
    }
    ```

---

#### **List Orders**
- **Endpoint**: `GET /api/orders`
- **Headers**:
    ```json
    {
        "Authorization": "Bearer <token>"
    }
    ```
- **Expected Response**:
    ```json
    [
        {
            "id": 1,
            "order_number": "123e4567-e89b-12d3-a456-426614174000",
            "status": "pending",
            "total_amount": 120.50,
            "shipping_amount": 10.00,
            "tax_amount": 5.00,
            "discount_amount": 2.50,
            "payment_status": "pending",
            "shipping_address_id": 1,
            "billing_address_id": 1,
            "created_at": "2024-11-27T10:00:00.000000Z",
            "updated_at": "2024-11-27T10:00:00.000000Z"
        }
    ]
    ```

---

## **Authorization**

### **Token-Based Authentication**
After successful login or registration, include the token in the `Authorization` header for all protected routes.
Example:
```
Authorization: Bearer your_access_token_here
```

---

## **Error Responses**

### **Validation Error**
- **Status Code**: `422`
- **Response**:
    ```json
    {
        "status": "error",
        "message": "Validation failed",
        "errors": {
            "email": ["The email field is required."],
            "password": ["The password field is required."]
        }
    }
    ```

### **Unauthorized**
- **Status Code**: `401`
- **Response**:
    ```json
    {
        "status": "error",
        "message": "Unauthorized"
    }
    ```

---

## **Roles**

- **Admin**: Can access `/admin` and other admin-specific routes.
- **Vendor**: Can access `/vendor` and other vendor-specific routes.
- **Customer**: Can access `/customer` and other customer-specific routes.

---

This collection provides developers with a structured guide to interact with your API endpoints effectively.