# 📘 Pagination

Pagination is the technique of splitting a large dataset into smaller,
more manageable chunks (pages). It improves **performance, scalability,
and UX** when fetching data from a database or API.


We'll expose `/users` with **two query parameter styles**:

-   **Limit/Offset Pagination** → `GET /users?page=2&limit=10`\
-   **Cursor-based Pagination** → `GET /users?cursor=20&limit=10`

------------------------------------------------------------------------

## 1️⃣ REST API Endpoints

### 🔹 Limit/Offset Example

    GET /users?page=3&limit=10

**Response:**

``` json
{
  "data": [
    { "id": 21, "name": "Alice" },
    { "id": 22, "name": "Bob" }
  ],
  "pagination": {
    "page": 3,
    "limit": 10,
    "totalCount": 100,
    "totalPages": 10
  }
}
```

------------------------------------------------------------------------

### 🔹 Cursor Example

    GET /users?cursor=20&limit=10

**Response:**

``` json
{
  "data": [
    { "id": 21, "name": "Alice" },
    { "id": 22, "name": "Bob" }
  ],
  "pagination": {
    "nextCursor": 30,
    "hasMore": true
  }
}
```

------------------------------------------------------------------------

## 2️⃣ Go REST API Implementation (Gin)

``` go
package main

import (
    "net/http"
    "strconv"

    "github.com/gin-gonic/gin"
    "gorm.io/driver/postgres"
    "gorm.io/gorm"
)

type User struct {
    ID   uint   `json:"id"`
    Name string `json:"name"`
}

var db *gorm.DB

func main() {
    dsn := "host=localhost user=postgres password=postgres dbname=test port=5432 sslmode=disable"
    database, err := gorm.Open(postgres.Open(dsn), &gorm.Config{})
    if err != nil {
        panic(err)
    }
    db = database

    r := gin.Default()
    r.GET("/users", getUsers)

    r.Run(":8080")
}

func getUsers(c *gin.Context) {
    // Query params
    pageStr := c.Query("page")
    limitStr := c.Query("limit")
    cursorStr := c.Query("cursor")

    limit, _ := strconv.Atoi(limitStr)
    if limit == 0 {
        limit = 10
    }

    // Case 1: Cursor-based pagination
    if cursorStr != "" {
        cursor, _ := strconv.Atoi(cursorStr)
        var users []User
        db.Where("id > ?", cursor).Order("id ASC").Limit(limit).Find(&users)

        nextCursor := 0
        if len(users) > 0 {
            nextCursor = int(users[len(users)-1].ID)
        }

        c.JSON(http.StatusOK, gin.H{
            "data": users,
            "pagination": gin.H{
                "nextCursor": nextCursor,
                "hasMore":    len(users) == limit,
            },
        })
        return
    }

    // Case 2: Limit/Offset pagination
    page, _ := strconv.Atoi(pageStr)
    if page < 1 {
        page = 1
    }
    offset := (page - 1) * limit

    var users []User
    db.Order("id ASC").Limit(limit).Offset(offset).Find(&users)

    var totalCount int64
    db.Model(&User{}).Count(&totalCount)
    totalPages := (int(totalCount) + limit - 1) / limit

    c.JSON(http.StatusOK, gin.H{
        "data": users,
        "pagination": gin.H{
            "page":       page,
            "limit":      limit,
            "totalCount": totalCount,
            "totalPages": totalPages,
        },
    })
}
```

------------------------------------------------------------------------

## 3️⃣ API Behavior

-   **Limit/Offset** → works with `page` & `limit`.\
-   **Cursor-based** → works with `cursor` & `limit`.\
-   If both are provided, cursor takes **priority** (can change if you
    want).\
-   Metadata is returned in the `pagination` field.

------------------------------------------------------------------------

✅ This gives you a **production-ready REST API with both pagination
styles**.
