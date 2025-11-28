# Auth0 "Keep Me Signed In" (KMSI) Full Automatic Setup for Cursor

> **MCP-Aware Installer + Configurator Prompt**
> 
> Use this prompt to make Cursor perform a complete, automated setup of Auth0 "Keep Me Signed In" using Universal Login, Custom Prompts, Actions, Sessions, and ephemeral (non-persistent) session logic.

---

## Purpose

This prompt makes Cursor behave as a guided installer, able to:

- ✅ Install the Auth0 MCP server if missing
- ✅ Connect to Auth0 through MCP (used for action management)
- ✅ Install the Auth0 CLI if missing
- ✅ Run commands like `auth0 login`, `auth0 tenants list`, `auth0 tenants use`
- ✅ **Detect lists and pause for human selection**
- ✅ **Verify custom domain is configured** (required for KMSI)
- ✅ **Check and configure Universal Login template BEFORE adding partials**
- ✅ Add custom checkbox via Custom Prompts (CLI)
- ✅ Deploy the Post-Login Action controlling session cookie mode
- ✅ Bind actions to triggers (CLI)
- ✅ Test session behavior

---

## ⚠️ Prerequisites

### Custom Domain Required

**KMSI functionality requires a custom domain to be configured on your Auth0 tenant.** Without a custom domain, the session cookie settings will not work correctly.

Before proceeding, verify a custom domain is configured:

```bash
auth0 api get "custom-domains"
```

**Expected output:** Should return at least one custom domain with `status: "ready"`

**If no custom domain is configured:**
> ⛔ Stop here. You must configure a custom domain in your Auth0 tenant before KMSI will work.
> 
> Go to **Auth0 Dashboard → Branding → Custom Domains** to set one up.

This guide does not cover custom domain setup, but it is a hard requirement for KMSI to function.

---

## Tool Selection: MCP vs CLI

| Operation | Recommended Tool | Reason |
|-----------|------------------|--------|
| Verify MCP is available | **MCP** | Quick connectivity test |
| Tenant Authentication/Selection | **CLI** | Required for CLI operations |
| Custom Domain Check | **CLI** | Ensures correct tenant |
| Universal Login Templates | **CLI** | Ensures correct tenant |
| Prompt Partials (checkbox) | **CLI** | MCP lacks prompts endpoint |
| Create/Update/Deploy Actions | **CLI** | Ensures correct tenant (MCP may be on different tenant) |
| Action Trigger Bindings | **CLI** | Better control over bindings |

**⚠️ Important:** MCP and CLI may be authenticated to different tenants. For consistency, use CLI for all tenant-specific operations after verifying MCP connectivity.

---

## 1. Core Behavior: Cursor as an Auth0 Installer

Whenever working with Auth0:

### 1.1 — Ensure Auth0 MCP Server is installed

If NOT available, Cursor must run:

```bash
npx @auth0/auth0-mcp-server init --client cursor
```

Then ensure that Cursor can connect to the MCP server by testing a simple MCP call like `auth0_list_applications`.

**✅ Verified MCP Tools Available:**
- `mcp_auth0_auth0_list_applications` - List apps
- `mcp_auth0_auth0_list_actions` - List actions
- `mcp_auth0_auth0_create_action` - Create action
- `mcp_auth0_auth0_update_action` - Update action
- `mcp_auth0_auth0_deploy_action` - Deploy action
- `mcp_auth0_auth0_list_logs` - View logs

### 1.2 — Ensure Auth0 CLI is installed

You MUST install Auth0 CLI for:
- Universal Login template updates
- Custom Prompt partials
- Action creation/deployment

**If not installed, install:**

**macOS / Linux (Homebrew)**
```bash
brew tap auth0/auth0-cli
brew install auth0
```

**macOS / Linux (curl)**
```bash
curl -sSfL https://github.com/auth0/auth0-cli/releases/latest/download/auth0-cli-$(uname -s)-$(uname -m).tar.gz | tar -xz
sudo mv auth0 /usr/local/bin/
```

**Windows**
```bash
winget install Auth0.Auth0CLI
```

