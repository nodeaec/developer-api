# Versions & Release Binaries

This guide documents how to manage version containers and distribution files. You can identify the product and version using either human-readable names (`:idOrSlug` and `:versionOrPublicId`) or Base62 `publicId`s.

---

## 1. Create a Version Draft

Create a new draft version for a product using a strict semantic version number (SemVer 2.0.0, e.g. `1.2.0`).

A product can have only **one open version** at a time. While another version is still a draft, in review, or returned by curation, creating a new draft (or submitting a different version) returns `409 VERSION_OPEN_EXISTS`. Publish or delete the open version first. Duplicate version strings within the same product return `409 VERSION_ALREADY_EXISTS`.

```http
POST /developer/products/:idOrSlug/versions HTTP/1.1
Host: api.nodeaec.com.br
Authorization: Bearer aec_...
Content-Type: application/json

{
  "version": "1.2.0",
  "description": "Release notes and changelog: added Revit 2026 support and improved BCF export performance.",
  "allowDownload": true
}
```

### Request Fields

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `version` | string | Yes | Strict SemVer 2.0.0 string (up to 64 characters, e.g. `1.2.0`, `2.0.0-beta.1`, or `1.0.0+build.5`). Must not have a leading `v`, and must be unique per product. Invalid versions return `400 INVALID_VERSION`. |
| `description` | string | No | Release notes / changelog (up to 5,000 characters). |
| `allowDownload` | boolean | No | Whether binary downloads are enabled upon publication (default: `false`). |

### Example cURL

```bash
curl -X POST "https://api.nodeaec.com.br/developer/products/smart-clash-detector/versions" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "version": "1.3.0",
    "description": "Added multi-threading for collision testing."
  }'
```

### Response `201 Created`

```json
{
  "version": {
    "publicId": "9z8y7x6w5v4u3t",
    "version": "1.3.0",
    "description": "Added multi-threading for collision testing.",
    "allowDownload": false,
    "status": "draft",
    "createdAt": "2026-10-20T03:15:00.000Z",
    "updatedAt": "2026-10-20T03:15:00.000Z",
    "files": []
  }
}
```

---

## 2. Update Version Metadata

Update the version string, release notes, or download availability for a version.

```http
PUT /developer/products/:idOrSlug/versions/:versionOrPublicId HTTP/1.1
Host: api.nodeaec.com.br
Authorization: Bearer aec_...
Content-Type: application/json

{
  "description": "Updated release notes with bug fix details.",
  "allowDownload": true
}
```

### Request Fields

All fields are optional; supply the ones you want to change:

| Field | Type | Description |
| :--- | :--- | :--- |
| `version` | string | New strict SemVer 2.0.0 string (same rules as creation, including `400 INVALID_VERSION` and `409 VERSION_ALREADY_EXISTS`). |
| `description` | string | Release notes up to 5,000 characters; `null` or an empty string clears it. |
| `allowDownload` | boolean | Whether binary downloads are enabled upon publication. |

The response returns the updated `version` with its `files` collection.

### Example cURL

```bash
curl -X PUT "https://api.nodeaec.com.br/developer/products/smart-clash-detector/versions/1.3.0" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "allowDownload": true
  }'
```

---

## 3. Delete a Version Draft

Delete a version that is not published, together with every release file it owns. Published versions cannot be deleted and return `400 VERSION_LOCKED`.

```bash
curl -X DELETE "https://api.nodeaec.com.br/developer/products/smart-clash-detector/versions/1.3.0" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN"
```

---

## 4. Upload Release Binaries (`files/upload`)

Upload distributable binary files, MSI/EXE installers, plugin ZIP packages, Revit models, or IFC reference models.

