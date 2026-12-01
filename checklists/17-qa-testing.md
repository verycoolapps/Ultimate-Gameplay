# 17 — QA & Testing

## Test infrastructure
- [ ] Test plan document exists (see templates/qa-test-plan.md): scope, cases, environments, sign-off criteria
- [ ] Automated tests: unit tests for core systems, integration tests for critical paths
- [ ] Build verification: smoke tests run on every build; automated crash reporting deployed
- [ ] Debug tools: cheat menu, teleport, spawn, god mode — gated behind dev flags

## Test coverage
- [ ] Functional testing: every feature works as designed on all target platforms
- [ ] Regression testing: every bug fix verified; previous bugs don't return
- [ ] Edge cases: save/load during every game state, quit during cutscene, die during boss phase transition
- [ ] Performance testing: fps/memory measured on min-spec during worst-case scenarios
- [ ] Localization testing: text expansion, font support, RTL if applicable
- [ ] Accessibility testing: all features work with accessibility options enabled

## Playtesting
- [ ] Internal playtests: weekly builds, structured feedback forms, bug triage process
- [ ] External playtests: target audience recruited, sessions recorded, findings documented
- [ ] Difficulty testing: completion rates tracked per difficulty; adjust based on data
- [ ] Speedrun/sequence-break testing: can players skip content or break sequence?

## Certification & compliance
- [ ] Platform certification requirements reviewed and met (TRC, XR, Nintendo Lotcheck)
- [ ] Rating board requirements: ESRB/PEGI/USK ratings obtained, content descriptors accurate
- [ ] Legal compliance: privacy policy, terms of service, GDPR/CCPA compliance for online features

## How to verify this is AAA
Zero known crashers; all certification requirements pass first submission; playtest data shows players understand and enjoy the game.
