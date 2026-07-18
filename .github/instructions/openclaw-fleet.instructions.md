# OpenClaw Fleet Instructions

<!-- OPENCLAW-FLEET-INSTRUCTIONS:START -->
## OpenClaw Fleet Access

- Treat C:\Users\madph\Documents\Projects\openclaw-fleet\registry\nodes.json as the fleet source of truth.
- Use the openclaw-fleet Codex skill for fleet, SSH, Tailscale, dual-boot, VS Code tunnel, model sync, or node setup work.
- Z13 Ubuntu native SSH: madpharmy@192.168.1.56.
- Z13 Ubuntu Tailscale: z13-linux / 100.91.245.35.
- Prefer LAN SSH while Tailscale SSH requires an extra web check.
- Before host-specific changes, verify hostname, whoami, and 	ailscale ip -4.
- Expected Z13 Ubuntu identity: hostname Z13, user madpharmy, Tailscale IP 100.91.245.35.
- Codex CLI and VS Code are installed on Z13 Ubuntu. Do not print, copy, or commit Codex auth files.
- Do not reboot machines or change firmware boot order unless Peter explicitly asks for that exact action.
<!-- OPENCLAW-FLEET-INSTRUCTIONS:END -->

