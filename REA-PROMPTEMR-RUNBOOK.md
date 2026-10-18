# REA -> PromptEMR Frontend Map : Local Runbook

Business: NeoLife Physical Therapy (intelligence-engine integration).
Pillar advanced: Operational Efficiency (PromptEMR -> Supabase pipeline).
Runs on: YOUR workstation. Not the cloud session. REA attaches to a browser
on your own machine over the DevTools Protocol; it cannot reach one that is
not local.

Changelog
- 2026-10-18 v1.0 Initial runbook. Scope: unauthenticated PromptEMR shell only.

--------------------------------------------------------------------------
## The one rule that keeps this clean

Point REA at the PromptEMR LOGIN / OAUTH SHELL ONLY. Do NOT log in. Do NOT
navigate to any patient screen while the debugging port is open.

Why: the moment an authenticated patient screen renders, the DOM and network
metadata REA captures contain PHI, and keeping those artifacts is a WALL hit.
The login shell is not PHI, and it already carries the full SPA bundle, which
is where the routes and API endpoints live. You get the map without ever
touching patient data.

If a patient record loads by accident: stop, close the browser, delete the
profile dir (step 6), and start over. Do not run any capture command on it.

--------------------------------------------------------------------------
## 0. Prerequisites (2 min)

- Node.js 22.19+ , 24.11+ , or 26+ , plus npm.  Check: `node -v`
- A Chrome-family browser (Chrome, Chromium, or Brave).
- macOS/Linux/Windows all fine.

--------------------------------------------------------------------------
## 1. Install REA (2 min)

    npm install --global rea-agents
    rea --help

(Or run each command below with `npx -y rea-agents@latest <command>` instead
of `rea <command>` if you prefer not to install globally.)

--------------------------------------------------------------------------
## 2. Launch a DEDICATED browser with a debugging port (1 min)

Use a throwaway profile. This isolates it from your real signed-in browser
and guarantees you are NOT carrying a logged-in PromptEMR session into it.

NOTE: since Chrome 136, --remote-debugging-port is ignored for the DEFAULT
profile. The dedicated --user-data-dir below is what makes the port work, so
it is required, not optional.

macOS (Chrome):

    "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
      --remote-debugging-port=9222 \
      --user-data-dir=/tmp/rea-promptemr-profile \
      https://beta.go.promptemr.com/

Linux (Chromium):

    chromium-browser \
      --remote-debugging-port=9222 \
      --user-data-dir=/tmp/rea-promptemr-profile \
      --password-store=basic \
      https://beta.go.promptemr.com/

Windows (Chrome, PowerShell):

    & "C:\Program Files\Google\Chrome\Application\chrome.exe" `
      --remote-debugging-port=9222 `
      --user-data-dir=$env:TEMP\rea-promptemr-profile `
      https://beta.go.promptemr.com/

Let the login page finish loading. STOP THERE. Do not type credentials.
Keep the debugging port on loopback (127.0.0.1) only; never bind it to a
non-loopback interface.

--------------------------------------------------------------------------
## 3. Find the target (30 sec)

    rea list-browser-targets http://127.0.0.1:9222 \
      --allowed-origins https://beta.go.promptemr.com \
      --json

Copy the `target_id` of the PromptEMR login page from the output.
Call it TARGET_ID below.

--------------------------------------------------------------------------
## 4. The money command: static bundle analysis (1 min)

No execution, no navigation. Parses the loaded JS into routes, API endpoint
candidates, chunk edges, and vendor fingerprints.

    rea analyze-web-bundle http://127.0.0.1:9222 TARGET_ID --json \
      > ~/promptemr-bundle.json

--------------------------------------------------------------------------
## 5. Optional: script sources + structure from the SAME login shell (1 min)

Still no PHI, because you are still on the login page.

    rea inspect-web-page http://127.0.0.1:9222 TARGET_ID \
      --include-script-sources \
      --include-json-body-shapes \
      --include-websocket-shapes \
      --json \
      > ~/promptemr-page.json

Note: --include-json-body-shapes and --include-websocket-shapes record PATHS,
TYPES, and COUNTS only, never values. That is why they are safe here. Do NOT
add --include-storage-keys or --include-accessibility-text on any screen that
might carry patient identifiers.

--------------------------------------------------------------------------
## 6. Tear down (30 sec)

Close the browser window, then delete the throwaway profile:

    rm -rf /tmp/rea-promptemr-profile        # macOS/Linux
    # Windows: Remove-Item -Recurse -Force $env:TEMP\rea-promptemr-profile

--------------------------------------------------------------------------
## 7. Send me the output

Paste the contents of `~/promptemr-bundle.json` (and `~/promptemr-page.json`
if you ran step 5) back into this session. I will turn the route and endpoint
candidates into the integration map for intelligence-engine:
  - the PromptEMR API surface your Supabase pipeline can target,
  - the OAuth / onDeck flow as a sequence,
  - the frontend data model inferred from the endpoint shapes.

If either file is large, drop it in the Neo repo working dir and tell me the
filename; I will read it from there.

--------------------------------------------------------------------------
## Authorization note (read once)

This runbook analyzes client-side code PromptEMR serves to your own browser on
the unauthenticated shell. That is interoperability analysis, which is what a
customer may do and what REA is built for.

It deliberately does NOT: log in, drive the app, defeat any control, or capture
PHI. If you ever want to go beyond the unauthenticated shell, that needs written
authorization from PromptEMR, and the PHI any such capture produces still sits
behind the WALL. REA will not help bypass authentication either; its own terms
say the same.
