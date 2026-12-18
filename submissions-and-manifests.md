# Submissions & Security Manifests

Node.aec operates a curated BIM software ecosystem. Before any plugin or product version can be published and made downloadable to customers, it must pass a formal curation review with a validated **Security Manifest**.

---

## 1. The Security Manifest Contract

The manifest a submission needs depends on the **artifact class** of the version's files, which the platform derives from each file's extension and content:

| Artifact class | Typical files | Manifest required |
| :--- | :--- | :--- |
| `software` | `.exe`, `.zip`, and any file whose content is an executable (or a ZIP containing one) | The full 6-capability manifest below (an empty object `{}` normalizes to the zero-privilege default). |
| `data` | `.rvt`, `.ifc` | Only the `dataAsset` block (section 1.1). |
| `document` | `.pdf` | None. Omit `securityManifest` or send an empty object. |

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

| Field | Type | Required | Limits |
| :--- | :--- | :--- | :--- |
| `software` | string[] | Yes | Up to 20 strings, each up to 100 characters. |
| `versions` | string[] | Yes | Up to 20 strings, each up to 100 characters. |
| `hasEmbeddedCode` | boolean | Yes | Must be a boolean. |
| `licenseScope` | string | Yes | Up to 1,000 characters. |

Unknown top-level sections in the manifest are rejected with `400 INVALID_SECURITY_MANIFEST`.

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

> **Manifest Validation**: All sections and fields are validated server-side. Unknown root sections, wrong types, or strings exceeding the character limits return `400 INVALID_SECURITY_MANIFEST`. Sections omitted from a `software` manifest are normalized to their zero-privilege defaults (`hasAccess: false` with empty lists/text).
>
> **Node.aec Licensing (`NodeAec.Licensing.Lite`)**: Offline Ed25519 license verification runs locally with zero network calls. You do **not** need to set `network.hasAccess: true` solely for Node.aec Connector licensing. See [Revit Licensing & Connector](revit-licensing.md).

---

## 2. Inspect Baseline Manifest (`/manifest`)

Before submitting, you can fetch the baseline security manifest for a version. This endpoint returns the manifest from:
- `live`: The currently approved manifest of a published version.
- `pending`: An active revision change awaiting curator review.
- `draft`: The latest submitted draft manifest for an unpublished version.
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

Submits an unreleased draft version (along with its uploaded release binaries) for curation review. Re-submitting before a curation decision replaces the pending request for that version.

### Prerequisites for Submission
0. The version must be the product's only open version (`409 VERSION_OPEN_EXISTS` otherwise), and the current Developer Agreement must be accepted (`403 DEVELOPER_AGREEMENT_REQUIRED`).
1. The version must be `draft` (`400 VERSION_NOT_DRAFT`).
2. At least one release file (`files/upload`) must be present in the version (`400 MISSING_VERSION_FILES`).
3. `securityManifest` must be a JSON object for `software` and `data` versions; `document` versions may omit it. For `software`, an empty object normalizes to the zero-privilege default; for `data`, include the `dataAsset` block.
4. `resubmissionNotes` is **required** when the latest curation decision for the version was a rejection (at least 10 characters, up to 5,000); otherwise it is optional.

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

`POST /developer/products/:idOrSlug/versions/:versionOrPublicId/submit` is an alias for the same endpoint.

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
    "securityManifest": { "...": "..." },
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

`productId` and `productVersionId` hold the Base62 public IDs.

---

## 4. Propose a Security Manifest Change on a Published Version

Calling the same `POST .../versions/:versionOrPublicId/submissions` endpoint on an already-published version does **not** create a new version review. Instead it proposes a security manifest change and records it as a `manifest_changed` entry on the version's revision submission.

The new manifest must differ from the manifest already proposed by the active revision, or from the live approved manifest when no revision is active; otherwise the API returns `400 MANIFEST_UNCHANGED`. A `changeReason` of 10 to 2,000 characters is required (`400 CHANGE_REASON_REQUIRED` or `400 INVALID_CHANGE_REASON`).

