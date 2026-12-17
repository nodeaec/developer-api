# Authentication & Authorization

All automated interactions with the Node.aec Developer API use dedicated **Developer API Tokens** passed via standard HTTP `Authorization` headers.

> [!TIP]
> **Using a coding agent?** Copy the ready prompt from [Use a coding agent](https://docs.nodeaec.com.br/#use-a-coding-agent) on the documentation home page; it tells the agent to read these docs, ask what you want to do with options, and confirm before making changes.

---

## Token Format

Node.aec developer tokens follow a strict format consisting of a fixed prefix and a high-entropy 64-character hexadecimal string:

```text
aec_e2b47cf391d80ac19385038c8dfa8910be2894ca730e0149fbc24a108c3d90ea
```

- **Prefix**: `aec_`
- **Entropy**: 256 bits (64 hexadecimal characters)
- **Hash algorithm**: SHA-256 (only the hash is stored in the Node.aec database; raw tokens are never persisted or retrievable after initial generation)

> [!WARNING]
> Prefer sharing tokens through the credential file downloaded from the Developer Portal or a secret store, and keep them out of screenshots, commits, and shared logs. CI/CD pipelines should store tokens in encrypted secrets (`NODE_AEC_API_TOKEN`).

---

## Generating an API Token

API tokens must be created through an interactive user session in the Node.aec Developer Portal:

1. Log into your account at `https://nodeaec.com.br/login`.
2. Navigate to your Developer Workbench (`/workspace#developer`).
3. Click the **API Tokens** tab in the navigation bar.
4. Click **Generate New Token**.
5. Provide a descriptive label (e.g., `GitHub Actions CI/CD - Revit Exporter`) and select an expiration policy:
   - **30 days**
   - **90 days** (Recommended for CI pipelines)
   - **365 days**
   - **Never expires**
6. Click **Generate**.
7. **Copy your token immediately**. The complete raw token is displayed only once.

---

## Using the Token in HTTP Requests

Pass the token in the `Authorization` header using the `Bearer` scheme:

```http
GET /developer/products HTTP/1.1
Host: api.nodeaec.com.br
Authorization: Bearer aec_e2b47cf391d80ac19385038c8dfa8910be2894ca730e0149fbc24a108c3d90ea
Content-Type: application/json
```

### cURL Example

```bash
curl -X GET "https://api.nodeaec.com.br/developer/products" \
  -H "Authorization: Bearer $NODE_AEC_API_TOKEN" \
  -H "Content-Type: application/json"
```

---

## Automatic Usage Tracking (`last_used_at`)

Every successful API request authenticated with an `aec_...` token automatically updates the token's `last_used_at` timestamp. This enables developers to monitor token activity and spot dormant or abandoned credentials directly in the Developer Portal tokens table.

---

## Privilege Boundaries & Scopes

To ensure least privilege and protect sensitive developer account settings against potential leakage from CI/CD runners, `aec_...` tokens have strict operational boundaries:

### Permitted Operations (`aec_...` Allowed)
- `GET /account/developer-profile` — Inspect the authenticated developer profile (name, slug, verification status).
- `GET /developer/products` — List products owned by the developer, optionally filtered by `status`.
- `GET /developer/products/slug-suggestion` — Suggest an available product slug before creation.
- `POST /developer/products` — Create new product drafts.
- `GET /developer/products/:idOrSlug` — Inspect product details, versions, release files, gallery media, and documents.
- `PUT /developer/products/:idOrSlug` — Update product metadata (name, description, requirements, price, allowTrials, category, tags; slug while not published).
- `DELETE /developer/products/:idOrSlug` — Delete products that have no licenses or downloads.
- `POST /developer/products/:idOrSlug/pause` — Pause a published product (transitions status to `paused`).
- `POST /developer/products/:idOrSlug/resume` — Resume a paused or archived product (transitions status to `published`).
- `POST /developer/products/:idOrSlug/archive` — Archive a product that is not suspended (transitions status to `archived`).
- `POST /developer/products/:idOrSlug/versions` — Create new semantic version drafts.
- `PUT /developer/products/:idOrSlug/versions/:versionOrPublicId` — Update version metadata (version string, description, download availability).
- `DELETE /developer/products/:idOrSlug/versions/:versionOrPublicId` — Delete non-published versions.
- `POST /developer/products/:idOrSlug/versions/:versionOrPublicId/files/upload` — Upload binaries and installers (.zip, .exe, .pdf, .rvt, .ifc). Adding a file to a published version records a revision and requires `changeReason`.
- `PUT /developer/products/:idOrSlug/versions/:versionOrPublicId/files/:filePublicId` — Update release name/description and set the default release binary.
- `DELETE /developer/products/:idOrSlug/versions/:versionOrPublicId/files/:filePublicId` — Delete draft or pending files, or request removal of an approved file on a published version with `changeReason`.
- `POST /developer/products/:idOrSlug/images/upload` — Upload gallery images and videos.
- `PUT /developer/products/:idOrSlug/images/reorder` — Reorder gallery media.
- `PUT /developer/products/:idOrSlug/images/:imagePublicId` — Update gallery `altText` or `position`.
- `DELETE /developer/products/:idOrSlug/images/:imagePublicId` — Remove gallery items.
- `POST /developer/products/:idOrSlug/documents/upload` — Upload reference PDF documents.
- `PUT /developer/products/:idOrSlug/documents/:documentPublicId` — Update document title, description, or download permission.
- `DELETE /developer/products/:idOrSlug/documents/:documentPublicId` — Remove reference documents.
- `GET /developer/products/:idOrSlug/versions/:versionOrPublicId/manifest` — Read the baseline security manifest (`live`, `pending`, `draft`, or `default`).
- `POST /developer/products/:idOrSlug/versions/:versionOrPublicId/submissions` (alias `/submit`) — Submit a draft version for curation review; on a published version, propose a manifest change with `changeReason`.
- `POST /developer/products/:idOrSlug/submit-review` — Submit a draft product for curation review, finding its eligible draft version and validating product prerequisites in one call.
- `GET /developer/products/submissions` — Query submission status across products (latest round per version, with `history`).
- `GET /developer/products/:idOrSlug/submissions` — List all submission rounds for one product.

### Prohibited Operations (Interactive User Session Required)
The following account actions **CANNOT** be performed using `aec_...` tokens and will return `401 INVALID_TOKEN`:
- `GET /account/developer-tokens` — Listing existing tokens.
- `POST /account/developer-tokens` — Generating new API tokens.
- `DELETE /account/developer-tokens/:publicId` — Revoking API tokens.
- `POST /account/developer-profile` — Creating a new developer profile.
- `PUT /account/developer-profile` — Modifying developer legal organization, payout settings, or public display profile.
- `POST /account/developer-profile/agreement` — Accepting the current Developer Agreement.
- Any other write under `/account/developer-profile` (avatar and identity updates). The token has read-only access to `GET /account/developer-profile`.

> **Security Rule**: API tokens can never be used to mint other API tokens or alter account payout information. If a CI/CD runner is compromised, the attacker cannot escalate privileges or generate persistent backdoors.

## Authentication Error Codes

When an API token fails authentication or authorization checks, the API responds with an appropriate HTTP 401 or 403 status code and machine-readable error payload:

| HTTP Status | Error Code | Description | Recommended Action |
| :--- | :--- | :--- | :--- |
| `401` | `INVALID_TOKEN` | The token header is missing, malformed, unknown, or used on a session-only route. | Verify the `Authorization: Bearer aec_...` header is correctly formatted and that the token has not been revoked. |
| `401` | `TOKEN_EXPIRED` | The token reached its configured expiration date. | Generate a fresh token in the Developer Portal and update your CI/CD secret. |
| `403` | `PROFILE_NOT_APPROVED` | The user account does not have an approved developer profile (`pending`, `rejected`, or unsubmitted). | Check your developer profile status at `/workspace#developer`. Only approved developers may use the Developer API. |
| `403` | `DEVELOPER_AGREEMENT_REQUIRED` | The profile owner has not accepted the current Developer Agreement (`/developer-agreement`). Reads and whole-product withdrawals (`DELETE /developer/products/:idOrSlug`, `/pause`, `/archive`) keep working; every other write, including `/resume`, deleting a version, release file, image or document, and any creation or update, is rejected. | Sign in to the Developer Portal at `/workspace#developer` and accept the agreement. A token cannot accept on your behalf. |
| `403` | `ACCOUNT_DISABLED` | The user account has been disabled or suspended. | Contact Node.aec support (`dev@nodeaec.com.br`). |
| `403` | `EMAIL_NOT_VERIFIED` | The account owner's email address has not been verified. | Complete email verification via the confirmation link sent during registration. |

### Example Error Response

```json
{
  "error": true,
  "status": 401,
  "type": "Unauthorized",
  "code": "TOKEN_EXPIRED",
  "message": "API token has expired."
}
```

---

## Token Revocation & Rotation

1. To revoke a token at any time, open the Developer Portal at `/workspace#developer` -> **API Tokens**.
2. Locate the token by its label and preview (`aec_...[4 chars]`).
3. Click the **Revoke** action button and confirm the modal prompt.
4. Revocation is instantaneous; any subsequent API call with the revoked token will be rejected immediately with `401 INVALID_TOKEN`.
