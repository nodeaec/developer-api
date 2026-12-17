# Products & Media Management

This guide covers endpoints for creating and updating products, suggesting product slugs, managing gallery images and videos, and attaching reference documentation (PDF user manuals, integration guides).

All endpoints accept either a product's 14-character Base62 `publicId` or its human-readable `slug` in the URL path:
```text
/developer/products/:idOrSlug
```

---

## 1. List Products

Retrieve all products owned by your developer profile, optionally filtered by status. The list is not paginated.

Products are returned in alphabetical order by name.

```http
GET /developer/products?status=published HTTP/1.1
Host: api.nodeaec.com.br
Authorization: Bearer aec_...
```

### Query Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `status` | string | No | Filter by status: `draft`, `published`, `paused`, `archived`, or `suspended`. An unknown value is ignored and all products are returned. |

### Example cURL

```bash
curl -s -X GET "https://api.nodeaec.com.br/developer/products?status=published" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN"
```

### Response `200 OK`

Each product carries its catalog fields, tags, images, and versions (with their release files). `price` is a number or `null`; `tags` are tag objects, not plain strings.

```json
{
  "products": [
    {
      "publicId": "1a2b3c4d5e6f7g",
      "name": "Smart Clash Detector",
      "slug": "smart-clash-detector",
      "description": "## Features\n\n- Real-time geometric intersection tests",
      "requirements": "Autodesk Revit 2024 or newer, Windows 10/11 64-bit",
      "status": "published",
      "curationNotes": null,
      "price": 0,
      "allowTrials": false,
      "createdAt": "2026-09-01T10:00:00.000Z",
      "updatedAt": "2026-10-18T14:32:00.000Z",
      "categoryId": "3k4j5h6g7f8d9s",
      "developerProfileId": "4r5t6y7u8i9o0p",
      "tags": [
        {
          "publicId": "7x8y9z0a1b2c3d",
          "name": "Revit",
          "slug": "revit",
          "createdAt": "2026-08-01T10:00:00.000Z",
          "updatedAt": "2026-08-01T10:00:00.000Z"
        }
      ],
      "images": [
        {
          "publicId": "4m5n6b7v8c9x0z",
          "imageUrl": "https://storage.example.com/signed-media-url",
          "altText": "Clash grouping dialog",
          "position": 0,
          "createdAt": "2026-09-01T10:05:00.000Z",
          "storedFile": true,
          "fileSizeBytes": 245120,
          "sha256": "3a7bd3e2360a3d29eea436cdfb27d37feeacab6035460f6ee8002d790f32ae48",
          "contentType": "image/webp"
        }
      ],
      "versions": [
        {
          "publicId": "9z8y7x6w5v4u3t",
          "version": "1.2.0",
          "description": "Added Revit 2026 support.",
          "allowDownload": true,
          "status": "published",
          "createdAt": "2026-10-10T07:45:00.000Z",
          "updatedAt": "2026-10-10T08:00:00.000Z",
          "files": []
        }
      ]
    }
  ]
}
```

---

## 2. Suggest a Product Slug

Ask the API for a free slug before creating a product. `base` itself is returned when available; otherwise the API suggests the first free `base-N` suffix.

```http
GET /developer/products/slug-suggestion?base=smart-clash-detector&excludePublicId=1a2b3c4d5e6f7g HTTP/1.1
Host: api.nodeaec.com.br
Authorization: Bearer aec_...
```

### Query Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `base` | string | Yes | Candidate slug (`[a-z0-9]+(?:-[a-z0-9]+)*`, up to 255 characters). Invalid values return `400 INVALID_SLUG`. |
| `excludePublicId` | string | No | Your own product's public ID, ignored when checking collisions (useful while editing an existing product). A product owned by another developer returns `404 RECORD_NOT_FOUND`. |

### Example cURL

```bash
curl -s -X GET "https://api.nodeaec.com.br/developer/products/slug-suggestion?base=smart-clash-detector" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN"
```

### Response `200 OK`

```json
{
  "slug": "smart-clash-detector-2",
  "available": false
}
```

`available` is `true` when `base` itself is free, so `slug` equals `base`. Otherwise `available` is `false` and `slug` is the first free suffixed alternative.

---

## 3. Get Product Details

Inspect a single product, including its current versions, release files, gallery media, reference documents, category, and tags. The product payload is wrapped under `product`.

```http
GET /developer/products/:idOrSlug HTTP/1.1
Host: api.nodeaec.com.br
Authorization: Bearer aec_...
```

