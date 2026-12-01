# golive.akamai.tools

Static single-page guide: **Akamai Go-Live Instructions**.

- `index.html` — served at `https://golive.akamai.tools/`
- `akamai-golive-instructions.html` — same content at a named path

Self-contained HTML (inline CSS/JS/SVG icons); the only external request is Google Fonts (IBM Plex Sans, JetBrains Mono), with system-font fallbacks. Deployed via Coolify
using the static/nginx build pack — no build step required.
