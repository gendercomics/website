# Changelog

## [3.1.2](https://github.com/gendercomics/website/compare/3.1.1...3.1.2) (2026-12-15)


### Bug Fixes

* **deps:** override vulnerable tar, glob and minimatch transitives ([#169](https://github.com/gendercomics/website/issues/169)) ([889fcb7](https://github.com/gendercomics/website/commit/889fcb759445aeb69cd207403d493b9c7f0bf7be))

## [3.1.1](https://github.com/gendercomics/website/compare/3.1.0...3.1.1) (2026-10-12)


### Bug Fixes

* **deps:** patch shell-quote, seroval and sharp vulnerabilities ([#143](https://github.com/gendercomics/website/issues/143)) ([9ed98c5](https://github.com/gendercomics/website/commit/9ed98c5c04cb9c63397ed8fbf719b01577577b31))

## [3.1.0](https://github.com/gendercomics/website/compare/3.0.6...3.1.0) (2026-10-12)


### Features

* **content:** load content from gendercomics/content repo ([#141](https://github.com/gendercomics/website/issues/141)) ([bae7c81](https://github.com/gendercomics/website/commit/bae7c81e945175ddc5b07b3fd41da54db55173e9))

## [3.0.6](https://github.com/gendercomics/website/compare/3.0.5...3.0.6) (2026-10-06)


### Bug Fixes

* **deps:** patch brace-expansion DoS vulnerabilities ([#133](https://github.com/gendercomics/website/issues/133)) ([fd156c9](https://github.com/gendercomics/website/commit/fd156c9134370962a23f4281457d86d5bf9f3f0c))
* **deps:** patch source-map-js event-loop DoS vulnerability ([#140](https://github.com/gendercomics/website/issues/140)) ([e78e622](https://github.com/gendercomics/website/commit/e78e62214e3e69cd2fef5cf2968c230e9cc56078))
* **deps:** patch undici and devalue transitive vulnerabilities ([#121](https://github.com/gendercomics/website/issues/121)) ([7fe3eff](https://github.com/gendercomics/website/commit/7fe3eff2d5a2655a869759cad64892870fe06ea1))

## [3.0.5](https://github.com/gendercomics/website/compare/3.0.4...3.0.5) (2026-09-15)


### Bug Fixes

* **deps:** patch js-yaml, sharp, svgo transitive vulnerabilities ([7ed9878](https://github.com/gendercomics/website/commit/7ed9878bd785052bc0c017a0d28b9e984a9ac92c))
* **deps:** patch js-yaml, sharp, svgo transitive vulnerabilities ([d5d2449](https://github.com/gendercomics/website/commit/d5d244992b498fa2b31b814166809f35f6794c0b))

## [3.0.4](https://github.com/gendercomics/website/compare/3.0.3...3.0.4) (2026-08-25)


### Bug Fixes

* **ci:** use a PAT for release-please so its tags trigger deploys ([e353cb8](https://github.com/gendercomics/website/commit/e353cb858c4ac69b5ac5fa49b8797711b8b4ef02))
* **ci:** use a PAT for release-please so its tags trigger deploys ([aa21a10](https://github.com/gendercomics/website/commit/aa21a10a5f714952316d7bf0b7e955c3bf3607e3))

## [3.0.3](https://github.com/gendercomics/website/compare/3.0.2...3.0.3) (2026-08-25)


### Bug Fixes

* **ci:** pass WEBSITE_VERSION inline instead of writing .env ([c53d9b8](https://github.com/gendercomics/website/commit/c53d9b8bf6d6d9f3834abbced7767f15942ac6a7))
* **ci:** pass WEBSITE_VERSION inline instead of writing .env ([5efff3d](https://github.com/gendercomics/website/commit/5efff3d3cfa2ca11c8f91d9ae3edac92275b692f))

## [3.0.2](https://github.com/gendercomics/website/compare/3.0.1...3.0.2) (2026-08-25)


### Bug Fixes

* **ci:** pin production deploys to the release tag instead of latest ([71927b2](https://github.com/gendercomics/website/commit/71927b2732f9818b815cbca7a6c8fe74501d05df))
* **ci:** pin production deploys to the release tag instead of latest ([55ea311](https://github.com/gendercomics/website/commit/55ea311550022a69000db0dadb46520e2fd98207))

## [3.0.1](https://github.com/gendercomics/website/compare/3.0.0...3.0.1) (2026-08-25)


### Bug Fixes

* **ci:** pull the correct image tag when deploying to production ([397f80d](https://github.com/gendercomics/website/commit/397f80daabb1c8be9787604123e1e50cf049449f))
* **ci:** pull the correct image tag when deploying to production ([898852a](https://github.com/gendercomics/website/commit/898852adb65035fdaf724951078e3b9610f50ded))

## [3.0.0](https://github.com/gendercomics/website/compare/2.4.2...3.0.0) (2026-08-24)


### ⚠ BREAKING CHANGES

* use new API for nuxt-content v3
* use new API for nuxt-content v3

### Features

* **analytics:** replace insights-js with PostHog ([d5707e0](https://github.com/gendercomics/website/commit/d5707e0e129f01509c0e3424262988d0a86a1157))
* **analytics:** replace insights-js with PostHog ([a02506f](https://github.com/gendercomics/website/commit/a02506f6f2560c9cff769c2d2d2b370319586d72))
* **analytics:** tag PostHog events with stage/production environment ([e5fce76](https://github.com/gendercomics/website/commit/e5fce76a6e9df256cf338a6169b25be9ce994b86))
* **analytics:** tag PostHog events with stage/production environment ([ae9d467](https://github.com/gendercomics/website/commit/ae9d4673c1087cb04cef32665b682b76877ac02d))


### Bug Fixes

* copy-paste problem fixed ([6fb5bbc](https://github.com/gendercomics/website/commit/6fb5bbcacbeac207c626209d71affa3747b079cd))
* patch dependency vulnerabilities flagged by Dependabot ([975d907](https://github.com/gendercomics/website/commit/975d907579c6a6dac9d644ea97ea154432b57461))
* run nuxt prepare via the real postinstall lifecycle hook ([f8ccd19](https://github.com/gendercomics/website/commit/f8ccd1929df410d16f6f739d90abd0591edeabc9))
* solves run problem with sqlite ([f6fd4f7](https://github.com/gendercomics/website/commit/f6fd4f7b5f03fcdc0d3e300837e6d6c8436c5081))
* solves run problem with sqlite ([f9b46ad](https://github.com/gendercomics/website/commit/f9b46ad3d66bcf8d5a1030141b1d71fdb6653b00))
* update FAQ data query path for Nuxt Content v3 ([ebd9314](https://github.com/gendercomics/website/commit/ebd9314d73d8be0e55b40f0daf5de161f2c9da65))


### Miscellaneous Chores

* migration to nuxt-content v3 ([82ca621](https://github.com/gendercomics/website/commit/82ca621a2f27a886a54bb2597dddfcfecaffe675))
* migration to nuxt-content v3 ([b22ec72](https://github.com/gendercomics/website/commit/b22ec729d9859c5a5df423d386c1d88b5edfebc8))