### Example cURL

```bash
curl -s -X GET "https://api.nodeaec.com.br/developer/products/smart-clash-detector" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN"
```

### Response `200 OK`

```json
{
  "product": {
    "publicId": "1a2b3c4d5e6f7g",
    "name": "Smart Clash Detector",
    "slug": "smart-clash-detector",
    "description": "## Features\n\n- Real-time geometric intersection tests\n- Rule-based tolerance filters\n- One-click BCF 2.1 reporting",
    "requirements": "Autodesk Revit 2024 or newer, Windows 10/11 64-bit",
    "status": "published",
    "curationNotes": null,
    "price": 0,
    "allowTrials": false,
    "createdAt": "2026-09-01T10:00:00.000Z",
    "updatedAt": "2026-10-18T14:32:00.000Z",
    "categoryId": "3k4j5h6g7f8d9s",
    "developerProfileId": "4r5t6y7u8i9o0p",
    "category": {
      "publicId": "3k4j5h6g7f8d9s",
      "name": "Quality & Coordination",
      "slug": "coordination",
      "description": null,
      "icon": "fa-layer-group",
      "createdAt": "2026-07-01T09:00:00.000Z",
      "updatedAt": "2026-07-01T09:00:00.000Z"
    },
    "tags": [
      {
        "publicId": "7x8y9z0a1b2c3d",
        "name": "Revit",
        "slug": "revit",
        "createdAt": "2026-08-01T10:00:00.000Z",
        "updatedAt": "2026-08-01T10:00:00.000Z"
      }
    ],
    "versions": [
      {
        "publicId": "9z8y7x6w5v4u3t",
        "version": "1.2.0",
        "description": "Added Revit 2026 support.",
        "allowDownload": true,
        "status": "published",
        "createdAt": "2026-10-10T07:45:00.000Z",
        "updatedAt": "2026-10-10T08:00:00.000Z",
        "files": [
          {
            "publicId": "2d3e4f5g6h7j8k",
            "name": "SmartClashDetector-1.2.0.zip",
            "description": "Portable ZIP archive with addin manifest",
            "isDefault": true,
            "fileUrl": null,
            "storedFile": true,
            "fileSizeBytes": 15482910,
            "sha256": "3a7bd3e2360a3d29eea436cdfb27d37feeacab6035460f6ee8002d790f32ae48",
            "contentType": "application/zip",
            "reviewStatus": "approved",
            "removalRequested": false,
            "artifactClass": "software",
            "artifactClassSource": "extension",
            "createdAt": "2026-10-10T07:50:00.000Z",
            "updatedAt": "2026-10-12T09:00:00.000Z",
            "downloadUrl": "https://storage.example.com/signed-download-url"
          }
        ]
      }
    ],
    "images": [
      {
        "publicId": "4m5n6b7v8c9x0z",
        "imageUrl": "https://storage.example.com/signed-media-url",
        "altText": "Clash grouping dialog",
        "position": 0,
        "createdAt": "2026-09-01T10:05:00.000Z",
        "storedFile": true,
        "fileSizeBytes": 245120,
        "sha256": "3a7bd3e2360a3d29eea436cdfb27d37feeacab6035460f6ee8002d790f32ae48",
        "contentType": "image/webp"
      }
    ],
    "documents": [
      {
        "publicId": "7p8o9i0u1y2t3r",
        "title": "Smart Clash Detector User Guide v1.2",
        "description": "Installation and usage guide.",
        "documentUrl": "https://storage.example.com/signed-media-url",
        "allowDownload": true,
        "createdAt": "2026-09-02T11:00:00.000Z",
        "storedFile": true,
        "fileSizeBytes": 3450120,
        "sha256": "3a7bd3e2360a3d29eea436cdfb27d37feeacab6035460f6ee8002d790f32ae48",
        "contentType": "application/pdf"
      }
    ]
  }
}
```

> [!NOTE]
> `imageUrl`, `documentUrl`, and `downloadUrl` are short-lived presigned URLs. Request the product again to obtain fresh links.

---

## 4. Create a Product Draft

Create a new product draft. The product starts in `draft` status; `categoryId` and `tags` accept human-readable slugs or 14-character Base62 `publicId`s.

