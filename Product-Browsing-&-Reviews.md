## **Endpoints**

### 1. **Product Browsing**

#### **show products**
- **Endpoint**: `GET /api/customer/products`
- **Description**: Showing all products.
- **Request Headers**:
    ```json
    {
        "Authorization": "Bearer your_access_token_here"
    }
    ```
- **Response**:
    ```json
    {
        "current_page": 1,
    "data": [
        {
            "id": 132,
            "artisan_id": 199,
            "category_id": 152,
            "name": "Repellendus ut sint",
            "slug": "repellendus-ut-sint",
            "description": "A eum laudantium delectus sed reiciendis. Earum ratione corrupti illum qui. Aut labore libero provident quis.",
            "price": "488.66",
            "discount_price": null,
            "stock_quantity": 67,
            "sku": "SKUJIO",
            "status": "active",
            "is_featured": 1,
            "meta_title": "Qui voluptas minima omnis tempora sed sapiente ea.",
            "meta_description": "Quas eveniet ab illum qui et sint ut.",
            "created_at": "2024-11-23T23:11:13.000000Z",
            "updated_at": "2024-11-23T23:11:13.000000Z",
            "deleted_at": null,
            "category": {
                "id": 152,
                "parent_id": null,
                "name": "Amet aperiam",
                "slug": "amet-aperiam-6742611105226",
                "description": "Quae porro non dicta officiis.",
                "image": "https://via.placeholder.com/640x480.png/00ddcc?text=repellat",
                "status": "active",
                "created_at": "2024-11-23T23:11:13.000000Z",
                "updated_at": "2024-11-23T23:11:13.000000Z"
            },
            "attributes": [],
            "images": []
        },
        {
            "id": 82,
            "artisan_id": 103,
            "category_id": 102,
            "name": "Ducimus iste sed",
            "slug": "ducimus-iste-sed",
            "description": "Et blanditiis mollitia dignissimos unde. Similique veniam architecto vero totam rem omnis. Qui voluptatibus porro accusantium suscipit explicabo est et voluptas.",
            "price": "233.80",
            "discount_price": null,
            "stock_quantity": 91,
            "sku": "SKUTXM",
            "status": "active",
            "is_featured": 0,
            "meta_title": "Nisi provident aut placeat possimus laboriosam voluptatem iste.",
            "meta_description": "Beatae est consequatur sed.",
            "created_at": "2024-11-23T23:11:12.000000Z",
            "updated_at": "2024-11-23T23:11:12.000000Z",
            "deleted_at": null,
            "category": {
                "id": 102,
                "parent_id": null,
                "name": "Qui explicabo",
                "slug": "qui-explicabo-6742611006eed",
                "description": "Autem natus non odit.",
                "image": "https://via.placeholder.com/640x480.png/009900?text=officia",
                "status": "inactive",
                "created_at": "2024-11-23T23:11:12.000000Z",
                "updated_at": "2024-11-23T23:11:12.000000Z"
            },
            "attributes": [],
            "images": []
        },
    }
    ```

---

#### **single product**
- **Endpoint**: `GET /api/customer/products/{productId}`
- **Description**: show details about specific product.
- **Request Headers**:
    ```json
    {
        "Authorization": "Bearer your_access_token_here"
    }
    ```
- **Response**:
    ```json
    {
        "id": 86,
    "artisan_id": 107,
    "category_id": 106,
    "name": "Molestiae voluptas molestiae",
    "slug": "molestiae-voluptas-molestiae",
    "description": "Eum quia qui est fugit. Labore vitae neque qui culpa quia tempore placeat laudantium.",
    "price": "439.70",
    "discount_price": null,
    "stock_quantity": 24,
    "sku": "SKUYZT",
    "status": "draft",
    "is_featured": 1,
    "meta_title": "Ab dolore consequatur possimus neque aliquam atque ut totam.",
    "meta_description": "Repellendus cum sunt suscipit accusamus.",
    "created_at": "2024-11-23T23:11:12.000000Z",
    "updated_at": "2024-11-23T23:11:12.000000Z",
    "deleted_at": null,
    "category": {
        "id": 106,
        "parent_id": null,
        "name": "Mollitia nesciunt",
        "slug": "mollitia-nesciunt-674261104b314",
        "description": "Ut facere maiores qui maxime mollitia unde.",
        "image": "https://via.placeholder.com/640x480.png/00dd33?text=et",
        "status": "active",
        "created_at": "2024-11-23T23:11:12.000000Z",
        "updated_at": "2024-11-23T23:11:12.000000Z"
    },
    "images": [],
    "attributes": [],
    "vendor": null,
    "reviews": [],
    "inventory_transactions": [],
    "views": [
        {
            "id": 1,
            "product_id": 86,
            "user_id": 108,
            "ip_address": "177.133.96.202",
            "created_at": "2024-11-23T23:11:12.000000Z",
            "updated_at": "2024-11-23T23:11:12.000000Z"
        }
    ],
    "wishlists": []
    }
    ```