```bash
curl -X POST "https://api.nodeaec.com.br/developer/products/smart-clash-detector/versions/1.2.0/submissions" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "changeReason": "Adds telemetry to diagnose export failures.",
    "securityManifest": {
      "network": { "hasAccess": false, "purpose": "", "domains": [] },
      "filesystem": { "hasAccess": true, "scope": "Reads active BIM project and saves report." },
      "processes": { "hasAccess": false, "justification": "" },
      "nativeCalls": { "hasAccess": false, "libraries": [] },
      "registry": { "hasAccess": false, "keys": [] },
      "telemetry": { "hasAccess": true, "fields": ["app_version"], "purpose": "Diagnose export failures." }
    }
  }'
```

Changes recorded against a published version share one revision submission. The live manifest stays in effect until curators approve the revision.

---

## 5. Submitting Review for a Complete Product (`submit-review`)

Use `POST /developer/products/:idOrSlug/submit-review` to submit a new product for its first publication review. The API automatically finds the product's eligible draft version (the first draft version that has at least one release file) and validates the product prerequisites in a single call.

### Prerequisites

- Product has `name`, `slug`, `categoryId`, and `description`.
- Product has at least one gallery **image** that is not a video (see [Products & Media](products-and-media.md)).
- A draft version exists with at least one release file.
- That draft version is the product's only open version (`409 VERSION_OPEN_EXISTS` otherwise).
- Current Developer Agreement accepted.
- `securityManifest` is optional for `software` products (omitting it uses the zero-privilege default); `data` products must include the `dataAsset` block (`400 INVALID_SECURITY_MANIFEST`).
- `resubmissionNotes` is required when the latest curation decision for the eligible version was a rejection.

Missing product prerequisites return `400 MISSING_REQUIRED_FIELDS` with `data.missing` listing the missing entries among `name`, `slug`, `category`, `description`, `images`, and `version_file`.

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

The response returns the created submission under `submission`, with `kind` set to `product` for a product's first publication and `version` for a new version of an already-published product.

---

## 6. Query Submission Status

Track the review progress of your submissions across all products or for a specific product.

### Across All Products

```http
GET /developer/products/submissions?product=smart-clash-detector&status=submitted HTTP/1.1
Host: api.nodeaec.com.br
Authorization: Bearer aec_...
```

The list returns the **latest submission per product version**, newest first, and is not paginated. Earlier rounds for the same version are nested under `history` (with internal analysis fields removed). `status` and `from`/`to` filters apply to the newest round only.

### Query Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `product` | string | No | Filter by product `slug` or Base62 `publicId`. |
| `status` | string | No | Filter by one status or a comma-separated list: `draft`, `submitted`, `in_review`, `approved`, `rejected`. |
| `from` | string | No | ISO 8601 date; only submissions created on or after it. |
| `to` | string | No | ISO 8601 date; only submissions created on or before it. |

Invalid filters return `400 INVALID_FILTER` with `data.field`. If the `product` filter matches none of your products, the API returns `200` with `{"submissions": []}`.

`kind` is `product` for a product's first review, `version` for a new version of a published product, and `revision` for changes to an already-published version. Revision submissions list their entries in `changes`, each with `type` (`file_added`, `file_removed`, or `manifest_changed`), `reason`, `requestedAt`, and — for file changes — `filePublicId` and `fileName`.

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
      "developerProfileId": "4r5t6y7u8i9o0p",
      "kind": "version",
      "artifactClass": "software",
      "status": "in_review",
      "securityManifest": { "...": "..." },
      "changes": [],
      "resubmissionNotes": null,
      "reviewNotes": null,
      "reviewedBy": null,
      "reviewedAt": null,
      "createdAt": "2026-10-20T03:30:00.000Z",
      "updatedAt": "2026-10-20T04:15:00.000Z",
      "history": []
    }
  ]
}
```

### For One Product

```http
GET /developer/products/:idOrSlug/submissions HTTP/1.1
Host: api.nodeaec.com.br
Authorization: Bearer aec_...
```

Returns every submission round for the product's versions, newest first, under `submissions`.

### Review Status Lifecycle

```mermaid
stateDiagram-v2
    [*] --> submitted: POST /submissions or /submit-review
    submitted --> in_review: Curator begins audit
    in_review --> approved: Curation passed (Version published)
    in_review --> rejected: Feedback provided (reviewNotes)
    rejected --> submitted: Re-submit with resubmissionNotes
    approved --> [*]
```

Revisions on published versions follow the same review statuses while the previously approved files and manifest remain live.
