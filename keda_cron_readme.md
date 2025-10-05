# KEDA Installation and Cron Scaler Setup

![KEDA Logo](https://keda.sh/img/logos/keda-icon-color.png)

## 📋 Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Architecture](#architecture)
- [Installation](#installation)
- [Cron Scaler Configuration](#cron-scaler-configuration)
- [Usage](#usage)
- [Monitoring](#monitoring)
- [Troubleshooting](#troubleshooting)
- [Additional Resources](#additional-resources)

## 🎯 Overview

This lab demonstrates how to install **KEDA (Kubernetes Event-Driven Autoscaling)** and configure time-based autoscaling using the **Cron ScaledObject**. KEDA extends Kubernetes autoscaling capabilities beyond CPU and memory metrics.

### What is KEDA?

KEDA is a Kubernetes-based event-driven autoscaler that allows you to scale applications based on:

- Time schedules (Cron)
- Message queue lengths
- External metrics
- Custom events

### What You'll Learn

- Installing KEDA using Helm
- Creating ScaledObjects for time-based autoscaling
- Configuring Cron expressions for scheduled scaling
- Monitoring autoscaling behavior

## ✅ Prerequisites

### Required

- Kubernetes cluster (v1.19+)
- `kubectl` CLI tool configured
- `helm` (v3.0+) installed

### Optional

- Metric server (not required for Cron scaler, but useful for other KEDA scalers)

### Verify Prerequisites

```bash
# Check kubectl connection
kubectl cluster-info

# Check Helm version
helm version

# Optional: Check if metric server is installed
kubectl get deployment metrics-server -n kube-system
```

## 🏗️ Architecture

```
┌─────────────────────────────────────────────┐
│           KEDA Components                    │
├─────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌──────────────────┐ │
│  │  KEDA Operator  │  │  Metrics API     │ │
│  │                 │  │  Server          │ │
│  └─────────────────┘  └──────────────────┘ │
│  ┌─────────────────┐                        │
│  │  Admission      │                        │
│  │  Webhooks       │                        │
│  └─────────────────┘                        │
└─────────────────────────────────────────────┘
                    │
                    ▼
         ┌──────────────────┐
         │  ScaledObject    │
         │  (Cron Trigger)  │
         └──────────────────┘
                    │
                    ▼
         ┌──────────────────┐
         │   Deployment     │
         │   (myapp)        │
         └──────────────────┘
                    │
                    ▼
         ┌──────────────────┐
         │   Pods           │
         │   (2 → 10 → 2)   │
         └──────────────────┘
```

## 🚀 Installation

### Step 1: Add KEDA Helm Repository

```bash
helm repo add kedacore https://kedacore.github.io/charts
helm repo update
```

### Step 2: Install KEDA

```bash
helm upgrade -i keda kedacore/keda \
  --namespace keda \
  --create-namespace
```

### Step 3: Verify Installation

```bash
kubectl get deployment -n keda
```

**Expected Output:**

```
NAME                              READY   UP-TO-DATE   AVAILABLE   AGE
keda-admission-webhooks           1/1     1            1           13m
keda-operator                     1/1     1            1           13m
keda-operator-metrics-apiserver   1/1     1            1           13m
```

## ⚙️ Cron Scaler Configuration

### Deploy Sample Application

```bash
# Create nginx deployment with 2 replicas
kubectl create deploy myapp --image nginx --replicas=2

# Verify deployment
kubectl get deployments
```

### Create Cron ScaledObject

Create a file named `cron.yaml`:

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: cron-scaledobject
  namespace: default
spec:
  scaleTargetRef:
    name: myapp
  triggers:
    - type: cron
      metadata:
        timezone: Asia/Kolkata
        start: 30 * * * *
        end: 45 * * * *
        desiredReplicas: "10"
```

### Apply Configuration

```bash
kubectl apply -f cron.yaml
```

### Verify ScaledObject

```bash
kubectl get scaledobject.keda.sh
```

## 📖 Usage

### Cron Expression Format

The Cron scaler uses standard Linux Cron format:

```
┌───────────── minute (0 - 59)
│ ┌───────────── hour (0 - 23)
│ │ ┌───────────── day of month (1 - 31)
│ │ │ ┌───────────── month (1 - 12)
│ │ │ │ ┌───────────── day of week (0 - 7) (Sunday = 0 or 7)
│ │ │ │ │
* * * * *
```

### Configuration Parameters

| Parameter         | Description                               | Example                                   |
| ----------------- | ----------------------------------------- | ----------------------------------------- |
| `timezone`        | IANA timezone identifier                  | `Asia/Kolkata`, `America/New_York`, `UTC` |
| `start`           | Cron expression for scale-up time         | `30 * * * *` (every hour at :30)          |
| `end`             | Cron expression for scale-down time       | `45 * * * *` (every hour at :45)          |
| `desiredReplicas` | Target replica count during active window | `"10"`                                    |

### Example Scenarios

#### Scale Up During Business Hours

```yaml
metadata:
  timezone: America/New_York
  start: 0 9 * * 1-5 # 9 AM Mon-Fri
  end: 0 18 * * 1-5 # 6 PM Mon-Fri
  desiredReplicas: "20"
```

#### Scale Up for Batch Processing

```yaml
metadata:
  timezone: UTC
  start: 0 2 * * * # 2 AM daily
  end: 0 4 * * * # 4 AM daily
  desiredReplicas: "15"
```

#### Scale Up on Weekends

```yaml
metadata:
  timezone: Europe/London
  start: 0 0 * * 6 # Saturday midnight
  end: 59 23 * * 0 # Sunday 11:59 PM
  desiredReplicas: "5"
```

## 📊 Monitoring

### Watch Real-Time Scaling

```bash
watch kubectl get all
```

### Check ScaledObject Status

```bash
kubectl describe scaledobject cron-scaledobject
```

### View HPA Created by KEDA

```bash
kubectl get hpa
```

### Check KEDA Operator Logs

```bash
kubectl logs -n keda deployment/keda-operator -f
```

### View Events

```bash
kubectl get events --sort-by='.lastTimestamp'
```

## 🔧 Troubleshooting

### Issue: Pods Not Scaling

**Check ScaledObject status:**

```bash
kubectl describe scaledobject cron-scaledobject
```

**Verify timezone:**

```bash
# List available timezones
timedatectl list-timezones | grep Asia
```

### Issue: KEDA Pods Not Running

**Check KEDA namespace:**

```bash
kubectl get pods -n keda
kubectl logs -n keda <pod-name>
```

### Issue: Wrong Time Triggering

**Common mistakes:**

- Incorrect timezone specification
- Misunderstanding Cron format
- Not accounting for server time vs local time

**Debug:**

```bash
# Check current time in cluster
kubectl run test --rm -it --image=busybox --restart=Never -- date
```

### Issue: ScaledObject Not Applied

**Validate YAML:**

```bash
kubectl apply -f cron.yaml --dry-run=client -o yaml
```

## 🧹 Cleanup

```bash
# Delete ScaledObject
kubectl delete scaledobject cron-scaledobject

# Delete application
kubectl delete deployment myapp

# Uninstall KEDA (optional)
helm uninstall keda -n keda
kubectl delete namespace keda
```

## 📚 Additional Resources

### Official Documentation

- [KEDA Official Website](https://keda.sh/)
- [KEDA GitHub Repository](https://github.com/kedacore/keda)
- [Cron Scaler Documentation](https://keda.sh/docs/latest/scalers/cron/)
- [KEDA Concepts](https://keda.sh/docs/latest/concepts/)

### Other KEDA Scalers

- CPU & Memory Scalers
- Kafka Scaler
- RabbitMQ Scaler
- Redis Scaler
- Prometheus Scaler
- Azure Queue Scaler
- AWS SQS Scaler

### Timezone Reference

- [IANA Time Zone Database](https://www.iana.org/time-zones)
- [Wikipedia: List of tz database time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)

### Cron Expression Tools

- [Crontab Guru](https://crontab.guru/) - Cron expression editor
- [Cron Expression Generator](https://www.freeformatter.com/cron-expression-generator-quartz.html)

## 💡 Tips and Best Practices

1. **Always specify timezone** - Avoid confusion with UTC vs local time
2. **Test with short intervals first** - Use minute-based intervals for testing
3. **Monitor resource usage** - Ensure your cluster can handle the scaled replicas
4. **Use meaningful names** - Name your ScaledObjects descriptively
5. **Document your schedule** - Add comments explaining the scaling logic
6. **Consider overlap** - Ensure end time doesn't conflict with next start time
7. **Plan for failures** - Have monitoring and alerts for scaling issues
