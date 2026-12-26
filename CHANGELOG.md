# CHANGELOG

## Emoji Cheatsheet
- :pencil2: doc updates
- :bug: when fixing a bug
- :rocket: when making general improvements
- :white_check_mark: when adding tests
- :arrow_up: when upgrading dependencies
- :tada: when adding new features

## Version History

### Pending Release

### v1.4.0 - 2026-12-24

- :bug: Refuse to relay to private, loopback, link-local and other special addresses - Credit @beartester34 - BTY-2026-12-23-TURN-Relay-Private-Network-Access
- :bug: Disable TCP relay allocations, WebRTC media only needs UDP relay
- :tada: Add `AllowedPeerIPs` parameter to exempt specific private addresses

### v1.3.0 - 2026-12-03

- :arrow_up: Update CoTURN server

### v1.2.0 - 2026-10-22

- :rocket: Move Secrets from `Environment` section to `Secrets`

### v1.0.1 - 2026-07-23

- :arrow_up: Update Core Deps

### v1.0.0 - 2026-06-08

- :tada: Initial release of @tak-ps/coturn
- :rocket: Migrated from media-infra repository
- :rocket: TURN/STUN server for WebRTC NAT traversal
- :rocket: EC2-based deployment with host networking for optimal performance
