# AttackIQ Endpoint Agent in Kubernetes

![App: 3.11.29-2](https://img.shields.io/badge/App_Version-3.11.29--2-informational?style=flat-square)
![Chart: 0.5.3](https://img.shields.io/badge/Chart_Version-0.5.3-informational?style=flat-square)

This is a helm chart for provisioning an AttackIQ endpoint agent into a k8s cluster.

## Prerequisites

* Kubernetes cluster where you want to install the agent.
* System that has appropriate roles and permissions on the cluster. This is where we will install the helm chart.
* The appropriate versions of `helm` and `kubectl` for your environment on that system.
* A valid auth token and platform address for the agent.

## Deployment Requirements

* This chart is designed to be deployed in a namespace dedicated to the agent. This is to avoid conflicts with other resources in the cluster.
* AttackIQ strongly recommends to deploy the agent into a staging environment first to ensure that it is working as expected before deploying into a production environment.
* The agent must be deployed in a location where it can reach the AttackIQ platform, whether you are using the platform from the cloud or on-premises.

### Node Disk

The agent image is about 270 MB to download and about 0.8 GB unpacked. A node using containerd keeps both, about 1.1 GB. Each node that runs an agent pod needs that much free disk for the image, plus room for scenario downloads and logs; plan for at least 3 GB free.

### Image Version

Each chart version deploys the image named by its `appVersion` (chart `0.5.3` deploys `3.11.29-2`). Install or upgrade the chart to change the image; do not set `image.tag` to a different version, because the chart and the image are released and tested together.

### Tool Versions

The chart was last tested with the tool versions below. Older versions are not tested; use them at your own risk.
While you may use the cluster of your choice when selecting a staging environment, we recommend using `minikube` for local testing.

* Kubernetes: `v1.35.1`
* `kubectl`: `v1.37.3`
* `helm`: `v4.3.3` (Helm 3 also works with the commands below)
* `minikube`: `v1.38.1` (staging/local only)

### Agent Version

Current Kubernetes scenarios require agent `3.10.5` or later, which bundles Python 3.13 or later.
Charts before `0.5.0` deploy agents that are too old for them: chart `0.4.0` deploys agent `3.8.21` (Python 3.11), and the `0.4.x-beta` prereleases deploy agent `3.9.60` or earlier.
These charts stay in the repository so that existing installations can be upgraded; do not use them for new installations.
See [Upgrading and Checking the Agent Version](#upgrading-and-checking-the-agent-version).

## Repo

`helm repo add attackiq https://helm-charts.attackiq.net/`

To refresh the repo (get new helm charts):

`helm repo update`

To see which version of the chart the repo offers:

`helm search repo attackiq/aiq-agent-k8s`

## Configure

First create a new namespace if you don't already have it.

`kubectl create namespace aiq-agent-k8s`

Next you will need to supply an agent configuration file. Here is an example template.

```
global:
  auth-token: <AUTH_TOKEN>
  platform-address: <PLATFORM_ADDRESS>
  platform-port: 443
  use-https: true
  verify-ssl: true
  update-policy: disabled
0:
  guid: <YOUR_GUID>
```

* AUTH_TOKEN will be your agent authorization token obtained from the platform.
* PLATFORM_ADDRESS will be the location of your AttackIQ server. For SaaS (cloud), use firedrill.attackiq.com.
* YOUR_GUID is a unique identifier specific to your config. You may pick whatever value you want as long as it is random and not shared by any other agent.

Fill the above file out and save it somewhere safe. It must be named `config.yml` for the following step.

This example will assume that you saved the file to your current working directory.

Issue the following command:

`kubectl create configmap agent-config --from-file=config.yml -n aiq-agent-k8s`

You are now ready to install the helm chart.

## Install

```
helm upgrade --install aiq-agent-k8s attackiq/aiq-agent-k8s \
  --version 0.5.3 \
  --namespace aiq-agent-k8s \
  --wait --timeout 10m
```

`helm upgrade --install` installs the chart when it is not present and upgrades an existing release otherwise, so the same command works for a new install and for an update.

When this command finishes, you should have a pod named `aiq-agent-k8s-0` running the agent. Check the logs on the pod for any errors or agent messages.

The agent image is several gigabytes uncompressed, so the first pull can take a while. If the command times out, check the status with
`kubectl get pods -n aiq-agent-k8s` and `kubectl describe pod <pod_name> -n aiq-agent-k8s` to see the specific status of the pod.

### Choosing the Image OS

Images are published for Ubuntu (default) and Oracle Linux. To use the Oracle Linux image, add `--set image.os=oracle` to the install command.

### Installing on OpenShift

The agent runs as UID 1000. The default OpenShift SCC, `restricted-v2`, does not allow a fixed UID, so without this option the pod is never created. On OpenShift, add this to the install (and upgrade) command:

`--set openshift.enabled=true`

This creates one RoleBinding in the agent namespace that lets the agent's service account use the built-in `nonroot-v2` SCC. `nonroot-v2` still requires a non-root user, drops all capabilities and blocks privilege escalation. Nothing is granted outside the agent namespace.

If you already granted an SCC yourself (for example with `oc adm policy add-scc-to-user nonroot-v2 -z default -n aiq-agent-k8s`), that grant keeps working. You can keep it or switch to the option and remove it.

### Setting Replica Count
If you wish to have more than one agent, make sure you have the following:
* In your configuration map for the agent, make sure to assign a GUID to the agent slot. These are numbered starting from 0. If you do not assign one, the pod will be provisioned with a random GUID.
* When you install the chart per the above, add the argument `--set replicaCount=N`, where N is the number of agents that you want. The default is 1 unless this value is overridden.

### Setting GUID

Pre-populating the GUID in the agent configmap is recommended, but not required. If you do not pre-populate the GUID, the 
agent will generate a random GUID for itself. This means that if the chart is re-provisioned, such as in an update, the
GUID will change and the agent will be treated as a new install by the platform. This can have undesirable effects on
reporting, which is why we are recommending (but not enforcing) that you pre-populate the GUID.

## Upgrading and Checking the Agent Version

To see which agent version a running pod has:

```
kubectl exec -n aiq-agent-k8s aiq-agent-k8s-0 -- /home/aiq-svc/.attackiq/agent/ai_exec_server version
```

The first field of the output is the agent version, for example `3.11.29-REL`, and the last is the bundled Python version.

To upgrade an existing installation, including one installed from chart `0.4.0`, refresh the repo and run the install command above:

```
helm repo update
helm upgrade --install aiq-agent-k8s attackiq/aiq-agent-k8s \
  --version 0.5.3 \
  --namespace aiq-agent-k8s \
  --wait --timeout 10m
```

The agent configmap is kept across upgrades. If the GUID is set in the configmap (see [Setting GUID](#setting-guid)), the upgraded agent keeps its identity on the platform.
Check the version again after the upgrade.

## Uninstall

`helm uninstall --debug aiq-agent-k8s -n aiq-agent-k8s`

This will remove the chart and all chart-managed resources. The agent config file will remain behind unless you remove it yourself.

If you want to delete the agent configuration, use this command:

`kubectl delete configmap agent-config -n aiq-agent-k8s`

## Troubleshooting

### Config

If you get an error when trying to start the deployment that looks like this:

```
Warning  FailedMount  22s (x7 over 53s)  kubelet MountVolume.SetUp failed for volume "config-volume" : configmap "agent-config" not found 
```

It means that you have not added the agent config (see above). Double check your setup:

`kubectl get configmap agent-config -n aiq-agent-k8s`

Should return something like the following:

```
NAME           DATA   AGE
agent-config   1      23s
```

You can directly examine the config map contents with the following:

`kubectl get configmap agent-config -n aiq-agent-k8s -o yaml`

### Agent

Agent logs may be viewed by running the following command. Any connection or communications errors the agent encounters will be logged here.

`kubectl logs aiq-agent-k8s-0 -n aiq-agent-k8s`

If you have provisioned more than one agent, replace the `0` with the appropriate number.

### Cluster

* If the deployment is in an unrecoverable state such as `ImagePullBackoff`, you may delete the deployment with helm (see Uninstall),
fix the issue, and reinstall it.
* If the initial image pull seems to be taking a long time, describe the pod to see if there are any errors. Otherwise, you may have a slow network connection.
* The agent image needs about 1.1 GB of node disk (images before `3.11.29-2` needed 3.4 to 5.2 GB). On nodes with little free disk, such as a single-node OpenShift Local or minikube VM, the node can report `DiskPressure` and evict the pod. Check with `kubectl describe node`, and give the node more disk or free some up.
* On OpenShift, if `kubectl describe statefulset aiq-agent-k8s -n aiq-agent-k8s` shows `unable to validate against any security context constraint`, install with `--set openshift.enabled=true` (see Installing on OpenShift).
