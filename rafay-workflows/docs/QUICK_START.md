# Quick Start Guide - WatsonX Orchestrate Deployment

This guide provides a quick reference for deploying WatsonX Orchestrate using Rafay workflows.

## Prerequisites Checklist

- [ ] OpenShift cluster 4.12+ with admin access
- [ ] OpenShift Data Foundation (ODF) installed
- [ ] Helper node with RHEL/CentOS/Rocky Linux 9
- [ ] IBM Entitlement Key obtained
- [ ] Storage classes verified (`oc get storageclass`)
- [ ] Sufficient cluster resources (see README.md)

## Quick Deployment Steps

### 1. Configure Deployment (5 minutes)

```bash
# Clone or download the workflow files
cd rafay-workflows

# Edit configuration
vi configs/deployment-config.yaml
# Update: OCP_URL, storage classes

# Edit secrets
vi configs/deployment-secrets.yaml
# Update: OCP_PASSWORD, IBM_ENTITLEMENT_KEY
```

### 2. Apply Configuration (2 minutes)

```bash
# Apply to Rafay/Kubernetes
kubectl apply -f configs/deployment-config.yaml
kubectl apply -f configs/deployment-secrets.yaml
```

### 3. Execute Deployment (4-6 hours)

```bash
# Via Rafay CLI
rafay workflow import -f workflows/main-workflow.yaml
rafay workflow execute watsonx-orchestrate-deployment

# Or via Rafay UI
# Navigate to Workflows → Import → Select main-workflow.yaml → Execute
```

### 4. Monitor Progress

```bash
# Check workflow status
rafay workflow status watsonx-orchestrate-deployment

# Check pods
watch -n 10 'oc get pods -n ibm-cpd-operands'

# Check component status
source ~/cpd_vars.sh
cpd-cli manage get-cr-status --cpd_instance_ns=ibm-cpd-operands
```

### 5. Access Console

```bash
# Get console URL
cat ~/cpd-console-url.txt

# Get credentials
cat ~/admin-credentials.txt

# Open browser to console URL and login
```

## Deployment Stages Overview

| # | Stage | Duration | Key Actions |
|---|-------|----------|-------------|
| 1 | System Preparation | 10 min | Disk, namespaces, Podman |
| 2 | CPD CLI Installation | 15 min | Download, install, configure |
| 3 | Environment Setup | 5 min | Login, verify cluster |
| 4 | Cluster Components | 30 min | Licensing, scheduling services |
| 5 | Knative Eventing | 20 min | Events operator, Knative |
| 6 | Project Creation | 20 min | Namespaces, case files |
| 7 | Storage Configuration | 10 min | NooBaa, MCG secrets |
| 8 | Operator Installation | 10 min | Instance-scoped operators |
| 9 | CPD Platform | 90 min | Platform, Zen, foundational services |
| 10 | WatsonX Orchestrate | 120 min | WatsonX, Watson Assistant |
| 11 | Post-Installation | 10 min | Verification, credentials |

## Common Commands

### Check Status

```bash
# Overall workflow
rafay workflow status watsonx-orchestrate-deployment

# Pods in operators namespace
oc get pods -n ibm-cpd-operators

# Pods in operands namespace
oc get pods -n ibm-cpd-operands

# Component custom resources
oc get watsonxorchestrate -n ibm-cpd-operands
oc get watsonassistant -n ibm-cpd-operands

# Storage
oc get pvc -n ibm-cpd-operands
```

### Troubleshooting

```bash
# Check pod logs
oc logs <pod-name> -n ibm-cpd-operands

# Describe pod for events
oc describe pod <pod-name> -n ibm-cpd-operands

# Check operator logs
oc logs deployment/cpd-mgmt-server -n ibm-cpd-operands

# Collect all logs
cpd-cli manage collect-logs \
  --cpd_instance_ns=ibm-cpd-operands \
  --log_dir=/tmp/cpd-logs
```

### Restart Failed Stage

```bash
# Restart from specific stage
rafay workflow execute watsonx-orchestrate-deployment \
  --from-stage=<stage-name>

# Example: Restart from CPD platform installation
rafay workflow execute watsonx-orchestrate-deployment \
  --from-stage=cpd-platform-installation
```

## Expected Results

After successful deployment:

1. **Console Access**: CPD console accessible via HTTPS
2. **Admin Login**: Admin credentials available in `~/admin-credentials.txt`
3. **Components Running**: All pods in Running/Completed state
4. **Services Available**: WatsonX Orchestrate and Watson Assistant ready
5. **Storage Bound**: All PVCs in Bound state

## Verification Checklist

- [ ] CPD console accessible
- [ ] Admin login successful
- [ ] All pods running (check with `oc get pods -n ibm-cpd-operands`)
- [ ] WatsonX Orchestrate CR shows Ready status
- [ ] Watson Assistant CR shows Ready status
- [ ] All PVCs bound
- [ ] No pods in Error/CrashLoopBackOff state

## Next Steps After Deployment

1. **Initial Configuration**
   - Log in to CPD console
   - Complete setup wizard
   - Configure authentication (LDAP/SAML if needed)

2. **User Management**
   - Create user accounts
   - Assign roles and permissions
   - Set up user groups

3. **WatsonX Orchestrate Setup**
   - Create assistants
   - Configure skills
   - Set up integrations
   - Test functionality

4. **Backup Configuration**
   - Configure backup schedules
   - Test restore procedures
   - Document backup locations

## Support

If you encounter issues:

1. Check the troubleshooting section in README.md
2. Review pod logs and events
3. Collect logs using `cpd-cli manage collect-logs`
4. Contact IBM Support with collected logs

## Important Notes

- **Duration**: Full deployment takes 4-6 hours
- **Resources**: Ensure sufficient cluster resources before starting
- **Network**: Stable network connection required throughout
- **Monitoring**: Monitor deployment progress regularly
- **Logs**: Keep deployment logs for troubleshooting

## Quick Reference URLs

- IBM Entitlement Key: https://myibm.ibm.com/products-services/containerlibrary
- CPD Documentation: https://www.ibm.com/docs/en/cloud-paks/cp-data
- WatsonX Docs: https://www.ibm.com/docs/en/watsonx/watsonx-orchestrate
- IBM Support: https://www.ibm.com/mysupport