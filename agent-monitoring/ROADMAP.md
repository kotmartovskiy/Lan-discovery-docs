# Agent Monitoring — roadmap

## Phase A — Core protocol and registry
- [x] Persistent per-agent UUID.
- [x] SQLite registry keyed by UUID.
- [x] IP/MAC history independent from identity.
- [x] ONLINE / WARNING / OFFLINE state calculation, including per-agent heartbeat timeout.
- [x] Plain HTTP API for heartbeat, list, detail and coordinator state.
- [x] Unit tests for registry and HTTP round-trip.
- [x] Remove HMAC, shared token, timestamp and nonce; use plain LAN protocol by owner decision.
- [ ] Full existing Lan-discovery-2.0 test suite after final changes.
- [ ] Review input validation, concurrency and Windows/Linux runtime behavior.

## Phase B — Coordinator and cross-platform agent
- [x] UDP beacon discovery without cryptographic authentication (trusted-LAN design).
- [x] Priority-based coordinator selection; Orange Pi is preferred.
- [x] Replicate each agent heartbeat to known peers.
- [ ] Validate discovery and replication on the actual home LAN.
- [ ] Confirm Windows Firewall and Linux firewall rules.
- [ ] Install resident service on Orange Pi after final backup verification.
- [ ] Install on Eng using its existing health-check journal.
- [ ] Install on Lenovo and confirm the local registry sees all peers.
- [ ] Add monitoring/alerting for stale peers and coordinator changes.

## Phase C — Windows desktop Monitor
- [x] Vertical Tkinter panel prototype.
- [x] Circle with last IPv4 octet and status color.
- [x] Click opens detailed card.
- [x] Device selection, opacity and always-on-top controls (manual UI validation still pending).
- [ ] Verify UI manually on Lenovo at normal desktop scaling.
- [ ] Install at user logon and confirm agent continues after Monitor closes.
- [ ] Confirm inbound firewall rule and peer-to-peer visibility.

## Phase D — Android and Phone Vault
- [ ] Inspect existing Phone Vault Android architecture and background services.
- [ ] Implement a shared Kotlin agent module.
- [ ] Integrate the module into Phone Vault without duplicating its existing health checks.
- [ ] Create a standalone Android application using the same module.
- [ ] Use WorkManager for battery-conscious periodic heartbeat; foreground service only when justified.
- [ ] Implement stable UUID storage in app-private storage.
- [ ] Test Doze, reboot, network changes, battery optimization and force-stop behavior on Huawei P60 Pro.
- [ ] Build and install both standalone app and Phone Vault version.

## Phase E — Acceptance and operations
- [ ] Simulate Orange Pi loss and confirm Eng/Lenovo coordinator takeover.
- [ ] Restore Orange Pi and confirm preferred coordinator returns automatically.
- [ ] Change DHCP address and MAC; verify UUID remains unchanged.
- [ ] Disconnect one peer and verify it becomes red only after timeout.
- [ ] Keep a device online but set health warning; verify yellow.
- [ ] Confirm devices without the resident module never appear in the Windows column.
- [ ] Document backup, restore, upgrades and removal for all platforms.
