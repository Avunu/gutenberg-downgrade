# Changelog

## [2.0.0](https://github.com/Avunu/gutenberg-downgrade/compare/v1.2.0...v2.0.0) (2026-12-10)


### ⚠ BREAKING CHANGES

* the bundled editor is Gutenberg 18.5 (WordPress 6.6 series), React 18.3.1; content and third-party scripts targeting the 5.9-era editor are no longer the target.

### Features

* Composer package (avunu/gutenberg-downgrade) ([#57](https://github.com/Avunu/gutenberg-downgrade/issues/57)) ([89d5cb5](https://github.com/Avunu/gutenberg-downgrade/commit/89d5cb51628a06a4ad0671e129d7e3121241cbf0))
* declare php 8.3 support ([9248bbe](https://github.com/Avunu/gutenberg-downgrade/commit/9248bbe5564fbf71836dbcb349ac1947f6fe2b82))
* full site editor support ([b3ffd28](https://github.com/Avunu/gutenberg-downgrade/commit/b3ffd28df1a9aeae3def11ab600cbb669837ddbc))
* vendor Gutenberg 18.5.0 (the WordPress 6.6 series) instead of 11.9.1 ([75cefcd](https://github.com/Avunu/gutenberg-downgrade/commit/75cefcddfd229ea201a6744e9ec1e75cae0b7492))


### Bug Fixes

* compatibility with SCF ([6b1e378](https://github.com/Avunu/gutenberg-downgrade/commit/6b1e3785ef6f6ebd9154e6dbc738f5b4e7bd1ec6))
* composition-c4 PHPStan &gt;= 2.2.13 RAM consumption ([293b380](https://github.com/Avunu/gutenberg-downgrade/commit/293b380e9c3ebf9a25afdb84f106e761ca14db48))
* ensure that auto-updater downloads the build release ([4af01f1](https://github.com/Avunu/gutenberg-downgrade/commit/4af01f1fb1da9cb7c0bc503e0b35d93905bd99b0))
* rankmath conflict ([7a29574](https://github.com/Avunu/gutenberg-downgrade/commit/7a29574ad436db0fd6695c31a9da51ef43734252))


### Miscellaneous Chores

* allow for debug files ([4ddebeb](https://github.com/Avunu/gutenberg-downgrade/commit/4ddebeb82c35d1ebc2b52fda7da2bb2c4dc06886))
* bump @types/node in /tests/playground in the playground group ([#1](https://github.com/Avunu/gutenberg-downgrade/issues/1)) ([89e05a8](https://github.com/Avunu/gutenberg-downgrade/commit/89e05a82899128292f5a790817a4687fbf6f017d))
* bump @types/node in /tests/playground in the playground group ([#14](https://github.com/Avunu/gutenberg-downgrade/issues/14)) ([31b4b22](https://github.com/Avunu/gutenberg-downgrade/commit/31b4b22c1557b18d21cfc89e47568abf82ab938e))
* bump @types/node in /tests/playground in the playground group ([#15](https://github.com/Avunu/gutenberg-downgrade/issues/15)) ([ea97ef3](https://github.com/Avunu/gutenberg-downgrade/commit/ea97ef3da540487e73fdb5188c0c88bdda4a05fa))
* bump @types/node in /tests/playground in the playground group ([#19](https://github.com/Avunu/gutenberg-downgrade/issues/19)) ([2529404](https://github.com/Avunu/gutenberg-downgrade/commit/25294042212b3aa9b15873cc7bf92b97f7149198))
* bump @types/node in /tests/playground in the playground group ([#24](https://github.com/Avunu/gutenberg-downgrade/issues/24)) ([01a40e9](https://github.com/Avunu/gutenberg-downgrade/commit/01a40e970379298fbb960a1a863081d9ec459569))
* bump @types/node in /tests/playground in the playground group ([#7](https://github.com/Avunu/gutenberg-downgrade/issues/7)) ([16ac795](https://github.com/Avunu/gutenberg-downgrade/commit/16ac795d8d1c6a6815075eda9ea8f7c63bd19de1))
* bump @wp-playground/cli ([264a524](https://github.com/Avunu/gutenberg-downgrade/commit/264a52467236155299b5eb1eddd092f0f73334ab))
* bump @wp-playground/cli ([#11](https://github.com/Avunu/gutenberg-downgrade/issues/11)) ([3f1aea2](https://github.com/Avunu/gutenberg-downgrade/commit/3f1aea2494c98e8e46276795d677ae74cee1580b))
* bump @wp-playground/cli ([#16](https://github.com/Avunu/gutenberg-downgrade/issues/16)) ([5ce2e20](https://github.com/Avunu/gutenberg-downgrade/commit/5ce2e20e2fcfa2dae6f206e7bd8a8f4ff09bdd40))
* bump @wp-playground/cli ([#25](https://github.com/Avunu/gutenberg-downgrade/issues/25)) ([34abeb1](https://github.com/Avunu/gutenberg-downgrade/commit/34abeb16c04ef1b84d0f71e9a1c98ecda4d574ed))
* bump @wp-playground/cli ([#31](https://github.com/Avunu/gutenberg-downgrade/issues/31)) ([ba47910](https://github.com/Avunu/gutenberg-downgrade/commit/ba4791065edb93cd8dba3173bf75023995d926c4))
* bump @wp-playground/cli ([#37](https://github.com/Avunu/gutenberg-downgrade/issues/37)) ([a6731b7](https://github.com/Avunu/gutenberg-downgrade/commit/a6731b77def6babfcaae274b531f48f3f396e2d4))
* bump @wp-playground/cli ([#42](https://github.com/Avunu/gutenberg-downgrade/issues/42)) ([ab9ae74](https://github.com/Avunu/gutenberg-downgrade/commit/ab9ae74c7d650a4664ab88dcfa4b1e59ee65eee8))
* bump @wp-playground/cli ([#47](https://github.com/Avunu/gutenberg-downgrade/issues/47)) ([902920d](https://github.com/Avunu/gutenberg-downgrade/commit/902920deb7f3c545ecc6366f163d71cbfca07890))
* bump @wp-playground/cli ([#50](https://github.com/Avunu/gutenberg-downgrade/issues/50)) ([8b6bdf4](https://github.com/Avunu/gutenberg-downgrade/commit/8b6bdf4e55cd505f6cc1a161e55a9cebd3913187))
* bump @wp-playground/cli ([#53](https://github.com/Avunu/gutenberg-downgrade/issues/53)) ([b20df0a](https://github.com/Avunu/gutenberg-downgrade/commit/b20df0ada6ff7bb493d8d18b6cb3f462486ddf37))
* bump @wp-playground/cli from 3.1.55 to 3.1.56 in /tests/playground in the playground group ([0d9d799](https://github.com/Avunu/gutenberg-downgrade/commit/0d9d7998cbb124fbbca0f4d7c159b3f3e876af88))
* bump brain/monkey in /tests/tools in the test-tools group ([#59](https://github.com/Avunu/gutenberg-downgrade/issues/59)) ([8175b28](https://github.com/Avunu/gutenberg-downgrade/commit/8175b2832670721bc8ce94ed22751339c3c6b995))
* bump nixpkgs from `151fa4e` to `7fd4004` in the nix group ([#33](https://github.com/Avunu/gutenberg-downgrade/issues/33)) ([6747056](https://github.com/Avunu/gutenberg-downgrade/commit/6747056f7ef268713260a87f6a7b8d8b6dd71fc6))
* bump nixpkgs from `7a0f122` to `151fa4e` in the nix group ([ac8663a](https://github.com/Avunu/gutenberg-downgrade/commit/ac8663ac5d3bf4a7dc8116fd0e3ffe1750c0ad8a))
* bump nixpkgs from `7a0f122` to `151fa4e` in the nix group ([f312746](https://github.com/Avunu/gutenberg-downgrade/commit/f312746a5c22185e0b47262da1e751ecb9cdfde4))
* bump php-stubs/wordpress-stubs ([#27](https://github.com/Avunu/gutenberg-downgrade/issues/27)) ([12da31b](https://github.com/Avunu/gutenberg-downgrade/commit/12da31bc3bce8d18cb5355d11eae94f9b9eff309))
* bump playwright-core in /tests/playground in the playground group ([#35](https://github.com/Avunu/gutenberg-downgrade/issues/35)) ([b91a307](https://github.com/Avunu/gutenberg-downgrade/commit/b91a3070ee5c455ff896caf7eaf571f3071a0c61))
* bump playwright-core in /tests/playground in the playground group ([#45](https://github.com/Avunu/gutenberg-downgrade/issues/45)) ([d3bf87d](https://github.com/Avunu/gutenberg-downgrade/commit/d3bf87db4fc0d08318f648b06e4a8eea2a3ebbc9))
* bump playwright-core in /tests/playground in the playground group ([#51](https://github.com/Avunu/gutenberg-downgrade/issues/51)) ([2ca74fd](https://github.com/Avunu/gutenberg-downgrade/commit/2ca74fd75d3eb0c5059c27473a07c6654051ddb6))
* bump the nix group across 1 directory with 2 updates ([#61](https://github.com/Avunu/gutenberg-downgrade/issues/61)) ([5e59dee](https://github.com/Avunu/gutenberg-downgrade/commit/5e59deeaae222693d067e4fb05c4eb1881eaaf4b))
* bump the nix group across 1 directory with 3 updates ([#40](https://github.com/Avunu/gutenberg-downgrade/issues/40)) ([d46321f](https://github.com/Avunu/gutenberg-downgrade/commit/d46321f7df4bd8833535749258b0ec8f1daf27fa))
* bump the nix group with 2 updates ([#18](https://github.com/Avunu/gutenberg-downgrade/issues/18)) ([b2d15ad](https://github.com/Avunu/gutenberg-downgrade/commit/b2d15ad2568dddaa48b39d307956bd9fae5802d7))
* bump the nix group with 2 updates ([#23](https://github.com/Avunu/gutenberg-downgrade/issues/23)) ([c3d481d](https://github.com/Avunu/gutenberg-downgrade/commit/c3d481d1e897e122d6b11edd6795b98f1170d7b8))
* bump the nix group with 2 updates ([#49](https://github.com/Avunu/gutenberg-downgrade/issues/49)) ([c062a3f](https://github.com/Avunu/gutenberg-downgrade/commit/c062a3f64b0dacdad3db6e976dfe4a4ce25707ec))
* bump the nix group with 2 updates ([#54](https://github.com/Avunu/gutenberg-downgrade/issues/54)) ([7156071](https://github.com/Avunu/gutenberg-downgrade/commit/71560713d8f981d0723bfa469f89dfe75a7174cc))
* bump the npm group across 1 directory with 2 updates ([#17](https://github.com/Avunu/gutenberg-downgrade/issues/17)) ([9684993](https://github.com/Avunu/gutenberg-downgrade/commit/9684993145af2b0d801bb2b40b573676e07a7aa5))
* bump the npm group across 1 directory with 2 updates ([#26](https://github.com/Avunu/gutenberg-downgrade/issues/26)) ([d380a7c](https://github.com/Avunu/gutenberg-downgrade/commit/d380a7c4155ad15c260031352835652c71b44ee0))
* bump the npm group across 1 directory with 2 updates ([#38](https://github.com/Avunu/gutenberg-downgrade/issues/38)) ([0bd903f](https://github.com/Avunu/gutenberg-downgrade/commit/0bd903f6d2f80bb43bb3d83a8e8c150882c0a988))
* bump the npm group across 1 directory with 2 updates ([#60](https://github.com/Avunu/gutenberg-downgrade/issues/60)) ([1f250ca](https://github.com/Avunu/gutenberg-downgrade/commit/1f250ca7f1c749502e2545a9b20acc1b6c017385))
* bump the npm group with 2 updates ([#12](https://github.com/Avunu/gutenberg-downgrade/issues/12)) ([80fe8a8](https://github.com/Avunu/gutenberg-downgrade/commit/80fe8a853d66647d2c6718e9490e7aebfe7e86ab))
* bump the npm group with 2 updates ([#20](https://github.com/Avunu/gutenberg-downgrade/issues/20)) ([8ce76cf](https://github.com/Avunu/gutenberg-downgrade/commit/8ce76cf7bc47e77b31cd3f33ada843e3f18083cb))
* bump the npm group with 2 updates ([#32](https://github.com/Avunu/gutenberg-downgrade/issues/32)) ([a0acd21](https://github.com/Avunu/gutenberg-downgrade/commit/a0acd212be7ee03d9a655816cbb6d8fe58ded64b))
* bump the npm group with 2 updates ([#43](https://github.com/Avunu/gutenberg-downgrade/issues/43)) ([97a55f9](https://github.com/Avunu/gutenberg-downgrade/commit/97a55f9d38f1be8c5f163a87efd536323a57ab75))
* bump the npm group with 2 updates ([#46](https://github.com/Avunu/gutenberg-downgrade/issues/46)) ([dfdda82](https://github.com/Avunu/gutenberg-downgrade/commit/dfdda823b578b559647e4262a19f5f0b195ba0b3))
* bump the npm group with 2 updates ([#48](https://github.com/Avunu/gutenberg-downgrade/issues/48)) ([96cb2d1](https://github.com/Avunu/gutenberg-downgrade/commit/96cb2d1ffece13261b8a6102d54d5773743004d0))
* bump the npm group with 2 updates ([#52](https://github.com/Avunu/gutenberg-downgrade/issues/52)) ([6154f6f](https://github.com/Avunu/gutenberg-downgrade/commit/6154f6fa8d05a8b8ced268044a425075b556cb3f))
* bump the npm group with 2 updates ([#65](https://github.com/Avunu/gutenberg-downgrade/issues/65)) ([6a1c91f](https://github.com/Avunu/gutenberg-downgrade/commit/6a1c91f22f572e450806bc712485c995fa24f8e2))
* bump the playground group across 1 directory with 2 updates ([#41](https://github.com/Avunu/gutenberg-downgrade/issues/41)) ([a9b3f95](https://github.com/Avunu/gutenberg-downgrade/commit/a9b3f958ff41273d9bb943e3f44e6947981810d6))
* bump the playground group across 1 directory with 3 updates ([#63](https://github.com/Avunu/gutenberg-downgrade/issues/63)) ([816006a](https://github.com/Avunu/gutenberg-downgrade/commit/816006a207eabc45a06d8ce7a20eba23ff451e72))
* bump the playground group in /tests/playground with 2 updates ([#30](https://github.com/Avunu/gutenberg-downgrade/issues/30)) ([c7c3600](https://github.com/Avunu/gutenberg-downgrade/commit/c7c3600cc78803ae1397e49d52a2cf138c294ea6))
* **main:** release 0.1.1 ([899197b](https://github.com/Avunu/gutenberg-downgrade/commit/899197be5a6e418fd792db282d57bd66a1da3b59))
* **main:** release 0.1.1 ([bf2b54c](https://github.com/Avunu/gutenberg-downgrade/commit/bf2b54c4d667f16e73d94874fefa4b15c7e34a41))
* **main:** release 1.0.0 ([c53518d](https://github.com/Avunu/gutenberg-downgrade/commit/c53518d197da0e8f3febbd38aacbf18c04e6d949))
* **main:** release 1.0.0 ([9ea2ad4](https://github.com/Avunu/gutenberg-downgrade/commit/9ea2ad402004fb207dc1280b80c2f21f02a9d062))
* **main:** release 1.0.1 ([dc80e8e](https://github.com/Avunu/gutenberg-downgrade/commit/dc80e8ecd341114181337e41fe7cdafa47a3cada))
* **main:** release 1.0.1 ([ce89761](https://github.com/Avunu/gutenberg-downgrade/commit/ce89761e69b71e79fb188c52913ffae1e0719334))
* **main:** release 1.1.0 ([bc6bff9](https://github.com/Avunu/gutenberg-downgrade/commit/bc6bff94789cbd83058bf18e03c17a34f963a499))
* **main:** release 1.1.0 ([f502165](https://github.com/Avunu/gutenberg-downgrade/commit/f502165fafc4259931a7953cf8000801241c814b))
* **main:** release 1.1.1 ([1abc71f](https://github.com/Avunu/gutenberg-downgrade/commit/1abc71f8804dee91b356c2698dc150d23e4d61c5))
* **main:** release 1.1.1 ([7c11431](https://github.com/Avunu/gutenberg-downgrade/commit/7c114310b3106e473d9e501e43e7bf35e602107f))
* **main:** release 1.1.2 ([49bd7e1](https://github.com/Avunu/gutenberg-downgrade/commit/49bd7e1c7cf9b13661ef14c9209d400cb3ed5888))
* **main:** release 1.1.2 ([d69eb9a](https://github.com/Avunu/gutenberg-downgrade/commit/d69eb9a85644e336aecf5553ae9258389b1786ee))
* **main:** release 1.1.3 ([#22](https://github.com/Avunu/gutenberg-downgrade/issues/22)) ([cb5b58d](https://github.com/Avunu/gutenberg-downgrade/commit/cb5b58da6167609609b7cb88b89ddd7ae7ad7f39))
* **main:** release 1.1.4 ([#29](https://github.com/Avunu/gutenberg-downgrade/issues/29)) ([2a1245b](https://github.com/Avunu/gutenberg-downgrade/commit/2a1245b7cd173b4cc0470bad056ffacad0636a8b))
* **main:** release 1.2.0 ([#36](https://github.com/Avunu/gutenberg-downgrade/issues/36)) ([54542e1](https://github.com/Avunu/gutenberg-downgrade/commit/54542e1713062715ed7527ad7db6a46d41c59203))
* update flake ([2906e18](https://github.com/Avunu/gutenberg-downgrade/commit/2906e186385ecf7d4ab6704100805467b4ca9e00))

## [1.2.0](https://github.com/Avunu/gutenberg-downgrade/compare/v1.1.4...v1.2.0) (2026-12-09)


### Features

* Composer package (avunu/gutenberg-downgrade) ([#57](https://github.com/Avunu/gutenberg-downgrade/issues/57)) ([89d5cb5](https://github.com/Avunu/gutenberg-downgrade/commit/89d5cb51628a06a4ad0671e129d7e3121241cbf0))


### Miscellaneous Chores

* bump @wp-playground/cli ([#37](https://github.com/Avunu/gutenberg-downgrade/issues/37)) ([a6731b7](https://github.com/Avunu/gutenberg-downgrade/commit/a6731b77def6babfcaae274b531f48f3f396e2d4))
* bump @wp-playground/cli ([#42](https://github.com/Avunu/gutenberg-downgrade/issues/42)) ([ab9ae74](https://github.com/Avunu/gutenberg-downgrade/commit/ab9ae74c7d650a4664ab88dcfa4b1e59ee65eee8))
* bump @wp-playground/cli ([#47](https://github.com/Avunu/gutenberg-downgrade/issues/47)) ([902920d](https://github.com/Avunu/gutenberg-downgrade/commit/902920deb7f3c545ecc6366f163d71cbfca07890))
* bump @wp-playground/cli ([#50](https://github.com/Avunu/gutenberg-downgrade/issues/50)) ([8b6bdf4](https://github.com/Avunu/gutenberg-downgrade/commit/8b6bdf4e55cd505f6cc1a161e55a9cebd3913187))
* bump @wp-playground/cli ([#53](https://github.com/Avunu/gutenberg-downgrade/issues/53)) ([b20df0a](https://github.com/Avunu/gutenberg-downgrade/commit/b20df0ada6ff7bb493d8d18b6cb3f462486ddf37))
* bump brain/monkey in /tests/tools in the test-tools group ([#59](https://github.com/Avunu/gutenberg-downgrade/issues/59)) ([8175b28](https://github.com/Avunu/gutenberg-downgrade/commit/8175b2832670721bc8ce94ed22751339c3c6b995))
* bump playwright-core in /tests/playground in the playground group ([#45](https://github.com/Avunu/gutenberg-downgrade/issues/45)) ([d3bf87d](https://github.com/Avunu/gutenberg-downgrade/commit/d3bf87db4fc0d08318f648b06e4a8eea2a3ebbc9))
* bump playwright-core in /tests/playground in the playground group ([#51](https://github.com/Avunu/gutenberg-downgrade/issues/51)) ([2ca74fd](https://github.com/Avunu/gutenberg-downgrade/commit/2ca74fd75d3eb0c5059c27473a07c6654051ddb6))
* bump the nix group across 1 directory with 2 updates ([#61](https://github.com/Avunu/gutenberg-downgrade/issues/61)) ([5e59dee](https://github.com/Avunu/gutenberg-downgrade/commit/5e59deeaae222693d067e4fb05c4eb1881eaaf4b))
* bump the nix group across 1 directory with 3 updates ([#40](https://github.com/Avunu/gutenberg-downgrade/issues/40)) ([d46321f](https://github.com/Avunu/gutenberg-downgrade/commit/d46321f7df4bd8833535749258b0ec8f1daf27fa))
* bump the nix group with 2 updates ([#49](https://github.com/Avunu/gutenberg-downgrade/issues/49)) ([c062a3f](https://github.com/Avunu/gutenberg-downgrade/commit/c062a3f64b0dacdad3db6e976dfe4a4ce25707ec))
* bump the nix group with 2 updates ([#54](https://github.com/Avunu/gutenberg-downgrade/issues/54)) ([7156071](https://github.com/Avunu/gutenberg-downgrade/commit/71560713d8f981d0723bfa469f89dfe75a7174cc))
* bump the npm group across 1 directory with 2 updates ([#38](https://github.com/Avunu/gutenberg-downgrade/issues/38)) ([0bd903f](https://github.com/Avunu/gutenberg-downgrade/commit/0bd903f6d2f80bb43bb3d83a8e8c150882c0a988))
* bump the npm group across 1 directory with 2 updates ([#60](https://github.com/Avunu/gutenberg-downgrade/issues/60)) ([1f250ca](https://github.com/Avunu/gutenberg-downgrade/commit/1f250ca7f1c749502e2545a9b20acc1b6c017385))
* bump the npm group with 2 updates ([#43](https://github.com/Avunu/gutenberg-downgrade/issues/43)) ([97a55f9](https://github.com/Avunu/gutenberg-downgrade/commit/97a55f9d38f1be8c5f163a87efd536323a57ab75))
* bump the npm group with 2 updates ([#46](https://github.com/Avunu/gutenberg-downgrade/issues/46)) ([dfdda82](https://github.com/Avunu/gutenberg-downgrade/commit/dfdda823b578b559647e4262a19f5f0b195ba0b3))
* bump the npm group with 2 updates ([#48](https://github.com/Avunu/gutenberg-downgrade/issues/48)) ([96cb2d1](https://github.com/Avunu/gutenberg-downgrade/commit/96cb2d1ffece13261b8a6102d54d5773743004d0))
* bump the npm group with 2 updates ([#52](https://github.com/Avunu/gutenberg-downgrade/issues/52)) ([6154f6f](https://github.com/Avunu/gutenberg-downgrade/commit/6154f6fa8d05a8b8ced268044a425075b556cb3f))
* bump the playground group across 1 directory with 2 updates ([#41](https://github.com/Avunu/gutenberg-downgrade/issues/41)) ([a9b3f95](https://github.com/Avunu/gutenberg-downgrade/commit/a9b3f958ff41273d9bb943e3f44e6947981810d6))
* bump the playground group across 1 directory with 3 updates ([#63](https://github.com/Avunu/gutenberg-downgrade/issues/63)) ([816006a](https://github.com/Avunu/gutenberg-downgrade/commit/816006a207eabc45a06d8ce7a20eba23ff451e72))

## [1.1.4](https://github.com/Avunu/gutenberg-downgrade/compare/v1.1.3...v1.1.4) (2026-10-19)


### Miscellaneous Chores

* bump @wp-playground/cli ([#31](https://github.com/Avunu/gutenberg-downgrade/issues/31)) ([ba47910](https://github.com/Avunu/gutenberg-downgrade/commit/ba4791065edb93cd8dba3173bf75023995d926c4))
* bump nixpkgs from `151fa4e` to `7fd4004` in the nix group ([#33](https://github.com/Avunu/gutenberg-downgrade/issues/33)) ([6747056](https://github.com/Avunu/gutenberg-downgrade/commit/6747056f7ef268713260a87f6a7b8d8b6dd71fc6))
* bump playwright-core in /tests/playground in the playground group ([#35](https://github.com/Avunu/gutenberg-downgrade/issues/35)) ([b91a307](https://github.com/Avunu/gutenberg-downgrade/commit/b91a3070ee5c455ff896caf7eaf571f3071a0c61))
* bump the npm group with 2 updates ([#32](https://github.com/Avunu/gutenberg-downgrade/issues/32)) ([a0acd21](https://github.com/Avunu/gutenberg-downgrade/commit/a0acd212be7ee03d9a655816cbb6d8fe58ded64b))
* bump the playground group in /tests/playground with 2 updates ([#30](https://github.com/Avunu/gutenberg-downgrade/issues/30)) ([c7c3600](https://github.com/Avunu/gutenberg-downgrade/commit/c7c3600cc78803ae1397e49d52a2cf138c294ea6))

## [1.1.3](https://github.com/Avunu/gutenberg-downgrade/compare/v1.1.2...v1.1.3) (2026-10-09)


### Miscellaneous Chores

* bump @types/node in /tests/playground in the playground group ([#14](https://github.com/Avunu/gutenberg-downgrade/issues/14)) ([31b4b22](https://github.com/Avunu/gutenberg-downgrade/commit/31b4b22c1557b18d21cfc89e47568abf82ab938e))
* bump @types/node in /tests/playground in the playground group ([#15](https://github.com/Avunu/gutenberg-downgrade/issues/15)) ([ea97ef3](https://github.com/Avunu/gutenberg-downgrade/commit/ea97ef3da540487e73fdb5188c0c88bdda4a05fa))
* bump @types/node in /tests/playground in the playground group ([#19](https://github.com/Avunu/gutenberg-downgrade/issues/19)) ([2529404](https://github.com/Avunu/gutenberg-downgrade/commit/25294042212b3aa9b15873cc7bf92b97f7149198))
* bump @types/node in /tests/playground in the playground group ([#24](https://github.com/Avunu/gutenberg-downgrade/issues/24)) ([01a40e9](https://github.com/Avunu/gutenberg-downgrade/commit/01a40e970379298fbb960a1a863081d9ec459569))
* bump @wp-playground/cli ([264a524](https://github.com/Avunu/gutenberg-downgrade/commit/264a52467236155299b5eb1eddd092f0f73334ab))
* bump @wp-playground/cli ([#16](https://github.com/Avunu/gutenberg-downgrade/issues/16)) ([5ce2e20](https://github.com/Avunu/gutenberg-downgrade/commit/5ce2e20e2fcfa2dae6f206e7bd8a8f4ff09bdd40))
* bump @wp-playground/cli ([#25](https://github.com/Avunu/gutenberg-downgrade/issues/25)) ([34abeb1](https://github.com/Avunu/gutenberg-downgrade/commit/34abeb16c04ef1b84d0f71e9a1c98ecda4d574ed))
* bump @wp-playground/cli from 3.1.55 to 3.1.56 in /tests/playground in the playground group ([0d9d799](https://github.com/Avunu/gutenberg-downgrade/commit/0d9d7998cbb124fbbca0f4d7c159b3f3e876af88))
* bump nixpkgs from `7a0f122` to `151fa4e` in the nix group ([ac8663a](https://github.com/Avunu/gutenberg-downgrade/commit/ac8663ac5d3bf4a7dc8116fd0e3ffe1750c0ad8a))
* bump nixpkgs from `7a0f122` to `151fa4e` in the nix group ([f312746](https://github.com/Avunu/gutenberg-downgrade/commit/f312746a5c22185e0b47262da1e751ecb9cdfde4))
* bump php-stubs/wordpress-stubs ([#27](https://github.com/Avunu/gutenberg-downgrade/issues/27)) ([12da31b](https://github.com/Avunu/gutenberg-downgrade/commit/12da31bc3bce8d18cb5355d11eae94f9b9eff309))
* bump the nix group with 2 updates ([#18](https://github.com/Avunu/gutenberg-downgrade/issues/18)) ([b2d15ad](https://github.com/Avunu/gutenberg-downgrade/commit/b2d15ad2568dddaa48b39d307956bd9fae5802d7))
* bump the nix group with 2 updates ([#23](https://github.com/Avunu/gutenberg-downgrade/issues/23)) ([c3d481d](https://github.com/Avunu/gutenberg-downgrade/commit/c3d481d1e897e122d6b11edd6795b98f1170d7b8))
* bump the npm group across 1 directory with 2 updates ([#17](https://github.com/Avunu/gutenberg-downgrade/issues/17)) ([9684993](https://github.com/Avunu/gutenberg-downgrade/commit/9684993145af2b0d801bb2b40b573676e07a7aa5))
* bump the npm group across 1 directory with 2 updates ([#26](https://github.com/Avunu/gutenberg-downgrade/issues/26)) ([d380a7c](https://github.com/Avunu/gutenberg-downgrade/commit/d380a7c4155ad15c260031352835652c71b44ee0))
* bump the npm group with 2 updates ([#20](https://github.com/Avunu/gutenberg-downgrade/issues/20)) ([8ce76cf](https://github.com/Avunu/gutenberg-downgrade/commit/8ce76cf7bc47e77b31cd3f33ada843e3f18083cb))

## [1.1.2](https://github.com/Avunu/gutenberg-downgrade/compare/v1.1.1...v1.1.2) (2026-09-16)


### Bug Fixes

* ensure that auto-updater downloads the build release ([4af01f1](https://github.com/Avunu/gutenberg-downgrade/commit/4af01f1fb1da9cb7c0bc503e0b35d93905bd99b0))

## [1.1.1](https://github.com/Avunu/gutenberg-downgrade/compare/v1.1.0...v1.1.1) (2026-09-16)


### Bug Fixes

* composition-c4 PHPStan &gt;= 2.2.13 RAM consumption ([293b380](https://github.com/Avunu/gutenberg-downgrade/commit/293b380e9c3ebf9a25afdb84f106e761ca14db48))
* rankmath conflict ([7a29574](https://github.com/Avunu/gutenberg-downgrade/commit/7a29574ad436db0fd6695c31a9da51ef43734252))


### Miscellaneous Chores

* allow for debug files ([4ddebeb](https://github.com/Avunu/gutenberg-downgrade/commit/4ddebeb82c35d1ebc2b52fda7da2bb2c4dc06886))
* bump @types/node in /tests/playground in the playground group ([#7](https://github.com/Avunu/gutenberg-downgrade/issues/7)) ([16ac795](https://github.com/Avunu/gutenberg-downgrade/commit/16ac795d8d1c6a6815075eda9ea8f7c63bd19de1))
* update flake ([2906e18](https://github.com/Avunu/gutenberg-downgrade/commit/2906e186385ecf7d4ab6704100805467b4ca9e00))

## [1.1.0](https://github.com/Avunu/gutenberg-downgrade/compare/v1.0.1...v1.1.0) (2026-09-13)


### Features

* full site editor support ([b3ffd28](https://github.com/Avunu/gutenberg-downgrade/commit/b3ffd28df1a9aeae3def11ab600cbb669837ddbc))

## [1.0.1](https://github.com/Avunu/gutenberg-downgrade/compare/v1.0.0...v1.0.1) (2026-09-12)


### Bug Fixes

* compatibility with SCF ([6b1e378](https://github.com/Avunu/gutenberg-downgrade/commit/6b1e3785ef6f6ebd9154e6dbc738f5b4e7bd1ec6))

## [1.0.0](https://github.com/Avunu/gutenberg-downgrade/compare/v0.1.1...v1.0.0) (2026-09-11)


### ⚠ BREAKING CHANGES

* the bundled editor is Gutenberg 18.5 (WordPress 6.6 series), React 18.3.1; content and third-party scripts targeting the 5.9-era editor are no longer the target.

### Features

* declare php 8.3 support ([9248bbe](https://github.com/Avunu/gutenberg-downgrade/commit/9248bbe5564fbf71836dbcb349ac1947f6fe2b82))
* vendor Gutenberg 18.5.0 (the WordPress 6.6 series) instead of 11.9.1 ([75cefcd](https://github.com/Avunu/gutenberg-downgrade/commit/75cefcddfd229ea201a6744e9ec1e75cae0b7492))

## [0.1.1](https://github.com/Avunu/gutenberg-downgrade/compare/v0.1.0...v0.1.1) (2026-09-11)


### Miscellaneous Chores

* bump @types/node in /tests/playground in the playground group ([#1](https://github.com/Avunu/gutenberg-downgrade/issues/1)) ([89e05a8](https://github.com/Avunu/gutenberg-downgrade/commit/89e05a82899128292f5a790817a4687fbf6f017d))

## Changelog