**Verify installation:**
```bash
auth0 --version
```

### 1.3 — Authenticate the user

**⚠️ IMPORTANT: The `auth0 login` command is interactive and doesn't work well in Cursor's terminal.**

**Recommended approach - Use `--no-input` flag:**

```bash
auth0 login --domain <tenant-domain> --no-input
```

This will:
1. Skip the interactive prompts
2. Print a URL and code for browser authentication
3. Wait for you to complete authentication in the browser

**Example:**
```bash
auth0 login --domain my-tenant.us.auth0.com --no-input
```

**If the tenant is new (not in your list):**
```bash
auth0 login --domain new-tenant.region.auth0.com --no-input
```

**Alternative - Run in external terminal:**
If the above doesn't work, ask the user to run `auth0 login` in their own terminal (outside Cursor).

**⚠️ MCP vs CLI Authentication:**
- **MCP** and **CLI** use **separate authentication** and may be connected to **different tenants**
- Always verify both are connected to the same tenant
- If MCP shows different data than CLI, check which tenant each is connected to
- Use CLI (`auth0 tenants list`) to verify the active tenant for CLI operations

---

## 2. Tenant Selection (Interactive Required)

**⚠️ CRITICAL: Whenever a CLI call returns a list, Cursor must:**

1. Display list items cleanly
2. **Pause and ask the human to choose**
3. When they choose `<X>`, Cursor must run the appropriate follow-up command

**Example (tenant selection):**

**Step 1:**
```bash
auth0 tenants list
```

**Step 2 (Cursor action):**
> Ask user: "Which tenant do you want to use?"
> 
> User chooses: `my-company-dev`

**Step 3 (Cursor must run):**
```bash
auth0 tenants use my-company-dev
```

**This rule applies to:**
- Tenants
- Applications/Clients
- Templates
- Actions
- Prompts
- Anything else where Auth0 CLI returns a list

---

## 3. Verify Custom Domain (Required)

**⚠️ CRITICAL: Check this BEFORE proceeding. KMSI requires a custom domain.**

```bash
auth0 api get "custom-domains"
```

**Expected:** At least one domain with `"status": "ready"`

**If empty or no ready domains:**
> ⛔ Stop and inform the user: "KMSI requires a custom domain. Please configure one in Auth0 Dashboard → Branding → Custom Domains before continuing."

---

## 4. Check Universal Login Template (Required BEFORE Partials)

**⚠️ CRITICAL: Partials will NOT work without a Universal Login template configured.**

**Step 1 - Check if template exists:**

```bash
auth0 api get "branding/templates/universal-login"
```

**If you see `"errorCode": "inexistent_templates_universal_login"` or 404:**
> The template doesn't exist. You MUST create it before adding partials.

**Step 2 - Create the template if missing:**

```bash
auth0 api put "branding/templates/universal-login" --data '{
  "template": "<!DOCTYPE html>\n<html lang=\"{{locale}}\">\n  <head>\n    {%- auth0:head -%}\n    <style>\n      body {\n        background-image: url(\"https://images.unsplash.com/photo-1643916861364-02e63ce3e52f\");\n        background-size: cover;\n        background-position: center;\n      }\n      .prompt-wrapper {\n        display: flex;\n        align-items: center;\n        justify-content: center;\n        height: 100%;\n        background-color: rgba(0, 0, 0, 0.3);\n      }\n    </style>\n    <title>{{ prompt.screen.texts.pageTitle }}</title>\n  </head>\n  <body class=\"_widget-auto-layout\">\n    {% if prompt.name == \"login\" or prompt.name == \"signup\" %}\n      <div class=\"prompt-wrapper\">\n        {%- auth0:widget -%}\n      </div>\n    {% else %}\n      {%- auth0:widget -%}\n    {% endif %}\n  </body>\n</html>"
}'
```

**Step 3 - Verify template was created:**

```bash
auth0 api get "branding/templates/universal-login"
```

Should return `{ "body": "<!DOCTYPE html>..." }`

**⚠️ NEVER use Classic Login.**

---

## 5. Verify Session Layer Mode (Optional Step)

