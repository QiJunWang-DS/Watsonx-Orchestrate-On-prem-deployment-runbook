# Watsonx-Orchestrate-On-prem-deployment-runbook
Watsonx Orchestrate On prem deployment runbook based on Techzone Openshift environment practice



## Document Information
- **Purpose**: Step-by-step installation guide for WatsonX Orchestrate on OpenShift
- **Target Platform**: Red Hat OpenShift Container Platform
- **CPD Version**: 5.3.1
- **Last Updated**: 2026-03-12

---

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [System Preparation](#system-preparation)
3. [CPD CLI Installation](#cpd-cli-installation)
4. [Environment Setup](#environment-setup)
5. [Cluster Components Installation](#cluster-components-installation)
6. [Knative Eventing Setup](#knative-eventing-setup)
7. [Project and Namespace Creation](#project-and-namespace-creation)
8. [Storage Configuration](#storage-configuration)
9. [Operator Installation](#operator-installation)
10. [CPD Platform Installation](#cpd-platform-installation)
11. [WatsonX Orchestrate Installation](#watsonx-orchestrate-installation)
12. [Post-Installation Configuration](#post-installation-configuration)
13. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Required Access
- Root or sudo access to the helper node
- OpenShift cluster admin credentials
- IBM Entitlement Key for container registry access

### Required Software
- RHEL/CentOS/Rocky Linux 9
- OpenShift CLI (oc)
- Podman or Docker
- CPD CLI 14.3.1

### Storage Requirements
- Block storage class (e.g., `ocs-storagecluster-ceph-rbd`)
- File storage class
- OpenShift Data Foundation (ODF) with NooBaa

---

## System Preparation

### Step 1: Fix Disk Space Issues

**Issue**: Unpartitioned disk space (260GB unused)

```bash
# Install required tools
sudo yum install -y cloud-utils-growpart

# Extend the physical partition
sudo growpart /dev/vda 3

# Resize the physical volume
sudo pvresize /dev/vda3

# Extend the logical volume (use all available space)
sudo lvextend -l +100%FREE /dev/sysvg/lv_root

# Resize the filesystem (XFS)
sudo xfs_growfs /

# OR for ext4 filesystems
# sudo resize2fs /dev/sysvg/lv_root

# Verify the new size
df -h /
```

**Expected Output**: Disk space should show increased capacity

---

### Step 2: Enable User Namespaces

**Issue**: Container runtime requires user namespaces

```bash
# Enable user namespaces
sudo sysctl -w user.max_user_namespaces=15000

# Make persistent across reboots
echo "user.max_user_namespaces=15000" | sudo tee -a /etc/sysctl.conf

# Verify setting
cat /proc/sys/user/max_user_namespaces
```

**Expected Output**: `15000`

---

### Step 3: Install Podman

```bash
# Install Podman
sudo yum install -y podman

# Verify installation
podman --version
```

**Expected Output**: Podman version information

---

## CPD CLI Installation

### Step 1: Download CPD CLI

```bash
# Download CPD CLI
cd ~
wget https://github.com/IBM/cpd-cli/releases/download/v14.3.1/cpd-cli-linux-EE-14.3.1.tgz

# Extract the archive
tar xvf cpd-cli-linux-EE-14.3.1.tgz
```

---

### Step 2: Configure PATH

```bash
# Add CPD CLI to PATH
vi ~/.bashrc

# Add this line:
export PATH=/home/itzuser/cpd-cli-linux-EE-14.3.1-2986:$PATH

# Reload bashrc
source ~/.bashrc

# Verify installation
cpd-cli manage restart-container
```

**Expected Output**: Container management commands should work

---

### Step 3: Install OpenShift CLI

```bash
# Transfer oc client to helper node (from local machine)
scp -P 10022 openshift-client-linux-amd64-rhel9-4.18.34.tar.gz itzuser@api.itz-t1idi0.tzaas.techzone.ibm.com:/home/itzuser/

# Extract and install
tar xvf openshift-client-linux-amd64-rhel9-4.18.34.tar.gz
sudo mv oc kubectl /usr/local/bin/

# Verify installation
oc version
```

---

## Environment Setup

### Step 1: Create Environment Variables File

```bash
# Create cpd_vars.sh
vi ~/cpd_vars.sh
```

Add the following content (adjust values for your environment):

[itzuser@itz-t1idi0-helper-1 ~]$ cat cpd_vars.sh 

```
#===============================================================================
# IBM Software Hub installation variables
#===============================================================================

# ------------------------------------------------------------------------------
# Client workstation 
# ------------------------------------------------------------------------------
# Set the following variables if you want to override the default behavior of the IBM Software Hub CLI.
#
# To export these variables, you must uncomment each command in this section.

# export CPD_CLI_MANAGE_WORKSPACE=<enter a fully qualified directory>
# export OLM_UTILS_LAUNCH_ARGS=<enter launch arguments>


# ------------------------------------------------------------------------------
# Cluster
# ------------------------------------------------------------------------------

export OCP_URL=https://api.itz-t1idi0.tzaas.techzone.ibm.com:6443
export OPENSHIFT_TYPE=self-managed
export IMAGE_ARCH=amd64
export OCP_USERNAME=kubeadmin
export OCP_PASSWORD=<>
# export OCP_TOKEN=<enter your token>
export SERVER_ARGUMENTS="--server=${OCP_URL}"
export LOGIN_ARGUMENTS="--username=${OCP_USERNAME} --password=${OCP_PASSWORD}"
# export LOGIN_ARGUMENTS="--token=${OCP_TOKEN}"
export CPDM_OC_LOGIN="cpd-cli manage login-to-ocp ${SERVER_ARGUMENTS} ${LOGIN_ARGUMENTS}"
export OC_LOGIN="oc login ${SERVER_ARGUMENTS} ${LOGIN_ARGUMENTS}"


# ------------------------------------------------------------------------------
# Proxy server
# ------------------------------------------------------------------------------

# export PROXY_HOST=<enter your proxy server hostname>
# export PROXY_PORT=<enter your proxy server port number>
# export PROXY_USER=<enter your proxy server username>
# export PROXY_PASSWORD=<enter your proxy server password>
# export NO_PROXY_LIST=<a comma-separated list of domain names>


# ------------------------------------------------------------------------------
# Projects
# ------------------------------------------------------------------------------

export PROJECT_LICENSE_SERVICE=ibm-licensing
export PROJECT_SCHEDULING_SERVICE=ibm-cpd-scheduler
#export PROJECT_IBM_EVENTS=<enter your IBM Events Operator project>
export PROJECT_PRIVILEGED_MONITORING_SERVICE="ibm-cpd-privileged"
export PROJECT_CPD_INST_OPERATORS=ibm-cpd-operators
export PROJECT_CPD_INST_OPERANDS=ibm-cpd-operands
# export PROJECT_CPD_INSTANCE_TETHERED=<enter your tethered project>
# export PROJECT_CPD_INSTANCE_TETHERED_LIST=<a comma-separated list of tethered projects>



# ------------------------------------------------------------------------------
# Storage
# ------------------------------------------------------------------------------

export STG_CLASS_BLOCK=ocs-storagecluster-ceph-rbd
export STG_CLASS_FILE=nfs
#export STG_CLASS_FILE=ocs-storagecluster-cephfs

# ------------------------------------------------------------------------------
# IBM Entitled Registry
# ------------------------------------------------------------------------------

export IBM_ENTITLEMENT_KEY=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJJQk0gTWFya2V0cGxhY2UiLCJpYXQiOjE3NDg0NDY1MTAsImp0aSI6IjdhYTdmZGM0Mjk2MDRiMzhiNWU0NTcwZDk4YzdiODk2In0.PQlrHO5nZbfpHXZevlt15nfYYCSHikN9WCRN9r6bvYw


# ------------------------------------------------------------------------------
# Private container registry
# ------------------------------------------------------------------------------
# Set the following variables if you mirror images to a private container registry.
#
# To export these variables, you must uncomment each command in this section.

# export PRIVATE_REGISTRY_LOCATION=<enter the location of your private container registry>
# export PRIVATE_REGISTRY_PUSH_USER=<enter the username of a user that can push to the registry>
# export PRIVATE_REGISTRY_PUSH_PASSWORD=<enter the password of the user that can push to the registry>
# export PRIVATE_REGISTRY_PULL_USER=<enter the username of a user that can pull from the registry>
# export PRIVATE_REGISTRY_PULL_PASSWORD=<enter the password of the user that can pull from the registry>


# ------------------------------------------------------------------------------
# Image pull configuration
# ------------------------------------------------------------------------------

export IMAGE_PULL_SECRET=image-pull-secret
export IMAGE_PULL_CREDENTIALS=$(echo -n "cp:$IBM_ENTITLEMENT_KEY" | base64 -w 0)
#export IMAGE_PULL_CREDENTIALS=$(echo -n "$PRIVATE_REGISTRY_PULL_USER:$PRIVATE_REGISTRY_PULL_PASSWORD" | base64 -w 0)
export IMAGE_PULL_PREFIX=icr.io
# export IMAGE_PULL_PREFIX=${PRIVATE_REGISTRY_LOCATION}


# ------------------------------------------------------------------------------
# IBM Software Hub version
# ------------------------------------------------------------------------------

export VERSION=5.3.1
export OLM_UTILS_IMAGE=icr.io/cpopen/cpd/olm-utils-v4:${VERSION}


# ------------------------------------------------------------------------------
# Components
# ------------------------------------------------------------------------------

export COMPONENTS=ibm-licensing,cpfs,cpd_platform,watsonx_orchestrate
# export COMPONENTS_TO_SKIP=<component-ID-1>,<component-ID-2>
# export IMAGE_GROUPS=<image-group-1>,<image-group-2>

```


[itzuser@itz-t1idi0-helper-1 ~]$ 


---

### Step 2: Load Environment Variables

```bash
# Source the variables
source ~/cpd_vars.sh

# Test OpenShift login
${OC_LOGIN}

# Verify cluster access
oc get nodes
```

**Expected Output**: List of cluster nodes

---

## Cluster Components Installation

### Step 1: Add IBM Entitlement Key to Global Pull Secret

```bash
# Login with CPD management credentials
${CPDM_OC_LOGIN}

# Verify cluster access
cpd-cli manage oc get nodes

# Add entitlement key to global pull secret
cpd-cli manage add-icr-cred-to-global-pull-secret \
--entitled_registry_key=${IBM_ENTITLEMENT_KEY}
```

**Expected Output**: Global pull secret updated successfully

---

### Step 2: Create Required Projects

```bash
# Login to OpenShift
${OC_LOGIN}

# Create licensing service project
oc new-project ${PROJECT_LICENSE_SERVICE}

# Create scheduling service project
oc new-project ${PROJECT_SCHEDULING_SERVICE}
```

**Expected Output**: Projects created successfully

---

### Step 3: Apply Cluster Components

```bash
# Apply cluster components
cpd-cli manage apply-cluster-components \
--release=${VERSION} \
--license_acceptance=true \
--licensing_ns=${PROJECT_LICENSE_SERVICE}
```

**Expected Output**: Cluster components applied successfully

**Verification**:
```bash
oc get pods -n ${PROJECT_LICENSE_SERVICE}
oc get pods -n ${PROJECT_SCHEDULING_SERVICE}
```

---

## Knative Eventing Setup

### Step 1: Create Knative Events Project

```bash
# Create project for Knative events
oc new-project ibm-knative-events
```

---

### Step 2: Deploy Knative Eventing (Initial)

```bash
# Login with CPD management credentials
${CPDM_OC_LOGIN}

# Deploy Knative Eventing
cpd-cli manage deploy-knative-eventing \
--release=${VERSION} \
--block_storage_class=${STG_CLASS_BLOCK}
```

**Note**: This may fail initially due to missing IBM Events Operator. Continue with next steps.

---

### Step 3: Download and Deploy IBM Events Operator

```bash
# Download IBM Events Operator case files
cpd-cli manage case-download \
--release=${VERSION} \
--components=ibm_events_operator

# Login to OpenShift
${OC_LOGIN}

# Deploy IBM Events Operator (cluster-scoped)
cpd-cli manage deploy-events-operator \
--release=${VERSION} \
--cluster_resources=true
```

**Expected Output**: CRDs file generated at `/home/itzuser/cpd-cli-workspace/olm-utils-workspace/work/ibm-events-operator-crds.yaml`

---

### Step 4: Apply IBM Events Operator CRDs

```bash
# Apply the CRDs
oc apply \
-f cpd-cli-workspace/olm-utils-workspace/work/ibm-events-operator-crds.yaml \
--server-side \
--force-conflicts
```

**Expected Output**: Multiple CRDs created (kafkas, kafkaconnects, kafkatopics, etc.)

---

### Step 5: Complete Knative Eventing Deployment

```bash
# Login with CPD management credentials
${CPDM_OC_LOGIN}

# Deploy Knative Eventing (complete)
cpd-cli manage deploy-knative-eventing \
--release=${VERSION} \
--block_storage_class=${STG_CLASS_BLOCK}
```

**Expected Output**: 
- Knative Kafka broker secret created
- Knative Kafka Operator installed
- Knative Eventing installation complete

**Verification**:
```bash
oc get pods -n knative-eventing
oc get pods -n openshift-serverless
```

---

## Project and Namespace Creation

### Step 1: Create CPD Operator and Operand Projects

```bash
# Create operators project
oc new-project ${PROJECT_CPD_INST_OPERATORS}

# Create operands project
oc new-project ${PROJECT_CPD_INST_OPERANDS}
```

**Expected Output**: Projects created successfully

---

### Step 2: Download Component Case Files

```bash
# Download case files with cluster resources
cpd-cli manage case-download \
--components=${COMPONENTS} \
--release=${VERSION} \
--operator_ns=${PROJECT_CPD_INST_OPERATORS} \
--cluster_resources=true

# Download case files without cluster resources
cpd-cli manage case-download \
--components=${COMPONENTS} \
--release=${VERSION}
```

**Expected Output**: Case files downloaded to workspace

---

### Step 3: Apply Cluster-Scoped Resources

```bash
# Navigate to work directory
cd cpd-cli-workspace/olm-utils-workspace/work

# Apply cluster-scoped resources
oc apply -f cluster_scoped_resources.yaml \
--server-side \
--force-conflicts
```

**Expected Output**: Cluster-scoped resources applied

---

### Step 4: Authorize Instance Topology

```bash
# Authorize instance topology
cpd-cli manage authorize-instance-topology \
--cpd_operator_ns=${PROJECT_CPD_INST_OPERATORS} \
--cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS}
```

**Expected Output**: Role bindings created/updated successfully

---

## Storage Configuration

### Step 1: Verify NooBaa Secrets

```bash
# List secrets in OpenShift Storage namespace
oc get secrets --namespace=openshift-storage | grep noobaa
```

**Expected Output**: List of NooBaa secrets including `noobaa-admin` and `noobaa-s3-serving-cert`

---

### Step 2: Setup MCG for Watson Assistant

```bash
# Setup Multi-Cloud Gateway for Watson Assistant
cpd-cli manage setup-mcg \
--components=watson_assistant \
--cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS} \
--noobaa_account_secret=${NOOBAA_ACCOUNT_CREDENTIALS_SECRET} \
--noobaa_cert_secret=${NOOBAA_ACCOUNT_CERTIFICATE_SECRET}
```

**Expected Output**: 
- `noobaa-account-watson-assistant` secret created
- `noobaa-cert-watson-assistant` secret created
- `noobaa-uri-watson-assistant` secret created

---

### Step 3: Setup MCG for WatsonX Orchestrate

```bash
# Setup Multi-Cloud Gateway for WatsonX Orchestrate
cpd-cli manage setup-mcg \
--components=watsonx_orchestrate \
--cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS} \
--noobaa_account_secret=${NOOBAA_ACCOUNT_CREDENTIALS_SECRET} \
--noobaa_cert_secret=${NOOBAA_ACCOUNT_CERTIFICATE_SECRET}
```

**Expected Output**: 
- `noobaa-account-watsonx-orchestrate` secret created
- `noobaa-cert-watsonx-orchestrate` secret created
- `noobaa-uri-watsonx-orchestrate` secret created

---

### Step 4: Verify MCG Secrets

```bash
# Verify secrets were created
oc get secrets --namespace=${PROJECT_CPD_INST_OPERANDS} | grep noobaa
```

**Expected Output**: All NooBaa secrets for both components listed

---

## Operator Installation

### Step 1: Deploy IBM Events Operator (Instance-Scoped)

```bash
# Deploy IBM Events Operator for CPD instance
cpd-cli manage deploy-events-operator \
--release=${VERSION} \
--events_operator_ns=${PROJECT_CPD_INST_OPERATORS} \
--events_operand_ns=${PROJECT_CPD_INST_OPERANDS}
```

**Expected Output**: IBM Events Operator installed successfully in operators project

**Verification**:
```bash
oc get pods -n ${PROJECT_CPD_INST_OPERATORS} | grep events
```

---

### Step 2: Create Docker Proxy Secret

```bash
# Create secret for WatsonX Orchestrate docker proxy
oc create secret generic wo-wxo-docker-proxy-env-secret \
-n ${PROJECT_CPD_INST_OPERANDS} \
--from-literal=IBM_CONTAINER_REGISTRY_API_KEY="$IBM_ENTITLEMENT_KEY" \
--dry-run=client -o yaml | oc apply -f -
```

**Expected Output**: Secret created

---

### Step 3: Label Docker Proxy Secret

```bash
# Add label to secret
oc label secret wo-wxo-docker-proxy-env-secret \
-n $PROJECT_CPD_INST_OPERANDS \
app.kubernetes.io/component=components-services \
--overwrite
```

**Expected Output**: Secret labeled

---

### Step 4: Create Docker Config File

```bash
# Create docker config JSON
cat <<EOF > dockerconfig.json 
{
  "auths": {
    "cp.icr.io": {
      "auth": "${IMAGE_PULL_CREDENTIALS}"
    },
    "icr.io":{
      "auth": "${IMAGE_PULL_CREDENTIALS}"
    }
  }
}
EOF
```

---

### Step 5: Create Image Pull Secrets

```bash
# Create image pull secret in operators namespace
oc create secret docker-registry ${IMAGE_PULL_SECRET} \
--from-file ".dockerconfigjson=dockerconfig.json" \
--namespace=${PROJECT_CPD_INST_OPERATORS}

# Create image pull secret in operands namespace
oc create secret docker-registry ${IMAGE_PULL_SECRET} \
--from-file ".dockerconfigjson=dockerconfig.json" \
--namespace=${PROJECT_CPD_INST_OPERANDS}
```

**Expected Output**: Secrets created in both namespaces

**Verification**:
```bash
oc get secret ${IMAGE_PULL_SECRET} -n ${PROJECT_CPD_INST_OPERATORS}
oc get secret ${IMAGE_PULL_SECRET} -n ${PROJECT_CPD_INST_OPERANDS}
```

---

## CPD Platform Installation

### Step 1: Install CPD Platform

```bash
# Install CPD Platform components
cpd-cli manage install-components \
--license_acceptance=true \
--components=cpd_platform \
--release=${VERSION} \
--operator_ns=${PROJECT_CPD_INST_OPERATORS} \
--instance_ns=${PROJECT_CPD_INST_OPERANDS} \
--block_storage_class=${STG_CLASS_BLOCK} \
--file_storage_class=${STG_CLASS_FILE} \
--image_pull_prefix=${IMAGE_PULL_PREFIX} \
--image_pull_secret=${IMAGE_PULL_SECRET} \
--run_storage_tests=true
```

**Expected Output**: 
- CPD management server created
- Components installed: cpfs, ibm_usage_metering, cpd_platform, zen
- Patcher roles and role bindings created

**Duration**: Approximately 60 minutes

**Verification**:
```bash
# Check operator pods
oc get pods -n ${PROJECT_CPD_INST_OPERATORS}

# Check operand pods
oc get pods -n ${PROJECT_CPD_INST_OPERANDS}

# Check CPD management server
oc get deployment cpd-mgmt-server -n ${PROJECT_CPD_INST_OPERANDS}
```

---

### Step 2: Install CPD Config Admission Controller

```bash
# Install CPD config admission controller
cpd-cli manage install-cpd-config-ac \
--cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS}
```

**Expected Output**: CPD config admission controller webhook deployed

**Verification**:
```bash
oc get deployment -n ${PROJECT_CPD_INST_OPERANDS} | grep cpd-config-ac
```

---

### Step 3: Enable CPD Config Admission Controller

```bash
# Enable CPD config admission controller
cpd-cli manage enable-cpd-config-ac \
--cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS}
```

**Expected Output**: Admission controller enabled

---

### Step 4: Apply Entitlement

```bash
# Set license name
export LICENSE_NAME=watsonx-orchestrate

# Apply entitlement (non-production)
cpd-cli manage apply-entitlement \
--cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS} \
--entitlement=${LICENSE_NAME} \
--production=false
```

**Expected Output**: 
- IBMLicensingDefinition created
- Entitlement applied successfully

**Verification**:
```bash
oc get ibmlicensingdefinition -n ${PROJECT_CPD_INST_OPERANDS}
```

---

## WatsonX Orchestrate Installation

### Step 1: Create Installation Options File

```bash
# Create install-options.yml
cat > ~/cpd-cli-workspace/install-options.yml <<'EOF'
################################################################################
# Installation parameter file for WatsonX Orchestrate
################################################################################

---
# ............................................................................
# watsonx Orchestrate parameters
# ............................................................................
non_olm:
  watsonxOrchestrate:
    installMode: "agentic_assistant"
    watsonxAI:
      watsonxaiifm: false
      syomModels: []
      ootbModels: []

---
# ............................................................................
# watsonx Assistant parameters
# ............................................................................
non_olm:
#  watsonAssistant:
#    # Add any custom parameters here if needed
EOF
```

---

### Step 2: Copy Installation Options to Container

```bash
# Copy file to workspace
cp ~/cpd-cli-workspace/install-options.yml ~/cpd-cli-workspace/olm-utils-workspace/work/

# Set proper permissions
chmod 644 ~/cpd-cli-workspace/olm-utils-workspace/work/install-options.yml

# Verify file is accessible in container
podman exec -it olm-utils-play-v4 ls /tmp/work
```

**Expected Output**: install-options.yml should be listed

---

### Step 3: Install WatsonX Orchestrate Components

```bash
# Install WatsonX Orchestrate and Watson Assistant
cpd-cli manage install-components \
--license_acceptance=true \
--components=${COMPONENTS} \
--release=${VERSION} \
--operator_ns=${PROJECT_CPD_INST_OPERATORS} \
--instance_ns=${PROJECT_CPD_INST_OPERANDS} \
--block_storage_class=${STG_CLASS_BLOCK} \
--file_storage_class=${STG_CLASS_FILE} \
--image_pull_prefix=${IMAGE_PULL_PREFIX} \
--image_pull_secret=${IMAGE_PULL_SECRET} \
--param-file=/tmp/work/install-options.yml
```

**Expected Output**: 
- Components installed successfully
- Patcher roles created for all components

**Duration**: Approximately 90-120 minutes

**Verification**:
```bash
# Check operator pods
oc get pods -n ${PROJECT_CPD_INST_OPERATORS}

# Check operand pods
oc get pods -n ${PROJECT_CPD_INST_OPERANDS}

# Check WatsonX Orchestrate custom resources
oc get watsonxorchestrate -n ${PROJECT_CPD_INST_OPERANDS}

# Check Watson Assistant custom resources
oc get watsonassistant -n ${PROJECT_CPD_INST_OPERANDS}
```

---



## TensorFlow Pod Failing - Troubleshooting Guide

### Issue Description
TensorFlow (tf) pods are failing to start or experiencing startup probe failures in Watson Assistant deployments. Additionally, NooBaa S3 storage may experience connection errors and upload failures.

### Symptoms
- TensorFlow pods stuck in CrashLoopBackOff or failing startup probes
- NooBaa endpoint logs showing errors like:
  ```
  Error: aborted
  at abortIncoming (node:_http_server:838:17)
  at socketOnClose (node:_http_server:832:3)
  code: 'ECONNRESET'
  ```
- S3 upload failures with `InternalError` messages:
  ```
  <Error><Code>InternalError</Code><Message>We encountered an internal error. Please try again.</Message>
  ```
- Object upload aborted errors in NooBaa logs

### Root Cause
The issue is typically caused by:
1. Insufficient memory resources allocated to NooBaa components (OCS storage), leading to connection resets and upload failures
2. TensorFlow serving adapter startup probe timing out before the pod is ready
3. NooBaa endpoint pods running out of memory during large object uploads

### Solution

#### Prerequisites
- OpenShift CLI (`oc`) access with cluster-admin privileges
- Identify your Watson Assistant operand namespace (e.g., `cpd-instance-1`, `wo-wa`, etc.)
- **Important:** Switch to your operand namespace before running commands:
  ```bash
  # Find your Watson Assistant namespace
  oc get wa -A
  
  # Set the namespace (replace with your actual namespace)
  export OPERAND_NAMESPACE=<your-namespace>
  oc project $OPERAND_NAMESPACE
  ```

#### Step 1: Backup Current Configuration

Before making any changes, backup the current OCS storage cluster and backing store configurations:

```bash
# Backup ocs-storageclusters
oc get -n openshift-storage storageclusters.ocs.openshift.io ocs-external-storagecluster -oyaml > ocs-external-storagecluster.bkp.yaml

# Backup backingstore
oc get -n openshift-storage backingstore noobaa-default-backing-store -oyaml > noobaa-default-backing-store.bkp.yaml
```

#### Step 2: Patch OCS Storage Cluster and Backing Store

Increase memory resources for NooBaa components to prevent resource contention:

```bash
# Patch the ocs-storageclusters
oc patch -n openshift-storage storageclusters.ocs.openshift.io ocs-external-storagecluster --type merge --patch '{"spec": {"resources": {"noobaa-core": {"limits": {"memory": "10Gi"},"requests": {"memory": "10Gi"}},"noobaa-db": {"limits": {"memory": "10Gi"},"requests": {"memory": "10Gi"}},"noobaa-endpoint": {"limits": {"memory": "10Gi"},"requests": {"memory": "10Gi"}}}}}'

# Patch the backingstore
oc patch -n openshift-storage backingstore noobaa-default-backing-store --type=merge --patch='{"spec":{"pvPool":{"numVolumes": 3, "resources":{"limits":{"memory": "10Gi"}}}}}'
```

#### Step 3: Apply Temporary Patch for CLU

Apply the temporary patch to fix the TensorFlow startup probe timing. **Note:** Replace `wo-wa` with your actual WatsonAssistantClu instance name.

```bash
# First, get your WatsonAssistantClu name
oc get wa -n $OPERAND_NAMESPACE

# Apply the patch (replace wo-wa with your instance name)
cat <<EOF | oc apply -n $OPERAND_NAMESPACE -f -
apiVersion: assistant.watson.ibm.com/v1
kind: TemporaryPatch
metadata:
  name: wa-tf-probe-fix
spec:
  apiVersion: assistant.watson.ibm.com/v1
  kind: WatsonAssistantClu
  name: wo-wa
  patchType: patchStrategicMerge
  patch:
    tf:
      deployment:
        spec:
          template:
            spec:
              containers:
              - name: tensorflow-serving-adapter
                startupProbe:
                  periodSeconds: 30
EOF
```

#### Step 4: Recreate TensorFlow Deployment

Delete the existing TensorFlow deployment to force recreation with the new configuration:

```bash
# Find the tf deployment in your operand namespace
oc get deployment -n $OPERAND_NAMESPACE | grep tf

# Delete the tf deployment (it will be automatically recreated)
oc delete deployment tf -n $OPERAND_NAMESPACE
```

The deployment will be automatically recreated by the Watson Assistant operator with the updated configuration.

#### Step 5: Verify the Fix

Monitor the TensorFlow pod status:

```bash
# Watch pod status
oc get pods -n $OPERAND_NAMESPACE -w | grep tf

# Check pod logs
oc logs -n $OPERAND_NAMESPACE -l app=tf --tail=100 -f

# Verify startup probe configuration
oc get deployment tf -n $OPERAND_NAMESPACE -o yaml | grep -A 10 startupProbe

# Verify the TemporaryPatch was applied
oc get temporarypatch -n $OPERAND_NAMESPACE
```

The TensorFlow pod should now start successfully with the increased startup probe period and sufficient NooBaa resources.









## Post-Installation Configuration

### Step 1: Get CPD Console URL

```bash
# Get the CPD route
oc get route cpd -n ${PROJECT_CPD_INST_OPERANDS} -o jsonpath='{.spec.host}'
```

**Expected Output**: CPD console URL (e.g., `cpd-ibm-cpd-operands.apps.cluster.domain.com`)

---

### Step 2: Get Admin Credentials

```bash
# Get admin username
oc get secret admin-user-details -n ${PROJECT_CPD_INST_OPERANDS} -o jsonpath='{.data.username}' | base64 -d

# Get admin password
oc get secret admin-user-details -n ${PROJECT_CPD_INST_OPERANDS} -o jsonpath='{.data.password}' | base64 -d
```

---

### Step 3: Verify Installation Status

```bash
# Check overall status
cpd-cli manage get-cr-status \
--cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS}

# Check specific component status
oc get watsonxorchestrate -n ${PROJECT_CPD_INST_OPERANDS} -o yaml
oc get watsonassistant -n ${PROJECT_CPD_INST_OPERANDS} -o yaml
```

**Expected Output**: All components should show `Completed` or `Ready` status

---

## Troubleshooting

### Issue 1: RabbitMQ API Error

**Symptom**: 
```
failed to get restmapping: unable to retrieve the complete list of server APIs: 
rabbitmq.opencontent.ibm.com/v1: no matches for rabbitmq.opencontent.ibm.com/v1
```

**Solution**: Enable master node scheduling

```bash
# Patch scheduler configuration
oc patch schedulers.config.openshift.io cluster \
--type='json' \
-p='[{"op": "replace", "path": "/spec/mastersSchedulable", "value": true}]'
```

---

### Issue 2: Connection Reset During Installation

**Symptom**: SSH connection drops during long-running operations

**Solution**: Use screen or tmux for long-running commands

```bash
# Install screen
sudo yum install -y screen

# Start a screen session
screen -S cpd-install

# Run your command
cpd-cli manage install-components ...

# Detach from screen: Ctrl+A, then D
# Reattach to screen: screen -r cpd-install
```

---

### Issue 3: Pod Not Starting

**Symptom**: Pods stuck in Pending or CrashLoopBackOff

**Troubleshooting Steps**:

```bash
# Check pod status
oc get pods -n ${PROJECT_CPD_INST_OPERANDS}

# Describe pod for events
oc describe pod <pod-name> -n ${PROJECT_CPD_INST_OPERANDS}

# Check pod logs
oc logs <pod-name> -n ${PROJECT_CPD_INST_OPERANDS}

# Check storage provisioning
oc get pvc -n ${PROJECT_CPD_INST_OPERANDS}

# Check node resources
oc describe nodes
```

---

### Issue 4: Storage Issues

**Symptom**: PVCs stuck in Pending state

**Troubleshooting Steps**:

```bash
# Check storage classes
oc get storageclass

# Check ODF health
oc get pods -n openshift-storage

# Check PVC events
oc describe pvc <pvc-name> -n ${PROJECT_CPD_INST_OPERANDS}

# Check Ceph cluster status
oc rsh -n openshift-storage $(oc get pods -n openshift-storage -l app=rook-ceph-tools -o name) ceph status
```

---

### Useful Commands

```bash
# Watch pod status
watch -n 5 'oc get pods -n ${PROJECT_CPD_INST_OPERANDS}'

# Get all resources in namespace
oc get all -n ${PROJECT_CPD_INST_OPERANDS}

# Check operator logs
oc logs -f deployment/<operator-name> -n ${PROJECT_CPD_INST_OPERATORS}

# Check CPD management server logs
oc logs -f deployment/cpd-mgmt-server -n ${PROJECT_CPD_INST_OPERANDS}

# Export logs for support
cpd-cli manage collect-logs \
--cpd_instance_ns=${PROJECT_CPD_INST_OPERANDS} \
--log_dir=/tmp/cpd-logs
```

---



## After WXO installation:


### 1. Apply hotfix.
### 2. Create an instance of WXO from software hub.
### 3. Register WatsonX Models FROM IBM cloud.


## Appendix

### A. Environment Variables Reference

| Variable | Description | Example |
|----------|-------------|---------|
| `VERSION` | CPD version | `5.3.1` |
| `PROJECT_CPD_INST_OPERATORS` | Operators namespace | `ibm-cpd-operators` |
| `PROJECT_CPD_INST_OPERANDS` | Operands namespace | `ibm-cpd-operands` |
| `STG_CLASS_BLOCK` | Block storage class | `ocs-storagecluster-ceph-rbd` |
| `STG_CLASS_FILE` | File storage class | `ocs-storagecluster-cephfs` |
| `COMPONENTS` | Components to install | `watsonx_orchestrate,watson_assistant` |

---

### B. Component Dependencies

```
WatsonX Orchestrate
├── CPD Platform
│   ├── Cloud Pak Foundational Services (cpfs)
│   ├── IBM Usage Metering
│   └── Zen
├── Watson Assistant
│   ├── IBM Events Operator
│   └── NooBaa (MCG)
├── Knative Eventing
│   ├── OpenShift Serverless
│   └── Knative Kafka
└── IBM Events Operator
```

---

### C. Port Requirements

| Service | Port | Protocol | Purpose |
|---------|------|----------|---------|
| OpenShift API | 6443 | TCP | Cluster API |
| CPD Console | 443 | HTTPS | Web UI |
| NooBaa S3 | 443 | HTTPS | Object storage |

---

### D. Resource Requirements

**Minimum Cluster Resources**:
- 3 master nodes (8 vCPU, 32GB RAM each)
- 3+ worker nodes (16 vCPU, 64GB RAM each)
- 500GB+ storage per worker node

**Component-Specific**:
- CPD Platform: ~50GB storage
- Watson Assistant: ~100GB storage
- WatsonX Orchestrate: ~150GB storage

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-03-12 | System | Initial creation based on installation logs |

---

## Support and References

- [IBM Cloud Pak for Data Documentation](https://www.ibm.com/docs/en/cloud-paks/cp-data)
- [WatsonX Orchestrate Documentation](https://www.ibm.com/docs/en/watsonx/watsonx-orchestrate)
- [OpenShift Documentation](https://docs.openshift.com/)
- IBM Support: https://www.ibm.com/mysupport

---

**End of Runbook**
