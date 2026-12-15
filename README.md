# Innovation IT Hub — update channel

Compiled releases of the Innovation IT Hub helpdesk and asset server, read by installed servers when they look
for updates. There is no source code here.

```text
stable/manifest.json, manifest.json.sig        the latest release
releases/<version>/manifest.json, .sig        each release and its files
```

* `manifest.json` lists every file of a release with its size and SHA-256.
* `manifest.json.sig` is an Ed25519 signature over the exact bytes of `manifest.json`, made with Innovation IT
  Hub's update key. Servers carry the public half and install nothing whose signature or checksums do not match,
  and never move to an older version.

Downloads for a manual install are in `releases/<version>/`:

| File | What it is |
|---|---|
| `innohub-server-<version>-linux-x64.tar.gz` | Server for Debian 12/13 and Ubuntu 22.04/24.04 (run `deploy/linux/install.sh`) |
| `InnovationServerSetup-<version>.exe` | Server for Windows 10/11 and Windows Server |
| `InnovationClientSetup-<version>.exe` | Employee app for Windows |
| `InnovationAgentSetup-<version>.exe` | Technician app for Windows |

A license from Innovation IT Hub unlocks the paid editions: <https://innithub.online>
