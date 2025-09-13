# API Design and Architecture

## What is an API?

**API** stands for **Application Programming Interface**. It allows different software applications to communicate and interact with each other, enabling integration and data exchange.

---

## Types of APIs

### 1. REST (Representational State Transfer)
- Uses standard HTTP methods: `GET`, `POST`, `PUT`, `DELETE`
- Stateless and scalable
- Commonly uses JSON for data exchange

### 2. SOAP (Simple Object Access Protocol)
- Relies on XML-based messaging
- Strict standards and built-in error handling

### 3. GraphQL
- Clients request only the data they need
- More flexible than REST
- Single endpoint for all requests (unlike REST's multiple endpoints)

### 4. gRPC (Google Remote Procedure Call)
- Uses HTTP/2 for transport
- Supports bi-directional streaming
- Ideal for microservices communication
- Uses Protocol Buffers for serialization

### 5. WebSockets
- Enables real-time, full-duplex communication over a single TCP connection
- Suitable for chat applications, live updates, and real-time features

---

## Data Formats

### JSON (JavaScript Object Notation)
A lightweight, human-readable data format commonly used in APIs.

```json
{
	"key": "value",
	"array": [1, 2, 3],
	"object": {
		"nestedKey": "nestedValue"
	}
}
```

### XML
Used in SOAP APIs for structured data exchange.

---

## REST API Design Principles

### HTTP Methods
- **GET**: Retrieve data from the server (should not change server state; idempotent)
- **POST**: Create a new resource
- **PUT**: Update/replace an existing resource (idempotent)
- **PATCH**: Partially update a resource
- **DELETE**: Remove a resource (idempotent)

### URL Structure

```
baseUrl/api/v1/resource/{id}
```

- `baseUrl`: Root URL of the API
- `api`: Indicates API endpoint
- `v1`: API version
- `resource`: The resource being accessed (e.g., users, products)
- `{id}`: Unique identifier for the resource

#### Examples

- **Get comments for a post:**
	```
	GET /posts/{postId}/comments
	```
- **Add a comment to a post:**
	```
	POST /posts/{postId}/comments
	Body:
	{
		"author": "John Doe",
		"content": "Great post!"
	}
	```
- **Update a comment:**
	```
	PUT /comments/{commentId}
	```
- **Partially update a comment:**
	```
	PATCH /comments/{commentId}
	Body:
	{
		"content": "Updated content"
	}
	```
- **Delete a comment:**
	```
	DELETE /comments/{commentId}
	```

### Path vs Query Parameters

- **Path Parameters**: Identify specific resources (e.g., `/users/{userId}/posts`)
- **Query Parameters**: Used for filtering, sorting, pagination (e.g., `/comments?author=JohnDoe`)
- **Request Body**: Used for creating or updating resources (often contains sensitive data)

---

## Idempotency

An operation is **idempotent** if performing it multiple times has the same effect as performing it once. (e.g., `PUT` and `DELETE` should be idempotent.)

---

## HTTP Status Codes

| Code | Meaning                                    |
|------|--------------------------------------------|
| 200  | OK – Request was successful                |
| 201  | Created – Resource was created             |
| 204  | No Content – Success, no content returned  |
| 300  | Redirect – Further action required         |
| 400  | Bad Request – Invalid request              |
| 401  | Unauthorized – Authentication required     |
| 403  | Forbidden – Access denied                  |
| 404  | Not Found – Resource not found             |
| 429  | Too Many Requests – Rate limiting          |
| 500  | Internal Server Error                      |
| 503  | Service Unavailable – Server overloaded    |

---

## Best Practices

- Use clear, consistent naming conventions
- Version your API (e.g., `/api/v1/`)
- Use proper HTTP status codes
- Document your API endpoints and data formats
- Secure sensitive data (use HTTPS, authentication, and authorization)

---

*This document provides a concise overview of API types, RESTful design, and best practices for building robust APIs.*


