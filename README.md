# Node.aec Developer API Reference

Welcome to the **Node.aec Developer API**. The Developer API provides approved developers and their coding agents with programmatic access to manage plugins, BIM assets, version drafts, binary release files, gallery media, documentation, and curation submissions — from a coding agent such as Claude Code, Codex, or OpenCode, a terminal, build scripts, or automated CI/CD pipelines.

> [!TIP]
> **Using a coding agent?** Start with [Use a coding agent](#use-a-coding-agent) below: copy the ready prompt into your agent, and it will read this documentation, ask what you want to do with numbered options, and wait for your confirmation before changing anything.
>
> **Documentation & Ready-to-Clone Examples**
> - **Interactive Documentation Site**: [https://docs.nodeaec.com.br/](https://docs.nodeaec.com.br/)
> - **Ready-to-Clone CI/CD Examples**: [`examples/`](https://github.com/nodeaec/developer-api/tree/main/examples)
>   - [GitHub Actions Workflow](https://github.com/nodeaec/developer-api/blob/main/examples/github-actions/release.yml) (`examples/github-actions/release.yml`)
>   - [POSIX Bash Release Script](https://github.com/nodeaec/developer-api/blob/main/examples/scripts/release.sh) (`examples/scripts/release.sh`)
>   - [PowerShell Windows / .NET Release Script](https://github.com/nodeaec/developer-api/blob/main/examples/scripts/Release-NodeAec.ps1) (`examples/scripts/Release-NodeAec.ps1`)

---

## Use a coding agent

Working through a coding agent is the default way to use the Developer API. The prompt below tells the agent to read this reference first, then ask what you want to do with a concrete menu of options before touching anything.

> [!NOTE]
> **Publishing a licensed Revit plugin?** Integrate the **Node.aec Connector** licensing gate into your plugin first using the **exact same product `slug`** (`Gate.Validate("<slug>")`), then publish the release here. See [Revit Licensing & Connector](revit-licensing.md) and [`nodeaec/revit-connector`](https://github.com/nodeaec/revit-connector).

### Copy this prompt into your agent

```text
You are helping me work with the Node.aec Developer API.

Before doing anything else, read the Node.aec Developer API documentation:
- Documentation site: https://docs.nodeaec.com.br/
- Markdown source: https://github.com/nodeaec/developer-api
- Authentication: https://github.com/nodeaec/developer-api/blob/main/authentication.md
- Products & media: https://github.com/nodeaec/developer-api/blob/main/products-and-media.md
- Revit licensing & Connector: https://github.com/nodeaec/developer-api/blob/main/revit-licensing.md
- Versions & releases: https://github.com/nodeaec/developer-api/blob/main/versions-and-releases.md
- Submissions & manifests: https://github.com/nodeaec/developer-api/blob/main/submissions-and-manifests.md

Follow the documented contracts and use https://api.nodeaec.com.br as the base URL.

Then ask me what I want to do. Do not create, update, upload, submit, publish, pause, archive, or delete anything until I choose an option and confirm. Present the options in my language, numbered like this, and let me pick one or describe something else:

1. Create a product from scratch — draft the product with name, slug, description, requirements, category, and tags, then prepare its showcase with gallery images/videos and PDF manuals.
2. Update a product — edit catalog metadata, tags, gallery media, or PDF documents; pause, resume, archive, or delete the product.
3. Publish a version — create a strict SemVer draft, write release notes, upload release files (.exe, .zip, .pdf, .rvt, .ifc), and set the default release.
4. Submit for approval — prepare the security manifest (6 capabilities for software, dataAsset for data files), submit a draft version or product, or propose a manifest change on a published version.
5. Track and fix reviews — list submissions, check review status and notes, and resubmit rejected versions with resubmissionNotes.
6. Inspect my account, products, or submissions.

After I choose, ask for the missing details (product slug/publicId, version, files/assets, changeReason, security capabilities) and show me a short plan before making changes. If I am publishing a Revit plugin that uses Node.aec licensing, check whether I already integrated the Node.aec Connector (`https://github.com/nodeaec/revit-connector`) with the same product slug before uploading the release binary. To authenticate API requests, ask me for either the local path to the credential file I downloaded from the Node.aec Developer Portal (node-aec-token*.json) or the API token itself, then use what I provide as `Authorization: Bearer <token>` against https://api.nodeaec.com.br. Handle and store the credential however you see fit.
```

### What happens next

1. The agent reads the documentation pages above and keeps them open as the contract for every request.
2. It asks what you want to do with the numbered options, in your language, without calling write endpoints.
3. Once you choose (or describe a custom task), it asks for the missing details and shows a short plan.
4. It asks you for the path to the credential file you downloaded or for the API token itself, then calls `https://api.nodeaec.com.br` with `Authorization: Bearer <token>`. How the agent stores and protects the credential is up to the agent.
5. It confirms before writes, uploads, submissions, or destructive lifecycle actions, then reports the returned identifiers and next steps.

### Before you start

- Generate a token in the **Developer Portal** at `/workspace#developer` → **API Tokens** (it is shown only once).
- The token needs an active, email-verified account with an **approved** developer profile; writes also require the current Developer Agreement to be accepted. See [Authentication & Security](authentication.md).
- In the generated-token modal, click **Download credential** to save `node-aec-token.json` to your browser's Downloads folder, or copy the token directly. The prompt asks your agent to request either the file path or the token from you.
- Copy the prompt from the generated-token modal or from the prompt CTA in the API Tokens tab and paste it into your agent (the prompt itself contains no secrets).
- Prefer manual requests or pipeline scripts? Start with [Authentication & Security](authentication.md), the [Products & Media guide](products-and-media.md), and the [CI/CD examples](ci-cd-examples.md).

---

## Table of Contents

1. [Use a coding agent](#use-a-coding-agent) — Copy-paste prompt that tells an agent to read this reference, present numbered options, and confirm before changing anything.
2. [Authentication & Security](authentication.md) — Token provisioning, Bearer headers, lifecycle, expiration, and privilege boundaries.
3. [Products & Media Management](products-and-media.md) — Slug suggestions, creating, updating, archiving, and deleting products, gallery images and videos, and reference PDFs.
4. [Versions & Release Binaries](versions-and-releases.md) — Drafting semantic versions, uploading release files (.exe, .zip, .pdf, .rvt, .ifc), and file lifecycle.
5. [Submissions & Security Manifests](submissions-and-manifests.md) — The 6-capability security contract, data-asset block, manifest declarations, curation submission, manifest-change proposals, and revision requests.
6. [Revit Licensing & Connector](revit-licensing.md) — Integrating the Node.aec Connector licensing gate and `NodeAec.Licensing.Lite` into licensed Revit plugins before publishing them.
7. [CI/CD Pipeline Examples](ci-cd-examples.md) — Copy-pasteable workflows for GitHub Actions, Bash/cURL release scripts, and PowerShell for Windows/.NET builds.

---

## Base URL

| Environment | Base URL |
| :--- | :--- |
| **Production** | `https://api.nodeaec.com.br` |
| **Local Development** | The API origin set in `API_URL` (for example `http://localhost:3000`). The web service does not proxy the API. |

All API endpoints are mounted under root routes (e.g. `https://api.nodeaec.com.br/developer/products`).

---

## Authentication Summary

Programmatic access requires a Developer API token generated in the **Developer Portal**:

```http
Authorization: Bearer aec_0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
```

- Token prefix: `aec_` followed by 64 hexadecimal characters.
- Requires an active, email-verified user account with an **approved** developer profile.
- Tokens can be created with expirations of 30 days, 90 days, 365 days, or never expiring.
- Each authenticated request automatically touches and updates the token's `last_used_at` timestamp.

For comprehensive details on token security, scopes, and revocation, see [Authentication](authentication.md).

---

## Human-Readable Identifiers vs. Base62 Public IDs

To simplify automated CI/CD pipelines and avoid redundant API lookups, all Developer API endpoints accept **dual identifier addressing**:

| Entity | Identifier Formats Accepted | Examples |
| :--- | :--- | :--- |
| **Product** | Human-readable `slug` or 14-character Base62 `publicId` | `revit-smart-exporter`<br>`1a2b3c4d5e6f7g` |
| **Version** | Semantic version string or 14-character Base62 `publicId` | `1.0.0`, `2.1.0-beta.1`<br>`9z8y7x6w5v4u3t` |
| **Category** | Category `slug` or 14-character Base62 `publicId` | `revit-plugins`<br>`3k4j5h6g7f8d9s` |
| **Tags** | Tag `slug` array or Base62 `publicId` array | `["revit", "export", "bim"]` |

### URL Path Examples

```http
# Using human-readable slug and semantic version (recommended for CI/CD):
GET /developer/products/revit-smart-exporter/versions/1.0.0/manifest

# Using internal Base62 public IDs (fully supported):
GET /developer/products/1a2b3c4d5e6f7g/versions/9z8y7x6w5v4u3t/manifest
```

---

## Request & Response Formats

- All JSON requests must supply the `Content-Type: application/json` header.
- Binary and media uploads (`images/upload`, `documents/upload`, `files/upload`) accept `multipart/form-data`.
- All response keys are serialized in **camelCase**.
- Datetime fields are returned in ISO 8601 UTC format (e.g. `2026-10-20T12:00:00.000Z`).

---

## Error Handling

The API uses standard HTTP response status codes. Expected failures return a structured JSON object with an application error code and message:

```json
{
  "error": true,
  "status": 404,
  "type": "Not Found",
  "code": "RECORD_NOT_FOUND",
  "message": "Product not found."
}
```

`error` is always `true`; branch on `code`, never on `message`. Some errors add a
`data` object with details (for example `data.field` on validation errors).

### Standard Status Codes

| Code | Status | Meaning |
| :--- | :--- | :--- |
| `200` | **OK** | Request completed successfully. |
| `201` | **Created** | New resource created (product, version, upload, submission). |
| `400` | **Bad Request** | Validation failed (missing required fields, invalid semver, duplicate slug). |
| `401` | **Unauthorized** | Token missing, invalid (`INVALID_TOKEN`), or expired (`TOKEN_EXPIRED`). |
| `403` | **Forbidden** | Account disabled, email unverified, developer profile not approved (`PROFILE_NOT_APPROVED`), or current Developer Agreement not accepted (`DEVELOPER_AGREEMENT_REQUIRED`). |
| `404` | **Not Found** | Resource not found or not owned by authenticated developer. |
| `409` | **Conflict** | Slug already in use (`PRODUCT_SLUG_TAKEN`), another version already open (`VERSION_OPEN_EXISTS`), product has customers (`PRODUCT_HAS_CUSTOMERS`), or another state conflict. |
| `413` | **Payload Too Large** | Upload exceeds the platform's per-file limit, which applies to releases, images, and documents alike. |
| `500` | **Internal Server Error** | Unexpected server condition. |

---

## Rate Limits & Usage Guidelines

- The Developer API has no per-token rate limit today. Keep automation polite anyway: run file uploads one at a time or with a concurrency of at most 2 per token.
- CI/CD build runs should securely store `NODE_AEC_API_TOKEN` in encrypted pipeline secrets (e.g. GitHub Repository Secrets).