```http
POST /developer/products HTTP/1.1
Host: api.nodeaec.com.br
Authorization: Bearer aec_...
Content-Type: application/json

{
  "name": "IFC Property Inspector",
  "slug": "ifc-property-inspector",
  "description": "Full product markdown description...",
  "requirements": "Windows 10/11 64-bit",
  "categoryId": "interoperability",
  "tags": ["ifc", "openbim", "revit"],
  "allowTrials": false
}
```

### Request Body Parameters

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `name` | string | Yes | Product display title (trimmed, up to 255 characters). |
| `slug` | string | Yes | URL-friendly identifier: lowercase letters, digits, and single hyphens (`[a-z0-9]+(?:-[a-z0-9]+)*`, up to 255 characters). Must be globally unique (`409 PRODUCT_SLUG_TAKEN`). Use `slug-suggestion` to pick a free slug. |
| `categoryId` | string | Yes | Category slug (e.g. `interoperability`) or Base62 `publicId`. |
| `description` | string | No | Full Markdown overview (up to 5,000 characters). |
| `requirements` | string | No | System requirements (up to 5,000 characters). |
| `price` | number/string | No | Price between `0` and `999999.99`, rounded to 2 decimals (`400 INVALID_PRODUCT_PRICE`). Omitted, blank, or `null` stores `null`. Checkout is not available yet; the Developer Portal shows the price field as unavailable until purchases launch. |
| `allowTrials` | boolean | No | Whether trial licenses are offered (default `false`). |
| `tags` | string[] | No | Up to 20 tag slugs or Base62 `publicId`s (`400 INVALID_TAGS` above the limit). |

### Example cURL

```bash
curl -X POST "https://api.nodeaec.com.br/developer/products" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "IFC Property Inspector",
    "slug": "ifc-property-inspector",
    "description": "Inspect and validate IFC 4x3 custom Pset schemas.",
    "requirements": "Windows 10/11 64-bit",
    "categoryId": "interoperability",
    "tags": ["ifc", "openbim", "revit"]
  }'
```

### Response `201 Created`

```json
{
  "product": {
    "publicId": "5f6e7d8c9b0a1z",
    "name": "IFC Property Inspector",
    "slug": "ifc-property-inspector",
    "description": "Inspect and validate IFC 4x3 custom Pset schemas.",
    "requirements": "Windows 10/11 64-bit",
    "status": "draft",
    "curationNotes": null,
    "price": null,
    "allowTrials": false,
    "createdAt": "2026-10-20T03:00:00.000Z",
    "updatedAt": "2026-10-20T03:00:00.000Z",
    "categoryId": "8h7g6f5e4d3c2b",
    "developerProfileId": "4r5t6y7u8i9o0p",
    "tags": [
      {
        "publicId": "5t6y7u8i9o0p1a",
        "name": "IFC",
        "slug": "ifc",
        "createdAt": "2026-08-01T10:00:00.000Z",
        "updatedAt": "2026-08-01T10:00:00.000Z"
      }
    ]
  }
}
```

---

## 5. Update a Product

Update metadata, description, requirements, pricing flags, categories, or tags on an existing product. All fields are optional; at least one change is expected. `slug` can only be changed while the product is not `published`; published products reject slug changes with `400 SLUG_LOCKED`.

```http
PUT /developer/products/:idOrSlug HTTP/1.1
Host: api.nodeaec.com.br
Authorization: Bearer aec_...
Content-Type: application/json

{
  "description": "Updated overview with support for IFC 4.3 Add2.",
  "requirements": "Windows 10/11 64-bit, Revit 2024+",
  "tags": ["ifc", "openbim", "revit", "ifc43"],
  "allowTrials": true
}
```

The request accepts the same fields as product creation: `name`, `slug`, `description`, `requirements`, `price`, `allowTrials`, `categoryId`, and `tags`.

### Example cURL

```bash
curl -X PUT "https://api.nodeaec.com.br/developer/products/ifc-property-inspector" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "description": "Updated overview with support for IFC 4.3 Add2.",
    "tags": ["ifc", "openbim", "revit", "ifc43"]
  }'
```

### Response `200 OK`

```json
{
  "product": {
    "publicId": "5f6e7d8c9b0a1z",
    "name": "IFC Property Inspector",
    "slug": "ifc-property-inspector",
    "description": "Updated overview with support for IFC 4.3 Add2.",
    "requirements": "Windows 10/11 64-bit, Revit 2024+",
    "status": "draft",
    "curationNotes": null,
    "price": null,
    "allowTrials": true,
    "createdAt": "2026-10-20T03:00:00.000Z",
    "updatedAt": "2026-10-20T04:00:00.000Z",
    "categoryId": "8h7g6f5e4d3c2b",
    "developerProfileId": "4r5t6y7u8i9o0p",
    "tags": []
  }
}
```