---

### 1. **Product Review**

#### **show Reviews**
- **Endpoint**: `GET /api/customer/products/{productId}/reviews`
- **Description**: showing all reviews about specific product.
- **Request Headers**:
    ```json
    {
        "Authorization": "Bearer your_access_token_here"
    }
    ```
- **Response**:
    ```json
    {
        "success": true,
    "data": [
        {
            "id": 342,
            "rating": 3,
            "title": "Id laudantium occaecati non culpa aperiam enim ex.",
            "comment": "Vel natus aperiam consequuntur veniam aut quia. Ullam nesciunt aut ad veniam nisi culpa. Amet culpa architecto et beatae nulla neque ratione.",
            "status": "approved",
            "created_at": "2024-11-23T23:11:04.000000Z",
            "updated_at": "2024-11-23T23:11:04.000000Z",
            "user_id": 30,
            "product_id": 35,
            "order_item_id": 342
        },
        {
            "id": 196,
            "rating": 3,
            "title": "Recusandae sed corrupti ut error sunt a officiis.",
            "comment": "Eos culpa repellat voluptates eos qui. Aut consequatur ipsa omnis. Beatae aut ut id hic. Voluptatem explicabo ipsa et labore commodi ullam.",
            "status": "approved",
            "created_at": "2024-11-23T23:11:01.000000Z",
            "updated_at": "2024-11-23T23:11:01.000000Z",
            "user_id": 20,
            "product_id": 35,
            "order_item_id": 196
        },
        {
            "id": 197,
            "rating": 2,
            "title": "Fuga aliquid dolores distinctio reiciendis voluptate.",
            "comment": "Sed ut eaque quisquam ea beatae. Aut enim sunt expedita nobis magnam et consequatur optio. Voluptatibus ad fuga ab non placeat. Ut omnis a nihil deserunt sit omnis laborum qui. Voluptates dolorem voluptatem error explicabo.",
            "status": "approved",
            "created_at": "2024-11-23T23:11:01.000000Z",
            "updated_at": "2024-11-23T23:11:01.000000Z",
            "user_id": 20,
            "product_id": 35,
            "order_item_id": 197
        },
        {
            "id": 3,
            "rating": 2,
            "title": "Nihil quisquam voluptas delectus sint sint.",
            "comment": "Ipsa in est dolores consequatur ut ea dolorem. Minima harum mollitia non commodi est placeat fuga. Voluptatibus vitae ex ipsa eius. Eius blanditiis ut voluptatibus praesentium voluptatem tempore odit ex.",
            "status": "approved",
            "created_at": "2024-11-23T23:10:58.000000Z",
            "updated_at": "2024-11-23T23:10:58.000000Z",
            "user_id": 55,
            "product_id": 35,
            "order_item_id": 3
        }
    ]
    }
    ```

---

#### **add review**
- **Endpoint**: `POST /api/customer/products/{productId}/reviews`
- **Description**: add review for specific product.
- **Request Headers**:
    ```json
    {
        "Authorization": "Bearer your_access_token_here"
    }
    ```
- **Request Body**:
    ```json
    {
        "rating": 4,
    "title": "nice",
    "comment": "good product",
    "order_id": 1
    }
    ```
- **Response**:
    ```json
    {
    "user_id": 207,
    "product_id": "35",
    "order_item_id": 1,
    "rating": 4,
    "title": "nice",
    "comment": "good product",
    "status": "pending",
    "updated_at": "2024-11-26T21:54:09.000000Z",
    "created_at": "2024-11-26T21:54:09.000000Z",
    "id": 455
}
    ```

---

#### **delete review**
- **Endpoint**: `DELETE /api/customer/reviews/{reviewId}`
- **Description**: delete review.
- **Request Headers**:
    ```json
    {
        "Authorization": "Bearer your_access_token_here"
    }
    ```
- **Response**:
    ```json
    {
       "message": "Review deleted successfully" 
    }
    ```

---

#### **update review status for admin**
- **Endpoint**: `PUT /api/admin/reviews/{reviewId}/status`
- **Description**: update review status from `pending` to `approved` or `rejected`.
- **Request Headers**:
    ```json
    {
        "Authorization": "Bearer your_access_token_here"
    }
    ```
- **Request Body**:
    ```json
    {
         "status": "approved"
    }
    ```
- **Response**:
    ```json
    {
        "message": "The review status has been changed from 'pending' to 'approved'.",
        "review": {
          "id": 455,
          "rating": 4,
          "title": "nice",
          "comment": "good product",
          "status": "approved",
          "created_at": "2024-11-26T21:54:09.000000Z",
          "updated_at": "2024-11-26T23:31:21.000000Z",
          "user_id": 207,
          "product_id": 35,
          "order_item_id": 1
      }
    }
    ```


---

