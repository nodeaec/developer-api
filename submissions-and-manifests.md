# Submissions & Security Manifests

Node.aec operates a curated BIM software ecosystem. Before any plugin or product version can be published and made downloadable to customers, it must pass a formal curation review with a validated **Security Manifest**.

---

## 1. The 6-Capability Security Manifest Contract

The manifest a submission needs depends on the **artifact class** of the version's files, which the platform derives from each file's extension and content:

| Artifact class | Typical files | Manifest required |
| :--- | :--- | :--- |
| `software` | `.exe`, `.zip`, and any file whose content is an executable (or a ZIP containing one) | The full 6-capability manifest below. |
| `data` | `.rvt`, `.ifc` (and other model formats when supported) | Only the `dataAsset` block (section 1.1). |
| `document` | `.pdf` | None. Send no `securityManifest` or an empty object. |

The strictest class among the version's files wins. The submission echoes the result in `artifactClass`.

### 1.1 `dataAsset` block (data artifacts)

```json
{
  "dataAsset": {
    "software": ["Autodesk Revit"],
    "versions": ["2024", "2025", "2026"],
    "hasEmbeddedCode": false,
    "licenseScope": "Use in client projects; redistribution of the family files is not allowed."
  }
}
```

`software` and `versions` take up to 20 strings of up to 100 characters each; `hasEmbeddedCode` is a boolean; `licenseScope` is up to 1,000 characters.

### 1.2 The 6-capability manifest (software artifacts)

Software submissions declare exactly what system capabilities the plugin requests, for administrators and enterprise customers. The manifest is an object composed of **6 capability sections**:

```json
{
  "network": {
    "hasAccess": true,
    "purpose": "License verification and analytics logging",
    "domains": ["api.mycompany.com", "licensing.nodeaec.com.br"]
  },
  "filesystem": {
    "hasAccess": true,
    "scope": "Reads user-selected Revit .rvt models; writes exported IFC and BCF report files to designated output directories."
  },
  "processes": {
    "hasAccess": false,
    "justification": ""
  },
  "nativeCalls": {
    "hasAccess": true,
    "libraries": ["kernel32.dll", "user32.dll"]
  },
  "registry": {
    "hasAccess": true,
    "keys": [
      "HKEY_CURRENT_USER\\Software\\MyCompany\\SmartClashDetector"
    ]
  },
  "telemetry": {
    "hasAccess": true,
    "fields": ["app_version", "revit_version", "execution_time_ms", "os_build"],
    "purpose": "Anonymous diagnostic crash metrics and feature adoption statistics."
  }
}
```

### Capability Definitions

| Capability | Property | Type | Description / Limits |
| :--- | :--- | :--- | :--- |
| **`network`** | `hasAccess`<br>`purpose`<br>`domains` | boolean<br>string<br>string[] | Declares outbound internet or intranet connectivity.<br>Max purpose length: 1,000 chars.<br>Max 50 domains, max 255 chars per domain. |
| **`filesystem`** | `hasAccess`<br>`scope` | boolean<br>string | Declares local filesystem read/write access.<br>Max scope text length: 255 chars. |
| **`processes`** | `hasAccess`<br>`justification` | boolean<br>string | Declares spawning or communicating with child subprocesses (e.g. `cmd.exe`, external CLI binaries).<br>Max justification length: 1,000 chars. |
| **`nativeCalls`** | `hasAccess`<br>`libraries` | boolean<br>string[] | Declares unmanaged P/Invoke, C/C++ native DLLs, or Windows API calls.<br>Max 50 libraries, max 255 chars per library. |
| **`registry`** | `hasAccess`<br>`keys` | boolean<br>string[] | Declares Windows Registry read/write keys (e.g. installation paths, licensing tokens).<br>Max 50 keys, max 255 chars per key. |
| **`telemetry`** | `hasAccess`<br>`fields`<br>`purpose` | boolean<br>string[]<br>string | Declares collection of telemetry, analytics, or error reporting.<br>Max 50 fields, max 100 chars per field.<br>Max purpose text length: 1,000 chars. |

> **Manifest Validation**: All keys in the manifest are validated server-side. Setting `hasAccess: true` without required justifications, or passing strings exceeding character limits, returns `400 INVALID_SECURITY_MANIFEST`.

---

## 2. Inspect Baseline Manifest (`/manifest`)

Before submitting, you can fetch the baseline security manifest for a version. This endpoint returns the manifest from:
- `live`: The currently approved manifest of a published version.
- `pending`: An active revision change awaiting curator review.
- `draft`: The latest submitted draft manifest.
- `default`: The default zero-privilege security manifest.

```http
GET /developer/products/:idOrSlug/versions/:versionOrPublicId/manifest HTTP/1.1
Host: api.nodeaec.com.br
Authorization: Bearer aec_...
```

### Example cURL

```bash
curl -s -X GET "https://api.nodeaec.com.br/developer/products/smart-clash-detector/versions/1.3.0/manifest" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN"
```

### Response `200 OK`

```json
{
  "securityManifest": {
    "network": { "hasAccess": false, "purpose": "", "domains": [] },
    "filesystem": { "hasAccess": false, "scope": "" },
    "processes": { "hasAccess": false, "justification": "" },
    "nativeCalls": { "hasAccess": false, "libraries": [] },
    "registry": { "hasAccess": false, "keys": [] },
    "telemetry": { "hasAccess": false, "fields": [], "purpose": "" }
  },
  "source": "default"
}
```

---

## 3. Submit Version for Curation Review