> [!NOTE]
> **Before uploading a licensed Revit plugin**: integrate `NodeAec.Licensing.Lite` via the [Node.aec Connector guide](revit-licensing.md) ([`nodeaec/revit-connector`](https://github.com/nodeaec/revit-connector)) and make sure the `slug` in `Gate.Validate("<slug>")` matches your product's `slug` on Node.aec.

- **Maximum file size**: one platform-wide per-file limit, shared with images and documents; larger uploads return `413 PAYLOAD_TOO_LARGE`.
- **Allowed extensions**: `.exe`, `.zip`, `.pdf`, `.rvt`, `.ifc` (others return `400 UNSUPPORTED_FILE_TYPE`). Ship `.dll`, `.msi`, `.addin`, or `.rfa` files inside a `.zip`.
- **Artifact class**: the platform classifies each file as `software`, `data`, or `document` from its extension and content, which decides the manifest the submission needs (see [Submissions](submissions-and-manifests.md)). A file whose content is an executable, or a ZIP that contains one, is always `software`.
- **Integrity**: The server computes and records the SHA-256 hash automatically.
- **Review status**: Uploaded files default to `pending` review and stay hidden from the public catalog until approved.
- **Default release**: The first file uploaded to a version automatically becomes its default release; later files can be promoted with `PUT .../files/:filePublicId`.
- **Published version rule**: If uploading a file to an already-published version, you **must** supply `changeReason` (10 to 2,000 characters) explaining why a new binary is being added. The upload is recorded as a `file_added` revision on the version and stays pending until curators approve it.

```http
POST /developer/products/:idOrSlug/versions/:versionOrPublicId/files/upload HTTP/1.1
Host: api.nodeaec.com.br
Authorization: Bearer aec_...
Content-Type: multipart/form-data
```

### Form-Data Parameters

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `file` | Binary | Yes | The file stream. |
| `name` | string | Yes | Display name for the file, unique within the version (e.g. `Revit 2026`, `Windows x64`). |
| `description` | string | No | Optional description of this binary (up to 5,000 characters). |
| `changeReason` | string | Conditional | **Required** if the version is already `published` (10 to 2,000 characters). |

### Example cURL (Draft Version)

```bash
curl -X POST "https://api.nodeaec.com.br/developer/products/smart-clash-detector/versions/1.3.0/files/upload" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN" \
  -F "file=@./dist/SmartClashDetector-1.3.0.zip" \
  -F "name=SmartClashDetector-1.3.0.zip" \
  -F "description=Portable ZIP archive with addin manifest"
```

### Example cURL (Adding File to Published Version)

```bash
curl -X POST "https://api.nodeaec.com.br/developer/products/smart-clash-detector/versions/1.2.0/files/upload" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN" \
  -F "file=@./dist/SmartClashDetector-1.2.0-ARM64.zip" \
  -F "name=SmartClashDetector-1.2.0-ARM64.zip" \
  -F "changeReason=Added native ARM64 binary build for Windows on Snapdragon workstations."
```

### Response `201 Created`

```json
{
  "file": {
    "publicId": "2d3e4f5g6h7j8k",
    "name": "SmartClashDetector-1.3.0.zip",
    "description": "Portable ZIP archive with addin manifest",
    "isDefault": true,
    "fileUrl": null,
    "storedFile": true,
    "fileSizeBytes": 15482910,
    "sha256": "3a7bd3e2360a3d29eea436cdfb27d37feeacab6035460f6ee8002d790f32ae48",
    "contentType": "application/zip",
    "reviewStatus": "pending",
    "removalRequested": false,
    "artifactClass": "software",
    "artifactClassSource": "extension",
    "createdAt": "2026-10-20T03:20:00.000Z",
    "updatedAt": "2026-10-20T03:20:00.000Z",
    "downloadUrl": "https://storage.example.com/signed-download-url"
  }
}
```

---

## 5. Update Release File Metadata & Default Binary

Set a file as the primary default download for users, or edit its display name/description. All fields are optional:

| Field | Type | Description |
| :--- | :--- | :--- |
| `name` | string | New unique display name within the version. |
| `description` | string | Release description up to 5,000 characters; `null` or empty clears it. |
| `isDefault` | boolean | Promote this file as the version's default release. |

```http
PUT /developer/products/:idOrSlug/versions/:versionOrPublicId/files/:filePublicId HTTP/1.1
Host: api.nodeaec.com.br
Authorization: Bearer aec_...
Content-Type: application/json

{
  "isDefault": true
}
```

> **Notes**
> - For a published version, only an **approved** file can be marked as default (`400 VERSION_FILE_PENDING_REVIEW`).
> - Files pending removal cannot become the default (`409 VERSION_FILE_REMOVAL_PENDING`).
> - Setting `isDefault: false` on the current default hands the role to the oldest remaining eligible release.
> - The response returns the updated file under `file`.

---

## 6. Delete or Request Removal of Release Files

- **Draft versions**: Deletes the file immediately from storage and the catalog.
- **Pending revision files**: Withdraws the unreviewed file from the revision immediately.
- **Rejected files**: Deleted immediately.
- **Approved files on published versions**: File removal requires curation review to avoid breaking existing users. You must provide `changeReason` (10 to 2,000 characters); the file remains active and is flagged `removalRequested: true` until curators approve removal. A published version must keep at least one release (`400 VERSION_FILE_LAST_RELEASE`).

### Example cURL (Requesting File Removal on Published Version)

```bash
curl -X DELETE "https://api.nodeaec.com.br/developer/products/smart-clash-detector/versions/1.2.0/files/2d3e4f5g6h7j8k" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "changeReason": "Deprecating 32-bit package in favor of the universal 64-bit bundle."
  }'
```

### Response `200 OK`

```json
{
  "file": {
    "publicId": "2d3e4f5g6h7j8k",
    "name": "SmartClashDetector-1.2.0-x86.zip",
    "isDefault": false,
    "reviewStatus": "approved",
    "removalRequested": true
  }
}
```

---

## 7. Public Latest Published Release (`GET /products/:slug/latest`)

Retrieve the latest published release for a product based on semantic versioning rules (`major.minor.patch`, where pre-releases sort below final releases). This is a public catalog endpoint and does not require a Developer API token.

The release must be published with download enabled (`allowDownload`), have an approved default file (`isDefault: true`), and contain a verified `sha256` checksum.

```http
GET /products/:slug/latest HTTP/1.1
Host: api.nodeaec.com.br
```

### Example cURL

```bash
curl -s -X GET "https://api.nodeaec.com.br/products/nodeaec-connector/latest"
```

### Response `200 OK`

```json
{
  "slug": "nodeaec-connector",
  "version": "0.4.0",
  "releasedAt": "2026-10-25T12:00:00.000Z",
  "notes": "Official release of Node.aec Connector with automatic update verification.",
  "file": {
    "versionPublicId": "VerConnect0001",
    "filePublicId": "FilConnect0001",
    "name": "NodeAecConnector-0.4.0-Setup.exe",
    "sizeBytes": 12345678,
    "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
  }
}
```

> [!NOTE]
> Connector versions must be published as plain `major.minor.patch[-prerelease]` without `+build`. The Connector rejects `+build` metadata suffixes (e.g. `0.4.1+5` would cause version check failures).

### Error Responses

- `404 Not Found` (`PRODUCT_NOT_FOUND`): The product slug does not exist or is not published.
- `404 Not Found` (`NO_PUBLISHED_VERSION`): No published downloadable version with an approved default file and SHA-256 is available.