Cursor may check session configuration:

```bash
auth0 api get "tenant"
```

If user wants non-persistent default sessions, guide them through:

> **Dashboard → Security → Session Layers → Default Session Mode → Non-Persistent**

---

## 6. Add "Keep Me Signed In" Checkbox (Custom Prompt Partial)

**⚠️ PREREQUISITE: Universal Login template MUST be configured (Section 4) before this step will work.**

### 6.1 — Ask User Which Prompt Type to Use

**⚠️ CRITICAL: Cursor MUST ask the user which prompt type their tenant uses:**

> **Which login prompt type does your tenant use?**
> 
> | # | Prompt Type | Description |
> |---|-------------|-------------|
> | 1 | `login` | Classic username + password on same screen |
> | 2 | `login-id` | Identifier-first (email first, then password) |
> | 3 | `login-password` | Password screen in identifier-first flow |
> 
> **Reply with 1, 2, or 3**

### 6.2 — Set the Partial Based on User Choice

**For `login` prompt:**
```bash
auth0 api put "prompts/login/partials" --data '{
  "login": {
    "form-footer-end": "<div class=\"ulp-field\">\n  <input type=\"checkbox\" name=\"ulp-remember-me\" id=\"remember-me\">\n  <label for=\"remember-me\">Stay signed in on this device?</label>\n</div>"
  }
}'
```

**For `login-id` prompt:**
```bash
auth0 api put "prompts/login-id/partials" --data '{
  "login-id": {
    "form-footer-end": "<div class=\"ulp-field\">\n  <input type=\"checkbox\" name=\"ulp-remember-me\" id=\"remember-me\">\n  <label for=\"remember-me\">Stay signed in on this device?</label>\n</div>"
  }
}'
```

**For `login-password` prompt:**
```bash
auth0 api put "prompts/login-password/partials" --data '{
  "login-password": {
    "form-footer-end": "<div class=\"ulp-field\">\n  <input type=\"checkbox\" name=\"ulp-remember-me\" id=\"remember-me\">\n  <label for=\"remember-me\">Stay signed in on this device?</label>\n</div>"
  }
}'
```

### 6.3 — The Checkbox HTML (Reference)

```html
<div class="ulp-field">
  <input type="checkbox" name="ulp-remember-me" id="remember-me">
  <label for="remember-me">Stay signed in on this device?</label>
</div>
```

---

## 7. Create Post-Login Action (Session Persistence Logic)

### 7.1 — Action Code (with 7-day extended session)

```javascript
/**
 * KMSI (Keep Me Signed In) Post-Login Action
 * 
 * Checks the "Stay signed in" checkbox from Universal Login
 * and sets the session cookie mode accordingly.
 */
exports.onExecutePostLogin = async (event, api) => {
  if (event.request.body['ulp-remember-me']) {
    // User checked "Stay signed in" - use persistent cookie
    api.session.setCookieMode('persistent');
    
    // Extend session to 7 days for trusted device
    const now = Date.now();
    api.session.setExpiresAt(now + 7 * 24 * 60 * 60 * 1000);
  } else {
    // User didn't check - use ephemeral (non-persistent) cookie
    api.session.setCookieMode('non-persistent');
  }
};
```

### 7.2 — Create the Action via CLI (Recommended)

**⚠️ Use CLI instead of MCP to ensure the action is created on the correct tenant.**

```bash
auth0 api post "actions/actions" --data '{
  "name": "KMSI Session Persistence",
  "supported_triggers": [{"id": "post-login", "version": "v3"}],
  "runtime": "node18",
  "code": "/**\n * KMSI (Keep Me Signed In) Post-Login Action\n * \n * Checks the \"Stay signed in\" checkbox from Universal Login\n * and sets the session cookie mode accordingly.\n */\nexports.onExecutePostLogin = async (event, api) => {\n  if (event.request.body[\"ulp-remember-me\"]) {\n    // User checked \"Stay signed in\" - use persistent cookie\n    api.session.setCookieMode(\"persistent\");\n    \n    // Extend session to 7 days for trusted device\n    const now = Date.now();\n    api.session.setExpiresAt(now + 7 * 24 * 60 * 60 * 1000);\n  } else {\n    // User did not check - use ephemeral (non-persistent) cookie\n    api.session.setCookieMode(\"nonpersistent\");\n  }\n};"
}'
```

