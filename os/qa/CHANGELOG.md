# CilicoOS v0.1.0 (QA sequence 3)

- Revision: `3c5d5543da2d33b5e9eebc3e1e11539678c85e3f`
- Source: `gabrielcilico/cilico-os-mirror` `release/v0.1.0`, run 49147548917
- Since: `56e3f2e3b7d135fee0c4ce6b3662e5ed8e3c1f16`

## Pull requests

- #25 [INF-20] QA deploy: image pruning and operator transport
- #22 [INF-20] Release CI, QA packaging and signed QA deploy
- #18 [CIL-104] Agenda: compromissos do dia local
- #17 [CIL-100] Agenda: appointments with local time zone

## Commits

- feat(infra): prune old QA images and document operator image transport (`77af8cf`)
- fix(infra): avoid bytecode caches in the deployment kit (`6a6c677`)
- fix(infra): retry unavailable QA images without consuming the authorization (`cdb27c5`)
- feat(infra): add release CI, QA packaging and signed QA deploy (`d5ad2e3`)
- style(assistant): format appointment day tests (`fcc10c8`)
- feat(assistant): select appointments by local day (`9a41b74`)
- feat(assistant): add appointments with local time zone and JSON round trip (`e193ce6`)

## Images

- api: `ghcr.io/gabrielcilico/cilico-os-api@sha256:e43cf6a7e3c8f24fd772449c2a6d47c6ad1e93ff0d27279f4a4350734040195a`
- web: `ghcr.io/gabrielcilico/cilico-os-web@sha256:cd660a94106db3dd271b13d52ea55c9a0579692af8849aba818e89d5a9b714c1`
