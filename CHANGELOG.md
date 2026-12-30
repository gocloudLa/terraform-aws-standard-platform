# Changelog

## [1.16.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v1.15.0...v1.16.0) (2026-12-30)


### Features

* **foundation/wrapper-ses:** (1.0.0→1.1.0) add events loggin for cloudwatch logs ([#173](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/173)) ([c306bcc](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/c306bcc00c6375380412037734fe2eda655feb31))


### Bug Fixes

* **foundation/wrapper-notifications:** (1.4.2→1.4.3) add sns subscription ingored message ([#171](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/171)) ([4f0edc6](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/4f0edc6f465c6c7ed07f8dde5658b41a81d7bb00))
* **foundation/wrapper-pritunl:** (1.1.0→1.1.1) change user data for mongo uri & change sg port to 19999 ([#172](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/172)) ([05f095b](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/05f095b074e3c3fd7d205942fa7945ed99ed1d98))

## [1.15.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v1.14.0...v1.15.0) (2026-12-15)


### Features

* **foundation/project:** update github runner, ecs cluster & rds modules version ([#168](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/168)) ([09fa372](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/09fa3721541ea26647e7c9bfcd3212226a1c42b1))

## [1.14.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v1.13.0...v1.14.0) (2026-11-03)


### Features

* **foundation/wrapper-health-events:** (1.0.0→1.1.0) add excluded events and services notifications ([#167](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/167)) ([203b159](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/203b159e9de15a420d7a8bc228d0926e69312ebc))


### Bug Fixes

* **foundation/wrapper-notifications:** (1.4.1→1.4.2) change health events to notification lambda processing ([#165](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/165)) ([9d6a9db](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/9d6a9db3a4948aa088d4a804580976dcb8f967ce))

## [1.13.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v1.12.0...v1.13.0) (2026-11-02)


### Features

* **foundation/wrapper-tgw:** (0.1.0→0.2.0) add named TGW route tables, RAM share, and attachment discovery ([#163](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/163)) ([70a8ff4](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/70a8ff43a2c3797e8a7ecf59cbc4648eba4bf4f9))
* **foundation/wrapper-vpn:** (0.1.0→0.2.0) reuse an existing customer gateway ([#164](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/164)) ([4ce85c6](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/4ce85c6a0acd033263fee3465341f38cb642c39c))
* **sec:** add guardduty / securityhub / config ([#161](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/161)) ([57714b1](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/57714b1e036054d98a41524bcfedf30147d73a74))

## [1.12.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v1.11.0...v1.12.0) (2026-10-22)


### Features

* **foundation/wrapper-service-scheduler:** (1.2.1→1.3.0) add individual power-on-rds action ([#158](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/158)) ([c73f207](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/c73f2077c73435c42a9ed35af4ac3942e64e5889))
* **foundation:** add github-runner ([#160](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/160)) ([80c54fd](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/80c54fd5d7c67692006ac9e305323753d158b45e))

## [1.11.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v1.10.0...v1.11.0) (2026-10-11)


### Features

* **workload/wrapper-ecs-service:** (1.5.0→1.6.0) add _null_ dns record support ([#156](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/156)) ([f035399](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/f0353998a09585c0d6044a530bf3db9c15f8d49b))

## [1.10.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v1.9.0...v1.10.0) (2026-09-26)


### Features

* **foundation/wrapper-cost-control:** (1.1.0→2.0.0) refactor notifications alerts creations ([#153](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/153)) ([7971a43](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/7971a43c58c2c502b7899e89db4fce02c4f162e5))


### Bug Fixes

* **foundation/wrapper-service-scheduler:** (1.2.0→1.2.1) change scan for rds stop & add variable for rds-re-stop ([#155](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/155)) ([3cf1156](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/3cf1156c63ce6eeeea22b88be6e188b878f2679a))

## [1.9.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v1.8.0...v1.9.0) (2026-09-25)


### Features

* **foundation/wrapper-iam:** (0.1.2→0.2.0) add IAM user module support ([#149](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/149)) ([004ac69](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/004ac699075ec601e48375ecc36e1339b78f2293))

## [1.8.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v1.7.0...v1.8.0) (2026-09-23)


### Features

* **foundation/wrapper-acm:** (1.1.1→1.2.0) add import & self-signed certificate support ([#147](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/147)) ([e6c23dc](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/e6c23dc323faba27a249182a6c26be75c56948e5))

## [1.7.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v1.6.0...v1.7.0) (2026-09-21)


### Features

* **project/wrapper-eks:** (1.0.1→1.1.0) improve addons & add pod identity ([#143](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/143)) ([239970c](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/239970c584648d8a89ec772999c4e2c5e2e7ac47))
* **project/wrapper-eks:** (1.1.0→1.2.0) add manifiest & helm charts deployment support ([#145](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/145)) ([9700b40](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/9700b40dc356afe10c3150abffcc35b73436bbc7))

## [1.6.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v1.5.0...v1.6.0) (2026-09-14)


### Features

* **sec:** add security layer & cloudtrail wrapper ([#141](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/141)) ([02cd961](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/02cd9617f2f342959c0938b42cf0c804620272ea))

## [1.5.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v1.4.0...v1.5.0) (2026-09-14)


### Features

* **project/wrapper-elasticache:** (1.6.3→1.7.0) add engine variable ([#139](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/139)) ([33c753e](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/33c753e5eda45fbec7c7c2cc5f2caaddb9460e65))

## [1.4.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v1.3.0...v1.4.0) (2026-09-14)


### Features

* **base:** add route53-resolver module ([#136](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/136)) ([8f02ffe](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/8f02ffeddaa00d064691f53e41c89b5770ae99f6))
* **foundation/wrapper-cost-control:** (1.0.0→1.1.0) add metrics and filter_expression support ([#138](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/138)) ([9ef7998](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/9ef79984e9291215b89a31d0e4adbaa1722d8460))

## [1.3.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v1.2.0...v1.3.0) (2026-08-28)


### Features

* **foundation/wrapper-pritunl:** (1.0.2→1.1.0) add custom rules support ([#134](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/134)) ([8c21751](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/8c217515d721be0573bfa7c9a2968c6946195349))

## [1.2.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v1.1.0...v1.2.0) (2026-08-14)


### Features

* **project/wrapper-rds-aurora:** (1.4.2→1.5.0) add custom security group name ([#131](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/131)) ([2803cc6](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/2803cc6506f173d2b71c9d73b5836e1b920cdd77))
* **project/wrapper-rds:** (1.4.0→1.5.0) update version and add database insights in readme ([#132](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/132)) ([5bcc0e5](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/5bcc0e5f9e44d4236b88bd3766eab09d61da5e96))
* **workload/wrapper-ec2-instance:** (0.2.1→0.3.0) add custom security group name ([#130](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/130)) ([308bc58](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/308bc5801f8e2f7b3112c6531e3e482f839c4ce8))

## [1.1.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v1.0.0...v1.1.0) (2026-07-31)


### Features

* **foundation/wrapper-service-scheduler:** (1.1.3→1.2.0) add scheduler actions for rds ([#122](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/122)) ([abcb14c](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/abcb14ca7f398a08a4853fe99cec49bfc3df701c))
* **foundation/wrapper-vpc:** (2.0.0→2.1.0) add seconday cidr variable ([#123](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/123)) ([22c05d0](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/22c05d0dbf9e0777b2121ff1c47dd086e33ca1b5))
* **project/wrapper-memorydb:** (1.2.2→1.3.0) add custom description for alarms ([#127](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/127)) ([c49b7c6](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/c49b7c684d8c799c6333474d5499adee41577634))
* **project/wrapper-rds:** (1.3.1→1.4.0) add custom alarm description ([#129](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/129)) ([7d57861](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/7d578617b839760d3a96794d47d29574ea011c30))
* **workload/wrapper-ecs-service:** (1.4.3→1.5.0) add custom alarm description ([#125](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/125)) ([285184a](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/285184ad16d4745631e56d583adc4edf0e39cba4))


### Bug Fixes

* **project/wrapper-elasticache:** (1.6.2→1.6.3) change default description for custom alarms ([#126](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/126)) ([63b6415](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/63b6415a002b7679bdfc7917833c46c5d64c3bc8))
* **project/wrapper-rds-aurora:** (1.4.0→1.4.1) change type in for each s3_dump_objects module ([#120](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/120)) ([c04ca3d](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/c04ca3dc1d662b5bbba14ecea6201f4119961f8f))
* **project/wrapper-rds-aurora:** (1.4.1→1.4.2) change default description for defaults alarms ([#128](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/128)) ([0df754a](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/0df754ae7fbc51132b16461acbb8907a211a9463))
* **project/wrapper-rds:** (1.3.0→1.3.1) change type in for each s3_dump_objects module ([#121](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/121)) ([2b9a881](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/2b9a8813f2587325e8ecc909f9c4cf6bb7db3cd8))

## [1.0.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.39.0...v1.0.0) (2026-07-26)


### ⚠ BREAKING CHANGES

* **base:** full networking upgrade ([#118](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/118))

### Features

* **base:** full networking upgrade ([#118](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/118)) ([d4d066c](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/d4d066c790a43990bbe6275fbf2668852e078fc1))

## [0.39.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.38.0...v0.39.0) (2026-07-14)


### Features

* **project/wrapper-apigateway-rest:** (0.1.0→0.2.0) decouple custom domains from route53 dns_records ([#116](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/116)) ([7486e19](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/7486e19a45843763f9421cb12aead88a8ec41154))

## [0.38.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.37.1...v0.38.0) (2026-07-14)


### Features

* **module:** add apigateway-rest module ([#115](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/115)) ([8b3969b](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/8b3969b98a4d902a2b6da8bad81367e3211d477e))
* **workload/wrapper-lambda:** (1.0.1→1.1.0) add apigateway rest support ([#113](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/113)) ([e68c317](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/e68c3176219870efa214411e1ded9435828203d7))

## [0.37.1](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.37.0...v0.37.1) (2026-07-09)


### Bug Fixes

* **workload/wrapper-static-site:** (1.0.5→1.0.6) change OAC key ([#111](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/111)) ([abc9255](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/abc92558b28755d18ae9246e219b72eb5bfed724))

## [0.37.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.36.0...v0.37.0) (2026-07-07)


### Features

* **workload/wrapper-batch-job:** (1.0.4→1.1.0) add ephemeral_storage_size_in_gib support ([#104](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/104)) ([5af65d4](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/5af65d484bedba4f8937ec1ff65c1bae6212dcf3))


### Bug Fixes

* **workload/wrapper-static-site:** (1.0.4→1.0.5) change origin access name ([#107](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/107)) ([a31b507](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/a31b507a118fcc4c11700274fab291348be2802b))

## [0.36.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.35.0...v0.36.0) (2026-06-28)


### Features

* **project:** add msk module ([#102](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/102)) ([f6750fc](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/f6750fc36796192d82c20a05aa4a8461cf774502))

## [0.35.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.34.0...v0.35.0) (2026-06-19)


### Features

* **project:** add cognito module ([#100](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/100)) ([82859ca](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/82859caa426477c595ddb7d22a6cf68c25734f39))

## [0.34.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.33.0...v0.34.0) (2026-06-14)


### Features

* **project/wrapper-rds-aurora:** (1.3.1→1.4.0) add parameter store tier variable ([#97](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/97)) ([948127a](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/948127ae0fb4c9f5b91b5a780c96716ab5ee4df8))
* **project/wrapper-rds:** (1.2.1→1.3.0) add parameter store tier variable ([#98](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/98)) ([03c3647](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/03c3647149329c8dd126e3183220efb9636d4fba))


### Bug Fixes

* **foundation/wrapper-notifications:** (1.4.0→1.4.1) add multiple embeds for long discord messages ([#96](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/96)) ([1373f90](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/1373f90873f42f3d03e738a4301fac4d0e15af47))

## [0.33.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.32.0...v0.33.0) (2026-06-08)


### Features

* **foundation/wrapper-notifications:** (1.3.0→1.4.0) add alarm link in cw alarms notifications ([#93](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/93)) ([4167fab](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/4167fabb08a3efa747d96615470afbf199cff586))

## [0.32.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.31.1...v0.32.0) (2026-06-02)


### Features

* **foundation/wrapper-notifications:** (1.2.0→1.3.0) update status code for teams messages ([#91](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/91)) ([1eb10d4](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/1eb10d4f317af8c702a65835731a6a5cee171d14))

## [0.31.1](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.31.0...v0.31.1) (2026-05-18)


### Bug Fixes

* **project/wrapper-rds:** (1.2.0→1.2.1) update final_snapshot_identifier_prefix variable ([#89](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/89)) ([35f30f9](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/35f30f9d99fd75b9f07f97cb44ebe75098fd87de))
* **workload/wrapper-ec2-instance:** (0.2.0→0.2.1) update custom policy to avoid deprecated message ([#88](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/88)) ([6d58798](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/6d58798e54f6c760256cc9e88cea9961da348c68))

## [0.31.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.30.0...v0.31.0) (2026-05-04)


### Features

* **foundation/wrapper-notifications:** (1.1.4→1.2.0) add cost anomaly alarm & fix unknown message process ([#85](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/85)) ([dd04b97](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/dd04b97ffcc3b04ed2fa44af4001cc4167e9b14b))
* **workload/wrapper-ec2-instance:** (0.1.4→0.2.0) update examples, readme & add loadbalancer integration ([#84](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/84)) ([2a117d0](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/2a117d055c72cff51a3a42f004ea604269dfb0fe))

## [0.30.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.29.0...v0.30.0) (2026-04-24)


### Features

* **project:** update rds module v1.2.0 ([#73](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/73)) ([8fb4146](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/8fb4146f2070ad1bf8dbfabcb5d100731183d67c))

## [0.29.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.28.0...v0.29.0) (2026-04-21)


### Features

* **modules:** update modules ecs-service, rds, rds-aurora ([#71](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/71)) ([579043e](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/579043ea4439850bf0eea22362dd9221674e0d3d))

## [0.28.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.27.0...v0.28.0) (2026-04-09)


### Features

* **project:** add opensearch module ([#69](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/69)) ([5e4862c](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/5e4862cc180b7c276e924c7bfb89dc38c180bb2c))

## [0.27.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.26.0...v0.27.0) (2026-04-03)


### Features

* **org:** update organization module v1.1.0 ([#67](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/67)) ([1df2d35](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/1df2d351e703b9d20b54d27faa628c021790b650))

## [0.26.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.25.0...v0.26.0) (2026-03-30)


### Features

* **project:** update version to rds_aurora, elasticache & memorydb modules ([#64](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/64)) ([bd92e3b](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/bd92e3bdb31f2d30249cae67a8a18eb79bcae3f0))

## [0.25.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.24.2...v0.25.0) (2026-03-17)


### Features

* **project:** add kinesis stream module ([#61](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/61)) ([cdb9c1c](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/cdb9c1ca3632c401d2109ff27a32889b97c08e9f))

## [0.24.2](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.24.1...v0.24.2) (2026-03-11)


### Bug Fixes

* **ecs-service:** update module v1.4.2 ([#58](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/58)) ([a25e70b](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/a25e70b6e7eeed2910ce3af667bee2cc55dd260b))
* **ecs:** update module v1.0.3 ([#60](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/60)) ([7b387e1](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/7b387e1e32ee8fc77f84132f63344cedba1aed5d))

## [0.24.1](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.24.0...v0.24.1) (2026-03-08)


### Bug Fixes

* **static-site:** update module 1.0.4 ([#56](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/56)) ([bdbba84](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/bdbba849877ca5fc8f98ec21f34b0b67d6d075b1))

## [0.24.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.23.0...v0.24.0) (2026-03-08)


### Features

* **modules:** external modules upgrade 20260307 ([#53](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/53)) ([ce11f5a](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/ce11f5a915818238165419876d8ab27468b8f80d))

## [0.23.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.22.0...v0.23.0) (2026-02-12)


### Features

* **project:** update rds and rds aurora modules ([#51](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/51)) ([23a296c](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/23a296c6374789fa30484a52ff58a9276358e578))

## [0.22.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.21.0...v0.22.0) (2026-02-12)


### Features

* **project:** add eks wrapper module ([#49](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/49)) ([661e9a2](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/661e9a29ddfa96c3544dd0b70b275c7e1ed1f258))

## [0.21.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.20.0...v0.21.0) (2026-02-10)


### Features

* **foundation:** update gitlab_runner version 1.2.0 ([#47](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/47)) ([262f1bd](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/262f1bdfd9967b6f60efbdab3c191cf16e3e9331))

## [0.20.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.19.0...v0.20.0) (2026-02-09)


### Features

* **workload:** update ec2 module version to 0.1.3 ([#45](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/45)) ([35b1a46](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/35b1a4621266a5b49f7d879bed2d9d0a9686f451))

## [0.19.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.18.0...v0.19.0) (2026-02-04)


### Features

* **project:** add kms wrapper module ([#5](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/5)) ([cdeaae5](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/cdeaae5402e798896f5669e647206dd3e39987f5))

## [0.18.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.17.0...v0.18.0) (2026-02-02)


### Features

* **base:** update notifications module version ([#42](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/42)) ([cdbaaa9](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/cdbaaa915713013771af1446cda95d490aa906d5))

## [0.17.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.16.0...v0.17.0) (2026-01-30)


### Features

* **modules:** update vpc & acm modules versions ([#40](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/40)) ([3d506bb](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/3d506bb604cb3ed674eccac2cefbac59e3bc942c))

## [0.16.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.15.0...v0.16.0) (2026-01-29)


### Features

* **project:** update rds_aurora, elasticache & alb modules versions ([#38](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/38)) ([4b7a0f8](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/4b7a0f844a591e7bf0b0235518c5f15a64efd356))

## [0.15.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.14.0...v0.15.0) (2026-01-28)


### Features

* **project/workload:** update ecs_service, alb & elasticache versions ([#36](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/36)) ([12e9332](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/12e9332ea3654a409c1113ab69a5d13793c58200))

## [0.14.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.13.2...v0.14.0) (2026-01-07)


### Features

* **module:** update vpc, gitlabrunner, alb, elasticache, aurora, dynamo, s3 & ec2 instance modules ([#34](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/34)) ([2ea3e94](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/2ea3e949c21eccadf760fe0af679f367ccc0724a))

## [0.13.2](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.13.1...v0.13.2) (2025-12-10)


### Bug Fixes

* **notifications:** upgrade module version 1.1.1 ([#32](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/32)) ([768a0d4](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/768a0d43304585c0cdbe62f4dc1df927d82e31c9))

## [0.13.1](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.13.0...v0.13.1) (2025-12-09)


### Bug Fixes

* **ecs-service:** md5 secrets per container ([#30](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/30)) ([5c9e1e8](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/5c9e1e8b005cca8de57b966e66b3d38d6c8933ee))

## [0.13.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.12.1...v0.13.0) (2025-11-27)


### Features

* **ecr:** add ecr wrapper module ([#28](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/28)) ([745411d](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/745411da8786b5881df4577cb5cea8103bb6807a))

## [0.12.1](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.12.0...v0.12.1) (2025-11-24)


### Bug Fixes

* **iam:** upgrade module version 0.1.1 ([#26](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/26)) ([fbbbe46](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/fbbbe46c285dda9f0ff555c56fcf8e101fcc5762))

## [0.12.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.11.0...v0.12.0) (2025-11-24)


### Features

* **iam:** add iam wrapper module ([#24](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/24)) ([b4a15fd](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/b4a15fd08ba946b1dbb8dc048d9faec3c7639a50))

## [0.11.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.10.0...v0.11.0) (2025-11-19)


### Features

* **module:** upgrade ecs_service to v1.3.0 ([#22](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/22)) ([9b6a173](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/9b6a173d5a3882c473611049c1623fa213241d30))

## [0.10.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.9.0...v0.10.0) (2025-11-07)


### Features

* **module:** upgrade elasticache to v1.3.0 & memorydb to v1.2.0 ([#20](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/20)) ([ef3793d](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/ef3793d5b35452631c123f8ba2b42b5673a3dc16))

## [0.9.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.8.0...v0.9.0) (2025-11-05)


### Features

* **module:** upgrade identity-center v1.1.0 ([#18](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/18)) ([fa7c002](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/fa7c002def5ac33cbd11a682257dc8dd5fb3e51b))

## [0.8.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.7.0...v0.8.0) (2025-10-31)


### Features

* **ec2:** add ec2 wrapper module ([#16](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/16)) ([34e17e7](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/34e17e72d261b17c33232abcebc24dff3210a353))

## [0.7.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.6.0...v0.7.0) (2025-10-29)


### Features

* **project:** update elasticache module ([#14](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/14)) ([1607b32](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/1607b32de02f80e99352a04c04449288c9524d66))

## [0.6.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.5.0...v0.6.0) (2025-10-23)


### Features

* **modules:** upgrade memorydb external module ([#12](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/12)) ([1858440](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/18584404ad9b4e3bb4ce89c322c720295b39c06a))

## [0.5.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.4.0...v0.5.0) (2025-10-21)


### Features

* **module:** upgrade service_scheduler & rds ([#10](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/10)) ([ef504b5](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/ef504b529424fb2583023eeb91e03063d0c5aeb5))

## [0.4.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.3.0...v0.4.0) (2025-10-12)


### Features

* **modules:** upgrade external wrapper modules ([#8](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/8)) ([7e13cae](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/7e13cae905cf4d7d847dcd7c4339e05bd0361f47))

## [0.3.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.2.0...v0.3.0) (2025-09-18)


### Features

* **modules:** external modules upgrade 20250910 ([#6](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/6)) ([5dfb0d4](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/5dfb0d45bfbd57d85430e617e7735e8a0aaf7512))

## [0.2.0](https://github.com/gocloudLa/terraform-aws-standard-platform/compare/v0.1.0...v0.2.0) (2025-09-09)


### Features

* **module:** refactor for registry compatibility ([#3](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/3)) ([19d6dfc](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/19d6dfc9ea734b8b3bd0db1df4f0774b37f75bc4))

## 0.1.0 (2025-09-08)


### Features

* **ci:** Add Dependabot configuration. ([a7d619d](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/a7d619d6a970c479e4bef2aa94999e567c94d2c6))
* **module:** initial release ([#1](https://github.com/gocloudLa/terraform-aws-standard-platform/issues/1)) ([639417f](https://github.com/gocloudLa/terraform-aws-standard-platform/commit/639417f0a1f231074de8e019d1dcf6d9e0392ee5))
