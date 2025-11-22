# Dynamic GPU Sharing Architecture for L40 Cluster

## 🎯 Core Concept: How Time-Slicing Works

**Answer to Question 1:** Yes, **time-slicing is configured through the NVIDIA GPU Operator**. They're not separate things. The GPU Operator automates the setup, and time-slicing is one of its configuration options.

**How it works:**
- **Physical Reality:** 4x L40 GPUs (48GB each)
- **Virtual View:** Kubernetes sees many "virtual GPUs" of whatever size we define
- **Magic:** GPU Operator + NVIDIA drivers make containers believe they have dedicated GPUs, while physically they're sharing

## 🏗️ Recommended Architecture: Dynamic Time-Slicing

### Physical Setup:
```
Server with 4x L40 GPUs (192GB total)
│
├── Kubernetes Cluster
│   ├── NVIDIA GPU Operator (manages sharing)
│   ├── GPU Time-Slicing Configuration
│   └── Monitoring Stack
│
└── Virtual GPU Pool: 16x "virtual GPUs" of 12GB each
```

### Logical Allocation:
```
Virtual GPU Pool (16x 12GB slices)
│
├── Lab 1: Can use 0-16 slices (0-192GB) as needed
├── Lab 2: Can use 0-16 slices (0-192GB) as needed  
├── Lab 3: Can use 0-16 slices (0-192GB) as needed
└── Lab 4: Can use 0-16 slices (0-192GB) as needed
```

## ⚙️ Single Example: Flexible 12GB Slice Strategy

### Configuration:
```yaml
# We split each physical 48GB GPU into 4x 12GB virtual GPUs
GPU 0 (48GB) → 4 virtual GPUs (12GB each)
GPU 1 (48GB) → 4 virtual GPUs (12GB each)  
GPU 2 (48GB) → 4 virtual GPUs (12GB each)
GPU 3 (48GB) → 4 virtual GPUs (12GB each)

# Total: 16 virtual GPUs, each with 12GB memory
```

### How Labs Use This:
```bash
# Lab 2 needs 96GB for large model training:
# They request 8 virtual GPUs (8 × 12GB = 96GB)
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: training-job
    resources:
      limits:
        nvidia.com/gpu: 8  # Gets 8 virtual GPUs = 96GB

# Lab 1 needs 24GB for ComfyUI:
# They request 2 virtual GPUs (2 × 12GB = 24GB)
    resources:
      limits:
        nvidia.com/gpu: 2  # Gets 2 virtual GPUs = 24GB

# Lab 3 & 4 are idle → 0 virtual GPUs used
```

## 🎪 User Experience (What They See)

### Simple Lab Dashboard:
```
Lab 1 Dashboard:
├── Available GPU Units: 16/16 units free
├── Your Current Usage: 2 units (24GB)
├── Running: ComfyUI (1 unit) + Ollama (1 unit)
└── Launch Options: [Small Model] [Medium Model] [Large Model]

Lab 2 Dashboard:  
├── Available GPU Units: 8/16 units free
├── Your Current Usage: 8 units (96GB)
├── Running: LLM Training (8 units)
└── Status: ████████░░ 80% complete

Cluster Overview (Admin):
├── Total Capacity: 16 units (192GB)
├── Current Usage: 10 units (120GB)
│   ├── Lab 1: 2 units (24GB) - ComfyUI + Ollama
│   ├── Lab 2: 8 units (96GB) - Model Training
│   ├── Lab 3: 0 units (idle)
│   └── Lab 4: 0 units (idle)
└── Available: 6 units (72GB) free capacity
```

## 🔧 Technical Implementation Plan

### Phase 1: Base Kubernetes + GPU Operator
```bash
# 1. Install Kubernetes on all servers
# 2. Install NVIDIA GPU Operator with time-slicing config

# GPU Operator configuration for time-slicing
apiVersion: v1
kind: ConfigMap
metadata:
  name: gpu-operator-config
data:
  # Split each GPU into 4 replicas of 12GB each
  default: |
    version: v1
    sharing:
      timeSlicing:
        renameByDefault: false
        failRequestsGreaterThanOne: false
        resources:
        - name: nvidia.com/gpu
          replicas: 4  # 48GB ÷ 4 = 12GB per slice
```

### Phase 2: Resource Management & Quotas
```yaml
# Set soft limits (can exceed if capacity available)
apiVersion: v1
kind: ResourceQuota
metadata:
  name: lab-quotas
  namespace: lab-1
spec:
  hard:
    nvidia.com/gpu: 8  # Max 96GB during peak
  # No hard limits → can use more if cluster is free
```

### Phase 3: Dynamic Power Management
```bash
# Script to monitor GPU usage and power down idle GPUs
# When total usage < 96GB for 30 minutes:
# - Power down GPU 3 & 4
# When demand increases:
# - Power up GPUs as needed

# This saves significant power costs!
```

## 🚀 Real-World Usage Scenarios

### Scenario 1: Normal Day
```
8:00 AM: All labs starting
  Lab 1: 2 units (24GB) - ComfyUI + small LLM
  Lab 2: 2 units (24GB) - Student projects
  Lab 3: 1 unit (12GB) - Research
  Lab 4: 0 units - Idle
Total: 5/16 units used → Could power down 2 physical GPUs
```

### Scenario 2: Training Day
```
2:00 PM: Lab 2 starts large training
  Lab 1: 2 units (24GB)
  Lab 2: 8 units (96GB) - Training job
  Lab 3: 1 unit (12GB) 
  Lab 4: 2 units (24GB) - New project
Total: 13/16 units used → All GPUs active
```

### Scenario 3: Night
```
10:00 PM: Minimal usage
  Lab 1: 1 unit (12GB) - Background process
  Lab 2: 0 units
  Lab 3: 0 units  
  Lab 4: 0 units
Total: 1/16 units used → Could power down 3 physical GPUs
```

## ✅ Benefits of This Approach

1. **Maximum Utilization:** No GPU sits idle while others need capacity
2. **Dynamic Scaling:** Labs can burst when others are idle
3. **Power Savings:** Can physically power down unused GPUs
4. **Flexible Workloads:** Supports both small (12GB) and large (96GB+) models
5. **Simple User Model:** Users just request "GPU units" without hardware knowledge

## ⚠️ Trade-offs to Discuss with Client

1. **Performance Impact:** Time-slicing has ~5-10% overhead vs dedicated GPUs
2. **No Hard Isolation:** One misbehaving process could affect others sharing same GPU
3. **Complexity:** More moving parts to monitor and maintain

## 🎯 Next Steps

1. **Confirm with client** they're comfortable with the sharing trade-offs
2. **If YES:** We proceed with time-slicing configuration
3. **If NO:** We fall back to dedicated GPU per lab (less flexible but simpler)

**Should I create the detailed installation guide for this time-slicing approach, or do you need to discuss the trade-offs with your client first?**