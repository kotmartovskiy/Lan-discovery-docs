# Agent Monitoring — roadmap

## Phase A — Core protocol and registry
- [x] Persistent per-agent UUID.
- [x] SQLite registry keyed by UUID.
- [x] IP/MAC history independent from identity.
- [x] ONLINE / WARNING / OFFLINE state calculation, including per-agent heartbeat timeout.
- [x] Plain HTTP API for heartbeat, list, detail and coordinator state.
- [x] UDP discovery, LAN subnet ACL and loopback access for local Monitor.
- [x] Remove HMAC, shared token and nonce authentication by owner decision.
- [x] Filter heartbeat fan-out to coordinator-capable peers only.
- [x] Full existing Lan-discovery-2.0 test suite: 550 passed, 5 skipped, 16 deselected.

## Phase B — Coordinator and cross-platform server agents
- [x] Priority-based coordinator selection; Orange Pi is preferred.
- [x] Heartbeat replication between Orange Pi, Eng and Lenovo.
- [x] Orange Pi systemd agent installed; backup and restore checks completed before deployment.
- [x] Eng systemd agent installed and reuses ENG_HEALTH from the existing journal.
- [x] Lenovo Windows agent installed as a Scheduled Task.
- [x] Additional Windows 10 node (Retro PC) resident agent installed and visible in the Lenovo registry; a static peer URL was needed because UDP beacon discovery did not expose the Lenovo node to this Windows peer.
- [x] Windows Firewall rules limited to Private profile / LocalSubnet.
- [x] Mutual heartbeat visibility verified: all three registries show Orange Pi, Eng and Lenovo online.
- [x] Failover tested: stopping only the Orange Pi agent for 60 seconds made Eng the coordinator on Eng and Lenovo.
- [x] Orange Pi agent restored; Orange Pi became preferred coordinator again. The original LAN Discovery service remained active.
- [ ] Add monitoring/alerting for stale peers and coordinator changes.

## Phase C — Windows desktop Monitor
- [x] Compact transparent capsule panel; no rectangular background or title bar.
- [x] Glossy 3-D status spheres with the last IPv4 octet.
- [x] Visible menu with separate add-to-panel and remove-from-panel actions for registered agents.
- [x] Opacity and always-on-top controls.
- [x] Closing the Monitor window leaves the resident agent running.
- [x] Visual screenshot confirms the capsule and menu.
- [x] Kept the “Проблемы:” line in the device card; show concise health_summary only and hide raw health_details JSON.
- [ ] Verify device-card opening and content by clicking a sphere on the real desktop.

## Phase D — Android and Phone Vault
- [x] Inspect Phone Vault Android architecture and existing native MethodChannel integration.
- [x] Implement shared Kotlin library with persistent UUID and WorkManager.
- [x] Integrate the library into Phone Vault and add a status/control card.
- [x] Create a standalone Android application using the same library.
- [x] Build both debug APKs successfully.
- [x] Flutter analyze: no issues; Flutter tests: all passed.
- [x] Phone Vault branch feature/lan-discovery-agent (commit 45bb0eb) pushed to GitHub.
- [x] Android battery-saving mode is peer-only and advertises coordinator_capable=false; it does not host a persistent HTTP API.
- [ ] Install and test on Huawei P60 Pro; ADB currently reports no connected device.
- [ ] Test Doze, reboot, network changes, battery optimization and force-stop behavior.
- [ ] Optional future mode: foreground HTTP server to make Android coordinator-capable; not enabled in the battery-saving profile.

## Phase E — Acceptance and operations
- [ ] Change DHCP address and MAC; verify UUID remains unchanged.
- [ ] Disconnect one peer and verify it becomes red only after timeout.
- [ ] Keep a device online but set health warning; verify yellow.
- [ ] Confirm devices without the resident module never appear in the Windows column.
- [x] Document backup, restore and deployment rollback for Orange Pi.
- [ ] Document upgrade/removal procedure for all platforms.