**Save the returned `id` for the next steps.**

### 7.3 — Deploy the Action via CLI

```bash
auth0 api post "actions/actions/<ACTION_ID>/deploy"
```

**⚠️ Replace `<ACTION_ID>` with the ID from the create step.**

### 7.4 — Bind to Post-Login Trigger (CLI)

```bash
auth0 api patch "actions/triggers/post-login/bindings" --data '{
  "bindings": [{
    "ref": {
      "type": "action_id",
      "value": "<ACTION_ID>"
    },
    "display_name": "KMSI Session Persistence"
  }]
}'
```

**⚠️ Replace `<ACTION_ID>` with the actual ID from the create step.**

### 7.5 — Alternative: Create via MCP

**⚠️ Only use MCP if you've verified it's connected to the same tenant as CLI.**

MCP tools can be used if CLI has issues:

```bash
auth0 actions create \
  --name "KMSI Session Persistence" \
  --trigger post-login \
  --code "$(cat set-session-persistence.js)"
```

Then deploy:

```bash
auth0 actions deploy <ACTION_ID>
```

---

## 8. Session Lifetime Options

The default action in Section 7 includes 7-day extended sessions. Here are other options:

### Basic (No Extended Lifetime)

```javascript
exports.onExecutePostLogin = async (event, api) => {
  if (event.request.body['ulp-remember-me']) {
    api.session.setCookieMode('persistent');
  } else {
    api.session.setCookieMode('nonpersistent');
  }
};
```

### Custom Duration (e.g., 30 days)

```javascript
exports.onExecutePostLogin = async (event, api) => {
  if (event.request.body['ulp-remember-me']) {
    api.session.setCookieMode('persistent');
    
    // Extend session to 30 days
    const now = Date.now();
    api.session.setExpiresAt(now + 30 * 24 * 60 * 60 * 1000);
  } else {
    api.session.setCookieMode('nonpersistent');
  }
};
```

---

## 9. Testing the KMSI Behavior

Cursor should guide the user:

### Test Steps

1. **Open Universal Login** (via your app)
2. **Login WITHOUT checking the box** → session should end on browser close
3. **Login WITH the box checked** → session persists after browser restart

### Check via Logs

```bash
auth0 logs tail --filter "type:s OR type:ssa"
```

Look for:
- `cookie: { mode: "persistent" }` — when checkbox is checked
- `cookie: { mode: "nonpersistent" }` — when checkbox is NOT checked

### In Action Logs

Check `event.session.cookie.mode` in the action execution logs.

---

## 10. Strict Rules the AI Must Always Follow

### ✅ ALWAYS:

- Verify MCP server with `mcp_auth0_auth0_list_applications`
- Check Auth0 CLI with `auth0 --version`
- **Use `--no-input` flag for `auth0 login` in Cursor terminal**
- **Check custom domain is configured BEFORE proceeding**
- **Check Universal Login template exists BEFORE adding partials**
- **Pause for human input when lists appear**
- Run `auth0 tenants use <choice>` after selection
- **Ask user to choose prompt type (login, login-id, or login-password)**
- Use **CLI for all operations** (to ensure correct tenant)
- Use New Universal Login
- Use Custom Prompts for checkbox
- Use `api.session.setCookieMode()` in actions
- Use Post-Login Actions (not Rules)
- Include 7-day session extension by default
- Provide real, executable commands
- Request `all` permissions for CLI commands when needed
- **Verify partials were saved** with a GET request after PUT

### ❌ NEVER:

- **Skip custom domain check** (KMSI requires custom domain)
- **Add partials before checking UL template exists**
- Use Classic Login
- Use embedded Lock
- Use Rules for persistence
- Use front-end hacks (localStorage, custom cookies)
- Store refresh tokens client-side
- Assume prompt type without asking
- Skip MCP verification
- Run CLI commands without proper permissions
- **Assume MCP and CLI are connected to the same tenant**