Submits an unreleased draft version (along with its uploaded release binaries) for curation review.

### Prerequisites for Submission
0. The version must be the product's only open version (`409 VERSION_OPEN_EXISTS` otherwise), and the current Developer Agreement must be accepted (`403 DEVELOPER_AGREEMENT_REQUIRED`).
1. Product must have a title, slug, category, and description.
2. At least one gallery image must be uploaded.
3. At least one release file (`files/upload`) must be present in the version.
4. If a previous submission was rejected, `resubmissionNotes` is **required**.

```http
POST /developer/products/:idOrSlug/versions/:versionOrPublicId/submissions HTTP/1.1
Host: api.nodeaec.com.br
Authorization: Bearer aec_...
Content-Type: application/json

{
  "securityManifest": {
    "network": {
      "hasAccess": true,
      "purpose": "Cloud license verification",
      "domains": ["auth.mycompany.com"]
    },
    "filesystem": {
      "hasAccess": true,
      "scope": "Reads current Revit model documents"
    },
    "processes": { "hasAccess": false, "justification": "" },
    "nativeCalls": { "hasAccess": false, "libraries": [] },
    "registry": { "hasAccess": false, "keys": [] },
    "telemetry": { "hasAccess": false, "fields": [], "purpose": "" }
  },
  "resubmissionNotes": "Resolved Revit 2026 crash on startup and tightened file permissions."
}
```

### Example cURL

```bash
curl -X POST "https://api.nodeaec.com.br/developer/products/smart-clash-detector/versions/1.3.0/submissions" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "securityManifest": {
      "network": { "hasAccess": false, "purpose": "", "domains": [] },
      "filesystem": { "hasAccess": true, "scope": "Reads active BIM project and saves report." },
      "processes": { "hasAccess": false, "justification": "" },
      "nativeCalls": { "hasAccess": false, "libraries": [] },
      "registry": { "hasAccess": false, "keys": [] },
      "telemetry": { "hasAccess": false, "fields": [], "purpose": "" }
    }
  }'
```

### Response `201 Created`

```json
{
  "submission": {
    "publicId": "6v7b8n9m0k1l2p",
    "productId": "1a2b3c4d5e6f7g",
    "productVersionId": "9z8y7x6w5v4u3t",
    "developerProfileId": "4r5t6y7u8i9o0p",
    "kind": "version",
    "artifactClass": "software",
    "status": "submitted",
    "securityManifest": { ... },
    "changes": [],
    "resubmissionNotes": null,
    "reviewNotes": null,
    "reviewedBy": null,
    "reviewedAt": null,
    "createdAt": "2026-10-20T03:30:00.000Z",
    "updatedAt": "2026-10-20T03:30:00.000Z"
  }
}
```

---

## 4. Submitting Review for a Complete Product (`submit-review`)

Alternatively, `POST /developer/products/:idOrSlug/submit-review` can be used to automatically find the eligible draft version and validate all product prerequisites in a single call:

```bash
curl -X POST "https://api.nodeaec.com.br/developer/products/smart-clash-detector/submit-review" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "securityManifest": {
      "network": { "hasAccess": false, "purpose": "", "domains": [] },
      "filesystem": { "hasAccess": true, "scope": "Saves clash matrix reports." },
      "processes": { "hasAccess": false, "justification": "" },
      "nativeCalls": { "hasAccess": false, "libraries": [] },
      "registry": { "hasAccess": false, "keys": [] },
      "telemetry": { "hasAccess": false, "fields": [], "purpose": "" }
    }
  }'
```

---

## 5. Query Submission Status

Track the review progress of your submissions across all products or for a specific product. The list returns the **latest submission per version** and is not paginated.

`kind` is `product` for a product's first review, `version` for a new version of a published product, and `revision` for changes (`file_added`, `file_removed`, `manifest_changed`, listed in `changes`) to an already-published version.

### Across All Products

```http
GET /developer/products/submissions?product=smart-clash-detector&status=submitted HTTP/1.1
Host: api.nodeaec.com.br
Authorization: Bearer aec_...
```

### Query Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `product` | string | No | Filter by product `slug` or Base62 `publicId`. |
| `status` | string | No | Filter by one status or a comma-separated list: `draft`, `submitted`, `in_review`, `approved`, `rejected`. |
| `from` | string | No | ISO 8601 date; only submissions created on or after it. |
| `to` | string | No | ISO 8601 date; only submissions created on or before it. |

Invalid filters return `400 INVALID_FILTER` with `data.field`.

### Example cURL

```bash
curl -s -X GET "https://api.nodeaec.com.br/developer/products/submissions?product=smart-clash-detector" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN"
```

### Response `200 OK`

```json
{
  "submissions": [
    {
      "publicId": "6v7b8n9m0k1l2p",
      "productId": "1a2b3c4d5e6f7g",
      "productVersionId": "9z8y7x6w5v4u3t",
      "kind": "version",
      "artifactClass": "software",
      "status": "in_review",
      "reviewNotes": null,
      "createdAt": "2026-10-20T03:30:00.000Z",
      "updatedAt": "2026-10-20T04:15:00.000Z"
    }
  ]
}
```

### Review Status Lifecycle

```mermaid
stateDiagram-v2
    [*] --> submitted: POST /submissions
    submitted --> in_review: Curator begins audit
    in_review --> approved: Curation passed (Version published)
    in_review --> rejected: Feedback provided (reviewNotes)
    rejected --> submitted: Re-submit with resubmissionNotes
    approved --> [*]
```
