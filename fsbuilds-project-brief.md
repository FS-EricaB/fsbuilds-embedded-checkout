# FSBuilds Project Brief
*Paste this at the start of any new coding conversation*

---

## Who I Am
Erica Barnett, Developer Relations at FastSpring. I'm newer to coding and building hands-on familiarity as part of my role. I want to understand every step — don't skip explanations.

## My Setup
- **Machine:** Mac (Apple Silicon)
- **Editor:** VS Code with terminal inside it
- **Runtime:** Node.js v24, npm v11, Git v2.50
- **API testing:** Bruno (Postman replacement)
- **Tunneling:** ngrok (for webhook testing)
- **AI assistant:** Claude Code in VS Code sidebar (in-editor help only)
- **Version control:** GitHub via SSH, manual commits — I control every commit myself
- **Hosting:** GitHub Pages

## Ground Rules
- **No auto-commits** — I stage and commit everything manually
- **No Claude-to-Claude communication** — don't suggest Claude Desktop and Claude.ai talk to each other
- **Explain the why** — I want to understand what each command does, not just run it
- **Terminal is my interface** — I work inside VS Code's built-in terminal

## The Project: FSBuilds
FSBuilds is a FastSpring blog/content series showing developers different FastSpring setups, integrations, and capabilities. Each build is a standalone template that can be used as a base.

**Naming convention:** `fsbuilds-[checkout-type]`

**Planned builds:**
- `fsbuilds-embedded-checkout` ← current build
- `fsbuilds-popup-checkout` ← next
- More TBD (store builder, integrations, etc.)

**Future:** A basic app that demonstrates going from web to app and back. Not in scope yet.

## Current Build: fsbuilds-embedded-checkout
**What it is:** A single-page embedded checkout template

**GitHub repo:** `https://github.com/FS-EricaB/fsbuilds-embedded-checkout`

**Live URL:** `https://fs-ericab.github.io/fsbuilds-embedded-checkout/`

**FastSpring storefront:** `ericateststore.test.onfastspring.com/embedded-readytoroll`

**FastSpring script:**
```html
<script
    id="fsc-api"
    src="https://sbl.onfastspring.com/sbl/1.0.7/fastspring-builder.min.js"
    type="text/javascript"
    data-storefront="ericateststore.test.onfastspring.com/embedded-readytoroll">
</script>
```

**Status:** Page is live on GitHub Pages. FastSpring storefront script is wired up. Next step is adding a product and confirming checkout loads.

## Other Repos
- `fsbuilds-nexus-integration` — exists on my machine, separate project

---

*Last updated: May 2026*
