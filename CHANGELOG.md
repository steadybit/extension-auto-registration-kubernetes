# Changelog

## v1.1.3

- build(deps): bump alpine from 3.24 to 3.25
- build(deps): bump github.com/steadybit/extension-kit

## v1.1.2

- build(deps): bump k8s.io/api from 0.37.2 to 0.37.3
- build(deps): bump k8s.io/apimachinery from 0.37.2 to 0.37.3
- build(deps): bump k8s.io/client-go from 0.37.2 to 0.37.3
- chore(deps): bump extension-kit to v1.13.1

## v1.1.1

- build(deps): bump github.com/steadybit/extension-kit
- fix: don't crash when the informer reports a missed pod or service deletion (#106)
- refactor: don't shadow the delete builtin in the watch callbacks (#107)

## v1.1.0

- ci: CLA check with a GitHub App token (#102)
- ci: stop passing unused secrets to the shared workflow (#104)
- feat: configurable credentials for the agent API (#105)

## v1.0.22

- build(deps): bump github.com/steadybit/extension-kit

## v1.0.21

- build(deps): bump k8s.io/client-go from 0.37.1 to 0.37.2
- chore(deps): bump golang.org/x/net to v0.62.0
- chore: add the SPDX license header to all Go files (#96)
- fix: register a service-based extension once per URL across all its pods (#95)

## v1.0.20

- build(deps): bump github.com/steadybit/extension-kit

## v1.0.19

- chore(deps): bump golang.org/x/net to v0.61.0

## v1.0.18

- build(deps): bump k8s.io/api from 0.37.0 to 0.37.1
- build(deps): bump k8s.io/client-go from 0.37.0 to 0.37.1

## v1.0.17

- Add OpenTelemetry tracing support
- Update dependencies

## v1.0.16

- build(deps): bump k8s.io/client-go from 0.36.4 to 0.37.0

## v1.0.15

- build(deps): bump github.com/stretchr/testify from 1.11.1 to 1.12.1
- build(deps): bump golang from 1.26-alpine to 1.27-alpine
- build(deps): bump k8s.io/client-go from 0.36.3 to 0.36.4

## v1.0.14

- chore(deps): bump steadybit kits and drop Go patch pin (#82)

## v1.0.13

- build(deps): bump github.com/steadybit/extension-kit

## v1.0.12

- chore(deps): update dependencies

## v1.0.11

- build(deps): bump github.com/steadybit/extension-kit
- build(deps): bump k8s.io/api from 0.36.2 to 0.36.3
- build(deps): bump k8s.io/apimachinery from 0.36.2 to 0.36.3
- build(deps): bump k8s.io/client-go from 0.36.2 to 0.36.3

## v1.0.10

- ci: skip build on .trivyignore.yml-only changes [skip ci]

## v1.0.9

- chore: update Go to 1.26.5
- refactor: apply go fix modernizations

## v1.0.8

- feat: register service cluster IPs as restricted IPs

## v1.0.7

- build(deps): bump github.com/steadybit/extension-kit

## v1.0.6

- build(deps): bump github.com/steadybit/extension-kit

## v1.0.5

- build(deps): bump alpine from 3.23 to 3.24
- build(deps): bump k8s.io/client-go from 0.36.1 to 0.36.2

## v1.0.4

- build(deps): bump k8s.io/api from 0.36.0 to 0.36.1
- build(deps): bump k8s.io/apimachinery from 0.36.0 to 0.36.1
- build(deps): bump k8s.io/client-go from 0.36.0 to 0.36.1
- chore: update dependencies
- feat: add weekly auto patch-release workflow

## v1.0.3

- Bump Go to 1.26.3
- Update dependencies

## v1.0.2

- Bump Go to 1.25.9
- Update dependencies

## v1.0.1

- Update dependencies

## v1.0.0

- Update dependencies

## v0.0.5

- Update dependencies

## v0.0.4

- Update dependencies

## v0.0.3

- Update dependencies

## v0.0.2

- removed support for deprecated `steadybit.com/extension-auto-discovery` annotations
- revisited debug-logging

## v0.0.1

- Initial release
