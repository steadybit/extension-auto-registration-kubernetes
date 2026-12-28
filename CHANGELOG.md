# Changelog

## v1.1.5

### Dependency updates

- Go 1.26.0 → 1.27.0
- github.com/cenkalti/backoff/v5 v5.0.3 (removed)
- github.com/emicklei/go-restful/v3 v3.13.0 (removed)
- github.com/fxamacker/cbor/v2 v2.9.2 → v2.9.4
- github.com/go-openapi/jsonpointer v1.0.1 → v1.0.2
- github.com/go-openapi/jsonreference v1.0.1 → v1.0.2
- github.com/go-openapi/swag/* v0.29.2 (removed) (8 modules)
- github.com/json-iterator/go v1.1.12 (removed)
- github.com/klauspost/compress v1.20.5 → v1.21.0
- github.com/modern-go/concurrent v0.0.0-20180306012644-bacd9c7ef1dd (removed)
- github.com/modern-go/reflect2 v1.0.3-0.20250322232337-35a7c28c31ee (removed)
- github.com/steadybit/extension-kit v1.13.4 → v1.13.6
- go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp v0.72.0 → v0.73.0
- go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc v1.47.0 → v1.48.0
- go.opentelemetry.io/proto/otlp v1.11.1 → v1.12.0
- golang.org/x/oauth2 v0.36.0 → v0.37.0
- golang.org/x/sys v0.50.0 → v0.51.0
- golang.org/x/time v0.15.0 → v0.16.0
- google.golang.org/genproto/* v0.0.0-20261202194610-22e8acf14972 → v0.0.0-20261208174415-ec42e8b014cb (2 modules)
- k8s.io/api v0.37.4 → v0.38.0
- k8s.io/apimachinery v0.37.4 → v0.38.0
- k8s.io/client-go v0.37.4 → v0.38.0
- k8s.io/kube-openapi v0.0.0-20260721132016-d427ff9ee9ad → v0.0.0-20261014044854-ca3452a79603
- sigs.k8s.io/structured-merge-diff/v6 v6.4.2 (removed)
- sigs.k8s.io/structured-merge-diff/v7 v7.0.1 (added)

## v1.1.4

### Dependency updates

- github.com/cenkalti/backoff/v7 v7.0.3 (added)
- github.com/ebitengine/purego v0.11.2 (added)
- github.com/elastic/go-sysinfo v1.15.5 → v1.16.0
- github.com/grpc-ecosystem/grpc-gateway/v2 v2.31.0 → v2.34.0
- github.com/steadybit/extension-kit v1.13.2 → v1.13.4
- go.opentelemetry.io/auto/sdk v1.2.1 → v1.2.2
- go.opentelemetry.io/otel/* v1.47.0 → v1.48.0 (7 modules)
- go.yaml.in/yaml/v3 v3.0.5 → v3.0.6
- golang.org/x/net v0.62.0 → v0.64.0
- golang.org/x/term v0.47.0 → v0.48.0
- golang.org/x/text v0.43.0 → v0.44.0
- google.golang.org/genproto/* v0.0.0-20260928230214-8a89bd6388cc → v0.0.0-20261202194610-22e8acf14972 (2 modules)
- google.golang.org/grpc v1.84.0 → v1.85.0
- k8s.io/api v0.37.3 → v0.37.4
- k8s.io/apimachinery v0.37.3 → v0.37.4
- k8s.io/client-go v0.37.3 → v0.37.4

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
