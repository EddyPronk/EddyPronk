# Eddy Pronk

📁 [Projects](#projects) · 🛠️ [Working on](#working-on) · 🤝 [Upstream contributions](#upstream-contributions)

## Projects

| Project | Description |
| --- | --- |
| [Podman Agent Sandbox](https://github.com/EddyPronk/podman-agent-sandbox) | Run Claude Code in a lightweight Podman sandbox. |
| [Agent MITM Proxy](https://github.com/EddyPronk/agent-mitm-proxy) | Control which internet resources agents can access. |
| [Podman Krun for Debian](https://github.com/EddyPronk/podman-krun-debian) | Package the lightweight krun microVM runtime for Debian. |
| [Jellyfin Gapless Audio Sink](https://github.com/EddyPronk/jellyfin-gapless-audio-sink) | Play live albums in Jellyfin without pauses between tracks. |
| [OpenShell](https://github.com/ai-openshell/openshell) | Run Claude Code with a Pro subscription in an OpenShell sandbox and access it remotely. |

## Working on

| Project | What I’m working on | Links |
| --- | --- | --- |
| Buildah (Redhat) | Fix file ownership during container builds. | [Issue #6503](https://github.com/podman-container-tools/buildah/issues/6503) · [Pull request #7272](https://github.com/podman-container-tools/buildah/pull/7272) |
| Claude Code (Anthropic) | Document a workaround for the `/sandbox` command on Ubuntu. | [Issue comment](https://github.com/anthropics/claude-code/issues/43454#issuecomment-6204547426) · [Workaround repo](https://github.com/EddyPronk/claude-code-bwrap-workaround) |
| OpenShell (NVIDIA) | Fix handling of numeric user IDs. | [Issue comment](https://github.com/ai-openshell/openshell/issues/5034#issuecomment-7088055499) · [Fix branch comparison](https://github.com/ai-openshell/openshell/compare/main...EddyPronk:OpenShell:fix/5034-numeric-uid-user-name/EddyPronk) |

## Upstream contributions

| Project | Contribution | Links |
| --- | --- | --- |
| Craft Parts (Canonical) | Fix dependency resolution when installing packages pinned to specific versions. (Team blocker for my CI Snapcraft build) | [Issue #1444](https://github.com/canonical/craft-parts/issues/1444) · [Pull request #1446](https://github.com/canonical/craft-parts/pull/1446) |
| Craft Parts / python-apt | Diagnosed why cached stage packages were downloaded on every build and submitted a patch to Debian. | [Craft Parts issue #1495](https://github.com/canonical/craft-parts/issues/1495) · [Debian bug #1130691](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1130691) |
| Robot Framework Python Remote Server | Added support for the `@keyword` decorator, including embedded arguments and keyword tags. | [Issue #35](https://github.com/robotframework/PythonRemoteServer/issues/35) · [Pull request #37](https://github.com/robotframework/PythonRemoteServer/pull/37) |
