# Changelog

## [0.3.3](https://github.com/vergissberlin/railwayapp-grafana/compare/v0.3.2...v0.3.3) (2026-12-29)


### Chores

* **deps:** update grafana/grafana docker tag to v13.4.1 ([#26](https://github.com/vergissberlin/railwayapp-grafana/issues/26)) ([c2f13a2](https://github.com/vergissberlin/railwayapp-grafana/commit/c2f13a2376525da5ab8f44980dce18946ace2bfb))

## [0.3.2](https://github.com/vergissberlin/railwayapp-grafana/compare/v0.3.1...v0.3.2) (2026-12-16)


### Bug Fixes

* **deps:** update Grafana to 13.4.0 (switch to grafana/grafana image) ([#24](https://github.com/vergissberlin/railwayapp-grafana/issues/24)) ([eb0c7ae](https://github.com/vergissberlin/railwayapp-grafana/commit/eb0c7ae5fda86c9b4a980117ccfe3b21326737ac))

## [0.3.1](https://github.com/vergissberlin/railwayapp-grafana/compare/v0.3.0...v0.3.1) (2026-10-28)


### Documentation

* use SERVICE_NAME placeholders instead of &lt;...&gt; in README ([#22](https://github.com/vergissberlin/railwayapp-grafana/issues/22)) ([56972b0](https://github.com/vergissberlin/railwayapp-grafana/commit/56972b05c8d9394d70ee07d314f6fd59e906e01e))

## [0.3.0](https://github.com/vergissberlin/railwayapp-grafana/compare/v0.2.3...v0.3.0) (2026-10-28)


### Features

* quiet first-boot migration logs and document resource requirements ([#20](https://github.com/vergissberlin/railwayapp-grafana/issues/20)) ([ca92269](https://github.com/vergissberlin/railwayapp-grafana/commit/ca92269d6a51303dbfc94b255976c672f741ac83))

## [0.2.3](https://github.com/vergissberlin/railwayapp-grafana/compare/v0.2.2...v0.2.3) (2026-10-28)


### Bug Fixes

* let Grafana auto-update bundled plugins such as Elasticsearch ([#19](https://github.com/vergissberlin/railwayapp-grafana/issues/19)) ([c1f0d7a](https://github.com/vergissberlin/railwayapp-grafana/commit/c1f0d7a4e1ade30613464d0b4ad3c0c3958457f9))


### Documentation

* fix Railway deploy button link and add template forum link ([#17](https://github.com/vergissberlin/railwayapp-grafana/issues/17)) ([0e4b0f2](https://github.com/vergissberlin/railwayapp-grafana/commit/0e4b0f20d77e52e9bd0ac12bc55fb87cd8be2148))

## [0.2.2](https://github.com/vergissberlin/railwayapp-grafana/compare/v0.2.1...v0.2.2) (2026-10-21)


### Bug Fixes

* pin Grafana to 13.0.2 and default the instance name ([#15](https://github.com/vergissberlin/railwayapp-grafana/issues/15)) ([92a39c9](https://github.com/vergissberlin/railwayapp-grafana/commit/92a39c94de045d0f1d158ab0368c83bfd1f4f7d1))

## [0.2.1](https://github.com/vergissberlin/railwayapp-grafana/compare/v0.2.0...v0.2.1) (2026-10-04)


### Bug Fixes

* drop Angular plugins that Grafana 11+ refuses to load ([7b68b64](https://github.com/vergissberlin/railwayapp-grafana/commit/7b68b640d293e45bf421d66de1e1493e60211656))
* point marketplace image at existing logo instead of banner ([7322674](https://github.com/vergissberlin/railwayapp-grafana/commit/73226745e1d78bd1a1b9cdc825fd943f977494c2))


### Documentation

* refresh shared template footer badges ([4c908c7](https://github.com/vergissberlin/railwayapp-grafana/commit/4c908c7e7e31a3cbd00628cb164ab954051b27d5))


### Chores

* update shared template footer ([69973b2](https://github.com/vergissberlin/railwayapp-grafana/commit/69973b2dbce4fce56a8be16b1aef5bc7a46525f8))
* update shared template footer ([5a1d278](https://github.com/vergissberlin/railwayapp-grafana/commit/5a1d278d77976fed3cc2d3eac4100bc673019dd0))

## [0.2.0](https://github.com/vergissberlin/railwayapp-grafana/compare/v0.1.0...v0.2.0) (2026-08-14)


### Features

* add railway-template.json metadata ([2435c12](https://github.com/vergissberlin/railwayapp-grafana/commit/2435c12d09eab788ef7f36c4833accc2597f69f9))
* declare banner logo and footer badge in template metadata ([f701a43](https://github.com/vergissberlin/railwayapp-grafana/commit/f701a4315a20b5c5286835b1d5fac1dd5d400ec0))
* declare banner logo and footer badge in template metadata ([bb86005](https://github.com/vergissberlin/railwayapp-grafana/commit/bb8600541f48bff086d22bbe1b880cab6d34ebe9))


### Bug Fixes

* add missing packages map to release-please-config.json ([9af3b6d](https://github.com/vergissberlin/railwayapp-grafana/commit/9af3b6d41f76dfa045f71ea2c11fc0fc5447f732))
* railway volume permissions, document image renderer, bump release-please ([#5](https://github.com/vergissberlin/railwayapp-grafana/issues/5)) ([3a2b996](https://github.com/vergissberlin/railwayapp-grafana/commit/3a2b9962f5804ca60535dfb4ddd4a5c13dcffe3e))
* remove duplicated footer marker and resync badge footer ([#8](https://github.com/vergissberlin/railwayapp-grafana/issues/8)) ([4093ffb](https://github.com/vergissberlin/railwayapp-grafana/commit/4093ffb5a50670786d689de9bfcf8e4eb739b931))
* **security:** remove committed .env with real-looking admin credentials ([#11](https://github.com/vergissberlin/railwayapp-grafana/issues/11)) ([6ae9949](https://github.com/vergissberlin/railwayapp-grafana/commit/6ae9949d29154f2833712b561ec14cce25628c32))


### Documentation

* add architecture diagram to README ([#12](https://github.com/vergissberlin/railwayapp-grafana/issues/12)) ([0a73969](https://github.com/vergissberlin/railwayapp-grafana/commit/0a73969ee66e43334b95ef326db88cc14ce57232))
* add flat template header banner with software logo ([04b298b](https://github.com/vergissberlin/railwayapp-grafana/commit/04b298b84a0e325720f9c79bb2f5bea6df554e6f))
* add RAILWAY.md for Grafana deployment instructions and update .gitignore to include the new file ([0621dfd](https://github.com/vergissberlin/railwayapp-grafana/commit/0621dfd75d0841b20a77303f44e4c7f208d05640))
* add software badge footer to template README ([0d3c094](https://github.com/vergissberlin/railwayapp-grafana/commit/0d3c09449032dd7e9737f5bd8bd639ccbe01a08c))
* normalize deploy button links to referral schema ([32fd8bb](https://github.com/vergissberlin/railwayapp-grafana/commit/32fd8bb5529ef7b8ca987eb318eda5fb580fafec))
* rename AGENT.md to AGENTS.md ([#9](https://github.com/vergissberlin/railwayapp-grafana/issues/9)) ([d2730da](https://github.com/vergissberlin/railwayapp-grafana/commit/d2730da7032b5a9f9becc992d689ad432d33e102))
* replace README footer with shared badge footer ([3c68860](https://github.com/vergissberlin/railwayapp-grafana/commit/3c688609005633344fa600f60881b4eca81be19b))
* sync template header and cross-repo footer badges ([9996f2a](https://github.com/vergissberlin/railwayapp-grafana/commit/9996f2a233e64d3f4d119ad750bd30bae6d9b14e))
* sync template header and cross-repo footer badges ([b57bec0](https://github.com/vergissberlin/railwayapp-grafana/commit/b57bec0852d935199d1c5f5a5adb4ab910fd95c2))
* use condensed shared footer badges in README ([916f498](https://github.com/vergissberlin/railwayapp-grafana/commit/916f4984299aa2d688f78adddd8cb2cf739ad5e9))


### Chores

* add manual trigger for release-please ([65dfc16](https://github.com/vergissberlin/railwayapp-grafana/commit/65dfc16ff4d5664a0d95d00707ca38ff96d8891c))
* add required mount path for Grafana in railway.toml and update README footer formatting ([07566f6](https://github.com/vergissberlin/railwayapp-grafana/commit/07566f6795db1b4d7ca16845bdf9bd5185550d6e))
* rename logo to the logo-{slug}.png convention ([#10](https://github.com/vergissberlin/railwayapp-grafana/issues/10)) ([b4a531f](https://github.com/vergissberlin/railwayapp-grafana/commit/b4a531faa1bde8cb191cb0e4a0db9a9e21aef970))

## Changelog

All notable changes to this project will be documented in this file.