---

## 6. Delete a Product

Permanently delete a product with all its versions, files, and media. This only works while nobody holds a license for the product and the product has no downloads; otherwise the API returns `409 PRODUCT_HAS_CUSTOMERS` and the product can only be archived (`POST /developer/products/:idOrSlug/archive`), which keeps licensed customers' downloads working.

Deleting, pausing, and archiving the whole product are the only writes allowed while the current Developer Agreement is not accepted.

```http
DELETE /developer/products/:idOrSlug HTTP/1.1
Host: api.nodeaec.com.br
Authorization: Bearer aec_...
```

### Example cURL

```bash
curl -X DELETE "https://api.nodeaec.com.br/developer/products/ifc-property-inspector" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN"
```

### Response `200 OK`

```json
{
  "product": {
    "publicId": "5f6e7d8c9b0a1z",
    "name": "IFC Property Inspector",
    "slug": "ifc-property-inspector",
    "status": "draft"
  }
}
```

The response returns the deleted product as it was.

---

## 7. Pause a Product

Pause a currently published product, temporarily removing it from the public marketplace. The product status transitions from `published` to `paused`; other states return `400 PRODUCT_NOT_PUBLISHED`. Customers who already hold a license keep downloading the versions their license covers.

```http
POST /developer/products/:idOrSlug/pause HTTP/1.1
Host: api.nodeaec.com.br
Authorization: Bearer aec_...
```

### Example cURL

```bash
curl -X POST "https://api.nodeaec.com.br/developer/products/ifc-property-inspector/pause" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN"
```

### Response `200 OK`

```json
{
  "product": {
    "publicId": "5f6e7d8c9b0a1z",
    "name": "IFC Property Inspector",
    "slug": "ifc-property-inspector",
    "status": "paused"
  }
}
```

---

## 8. Resume a Product

Resume a `paused` or `archived` product, returning it to `published` status in the marketplace. Other states return `400 PRODUCT_NOT_PAUSED`.

```http
POST /developer/products/:idOrSlug/resume HTTP/1.1
Host: api.nodeaec.com.br
Authorization: Bearer aec_...
```

### Example cURL

```bash
curl -X POST "https://api.nodeaec.com.br/developer/products/ifc-property-inspector/resume" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN"
```

### Response `200 OK`

```json
{
  "product": {
    "publicId": "5f6e7d8c9b0a1z",
    "name": "IFC Property Inspector",
    "slug": "ifc-property-inspector",
    "status": "published"
  }
}
```

---

## 9. Archive a Product

Retire a product from the catalog without deleting it, keeping licensed customers' downloads available. Any status can be archived except `archived` (`400 PRODUCT_ALREADY_ARCHIVED`) and `suspended` (`400 PRODUCT_SUSPENDED`).

```http
POST /developer/products/:idOrSlug/archive HTTP/1.1
Host: api.nodeaec.com.br
Authorization: Bearer aec_...
```

### Example cURL

```bash
curl -X POST "https://api.nodeaec.com.br/developer/products/ifc-property-inspector/archive" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN"
```

### Response `200 OK`

```json
{
  "product": {
    "publicId": "5f6e7d8c9b0a1z",
    "name": "IFC Property Inspector",
    "slug": "ifc-property-inspector",
    "status": "archived"
  }
}
```

---

## 10. Gallery Media Management

### Upload a gallery image or video

The gallery accepts PNG, JPEG, WebP, MP4 and WebM. The declared MIME type must match the file extension (`image/png`, `image/jpeg`, `image/webp`, `video/mp4`, `video/webm`); anything else returns `400 UNSUPPORTED_FILE_TYPE`. Images and videos share the limit of 10 items per product (`400 PRODUCT_MAX_IMAGES_EXCEEDED`) and use the platform's per-file upload limit (`413 PAYLOAD_TOO_LARGE`). Use H.264 for MP4 or VP8/VP9 for WebM for browser playback.

```bash
curl -X POST "https://api.nodeaec.com.br/developer/products/ifc-property-inspector/images/upload" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN" \
  -F "file=@./media/overview.mp4;type=video/mp4" \
  -F "altText=Property set editor" \
  -F "position=0"
```