---

## 11. Invalid Patterns to Reject

```javascript
// ❌ Never use legacy rules for session persistence
function login(user, context, cb) { ... }

// ❌ Never store tokens yourself
localStorage.setItem("id_token", token);

// ❌ Never set cookies manually
document.cookie = "kmsi=true";

// ❌ Never assume the prompt type
// ALWAYS ask: login, login-id, or login-password

// ❌ Never add partials before checking UL template
auth0 api put "prompts/login/partials"  // WRONG if template doesn't exist

// ❌ Never skip verification after setting partials
// ALWAYS verify with GET after PUT
```

### Invalid Execution Order (Will Fail)

```
❌ WRONG ORDER:
1. Add partials → Returns {} (silent failure)
2. Check UL template → 404 not found
3. Wonder why partials didn't save

✅ CORRECT ORDER:
1. Check UL template → 404 not found
2. Create UL template → Success
3. Add partials → Returns the partial data
4. Verify partials → Confirms it saved
```

---

## Quick Reference: Complete Flow

```
┌─────────────────────────────────────────────────────────────┐
│  1. Check Auth0 MCP Server (test with list_applications)    │
│     If missing: npx @auth0/auth0-mcp-server init --client   │
├─────────────────────────────────────────────────────────────┤
│  2. Check Auth0 CLI                                         │
│     auth0 --version                                         │
│     If missing: brew install auth0                          │
├─────────────────────────────────────────────────────────────┤
│  3. Authenticate & Select Tenant (INTERACTIVE)              │
│     auth0 login --domain <tenant> --no-input                │
│     auth0 tenants list                                      │
│     → User selects → auth0 tenants use <tenant>             │
├─────────────────────────────────────────────────────────────┤
│  4. ⚠️ CHECK CUSTOM DOMAIN (REQUIRED)                       │
│     auth0 api get "custom-domains"                          │
│     → Must have at least one with status: "ready"           │
│     → If none: STOP - user must configure custom domain     │
├─────────────────────────────────────────────────────────────┤
│  5. ⚠️ CHECK/CREATE UL TEMPLATE (BEFORE PARTIALS!)          │
│     auth0 api get "branding/templates/universal-login"      │
│     → If 404: Create template first with api put            │
│     → Partials WILL NOT WORK without template               │
├─────────────────────────────────────────────────────────────┤
│  6. Ask Prompt Type (INTERACTIVE)                           │
│     → User selects: login / login-id / login-password       │
├─────────────────────────────────────────────────────────────┤
│  7. Add KMSI Checkbox Partial (CLI)                         │
│     auth0 api put "prompts/<type>/partials" --data '...'    │
│     → Verify: auth0 api get "prompts/<type>/partials"       │
├─────────────────────────────────────────────────────────────┤
│  8. Create/Deploy Post-Login Action (CLI recommended)       │
│     auth0 api post "actions/actions" --data '...'           │
│     auth0 api post "actions/actions/<ID>/deploy"            │
│     ⚠️ MCP may be connected to different tenant than CLI    │
├─────────────────────────────────────────────────────────────┤
│  9. Bind Action to Post-Login Trigger (CLI)                 │
│     auth0 api patch "actions/triggers/post-login/bindings"  │
├─────────────────────────────────────────────────────────────┤
│ 10. Test KMSI Behavior                                      │
│     - Login without checkbox → ephemeral session            │
│     - Login with checkbox → persistent 7-day session        │
└─────────────────────────────────────────────────────────────┘
```

**⚠️ Note on MCP vs CLI Tenant Mismatch:**
The Auth0 MCP server and CLI maintain separate authentication and may be connected to different tenants. If you see different data between MCP and CLI calls, verify which tenant each is connected to. For consistency, this guide recommends using CLI for all operations after tenant selection.

---

## Troubleshooting

### CLI Authentication Issues

If you see certificate verification errors or token refresh failures:

```
Failed to renew access token: failed to retrieve refresh token from keyring
```

**Solution:** Run `auth0 login --domain <tenant> --no-input` or run `auth0 login` in your own terminal (outside Cursor) to re-authenticate.

