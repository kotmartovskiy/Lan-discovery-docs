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
- [x] Windows Firewall rules limited to Private profile / LocalSubnet.
- [x] Mutual discovery and heartbeat visibility verified on the home LAN.
- [ ] Simulate Orange Pi loss and confirm Eng/Lenovo coordinator takeover.
- [ ] Restore Orange Pi and confirm preferred coordinator returns automatically.
- [ ] Add monitoring/alerting for stale peers and coordinator changes.

## Phase C — Windows desktop Monitor
- [x] Vertical Tkinter panel with circles and last IPv4 octet.
- [x] Click opens detailed card.
- [x] Device selection, opacity and always-on-top controls.
- [x] Agent and Monitor installed as separate logon tasks; agent remains independent from the window.
- [ ] Verify UI visually on Lenovo at normal desktop scaling.
- [ ] Close Monitor window and confirm agent continues running.

## Phase D — Android and Phone Vault
- [x] Inspect Phone Vault Android architecture and existing native MethodChannel integration.
- [x] Implement shared Kotlin library with persistent UUID and WorkManager.
- [x] Integrate the library into Phone Vault and add a status/control card.
- [x] Create a standalone Android application using the same library.
- [x] Build both APKs successfully.
- [x] Flutter analyze: no issues; Flutter tests: all passed.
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
