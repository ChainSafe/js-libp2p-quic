# Changelog

## [2.1.7](https://github.com/ChainSafe/js-libp2p-quic/compare/v2.1.6...v2.1.7) (2026-12-08)


### Bug Fixes

* do not send address validation tokens to other peers ([#83](https://github.com/ChainSafe/js-libp2p-quic/issues/83)) ([4aee0f7](https://github.com/ChainSafe/js-libp2p-quic/commit/4aee0f759b87e407dd0f2b1c1c48dd0de39d0175))

## [2.1.6](https://github.com/ChainSafe/js-libp2p-quic/compare/v2.1.5...v2.1.6) (2026-11-23)


### Bug Fixes

* avoid use-after-free in async methods on worker teardown ([#79](https://github.com/ChainSafe/js-libp2p-quic/issues/79)) ([517940b](https://github.com/ChainSafe/js-libp2p-quic/commit/517940bdfbd19da3a134d8c8a3e4469522146967))
* report listener metrics for all listeners ([#81](https://github.com/ChainSafe/js-libp2p-quic/issues/81)) ([d691c54](https://github.com/ChainSafe/js-libp2p-quic/commit/d691c54e4e09d43a3d26bf43e7639948d43b190b))
* run inbound handshakes concurrently and apply handshakeTimeout ([#78](https://github.com/ChainSafe/js-libp2p-quic/issues/78)) ([6ff73ac](https://github.com/ChainSafe/js-libp2p-quic/commit/6ff73ac874a00c6b69d629ea714582e82ad92164))

## [2.1.5](https://github.com/ChainSafe/js-libp2p-quic/compare/v2.1.4...v2.1.5) (2026-10-05)


### Bug Fixes

* return an error instead of panicking when deriving the remote peer id ([#76](https://github.com/ChainSafe/js-libp2p-quic/issues/76)) ([1faabe4](https://github.com/ChainSafe/js-libp2p-quic/commit/1faabe43c1c0ec95d2b9ca77f740cc9fd6e2bdd1))


### Miscellaneous Chores

* refresh Rust dependencies ([#69](https://github.com/ChainSafe/js-libp2p-quic/issues/69)) ([87687b4](https://github.com/ChainSafe/js-libp2p-quic/commit/87687b41e5174bb14c134d15d90de7e5a4f2025c))
* release on chore and deps commits ([#74](https://github.com/ChainSafe/js-libp2p-quic/issues/74)) ([8449496](https://github.com/ChainSafe/js-libp2p-quic/commit/8449496dc41015d360692b6ed2e23a14d86af209))

## [2.1.4](https://github.com/ChainSafe/js-libp2p-quic/compare/v2.1.3...v2.1.4) (2026-09-12)


### Bug Fixes

* update quinn to 0.11.11 and quinn-proto to 0.11.17 ([#70](https://github.com/ChainSafe/js-libp2p-quic/issues/70)) ([8a3bac6](https://github.com/ChainSafe/js-libp2p-quic/commit/8a3bac6258117f8f5a57ccf6fbc06af0a23f92e0))

## [2.1.3](https://github.com/ChainSafe/js-libp2p-quic/compare/v2.1.2...v2.1.3) (2026-08-09)


### Bug Fixes

* settle connection.closed() when the connection is aborted ([#66](https://github.com/ChainSafe/js-libp2p-quic/issues/66)) ([554deb1](https://github.com/ChainSafe/js-libp2p-quic/commit/554deb15c566e8fb7ac37734afffba2f242c4252))

## [2.1.2](https://github.com/ChainSafe/js-libp2p-quic/compare/v2.1.1...v2.1.2) (2026-08-07)


### Bug Fixes

* bound QUIC listener shutdown ([#64](https://github.com/ChainSafe/js-libp2p-quic/issues/64)) ([ec1b7a4](https://github.com/ChainSafe/js-libp2p-quic/commit/ec1b7a43754d29e259900f0deef99ed676f12f4e))
* update quinn-proto to 0.11.15 ([#63](https://github.com/ChainSafe/js-libp2p-quic/issues/63)) ([8896f1c](https://github.com/ChainSafe/js-libp2p-quic/commit/8896f1c63e65082e4b53cec577fec1dc768b94f1))

## [2.1.1](https://github.com/ChainSafe/js-libp2p-quic/compare/v2.1.0...v2.1.1) (2026-07-13)


### Bug Fixes

* pin npm for releases ([#61](https://github.com/ChainSafe/js-libp2p-quic/issues/61)) ([706e28a](https://github.com/ChainSafe/js-libp2p-quic/commit/706e28a8b13b40e953303293098bb868e9b87979))

## [2.1.0](https://github.com/ChainSafe/js-libp2p-quic/compare/v2.0.1...v2.1.0) (2026-07-09)


### Features

* implement Startable lifecycle for QuicTransport ([#59](https://github.com/ChainSafe/js-libp2p-quic/issues/59)) ([47d3187](https://github.com/ChainSafe/js-libp2p-quic/commit/47d3187eb0d1b3d7201afff462ed3e411a9cb0d9))

## [2.0.1](https://github.com/ChainSafe/js-libp2p-quic/compare/v2.0.0...v2.0.1) (2026-03-26)


### Bug Fixes

* allow selective IPv4/IPv6 QUIC client creation ([#56](https://github.com/ChainSafe/js-libp2p-quic/issues/56)) ([ca3050a](https://github.com/ChainSafe/js-libp2p-quic/commit/ca3050a69c8e652b49473de43d23fb4da5d2c264))
* **ci:** switch x86_64 GNU target from napi-cross to zigbuild ([#57](https://github.com/ChainSafe/js-libp2p-quic/issues/57)) ([44e2aa9](https://github.com/ChainSafe/js-libp2p-quic/commit/44e2aa909792c2c94f6d17124a4fbd20409b30fe))

## [2.0.0](https://github.com/ChainSafe/js-libp2p-quic/compare/v1.1.8...v2.0.0) (2026-03-09)


### ⚠ BREAKING CHANGES

* requires @libp2p/interface ^3.1.0 and @libp2p/utils ^7.0.11

### Features

* migrate to libp2p v3 ([#54](https://github.com/ChainSafe/js-libp2p-quic/issues/54)) ([5485f23](https://github.com/ChainSafe/js-libp2p-quic/commit/5485f23181f57b504f5b8fca2d9bb7c6d19c501b))


### Bug Fixes

* drop Uint8Array on JS thread to prevent stream.write segfault ([#53](https://github.com/ChainSafe/js-libp2p-quic/issues/53)) ([901f4d2](https://github.com/ChainSafe/js-libp2p-quic/commit/901f4d2d244194f8cbae6901f5a7d39cdc3733e6))

## [1.1.8](https://github.com/ChainSafe/js-libp2p-quic/compare/v1.1.7...v1.1.8) (2025-12-12)


### Bug Fixes

* remove unsafe rust code ([#51](https://github.com/ChainSafe/js-libp2p-quic/issues/51)) ([6267ce3](https://github.com/ChainSafe/js-libp2p-quic/commit/6267ce36ee19e7e4b3752b68411c7b95117a816b))

## [1.1.7](https://github.com/ChainSafe/js-libp2p-quic/compare/v1.1.6...v1.1.7) (2025-12-12)


### Bug Fixes

* broken npm publish ([#48](https://github.com/ChainSafe/js-libp2p-quic/issues/48)) ([1758fcb](https://github.com/ChainSafe/js-libp2p-quic/commit/1758fcbbe418f531a5d7e9f3460bb3f30e35e803))

## [1.1.6](https://github.com/ChainSafe/js-libp2p-quic/compare/v1.1.5...v1.1.6) (2025-12-12)


### Bug Fixes

* publish workflow ([#46](https://github.com/ChainSafe/js-libp2p-quic/issues/46)) ([d034cec](https://github.com/ChainSafe/js-libp2p-quic/commit/d034cec4cf36a6e08f066f9b500e8cfacd65ec28))

## [1.1.5](https://github.com/ChainSafe/js-libp2p-quic/compare/v1.1.4...v1.1.5) (2025-12-11)


### Bug Fixes

* migrate `yarn` to `pnpm` ([#44](https://github.com/ChainSafe/js-libp2p-quic/issues/44)) ([7847f2e](https://github.com/ChainSafe/js-libp2p-quic/commit/7847f2e6e9b17881f156588290861cad2b47e603))

## [1.1.4](https://github.com/ChainSafe/js-libp2p-quic/compare/v1.1.3...v1.1.4) (2025-12-05)


### Bug Fixes

* remove dead code ([#42](https://github.com/ChainSafe/js-libp2p-quic/issues/42)) ([b1a060c](https://github.com/ChainSafe/js-libp2p-quic/commit/b1a060c2a1002df1edbc1b9a1d084977f035596b))

## [1.1.3](https://github.com/ChainSafe/js-libp2p-quic/compare/v1.1.2...v1.1.3) (2025-07-08)


### Bug Fixes

* add error metrics ([#39](https://github.com/ChainSafe/js-libp2p-quic/issues/39)) ([ee6dfe5](https://github.com/ChainSafe/js-libp2p-quic/commit/ee6dfe5734994f5389e482dee9eaabfa9d985ba4))
* race signal instead of setting up listeners ([#36](https://github.com/ChainSafe/js-libp2p-quic/issues/36)) ([ffb35af](https://github.com/ChainSafe/js-libp2p-quic/commit/ffb35af4d2f80f57c714b891c521445bbae0da9d))

## [1.1.2](https://github.com/ChainSafe/js-libp2p-quic/compare/v1.1.1...v1.1.2) (2025-07-07)


### Bug Fixes

* do not throw unimplemented error ([#30](https://github.com/ChainSafe/js-libp2p-quic/issues/30)) ([b730d02](https://github.com/ChainSafe/js-libp2p-quic/commit/b730d02c456568e2f6d93f5a441ee86b68f2ae12)), closes [#27](https://github.com/ChainSafe/js-libp2p-quic/issues/27)
* listen on multiple wildcards ([#32](https://github.com/ChainSafe/js-libp2p-quic/issues/32)) ([9a22a8f](https://github.com/ChainSafe/js-libp2p-quic/commit/9a22a8f581c51c702126b05c1389cd5ec3ee602d))

## [1.1.1](https://github.com/ChainSafe/js-libp2p-quic/compare/v1.1.0...v1.1.1) (2025-04-05)


### Bug Fixes

* remove aarch64 windows target ([#25](https://github.com/ChainSafe/js-libp2p-quic/issues/25)) ([bda4a0c](https://github.com/ChainSafe/js-libp2p-quic/commit/bda4a0cf74c9a26a9669e5ad23b0468c77567ad4))

## [1.1.0](https://github.com/ChainSafe/js-libp2p-quic/compare/v1.0.5...v1.1.0) (2025-03-27)


### Features

* add socket buffer size configuration ([#22](https://github.com/ChainSafe/js-libp2p-quic/issues/22)) ([8f9c30f](https://github.com/ChainSafe/js-libp2p-quic/commit/8f9c30fd14ccd004d68b0407b3f350ce4074d976))

## [1.0.5](https://github.com/ChainSafe/js-libp2p-quic/compare/v1.0.4...v1.0.5) (2025-03-13)


### Bug Fixes

* add browser shim ([#18](https://github.com/ChainSafe/js-libp2p-quic/issues/18)) ([557234d](https://github.com/ChainSafe/js-libp2p-quic/commit/557234d7920d95d54a50c8c2efb4e76c822fd287))
* add missing deps ([aa8b5ba](https://github.com/ChainSafe/js-libp2p-quic/commit/aa8b5baac6cf54f1ef905c4ac82d9fe328459c8e))
* build ts before publish ([#19](https://github.com/ChainSafe/js-libp2p-quic/issues/19)) ([c22f429](https://github.com/ChainSafe/js-libp2p-quic/commit/c22f4299b3c29c7834d524b3ce8c5d3d1a2f15ac))

## [1.0.5](https://github.com/ChainSafe/js-libp2p-quic/compare/v1.0.4...v1.0.5) (2025-03-13)


### Bug Fixes

* add browser shim ([#18](https://github.com/ChainSafe/js-libp2p-quic/issues/18)) ([557234d](https://github.com/ChainSafe/js-libp2p-quic/commit/557234d7920d95d54a50c8c2efb4e76c822fd287))
* build ts before publish ([#19](https://github.com/ChainSafe/js-libp2p-quic/issues/19)) ([c22f429](https://github.com/ChainSafe/js-libp2p-quic/commit/c22f4299b3c29c7834d524b3ce8c5d3d1a2f15ac))

## [1.0.4](https://github.com/ChainSafe/js-libp2p-quic/compare/v1.0.3...v1.0.4) (2025-03-13)


### Bug Fixes

* pass interface compliance tests ([#15](https://github.com/ChainSafe/js-libp2p-quic/issues/15)) ([4f9024e](https://github.com/ChainSafe/js-libp2p-quic/commit/4f9024e4d771d9f1adcbdeb78a90f9165e141726))

## [1.0.3](https://github.com/ChainSafe/js-libp2p-quic/compare/v1.0.2...v1.0.3) (2025-03-12)


### Bug Fixes

* publish with provenance bug ([#13](https://github.com/ChainSafe/js-libp2p-quic/issues/13)) ([7bcd76b](https://github.com/ChainSafe/js-libp2p-quic/commit/7bcd76bb947c78b030955e39f03c99989ff18b43))

## [1.0.2](https://github.com/ChainSafe/js-libp2p-quic/compare/v1.0.1...v1.0.2) (2025-03-12)


### Bug Fixes

* ci publish step depends on build ([5730e51](https://github.com/ChainSafe/js-libp2p-quic/commit/5730e516e7b88579b7f04a4486090cd41172b612))
* pass signal to inbound upgrade ([#12](https://github.com/ChainSafe/js-libp2p-quic/issues/12)) ([9580c45](https://github.com/ChainSafe/js-libp2p-quic/commit/9580c45c9c056793abe1c0f415e9dbad32e9a7ed))

## [1.0.1](https://github.com/ChainSafe/js-libp2p-quic/compare/v1.0.0...v1.0.1) (2025-03-11)


### Bug Fixes

* remove whitespace ([ad7435a](https://github.com/ChainSafe/js-libp2p-quic/commit/ad7435aa65f3abd4a574dce5ce568726e7fef545))

## 1.0.0 (2025-03-04)


### Bug Fixes

* update interface tests ([#5](https://github.com/ChainSafe/js-libp2p-quic/issues/5)) ([beb0937](https://github.com/ChainSafe/js-libp2p-quic/commit/beb0937fc5f0bd4ea6d8c63ed76d441774c22226))
* yarn test script ([f56cfad](https://github.com/ChainSafe/js-libp2p-quic/commit/f56cfad495821d6f1c56d857a98a36ddab2c07cd))
