# Revit Licensing & Node.aec Connector

If you are publishing a **Revit plugin** that uses **Node.aec licensing** (paid products or evaluation trials), integrate the **Node.aec Connector** licensing gate into your plugin **before** uploading your release binary through the Developer API.

Products that do not use Node.aec licensing (such as free tools, `.rvt`/`.ifc` data assets, or `.pdf` manuals) do not need the Connector.

---

## How It Works

1. **End users** sign in once in the browser through the **Node.aec Connector** add-in for Revit; all their Node.aec plugins unlock on that workstation (including up to 30 days offline).
2. **Your plugin** adds `NodeAec.Licensing.Lite` and validates the license locally at the start of each licensed command using your product's `slug` — no login screen, server, or custom license keys required.
3. **You publish** the packaged plugin (`.zip` or `.exe`) via the [Versions & Releases API](versions-and-releases.md) using the **exact same product `slug`**.

> [!IMPORTANT]
> The `slug` passed to `Gate.Validate("<your-product-slug>")` must match the `slug` registered for your product on Node.aec.

---

## Integrate with a Coding Agent (1 Prompt)

Point your coding agent (Claude Code, Codex, OpenCode, Cursor, Antigravity, etc.) at [`nodeaec/revit-connector`](https://github.com/nodeaec/revit-connector). Replace `<your-product-slug>` with your product slug on Node.aec.

### Existing Revit plugin

```text
Integrate Node.aec licensing into my existing Autodesk Revit plugin (product slug: <your-product-slug>).
Follow the agent instructions in the repository https://github.com/nodeaec/revit-connector (start at AGENTS.md).
Before changing any files, ask me the questions required there and wait for my answers.
When finished, build the plugin and list the manual Revit checks I still have to run.
```

### New Revit plugin

```text
Create a new Autodesk Revit plugin licensed through Node.aec (product slug: <your-product-slug>).
Follow the agent instructions in the repository https://github.com/nodeaec/revit-connector (start at AGENTS.md).
Before writing any code, ask me the questions required there and wait for my answers.
When finished, build the plugin and list the manual Revit checks I still have to run.
```

---

## Manual Integration in 30 Seconds

Install [`NodeAec.Licensing.Lite`](https://www.nuget.org/packages/NodeAec.Licensing.Lite):

```bash
dotnet add package NodeAec.Licensing.Lite
```

Then validate at the start of each licensed command:

```csharp
using NodeAec.Licensing;

var gate = Gate.Validate("your-product-slug");
if (!gate.IsLicensed)
{
    TaskDialog.Show("Node.aec", gate.GetMessage(MessageLanguage.English));
    return Result.Cancelled;
}
```

> [!TIP]
> `NodeAec.Licensing.Lite` validates licenses **100% offline** (fail-closed Ed25519 verification, no network calls). You do **not** need to declare `network.hasAccess: true` in your [Security Manifest](submissions-and-manifests.md) just for Node.aec licensing.

---

## Reference Repositories

| Resource | Purpose |
| :--- | :--- |
| [`nodeaec/revit-connector`](https://github.com/nodeaec/revit-connector) | Connector add-in, `AGENTS.md`, coding-agent skill, and [Partner Integration Guide](https://github.com/nodeaec/revit-connector/blob/main/docs/PARTNER_INTEGRATION.md). |
| [`nodeaec/revit-sample-plugin`](https://github.com/nodeaec/revit-sample-plugin) | Complete working sample Revit plugin with license-gated commands. |
| [`nodeaec/templates-revit`](https://github.com/nodeaec/templates-revit) | `dotnet new nodeaec-revit-plugin` project template with offline licensing built in. |
| [`nodeaec/licensing-lite`](https://github.com/nodeaec/licensing-lite) | Offline Ed25519 license verification library (`NodeAec.Licensing.Lite`). |

---

## Next Step

Once your plugin builds and passes local checks, package it and publish your release through the [Versions & Releases](versions-and-releases.md) and [Submissions & Security Manifests](submissions-and-manifests.md) guides.
