# WatsonX Orchestrate Deployment on OpenShift - Rafay Workflow Automation

This repository contains Rafay platform workflow automation files for deploying IBM WatsonX Orchestrate on Red Hat OpenShift Container Platform.

## Overview

The automation provides a complete, step-by-step deployment workflow that installs:
- IBM Cloud Pak for Data (CPD) Platform 5.3.1
- IBM WatsonX Orchestrate
- IBM Watson Assistant
- All required dependencies and services

## Architecture

The deployment is organized into 11 sequential workflow stages:

1. **System Preparation** - Prepare helper node and verify prerequisites
2. **CPD CLI Installation** - Install and configure CPD CLI tools
3. **Environment Setup** - Configure environment and verify OpenShift connectivity
4. **Cluster Components** - Install cluster-wide components and services
5. **Knative Eventing** - Deploy Knative Eventing and IBM Events Operator
6. **Project Creation** - Create CPD operator and operand projects
7. **Storage Configuration** - Configure NooBaa and Multi-Cloud Gateway
8. **Operator Installation** - Install IBM Events Operator for CPD instance
9. **CPD Platform Installation** - Install Cloud Pak for Data platform
10. **WatsonX Orchestrate Installation** - Install WatsonX Orchestrate and Watson Assistant
11. **Post-Installation** - Verify installation and retrieve access credentials

## Directory Structure

```
rafay-workflows/
├── workflows/              # Workflow definition files
│   ├── main-workflow.yaml
│   ├── system-preparation-workflow.yaml
│   ├── cpd-cli-installation-workflow.yaml
│   ├── environment-setup-workflow.yaml
│   ├── cluster-components-workflow.yaml
│   ├── knative-eventing-workflow.yaml
│   ├── project-creation-workflow.yaml
│   ├── storage-configuration-workflow.yaml
│   ├── operator-installation-workflow.yaml
│   ├── cpd-platform-installation-workflow.yaml
│   ├── watsonx-orchestrate-installation-workflow.yaml
│   └── post-installation-workflow.yaml
├── configs/                # Configuration files
│   ├── deployment-config.yaml
│   └── deployment-secrets.yaml
├── scripts/                # Helper scripts (optional)
├── docs/                   # Additional documentation
└── README.md              # This file
```

## Prerequisites

### Infrastructure Requirements

- **OpenShift Cluster**: Red Hat OpenShift Container Platform 4.12+
  - Minimum 3 master nodes (8 vCPU, 32GB RAM each)
  - Minimum 3 worker nodes (16 vCPU, 64GB RAM each)
  - 500GB+ storage per worker node

- **Helper Node**: RHEL/CentOS/Rocky Linux 9
  - Root or sudo access
  - 100GB+ available disk space
  - Network connectivity to OpenShift cluster

### Software Requirements