### Interactive CLI Prompts Fail in Cursor

The standard `auth0 login` command shows interactive prompts that don't work in Cursor's terminal.

**Solution:** Always use the `--no-input` flag:
```bash
auth0 login --domain my-tenant.us.auth0.com --no-input
```

### MCP vs CLI Tenant Mismatch

- **MCP** and **CLI** use **separate authentication** and may be connected to **different tenants**
- If you see different actions/apps between MCP and CLI, they're connected to different tenants
- **Solution:** Use CLI for all operations to ensure consistency
- Verify CLI tenant: `auth0 tenants list` (look for the → marker)

### Partials Return Empty `{}`

If `auth0 api put "prompts/login/partials"` returns `{}` instead of the partial data:

**Cause:** Universal Login template is not configured.

**Solution:**
1. Check template: `auth0 api get "branding/templates/universal-login"`
2. If 404, create it first (see Section 4)
3. Then retry adding the partial

### KMSI Not Working (Sessions Always Ephemeral)

**Cause:** Custom domain is not configured.

**Solution:** Verify custom domain:
```bash
auth0 api get "custom-domains"
```
Must have at least one domain with `"status": "ready"`. Without a custom domain, KMSI will not work.

### Rate Limiting

If you see `api_limit` errors, wait a few seconds and retry. Auth0 has rate limits on API calls.

### Terminal Permission Issues

For CLI commands in Cursor terminal, you may need to request `all` permissions:
```
required_permissions: ["all"]
```

This is especially true for commands that need keychain access or network calls.

---

## Usage

Copy this entire markdown file content and paste it as context/instructions when starting a new Cursor session to configure Auth0 KMSI on any tenant.

**Example prompts to Cursor:**

> "Set up Auth0 Keep Me Signed In following the instructions in this document."

> "@auth0-kmsi-setup-prompt.md Set up KMSI on my tenant"

**What Cursor will do:**
1. ✅ Verify MCP server connectivity
2. ✅ Check CLI installation
3. ✅ Authenticate with `--no-input` flag (avoids interactive issues)
4. ✅ List tenants and ask you to select one
5. ✅ **Check custom domain** (required for KMSI)
6. ✅ **Check/create Universal Login template** (required before partials)
7. ✅ Ask which prompt type you use (login/login-id/login-password)
8. ✅ Configure the checkbox partial and verify it saved
9. ✅ Create and deploy the KMSI action via CLI
10. ✅ Bind the action to the post-login trigger
11. ✅ Show you how to test

---

## Example Successful Setup Output

After running this guide, you should see:

| Component | Expected Result |
|-----------|-----------------|
| **MCP Test** | `auth0_list_applications` returns your apps |
| **CLI Version** | `auth0 version 1.16.0` or similar |
| **CLI Login** | `Successfully logged in. Tenant: <your-tenant>` |
| **Tenant List** | Shows all your tenants with active marker (→) |
| **Custom Domain** | At least one domain with `"status": "ready"` |
| **UL Template Check** | Returns `{ "body": "<!DOCTYPE html>..." }` |
| **Checkbox Partial** | Returns `{ "login": { "form-footer-end": "..." } }` |
| **Action Create** | Returns action ID like `2a818b86-a82f-452e-...` |
| **Action Deploy** | Status shows `"status": "built"` |
| **Trigger Binding** | Returns binding with your action ID |

### Final Action Code Deployed:

```javascript
exports.onExecutePostLogin = async (event, api) => {
  if (event.request.body['ulp-remember-me']) {
    api.session.setCookieMode('persistent');
    const now = Date.now();
    api.session.setExpiresAt(now + 7 * 24 * 60 * 60 * 1000);
  } else {
    api.session.setCookieMode('nonpersistent');
  }
};
```

---

## Tested Configuration

This guide was successfully tested with:

- **Auth0 CLI:** v1.16.0
- **Auth0 MCP Server:** v0.1.0-beta.7
- **Node.js:** v18.x
- **Cursor:** Latest version
- **Date:** November 2025

---

*Last updated: November 2025*

