<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `web/node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

# Repo layout

The Next.js app (and its Capacitor `android/` + `ios/` shells) lives in `web/` — run every `npm`/`npx` command from there. Repo root keeps `deploy/`, the docker-compose files, `.github/`, `.claude/`, `.pipeline/` and the tracker docs. A Flutter app is planned in `mobile_app/`.
