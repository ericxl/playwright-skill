---
name: playwright-skill
description: Complete browser automation with Playwright.
---

# Playwright Browser Automation

Browser automation using installed Chrome via CDP (Chrome DevTools Protocol).

## Two Commands

1. **pwlaunch** - Launches Chrome with CDP (run in background)
2. **pwrun** - Executes scripts on a running Chrome session

## Workflow

### Step 1: Launch Chrome (in background)

```bash
# Empty profile (fresh state)
node $SKILL_DIR/pwlaunch &

# With cookies/logins synced from your default Chrome profile
node $SKILL_DIR/pwlaunch --profile &

# Custom port
node $SKILL_DIR/pwlaunch --port=9333 &
```

Wait for output like `CDP_PORT=9222` to confirm Chrome is ready.

Note: `--profile` copies cookies and login data from your default Chrome profile to a debug profile. This allows CDP to work (Chrome's default profile can't be used directly with remote debugging).

### Step 2: Run Scripts

```bash
# Simple inline (for short scripts without special chars)
node $SKILL_DIR/pwrun "await page.goto('https://example.com'); console.log(await page.title());"

# RECOMMENDED: Heredoc for complex scripts (regex, special chars)
node $SKILL_DIR/pwrun <<'EOF'
const text = await page.evaluate(() => document.body.innerText);
const match = text.match(/\$[\d.]+/);
console.log(match);
EOF

# From file
node $SKILL_DIR/pwrun --port=9333 myscript.js
```

**Important**: Use heredoc (`<<'EOF'`) for scripts with regex, `$`, backslashes, or brackets. The quotes around EOF prevent shell expansion.

## Pre-injected Globals

Scripts have these globals:
- `browser` - Connected browser instance
- `context` - Browser context
- `page` - First tab (or new tab if none)
- `CDP_PORT` - The CDP port

## Examples

### Basic Navigation

```bash
node $SKILL_DIR/pwlaunch &
# Wait for CDP_PORT=9222

node $SKILL_DIR/pwrun "
await page.goto('https://example.com');
console.log('Title:', await page.title());
await page.screenshot({ path: '/tmp/example.png' });
"
```

### With Logged-in State

```bash
node $SKILL_DIR/pwlaunch --profile &
# Wait for CDP_PORT=9222

node $SKILL_DIR/pwrun "
await page.goto('https://github.com');  // Already logged in!
console.log('Title:', await page.title());
"
```

### Multiple Scripts on Same Session

```bash
node $SKILL_DIR/pwlaunch &
# Wait for ready

# First script
node $SKILL_DIR/pwrun "await page.goto('https://google.com');"

# Second script (same Chrome session)
node $SKILL_DIR/pwrun "console.log('Still on:', page.url());"
```

## Command Reference

### pwlaunch

```
node $SKILL_DIR/pwlaunch [options]

Options:
  --profile     Use default Chrome profile (cookies, logins)
  --port=PORT   CDP port (default: 9222)
```

### pwrun

```
node $SKILL_DIR/pwrun [options] <script.js | "inline code">

Options:
  --port=PORT   CDP port to connect to (default: 9222)
```
