# API Documentation — Smart Leads Dashboard

Base URL: `http://localhost:5000/api`

---

## Authentication

### POST /auth/register
Register a new user.

**Body:**
```json
{ "name": "John", "email": "john@example.com", "password": "pass123", "role": "sales" }
```
`role` is optional — defaults to `sales`. Use `admin` for full access.

**Response 201:**
```json
{ "message": "Registered", "userId": "abc123" }
```

---

### POST /auth/login
Login and get JWT token.

**Body:**
```json
{ "email": "john@example.com", "password": "pass123" }
```

**Response 200:**
```json
{
  "token": "eyJ...",
  "user": { "id": "abc123", "name": "John", "email": "john@example.com", "role": "sales" }
}
```

---

## Leads
All lead endpoints require `Authorization: Bearer <token>` header.

---

### GET /leads
Get paginated list of leads with optional filters.

**Query Params:**

| Param | Type | Description |
|-------|------|-------------|
| status | string | Filter: `New`, `Contacted`, `Qualified`, `Lost` |
| source | string | Filter: `Website`, `Instagram`, `Referral` |
| search | string | Search by name or email |
| sort | string | `latest` (default) or `oldest` |
| page | number | Page number (default: 1) |
| limit | number | Per page (default: 10) |

**Example:** `GET /leads?status=Qualified&source=Instagram&search=Rahul&sort=latest&page=1`

**Response 200:**
```json
{
  "leads": [
    {
      "_id": "abc123",
      "name": "Rahul Sharma",
      "email": "rahul@example.com",
      "status": "Qualified",
      "source": "Instagram",
      "createdBy": { "_id": "xyz", "name": "Admin", "email": "admin@example.com" },
      "createdAt": "2026-05-18T10:00:00.000Z",
      "updatedAt": "2026-05-18T10:00:00.000Z"
    }
  ],
  "pagination": { "total": 1, "page": 1, "limit": 10, "pages": 1 }
}
```

---

### GET /leads/export
Export all leads as CSV. **Admin only.**

**Response:** CSV file download (`leads.csv`)

---

### GET /leads/:id
Get a single lead by ID.

**Response 200:** Lead object (same as above)
**Response 404:** `{ "message": "Lead not found" }`

---

### POST /leads
Create a new lead.

**Body:**
```json
{ "name": "Priya Singh", "email": "priya@example.com", "status": "New", "source": "Website" }
```
`status` is optional — defaults to `New`.

**Response 201:** Created lead object

---

### PUT /leads/:id
Update a lead. Sales users can only update their own leads.

**Body (any fields):**
```json
{ "status": "Contacted" }
```

**Response 200:** Updated lead object
**Response 403:** Forbidden (sales trying to edit another user's lead)
**Response 404:** Lead not found

---

### DELETE /leads/:id
Delete a lead. **Admin only.**

**Response 200:** `{ "message": "Deleted" }`

---

## Error Format
All errors follow this format:
```json
{ "message": "Error description here" }
```

## Status Codes
| Code | Meaning |
|------|---------|
| 200 | Success |
| 201 | Created |
| 400 | Bad request / validation error |
| 401 | Unauthorized (missing/invalid token) |
| 403 | Forbidden (insufficient role) |
| 404 | Not found |
| 409 | Conflict (e.g. email already exists) |
| 500 | Internal server error |
