# HAOS

A menu bar app that runs [Home Assistant OS](https://www.home-assistant.io/installation/macos/) in a virtual machine on your Mac, bridged onto your local network.

No Dock icon, no window to keep open: a house icon in the menu bar tells you whether Home Assistant is up, and the virtual machine starts automatically at login.

**[Download the latest release](https://github.com/LeonidEmelianov/HAOS-releases/releases)**

![HAOS on a first launch: the image downloading in the menu bar, then Home Assistant's welcome screen](docs/demo-preview.gif)

## Requirements

- A Mac with **Apple silicon**. Intel Macs are not supported.
- **macOS 27 or later.**
- For bridged networking, a **Wi-Fi or Ethernet** connection that allows bridging.

## Install

1. Download the `.dmg` from [Releases](https://github.com/LeonidEmelianov/HAOS-releases/releases).
2. Open it and drag **HAOS** to **Applications**.
3. Open HAOS from Applications. Because it was downloaded from the Internet, macOS asks once whether you want to open it.

On first launch, a setup assistant lets you choose the CPU cores, memory, disk size, Home Assistant OS release and network mode. HAOS then downloads Home Assistant OS, boots it and follows along until Home Assistant answers at `http://homeassistant.local:8123`. There is nothing to download or convert yourself. macOS may ask to allow access to your local network.

While Home Assistant is still installing, the guest's console may show an "emergency console" warning that the Home Assistant CLI isn't starting. Nothing needs doing: it takes a few minutes, and the menu says *installing Home Assistant* until the web interface is up.

## What's included

This GitHub build is the free tier of HAOS, with bridged networking:

- **Automatic setup**, or **Import from UTM…** to bring over an existing Home Assistant OS machine (UTM's Apple Virtualization backend with a raw disk).
- **Bridged networking.** Home Assistant gets its own address from your router, so mDNS, SSDP and Matter discovery can find your devices. **Shared** networking is there for networks that don't allow a second device behind your Mac.
- **Shared folders** for Home Assistant's backups, media and `/share`, so backups land in the Finder and in Time Machine.
- **Console access** to the boot log and the Home Assistant CLI.
- **Clean shutdown** when you quit, and your Mac stays awake while Home Assistant runs.
- **Prometheus metrics**, optionally, at `localhost:9210/metrics`.
- The **Home Assistant integration** and the **MCP server**, described below.

## HAOS Pro and the App Store

**HAOS Pro** is a subscription in the Mac App Store version of HAOS, which is itself free to download. It adds:

- **USB passthrough**: hand a Zigbee, Z-Wave or Thread stick plugged into the Mac to Home Assistant.
- **Controlling Home Assistant over MCP**: let an AI assistant call services, create automations and edit dashboards.

Neither is available in the GitHub build.

> **App Store link: coming soon.** *(Placeholder: there is no App Store listing yet.)*

## Home Assistant integration

Unless you turn it off in the setup assistant, HAOS installs its **HAOS Mac** integration into Home Assistant and adds it for you, with no token to paste, and updates it along with the app. Your Mac appears as a device with sensors for memory, disk, CPU and thermal state, controls for the virtual machine's settings and restart, and a **Mac** dashboard in the sidebar. The app and the integration talk over a private link between the Mac and its virtual machine, not over your network.

## MCP server

HAOS includes an [MCP](https://modelcontextprotocol.io/) server, so Claude Code, Claude Desktop or another MCP client on your Mac can check on HAOS, change its settings, start, stop and restart Home Assistant, and read your entities, their history, the available services and templates. Reading Home Assistant needs the integration connected. Controlling Home Assistant takes HAOS Pro, in the App Store version.

It runs locally over stdio, with no network port and no token, and you can turn it off under **Settings → MCP Server**. To connect Claude Code:

```bash
claude mcp add haos -- /Applications/HAOS.app/Contents/MacOS/HAOS --mcp
```

For other clients, use the command `/Applications/HAOS.app/Contents/MacOS/HAOS` with the argument `--mcp`. The settings page can copy either form for you.

## Feedback and bug reports

Choose **Report a Problem…** or **Send Feedback…** in the HAOS menu. HAOS opens a [new issue](https://github.com/LeonidEmelianov/HAOS-releases/issues/new/choose) here with your HAOS and macOS versions filled in, and copies its diagnostics to your clipboard for you to paste. It posts nothing itself, and HAOS takes IP and MAC addresses and your user name out of the diagnostics. Issues are public, so read them before you submit.

For a private report, or without a GitHub account, email [haosfeedbackmail@icloud.com](mailto:haosfeedbackmail@icloud.com). **Settings → Feedback & Support → Write Email…** in HAOS writes the message with the diagnostics attached.

---

Home Assistant and Home Assistant OS are projects of the [Open Home Foundation](https://www.openhomefoundation.org/). HAOS downloads and boots their published images and is not affiliated with them.
