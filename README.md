# crisp-updates

A first-party copy of Crisp's signed update payloads, served by GitHub Pages at https://updates.crispvideo.app/, so a GitHub
release-asset outage can't stop updates. The ship step force-pushes ONE orphan commit per release holding the current and
previous version's payloads and their .sig files only (no history growth). Files over 95 MB are refused (Pages' limit is
100 MB). The signature check in the app is unchanged. Plan: ops launch/crisp/update-mirror-plan-2026-11-09.md.