### Form-Data Parameters

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `file` | Binary | Yes | Gallery image or video file (PNG, JPEG, WebP, MP4, WebM). |
| `altText` | string | No | Description up to 255 characters (`400 INVALID_ALT_TEXT`). |
| `position` | integer | No | Non-negative gallery position (`400 INVALID_POSITION`). Defaults to `0`. |

### Response `201 Created`

```json
{
  "image": {
    "publicId": "4m5n6b7v8c9x0z",
    "imageUrl": "https://storage.example.com/signed-media-url",
    "altText": "Property set editor",
    "position": 0,
    "createdAt": "2026-10-20T03:05:00.000Z",
    "storedFile": true,
    "fileSizeBytes": 245120,
    "sha256": "3a7bd3e2360a3d29eea436cdfb27d37feeacab6035460f6ee8002d790f32ae48",
    "contentType": "video/mp4"
  }
}
```

The `image` response and `images` collection carry both media types. For stored items, use `contentType` to determine how to render the URL.

> [!NOTE]
> At least one gallery **image** (not a video) is required before submitting a new product for review through `POST /developer/products/:idOrSlug/submit-review`.

### Reorder gallery items

```bash
curl -X PUT "https://api.nodeaec.com.br/developer/products/ifc-property-inspector/images/reorder" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "imagePublicIds": [
      "4m5n6b7v8c9x0z",
      "6k7l8m9n0p1q2r",
      "8s9t0u1v2w3x4y"
    ]
  }'
```

`imagePublicIds` must be a non-empty array of unique gallery item public IDs belonging to the product (`400 INVALID_FIELD`, `404 IMAGE_NOT_FOUND`). Each listed item receives its array index as `position`. The response returns the updated items in the supplied order under `images`.

### Update or delete a gallery item

`PUT .../images/:imagePublicId` accepts `altText` (string up to 255 characters or `null` to clear) and/or `position` (non-negative integer). `DELETE .../images/:imagePublicId` removes the item and returns it under `image`.

```bash
# Update the description
curl -X PUT "https://api.nodeaec.com.br/developer/products/ifc-property-inspector/images/4m5n6b7v8c9x0z" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"altText": "Updated description"}'

# Delete the gallery item
curl -X DELETE "https://api.nodeaec.com.br/developer/products/ifc-property-inspector/images/4m5n6b7v8c9x0z" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN"
```

---

## 11. Reference Documents (PDF)

Attach PDF manuals, user guides, or compliance certificates. Only PDF is accepted, the declared MIME type must be `application/pdf`, and the platform's single per-file upload limit applies.

### Upload Document

```bash
curl -X POST "https://api.nodeaec.com.br/developer/products/ifc-property-inspector/documents/upload" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN" \
  -F "document=@./docs/UserManual.pdf;type=application/pdf" \
  -F "title=IFC Property Inspector User Guide" \
  -F "description=Installation and usage guide."
```

### Form-Data Parameters

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `document` | Binary | Yes | PDF file (`application/pdf`). |
| `title` | string | Yes | Document title, up to 255 characters (`400 INVALID_TITLE`). |
| `description` | string | No | Description up to 5,000 characters (`400 INVALID_DOCUMENT_DESCRIPTION`). |

### Response `201 Created`

```json
{
  "document": {
    "publicId": "7p8o9i0u1y2t3r",
    "title": "IFC Property Inspector User Guide",
    "description": "Installation and usage guide.",
    "documentUrl": "https://storage.example.com/signed-media-url",
    "allowDownload": true,
    "createdAt": "2026-10-20T03:10:00.000Z",
    "storedFile": true,
    "fileSizeBytes": 3450120,
    "sha256": "3a7bd3e2360a3d29eea436cdfb27d37feeacab6035460f6ee8002d790f32ae48",
    "contentType": "application/pdf"
  }
}
```

### Update or Delete Document

`PUT .../documents/:documentPublicId` accepts `title` (required non-empty string up to 255 characters), `description` (up to 5,000 characters, or `null`/empty to clear), and `allowDownload` (boolean). `DELETE .../documents/:documentPublicId` removes the document and returns it under `document`.

```bash
# Update document metadata
curl -X PUT "https://api.nodeaec.com.br/developer/products/ifc-property-inspector/documents/7p8o9i0u1y2t3r" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "Revised Quick Start Manual", "allowDownload": true}'

# Delete document
curl -X DELETE "https://api.nodeaec.com.br/developer/products/ifc-property-inspector/documents/7p8o9i0u1y2t3r" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN"
```