- OpenShift CLI (oc)
- Podman or Docker
- IBM Entitlement Key (from https://myibm.ibm.com/products-services/containerlibrary)

### Storage Requirements

- **OpenShift Data Foundation (ODF)** installed and configured
- Block storage class (e.g., `ocs-storagecluster-ceph-rbd`)
- File storage class (e.g., `nfs` or `ocs-storagecluster-cephfs`)
- NooBaa Multi-Cloud Gateway configured

## Configuration

### Step 1: Update Configuration File

Edit `configs/deployment-config.yaml` and update the following values:

```yaml
# OpenShift Configuration
OCP_URL: "https://api.your-cluster.example.com:6443"
OCP_USERNAME: "kubeadmin"

# Storage Classes (verify these exist in your cluster)
STG_CLASS_BLOCK: "ocs-storagecluster-ceph-rbd"
STG_CLASS_FILE: "nfs"

# Other settings as needed
```

### Step 2: Update Secrets File

Edit `configs/deployment-secrets.yaml` and provide:

```yaml
# OpenShift Credentials
OCP_PASSWORD: "<your-openshift-password>"

# IBM Entitlement Key
IBM_ENTITLEMENT_KEY: "<your-ibm-entitlement-key>"

# Notification settings
NOTIFICATION_EMAIL: "admin@example.com"
```

### Step 3: Apply Configuration to Rafay

```bash
# Apply ConfigMap
kubectl apply -f configs/deployment-config.yaml

# Apply Secrets
kubectl apply -f configs/deployment-secrets.yaml
```

## Deployment

### Option 1: Deploy via Rafay Platform UI

1. Log in to Rafay Platform
2. Navigate to Workflows
3. Import `workflows/main-workflow.yaml`
4. Review configuration
5. Execute workflow

### Option 2: Deploy via Rafay CLI

```bash
# Import the main workflow
rafay workflow import -f workflows/main-workflow.yaml

# Execute the workflow
rafay workflow execute watsonx-orchestrate-deployment
```

### Option 3: Deploy Individual Stages

You can execute individual workflow stages for testing or troubleshooting:

```bash
# Execute a specific stage
rafay workflow execute system-preparation-workflow
rafay workflow execute cpd-cli-installation-workflow
# ... etc
```

## Deployment Timeline

Expected duration for each stage:

| Stage | Duration | Notes |
|-------|----------|-------|
| System Preparation | 5-10 min | Depends on disk operations |
| CPD CLI Installation | 10-15 min | Includes downloads |
| Environment Setup | 5 min | Verification only |
| Cluster Components | 20-30 min | Operator installations |
| Knative Eventing | 15-20 min | Includes retries |
| Project Creation | 15-20 min | Case file downloads |
| Storage Configuration | 10 min | MCG setup |
| Operator Installation | 10 min | Instance-scoped operators |
| CPD Platform | 60-90 min | Major installation |
| WatsonX Orchestrate | 90-120 min | Major installation |
| Post-Installation | 10 min | Verification |
| **Total** | **4-6 hours** | End-to-end deployment |

## Monitoring Deployment

### Check Workflow Status

```bash
# Via Rafay CLI
rafay workflow status watsonx-orchestrate-deployment

# Via kubectl
kubectl get workflows -n rafay-system
```

### Check Pod Status

```bash
# Check operator pods
oc get pods -n ibm-cpd-operators

# Check operand pods
oc get pods -n ibm-cpd-operands

# Watch pod status
watch -n 5 'oc get pods -n ibm-cpd-operands'
```

### Check Component Status

```bash
# Source environment variables
source ~/cpd_vars.sh

# Check overall status
cpd-cli manage get-cr-status --cpd_instance_ns=ibm-cpd-operands

# Check specific components
oc get watsonxorchestrate -n ibm-cpd-operands
oc get watsonassistant -n ibm-cpd-operands
```

## Post-Deployment

### Access CPD Console

After successful deployment, access information will be available in:

```bash
# Console URL
cat ~/cpd-console-url.txt

# Admin credentials
cat ~/admin-credentials.txt

# Deployment summary
cat ~/deployment-summary.txt
```

### Initial Login

1. Navigate to the CPD console URL (https://cpd-ibm-cpd-operands.apps.your-cluster.com)
2. Accept the self-signed certificate warning
3. Log in with admin credentials
4. Complete initial setup wizard

### Configure WatsonX Orchestrate

1. Navigate to WatsonX Orchestrate service
2. Create your first assistant
3. Configure skills and integrations
4. Set up user access and permissions

## Troubleshooting

### Common Issues

#### Issue: Pods stuck in Pending state

**Solution**: Check PVC status and storage provisioning

```bash
oc get pvc -n ibm-cpd-operands
oc describe pvc <pvc-name> -n ibm-cpd-operands
```

#### Issue: Installation timeout

**Solution**: Check pod logs and events

```bash
oc get pods -n ibm-cpd-operands
oc logs <pod-name> -n ibm-cpd-operands
oc describe pod <pod-name> -n ibm-cpd-operands
```

#### Issue: Operator not installing

**Solution**: Check operator subscription and CSV

```bash
oc get subscriptions -n ibm-cpd-operators
oc get csv -n ibm-cpd-operators
oc describe subscription <subscription-name> -n ibm-cpd-operators
```

### Collect Logs for Support

```bash
# Collect all logs
cpd-cli manage collect-logs \
  --cpd_instance_ns=ibm-cpd-operands \
  --log_dir=/tmp/cpd-logs

# Check specific component logs
oc logs deployment/cpd-mgmt-server -n ibm-cpd-operands
```

### Restart Failed Workflow Stage

If a workflow stage fails, you can restart from that stage:

```bash
# Restart from specific stage
rafay workflow execute watsonx-orchestrate-deployment --from-stage=<stage-name>
```

## Cleanup

To remove the deployment:

```bash
# Uninstall components
cpd-cli manage uninstall-components \
  --components=watsonx_orchestrate,watson_assistant,cpd_platform \
  --cpd_instance_ns=ibm-cpd-operands

# Delete projects
oc delete project ibm-cpd-operators
oc delete project ibm-cpd-operands
oc delete project ibm-licensing
oc delete project ibm-cpd-scheduler
oc delete project ibm-knative-events
```

## Support and Resources

### Documentation

- [IBM Cloud Pak for Data Documentation](https://www.ibm.com/docs/en/cloud-paks/cp-data)
- [WatsonX Orchestrate Documentation](https://www.ibm.com/docs/en/watsonx/watsonx-orchestrate)
- [OpenShift Documentation](https://docs.openshift.com/)
- [Rafay Platform Documentation](https://docs.rafay.co/)

### Support

- IBM Support: https://www.ibm.com/mysupport
- Red Hat Support: https://access.redhat.com/support
- Rafay Support: https://support.rafay.co/

### Community

- IBM Community: https://community.ibm.com/
- OpenShift Community: https://www.openshift.com/community

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-03-31 | Initial release based on CPD 5.3.1 |

## License

This automation is provided as-is for deploying IBM WatsonX Orchestrate. Refer to IBM license terms for the software being deployed.

## Contributing

For issues, improvements, or questions about this automation:

1. Review the troubleshooting section
2. Check existing documentation
3. Contact your Rafay administrator
4. Open a support ticket if needed

## Acknowledgments

Based on the official IBM WatsonX Orchestrate installation runbook and best practices for OpenShift deployments.