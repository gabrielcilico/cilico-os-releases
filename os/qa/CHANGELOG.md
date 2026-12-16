# CilicoOS v0.1.0 (QA sequence 20)

- Revision: `d5b2590ee14e95968db44c7ce93dbcc58d4aeb6b`
- Source: `cilico-labs/cilico-os-mirror` `release/v0.1.0`, run 49879696411
- Since: `7ddcb81c83977a6bb4558a1049498f4e3834d1c2`

## Pull requests

- #83 fix(deploy): publicador valida o manifesto contra a própria origem e namespace
- #80 [INFRA] QA kit live parity: kit instalado na VPS (fad3ceb + patches de QA), âncora de produção, namespace configurável e rollback documentado
- 01baa02 The VPS runs infra/deploy from gabrielcilico/cilico-os fad3ceb (PR #33), not

## Commits

- fix(deploy): the publisher checks its manifest against what it publishes (`76256ca`)
- fix(deploy): production keeps the health check of the installed kit (`949b81a`)
- fix(deploy): keep the synthetic FinanceOS smoke to QA (`c945a61`)
- Isolate QA signing secrets in the release environment (`41e0afc`)
- Documenta transporte opcional e retenção de digests de rollback (`d510fb2`)
- Avoid duplicate Flutter builds and gate QA packaging on every check (`cf596bf`)
- Document the QA registry credential and Pluggy suspension (`3eb0708`)
- Verify installed profiles keep Pluggy suspended (`4e3c390`)
- Verify registry credential separation across deploy profiles (`25c42c3`)
- Keep the QA install independent of Pluggy (`37a321b`)
- Use a dedicated QA registry auth file and suspend Pluggy (`4485b8d`)
- Correct install-qa comments after Pluggy validation (`3c74111`)
- Validate the Pluggy credential file before installing QA (`72ecbb8`)
- Document the QA rollback drill, the namespace settings and VPS parity (`c7149d3`)
- Parametrize owner, ledger, source repositories and GHCR namespace (`fef2261`)
- Version the QA Cloudflare Access env_file hand patch as a QA-only overlay (`1bacdf0`)
- fix(infra): isolate the production deployer from QA (`fad3ceb`)
- feat(infra): production profile for the CilicoOS deployer with the Founder trust anchor (`1e2e954`)
- feat(infra): let the Cloudflare tunnel reach the QA router on a dedicated loopback address (`aaa1cc5`)

## Images

- api: `ghcr.io/cilico-labs/cilico-os-api@sha256:67cec8e6743077e461b38cd0b478a70e2d9a84d30ef93e48d5fee5c89eaed16d`
- web: `ghcr.io/cilico-labs/cilico-os-web@sha256:857979bfaad2ce14b101c8c11c47048baf7a1969b8048e661cb499bc4bf54ab9`
