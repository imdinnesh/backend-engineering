
# API Response Structure

When designing API responses, consistency and clarity are key. Common response formats include:

- **Array**: `[ ... ]` (for lists of items)
- **Object**: `{ ... }` (for single resources)
- **Nested Object**: `{ ... }` (recommended, includes metadata and data)

### Example: Standard Nested API Response

```json
{
    "status": "success",
    "message": "Data retrieved successfully",
    "continuationToken": null,
    "data": {
        "id": 1,
        "name": "John Doe",
        "email": "john.doe@example.com"
    }
}
```

**Field Descriptions:**
- `status`: Indicates success or error (e.g., "success", "error")
- `message`: Human-readable message for context
- `continuationToken`: For pagination (null if not paginated)
- `data`: The actual resource or result

---

# HTTP Status Codes

Use the correct status code to indicate the result of an API request. Here are the most common ones:

| Code | Name                   | Description                                 |
|------|------------------------|---------------------------------------------|
| 200  | OK                     | Request succeeded                           |
| 201  | Created                | Resource created                            |
| 204  | No Content             | Success, no content to return               |
| 301  | Permanent Redirect     | Resource moved permanently                  |
| 302  | Temporary Redirect     | Resource moved temporarily                  |
| 400  | Bad Request            | Invalid request from client                 |
| 401  | Unauthorized           | Authentication required/failed              |
| 403  | Forbidden              | Authenticated but not allowed               |
| 404  | Not Found              | Resource not found                          |
| 409  | Conflict               | Request conflicts with current state        |
| 500  | Internal Server Error  | Server encountered an error                 |
| 502  | Bad Gateway            | Invalid response from upstream server       |
| 503  | Service Unavailable    | Server temporarily unavailable              |
| 504  | Gateway Timeout        | Upstream server failed to respond in time   |

---

**Tips:**
- Always return a clear, structured response body (even for errors)
- Use status codes consistently
- Include helpful messages for clients

---

*This document summarizes best practices for API response formats and status code usage.*

