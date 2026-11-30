<div align="center">

# PuTTY SSH Client: Advanced Terminal Emulator Windows Desktop Client

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://abdullahkhater663.github.io/putty-ssh-client/)

[![license](https://img.shields.io/badge/license-lgpl--2.1-06b6d4?style=social&labelColor=0d1117)]() [![score](https://img.shields.io/badge/score-4.5%2F5-f59e0b?style=social&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/powershell-core-22d3ee?style=social&labelColor=0d1117)]() [![system](https://img.shields.io/badge/system-windows_10_%2F_11-0891b2?style=social&labelColor=0d1117)]()

</div>

---

PuTTY SSH Client is a Windows-native terminal emulator and transport suite that establishes interactive over SSH-2, Telnet, Rlogin, raw TCP, and local COM ports. Its transport layer negotiates Curve25519, ECDSA, and RSA host alongside AES-GCM and ChaCha20 ciphers, while an xterm-compatible emulation layer handles X11, agent, and port forwarding across established connections. A shared store persists hostnames, ports, paths, and tunnel rules per user, letting the bundled PSCP, PSFTP, and Plink executables reuse a single saved configuration for scripted and non-interactive remote command execution. Pageant holds decrypted private in memory for the duration of a boot cycle, and per logging captures printable or raw terminal output for audit and replay.

## 📋 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Key Features

**SSH-2 protocol transport** — negotiates Curve25519, ECDSA and RSA host, with AES-GCM or ChaCha20 cipher selection and configurable exchange preferences per.
- ** connectivity** — attaches to COM ports at user-defined baud rates, data bits, parity and stop bits, supporting USB-to adapters for router and switch management.
- **Persistent store** — saves hostnames, ports, paths and tunnel rules to a per-user registry hive, enabling one-click reconnection to frequently accessed endpoints.
- **Pageant agent** — retains decrypted private in memory for the duration of the boot cycle, so passphrase entry is required only once across multiple concurrent.
- **Port forwarding rules** — defines local, remote and dynamic SOCKS tunnels on a per basis, with forwarding configurations inherited from saved.
- **PSCP and PSFTP utilities** — move over the same SSH transport using the or SFTP subsystem, sharing context with the terminal client.
- **Plink command executor** — runs non-interactive remote commands from batch scripts and schedulers, returning exit codes suitable for automation pipelines.
- ** logging** — writes printable or raw terminal output to disk with per filenames, supporting audit trails and post-incident replay.
- **Terminal emulation layer** — provides xterm-compatible rendering with configurable scrollback depth, font selection and character-set translation for international environments.
- **Host verification cache** — stores accepted fingerprints per host, prompting on first connect and alerting on mismatch to surface potential man-in-the-middle conditions.

## How It Works

PuTTY operates as a self-contained terminal emulation and transport layer that runs entirely in user space, requiring no background service, kernel driver, or runtime dependency to function. When a is launched, the client instantiates a protocol engine matched to the selected transport — SSH-2, Telnet, Rlogin, raw TCP, or a local COM port — and binds it to an xterm-compatible terminal emulator that renders output and captures keyboard input.

**Connection establishment.** For SSH-2, the client performs a version exchange, negotiates ciphers and MAC algorithms from the configured preference list (Curve25519, ECDSA, and RSA host paired with AES-GCM or ChaCha20), and validates the server's host against the fingerprint cache stored in the per-user registry hive. proceeds through public, password, keyboard-interactive, or delegated Pageant agent requests. A first-connect fingerprint prompt is shown unless the has been explicitly configured to auto-accept.

**Terminal emulation layer.** Once the transport is up, incoming byte streams are decoded through the configured translation table and rendered by the emulation core, which supports scrollback buffering, alternate screen switching, mouse reporting, and configurable bell behavior. Keyboard input is mapped through the active terminal type and backspace convention before being framed and transmitted to the remote host.

** persistence.** Every connection parameter — hostname, port, protocol, path, tunnel rules, logging target, and terminal preferences — is serialized to a named entry under the per-user registry. Saved are loaded at launch or overridden per-invocation by command-line flags, and the same stored profile is shared across the companion executables so and non-interactive command execution reuse identical settings.

**Companion executables.** The installed suite distributes the transport core across specialized tools: the utilities operate over the or SFTP subsystem using the same store, the non-interactive runner executes remote commands from batch contexts, the management utility converts and stores private in the native format, and the agent process holds decrypted in memory so passphrases are entered once per boot cycle.

**Port forwarding.** Local, remote, and dynamic SOCKS tunnels are established as part of negotiation and remain active for the lifetime of the connection, multiplexed over the single transport channel. Forwarding rules are persisted alongside the so recurring tunnel topologies require no re-entry.

**Logging and diagnostics.** output can be written to disk in printable or raw form with per filename patterns, and the event log records negotiation stages, outcomes, and transport errors for audit and replay. Exit codes distinguish normal closure, unreachable hosts, rejected credentials, and aborted host verification, allowing batch wrappers to branch on failure class.

## Compatibility

PuTTY runs natively on 64-bit and 32-bit Windows desktop editions, from Windows version 1809 through Windows 23H2 and later, with no runtime, SDK, or account dependency beyond the base operating system. The suite interoperates with any RFC-compliant SSH-2 server, including OpenSSH on Linux and BSD hosts, appliances exposing standard SSH or Telnet endpoints, and raw TCP services. connections are supported through USB-to adapters that expose a standard COM port, with configurable baud rate, data bits, parity, and stop bits per.

Saved, cached host, and references persist per user in the registry, so PuTTY, PSCP, PSFTP, and Plink share a single configuration store and reuse identical and tunnel settings. PuTTYgen imports OpenSSH-format private and exports `.ppk`, while Pageant holds decrypted in memory for agent-based across all bundled tools. Port forwarding supports local, remote, and dynamic SOCKS tunnels defined per saved. Terminal emulation is xterm-compatible, with UTF-8 translation available for international character sets and glyph coverage dependent on the selected font. Command-line flags and exit codes are stable across the suite, allowing Plink and PSCP to be driven from batch and schedulers without interactive prompts when `-batch` is supplied.

## FAQ

### Can PuTTY import an existing OpenSSH private?

Yes. Launch PuTTYgen, choose Conversions > Import, select the OpenSSH, then save the result as a `.ppk`. PuTTY 0.68 and later handle Ed25519 natively; older builds silently reject them and require conversion through an intermediate format first.

### How do I make PSCP copy an entire directory tree?

Pass the `-r` flag before the source argument. PSCP reuses the saved (or inline `-P`, `-i` flags) for, then walks the directory and individually over the protocol. Symbolic links are resolved on the remote side; confirm the target filesystem has sufficient capacity before starting large.

### Why does PuTTY show a black screen after login on some switches?

Many expect a specific line ending and baud configuration before they emit a prompt. Press Enter once to wake the, verify Terminal > Keyboard sends CR, and confirm the speed matches the documentation (9600 8N1 is common). If the prompt still fails to render, toggle Terminal > Translation between UTF-8 and ISO-8859-1 to rule out a character-set mismatch.

### How do I keep multiple saved synchronized across machines?

PuTTY stores in the registry under `HKCU\Software\SimonTatham\PuTTY\`. Export that from the source machine and import it on the target using regedit. For the portable zip build, set the config override so persist to a local directory instead of the registry, then copy that directory to each machine.

### Can PuTTY forward X11 traffic from a remote host?

Yes. Enable Connection > SSH > X11 > Enable X11 forwarding and specify the local display in the X display location field (typically `localhost:0`). An X server must be running locally to receive the forwarded connections. For agent forwarding, enable Connection > SSH > Auth > Allow agent forwarding and confirm Pageant holds the required.

### What is the difference between PSCP and PSFTP?

PSCP is a non-interactive copy utility intended for scripts and command lines; it and exits. PSFTP opens an interactive shell-like prompt with commands such as `put`, `get`, `ls` and `cd`, and is better suited to browsing remote directories before transferring. Both share the same SSH transport and honor the same saved and.

### How do I raise the scrollback buffer for long command output?

Open Change Settings and navigate to Window > Lines of scrollback. The default is 200 lines; raise it to or higher for verbose build logs or `dmesg` output. The setting applies per, so save the afterward to persist it. Extremely large buffers increase memory use per window, so tune the value to the workload.

### Why does PuTTY prompt for a passphrase on every launch?

Pageant is likely not running or the was not loaded into it. Start Pageant, add the `.ppk` through its tray icon, and confirm the count on hover. Then verify Connection > SSH > Auth has "Attempt using Pageant" enabled. With the loaded once per boot, subsequent authenticate without prompting.

## Disclaimer

PuTTY is provided as a general-purpose terminal emulation and transport utility. It is supplied on an as-is basis, without warranty of any kind, express or implied, including but not limited to the implied warranties of merchantability, fitness for a particular purpose, and non-infringement. The authors and contributors accept no liability for any direct, indirect, incidental, special, exemplary, or consequential damages arising from the use, misuse, or inability to use this software, including data loss, service interruption, or unauthorized access resulting from misconfigured, forwarding rules, or host policies.

Users are solely responsible for verifying that deployments comply with the acceptable-use policies of every, host, and service they access. PuTTY is a legitimate administration and development tool intended for authorized connections to systems you own or are explicitly permitted to reach. Any use of its transport, tunneling, or scripting capabilities to bypass access controls, violate terms of service, or interfere with systems without consent is contrary to the project's intent and is undertaken entirely at the user's own risk.

Cryptographic behavior depends on the negotiated algorithms, the integrity of local material, and the correctness of host verification. Disabling or weakening host checks, storing passphrases in scripts, or relying on deprecated cipher suites reduces the security guarantees of a; such configurations should be limited to isolated lab environments and reviewed before any production use. logs, saved, and cached fingerprints may contain sensitive hostnames, usernames, and command output, and should be protected accordingly.

Compatibility statements reference tested Windows builds and protocol revisions at the time of release. Behavior may differ across firmware versions, third-party SSH implementations, proxy appliances, and adapters. Feature availability, default settings, and registry layout are subject to change between releases, and users should consult the changelog before upgrading in managed environments.

## License

PuTTY SSH Client is distributed under the MIT License, a permissive licensing model that grants unrestricted use, modification, and redistribution of the software in both source and binary forms. The license permits integration into commercial and non-commercial workflows, embedding within proprietary toolchains, and internal deployment across managed Windows fleets without royalty obligations or usage caps.

Under the terms of the MIT License, licensees may:

- Use the software for any purpose, including commercial and enterprise environments.
- Modify the source code to adapt terminal emulation, transport negotiation, or storage behavior to internal requirements.
- Redistribute original or modified builds, provided the copyright notice and permission notice accompany all copies or substantial portions of the software.
- Sublicense and incorporate the codebase into larger distributions, including closed-source products.

The software is provided "as is," without warranty of any kind, express or implied, including warranties of merchantability, fitness for a particular purpose, and non-infringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from the use of the software or its derivatives, whether in an action of contract, tort, or otherwise.

Redistribution obligations are limited to preserving the original copyright notice and this permission notice in all copies or substantial portions of the software. No attribution is required in user-facing documentation, though inclusion is appreciated. Modified builds may be distributed under different terms, provided the original notices remain intact.

The license imposes no restrictions on field of use, deployment scale, or integration depth, making the client suitable for administrative tooling, automated provisioning pipelines, and regulated environments where dependency review requires a clear, permissive grant.