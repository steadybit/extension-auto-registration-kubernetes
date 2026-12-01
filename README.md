# Extension Auto Registration for Kubernetes

The image provided by this repository is used to discover and register extensions that are installed a Kubernetes cluster.

The image needs to be added as an additional container in the agent deployment. It will then use the kubernetes api to
discover extensions that are installed in the cluster and will sync/register them with the steadybit agent.

## Configuration

| Environment Variable                                   | Meaning                                                                                                                                              | required | default |
|--------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|----------|---------|
| `STEADYBIT_LOG_LEVEL`                                  | The Log Level.                                                                                                                                       | no       | INFO    |
| `STEADYBIT_EXTENSION_AGENT_API_USERNAME`               | Username for basic authentication at the agent API. Must match the agent's `STEADYBIT_AGENT_API_AUTH_USERNAME`.                                      | no       | `_`     |
| `STEADYBIT_EXTENSION_AGENT_API_PASSWORD`               | Password for basic authentication at the agent API: the agent's `STEADYBIT_AGENT_API_AUTH_PASSWORD`, or the agent key if the agent uses the default. | yes      |         |
| `STEADYBIT_EXTENSION_AGENT_KEY`                        | **Deprecated**, use `STEADYBIT_EXTENSION_AGENT_API_PASSWORD`. Used as the agent API password when that is not set.                                   | no       |         |
| `STEADYBIT_EXTENSION_AGENT_PORT`                       | The port where the agent is running.                                                                                                                 | no       | 42899   |
| `STEADYBIT_EXTENSION_NAMESPACE_FILTER`                 | Option to limit the extension lookup to a single namespace.                                                                                          | no       |         |
| `STEADYBIT_EXTENSION_MATCH_LABELS`                     | Only register extension pods that have all of these labels, as JSON: `[{"key":"app","value":"my-extension"}]`.                                       | no       |         |
| `STEADYBIT_EXTENSION_MATCH_LABELS_EXCLUDE`             | Don't register extension pods that have all of these labels, same format as `STEADYBIT_EXTENSION_MATCH_LABELS`.                                      | no       |         |
| `STEADYBIT_EXTENSION_AGENT_REGISTRATION_INITIAL_DELAY` | The initial delay after startup before reporting extensions to the agent.                                                                            | no       | 25s     |

## Pre-requisites

### Permissions

The process requires access rights to interact with the Kubernetes API.

The cluster role for the agent requires "read"/"list" and "watch"  permissions for "pods" and "services" in the cluster.
