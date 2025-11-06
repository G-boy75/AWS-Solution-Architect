# Amazon EC2 (Elastic Compute Cloud)

## Overview
Amazon EC2 provides scalable virtual servers (instances) in the cloud, allowing you to run applications without managing physical hardware.

**Key Use Cases:**
- Web application hosting
- Batch processing and analytics
- Development and test environments
- High-performance computing (HPC)
- Gaming servers

---

## Core Concepts

### Instance Types
EC2 instances are categorized by family, optimized for different workloads:
- **General Purpose (T, M):** Balanced CPU, memory, networking
- **Compute Optimized (C):** High-performance processors
- **Memory Optimized (R, X, Z):** Large datasets in memory
- **Storage Optimized (I, D, H):** High sequential read/write
- **Accelerated Computing (P, G, F):** GPU/FPGA for ML/graphics

### AMI (Amazon Machine Image)
Pre-configured template containing OS and software needed to launch an instance.

### Instance Store vs EBS
- **Instance Store:** Temporary storage, data lost on stop/terminate
- **EBS:** Persistent block storage, survives instance lifecycle

---

## Key Features

| Feature | Description | Use Case |
|---------|-------------|----------|
| Auto Scaling | Automatically adjust capacity | Handle variable traffic |
| Elastic IP | Static public IP address | Maintain consistent endpoint |
| Security Groups | Virtual firewall rules | Control inbound/outbound traffic |
| Placement Groups | Control instance placement | Low latency or high availability |
| User Data | Bootstrap scripts | Automate instance configuration |

---

## Architecture Patterns

### Auto Scaling with Load Balancer

```mermaid
graph TD
    Users[Users] --> ALB[Application Load Balancer]
    ALB --> ASG[Auto Scaling Group]
    ASG --> EC2-1[EC2 Instance 1]
    ASG --> EC2-2[EC2 Instance 2]
    ASG --> EC2-N[EC2 Instance N]
    EC2-1 --> RDS[(RDS Database)]
    EC2-2 --> RDS
    EC2-N --> RDS
```

---

## Pricing Model

**Pricing Options:**

| Model | Description | Best For | Savings |
|-------|-------------|----------|---------|
| On-Demand | Pay by hour/second | Short-term, unpredictable workloads | Baseline |
| Reserved | 1 or 3-year commitment | Steady-state usage | Up to 75% |
| Spot | Bid on unused capacity | Fault-tolerant, flexible workloads | Up to 90% |
| Savings Plans | Flexible commitment | Consistent usage across services | Up to 72% |
| Dedicated Hosts | Physical server dedicated to you | Licensing, compliance | Premium |

> **💡 Cost Optimization Tip:** Use Reserved Instances or Savings Plans for baseline capacity, Spot Instances for flexible workloads, and On-Demand for peak overflow.

---

## Best Practices

✅ **DO:**
- Use IAM roles instead of storing credentials on instances
- Enable detailed monitoring for production workloads
- Use security groups as whitelists (deny by default)
- Tag all resources for cost allocation and management
- Use latest generation instance types for better price/performance
- Enable termination protection for critical instances

❌ **DON'T:**
- Leave unused instances running
- Use the same security group for all instances
- Store sensitive data on instance store volumes
- Hardcode AWS credentials in applications
- Ignore CloudWatch metrics and alarms

---

## Common Use Cases

### Use Case 1: Web Application Tier
**Scenario:** Host a scalable web application
**Solution:** EC2 instances behind Application Load Balancer with Auto Scaling
**Implementation:**
- Deploy EC2 instances in multiple AZs
- Configure Auto Scaling based on CPU/memory metrics
- Use ALB for traffic distribution
- Connect to RDS for database tier

### Use Case 2: Batch Processing
**Scenario:** Process large datasets periodically
**Solution:** Spot Instances for cost-effective compute
**Implementation:**
- Use Spot Instances for worker nodes
- Implement graceful shutdown handling
- Store results in S3 for durability

---

## Limits & Quotas

| Resource | Default Limit | Adjustable? |
|----------|---------------|-------------|
| On-Demand Instances (vCPUs) | 5-1152 (varies by type) | Yes |
| Reserved Instances | 20 per AZ per month | Yes |
| Elastic IPs | 5 per region | Yes |
| Security Groups per Instance | 5 | Yes (up to 16) |

---

## CLI Examples

```bash
# Launch an EC2 instance
aws ec2 run-instances \
  --image-id ami-0abcdef1234567890 \
  --instance-type t3.micro \
  --key-name MyKeyPair \
  --security-group-ids sg-0123456789abcdef0 \
  --subnet-id subnet-0123456789abcdef0

# List all instances
aws ec2 describe-instances

# Stop an instance
aws ec2 stop-instances --instance-ids i-0123456789abcdef0

# Terminate an instance
aws ec2 terminate-instances --instance-ids i-0123456789abcdef0

# Create an AMI from an instance
aws ec2 create-image \
  --instance-id i-0123456789abcdef0 \
  --name "MyCustomAMI" \
  --description "My custom AMI"
```

---

## Exam Tips

> **🎯 Key Point:** Security groups are STATEFUL (return traffic automatically allowed). NACLs are STATELESS (must explicitly allow return traffic).

> **🎯 Key Point:** Stopping an EC2 instance releases the public IP but keeps the private IP. Elastic IP persists across stops.

> **⚠️ Common Pitfall:** Instance store data is lost on stop/terminate. Only use for temporary data or caching.

> **⚠️ Common Pitfall:** Changing instance type requires stopping the instance first (except for some newer instance families).

> **🔍 Remember:** "FIGHT DR MC PXZ" for instance type families - F(PGA), I(ntensive I/O), G(PU), H(igh disk), T/M(general), D(ense storage), R(AM), C(ompute), P(ictures/GPU), X(treme memory), Z(high freq)

---

## Related Services

- **Auto Scaling:** Automatically scale EC2 capacity
- **Elastic Load Balancing:** Distribute traffic across instances
- **Amazon EBS:** Persistent block storage for instances
- **Amazon CloudWatch:** Monitor instance metrics and logs
- **AWS Systems Manager:** Manage and patch instances at scale
- **AWS Lambda:** Serverless alternative for event-driven workloads

---

## Comparison with Alternatives

| Criteria | EC2 | Lambda | ECS/EKS | Lightsail |
|----------|-----|--------|---------|-----------|
| Control | Full OS control | Limited | Container-level | Simplified |
| Scaling | Manual/Auto Scaling | Automatic | Orchestrated | Manual |
| Pricing | Per hour/second | Per request | Per resource | Fixed monthly |
| Best For | Traditional apps | Event-driven | Containerized apps | Simple workloads |
| Management | High | Low | Medium | Very Low |

---

## Additional Resources

- [Official Documentation](https://docs.aws.amazon.com/ec2/)
- [Instance Types](https://aws.amazon.com/ec2/instance-types/)
- [Pricing Calculator](https://calculator.aws/)
- [EC2 FAQs](https://aws.amazon.com/ec2/faqs/)

---

**Last Updated:** 2025-11-06
**Status:** ✅ Example Complete
