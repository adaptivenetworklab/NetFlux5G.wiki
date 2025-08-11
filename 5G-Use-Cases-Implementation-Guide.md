# 5G Use Cases Implementation Guide for NetFlux5G

## Table of Contents
1. [Overview](#overview)
2. [5G Use Cases Introduction](#5g-use-cases-introduction)
3. [EMBB Implementation](#embb-implementation)
4. [URLLC Implementation](#urllc-implementation)
5. [MMTC Implementation](#mmtc-implementation)
6. [System Requirements and Limitations](#system-requirements-and-limitations)
7. [Performance Optimization](#performance-optimization)
8. [Troubleshooting](#troubleshooting)
9. [Advanced Configuration](#advanced-configuration)
10. [Best Practices](#best-practices)

## Overview

NetFlux5G provides a comprehensive platform for simulating and implementing the three main 5G use cases:
- **Enhanced Mobile Broadband (EMBB)**: High-speed data services
- **Ultra-Reliable Low-Latency Communications (URLLC)**: Mission-critical applications
- **Massive Machine Type Communications (MMTC)**: IoT and sensor networks

This guide explains how to implement each use case within the NetFlux5G environment, along with their specific limitations and system requirements.

## 5G Use Cases Introduction

### Enhanced Mobile Broadband (EMBB)
- **Purpose**: High-speed data transfer, video streaming, AR/VR applications
- **Key Requirements**: High throughput (up to 20 Gbps), wide bandwidth
- **Target Applications**: 4K/8K video streaming, cloud gaming, virtual reality

### Ultra-Reliable Low-Latency Communications (URLLC)
- **Purpose**: Mission-critical applications requiring extremely low latency
- **Key Requirements**: Ultra-low latency (1ms), high reliability (99.999%)
- **Target Applications**: Autonomous vehicles, industrial automation, remote surgery

### Massive Machine Type Communications (MMTC)
- **Purpose**: Connect massive numbers of IoT devices
- **Key Requirements**: High device density (1M devices/km²), energy efficiency
- **Target Applications**: Smart cities, agriculture sensors, environmental monitoring

## EMBB Implementation

### Configuration Overview
EMBB focuses on providing high-speed data services with maximum throughput capabilities.

### Step 1: Basic EMBB Setup

#### 1.1 UE Configuration for EMBB
```yaml
# Enhanced UE configuration for high-speed data
UE_Properties:
  # Basic 5G Configuration
  UE_APN: "embb-internet"
  UE_MCC: "999"
  UE_MNC: "70"
  UE_SST: "1"  # EMBB slice type
  UE_SD: "0x000001"  # EMBB slice differentiator
  
  # High-bandwidth configuration
  UE_PDUSessions: 4  # Multiple PDU sessions for EMBB
  UE_SessionType: "IPv4v6"  # Dual-stack for maximum compatibility
  
  # Radio configuration optimized for throughput
  UE_Power: 23  # Maximum power for best signal
  UE_NumberOfUE: 5  # Multiple UEs for testing
```

#### 1.2 gNB Configuration for EMBB
```yaml
GNB_Properties:
  # 5G Core connectivity
  5g_amf_hostname: "mn.amf1"
  5g_mcc: "999"
  5g_mnc: "70"
  5g_sst: "1"
  5g_sd: "0x000001"
  
  # High-bandwidth radio configuration
  GNB_AP_Channel: 6  # Optimal channel for EMBB
  ap_ap_mode: "ac"  # 802.11ac for high throughput
  wireless_txpower: 30  # Maximum transmission power
```

#### 1.3 Network Slice Configuration
```yaml
# Open5GS Core configuration for EMBB slice
Network_Slice_EMBB:
  slice:
    sst: 1
    sd: "0x000001"
    default_indicator: true
    session:
      - name: "embb-internet"
        type: 3  # IPv4v6
        ambr:
          uplink: 
            value: 10  # 10 Gbps uplink
            unit: 4    # Unit: Gbps
          downlink:
            value: 20  # 20 Gbps downlink 
            unit: 4    # Unit: Gbps
        qos:
          index: 9  # Non-GBR QoS
          arp:
            priority_level: 8
            pre_emption_capability: 1
            pre_emption_vulnerability: 1
```

### Step 2: EMBB Performance Testing

#### 2.1 Bandwidth Testing
```bash
# High-throughput testing using iperf3
# In UE container
docker exec mn.ue1 iperf3 -c 10.100.0.1 \
  -B $(docker exec mn.ue1 ip -f inet addr show uesimtun0 | sed -En -e 's/.*inet ([0-9.]+).*/\1/p') \
  -i 1 -p 5001 -f G -b 10G -t 60 -P 4

# Parallel streams for maximum throughput
docker exec mn.ue1 iperf3 -c 10.100.0.1 \
  -B $(docker exec mn.ue1 ip -f inet addr show uesimtun0 | sed -En -e 's/.*inet ([0-9.]+).*/\1/p') \
  -i 1 -p 5001 -f G -b 20G -t 60 -P 8 --reverse
```

#### 2.2 Video Streaming Simulation
```bash
# Simulate 4K video streaming
docker exec mn.ue1 wget -O /dev/null --limit-rate=25M \
  http://10.100.0.1/4k_video_stream

# Multiple concurrent video streams
for i in {1..4}; do
  docker exec mn.ue$i wget -O /dev/null --limit-rate=25M \
    http://10.100.0.1/4k_video_stream_$i &
done
```

### Limitations and Considerations for EMBB

#### CPU-Dependent Performance
- **Primary Limitation**: EMBB speed is heavily dependent on the host machine's CPU performance
- **Impact**: 
  - Single-core performance affects individual UE throughput
  - Multi-core performance affects concurrent UE handling
  - CPU intensive tasks can bottleneck data processing

#### Memory Requirements
- **High Memory Usage**: EMBB scenarios require substantial RAM for:
  - Multiple concurrent PDU sessions
  - Large buffer sizes for high-throughput data
  - Container orchestration overhead

#### Network Interface Limitations
- **Host Network Bottleneck**: Physical network interface becomes the limiting factor
- **Docker Network Overhead**: Container networking introduces latency and reduces throughput

## URLLC Implementation

### Configuration Overview
URLLC focuses on ultra-low latency and high reliability for mission-critical applications.

### Step 1: Basic URLLC Setup

#### 1.1 UE Configuration for URLLC
```yaml
# URLLC-optimized UE configuration
UE_Properties:
  # URLLC slice configuration
  UE_APN: "urllc-critical"
  UE_MCC: "999"
  UE_MNC: "70"
  UE_SST: "2"  # URLLC slice type
  UE_SD: "0x000002"  # URLLC slice differentiator
  
  # Low-latency optimization
  UE_PDUSessions: 1  # Single dedicated session
  UE_SessionType: "IPv4"  # IPv4 only for reduced overhead
  
  # Radio optimization for low latency
  UE_Power: 23  # Maximum power for reliability
  UE_NumberOfUE: 2  # Limited UEs for testing
```

#### 1.2 gNB Configuration for URLLC
```yaml
GNB_Properties:
  # URLLC slice configuration
  5g_sst: "2"
  5g_sd: "0x000002"
  
  # Low-latency radio settings
  GNB_AP_Channel: 36  # 5GHz for lower congestion
  ap_ap_mode: "ax"  # 802.11ax for URLLC features
  wireless_txpower: 30
  
  # QoS prioritization
  ap_ap_failmode: "secure"  # Secure mode for reliability
  ap_openflow_protocols: "OpenFlow14"
```

#### 1.3 Network Slice Configuration for URLLC
```yaml
# URLLC slice with strict QoS requirements
Network_Slice_URLLC:
  slice:
    sst: 2  # URLLC slice
    sd: "0x000002"
    default_indicator: false
    session:
      - name: "urllc-critical"
        type: 1  # IPv4 only
        ambr:
          uplink: 
            value: 100  # 100 Mbps - sufficient for URLLC
            unit: 3     # Unit: Mbps
          downlink:
            value: 100  # 100 Mbps
            unit: 3
        qos:
          index: 1  # GBR QoS for guaranteed service
          arp:
            priority_level: 1  # Highest priority
            pre_emption_capability: 0  # Cannot be pre-empted
            pre_emption_vulnerability: 0  # Cannot pre-empt others
```

### Step 2: URLLC Latency Testing

#### 2.1 RTT Measurement
```bash
# Ultra-low latency ping testing
docker exec mn.ue1 ping -i 0.01 -c 1000 \
  -I uesimtun0 10.100.0.1 | \
  awk '/time=/ {sum+=$7; count++} END {print "Average RTT:", sum/count "ms"}'

# Continuous latency monitoring
docker exec mn.ue1 ping -i 0.001 -I uesimtun0 10.100.0.1 > urllc_latency.log &
```

#### 2.2 Jitter Analysis
```bash
# Packet timing analysis
docker exec mn.ue1 hping3 -i u1000 -c 10000 \
  -I uesimtun0 10.100.0.1 | \
  awk '/time=/ {print $7}' > urllc_jitter.dat
```

### Limitations and Considerations for URLLC

#### System Resource Dependency
- **CPU Impact**: URLLC requires consistent CPU performance to maintain low latency
- **Real-time Scheduling**: Limited by Linux kernel scheduling capabilities
- **Container Overhead**: Docker networking introduces unavoidable latency

#### Network Stack Limitations
- **Kernel Network Stack**: Standard Linux networking not optimized for sub-millisecond latency
- **Virtualization Overhead**: Container virtualization adds latency layers
- **Host System Load**: Other processes can impact URLLC performance

#### Hardware Limitations
- **Network Interface**: Standard Ethernet interfaces have inherent latency
- **Clock Synchronization**: Precision timing requires specialized hardware

## MMTC Implementation

### Configuration Overview
MMTC focuses on connecting massive numbers of low-power, low-data-rate devices.

### Step 1: Basic MMTC Setup

#### 1.1 UE Configuration for MMTC
```yaml
# MMTC-optimized UE configuration
UE_Properties:
  # MMTC slice configuration
  UE_APN: "mmtc-iot"
  UE_MCC: "999"
  UE_MNC: "70"
  UE_SST: "3"  # MMTC slice type
  UE_SD: "0x000003"  # MMTC slice differentiator
  
  # IoT device characteristics
  UE_PDUSessions: 1  # Single session per device
  UE_SessionType: "IPv4"  # IPv4 for simplicity
  
  # Low-power configuration
  UE_Power: 10  # Reduced power for IoT devices
  UE_NumberOfUE: 100  # Massive number of devices
```

#### 1.2 gNB Configuration for MMTC
```yaml
GNB_Properties:
  # MMTC slice configuration
  5g_sst: "3"
  5g_sd: "0x000003"
  
  # IoT-optimized radio settings
  GNB_AP_Channel: 11  # Less congested channel
  ap_ap_mode: "n"   # 802.11n sufficient for IoT
  wireless_txpower: 20  # Moderate power
  
  # Energy efficiency
  ap_ap_failmode: "standalone"  # Standalone for energy saving
```

#### 1.3 Network Slice Configuration for MMTC
```yaml
# MMTC slice optimized for many low-bandwidth devices
Network_Slice_MMTC:
  slice:
    sst: 3  # MMTC slice
    sd: "0x000003"
    default_indicator: false
    session:
      - name: "mmtc-iot"
        type: 1  # IPv4
        ambr:
          uplink: 
            value: 1    # 1 Mbps per device
            unit: 3     # Unit: Mbps
          downlink:
            value: 1    # 1 Mbps per device
            unit: 3
        qos:
          index: 9  # Non-GBR QoS
          arp:
            priority_level: 15  # Lowest priority
            pre_emption_capability: 1
            pre_emption_vulnerability: 1
```

### Step 2: MMTC Scale Testing

#### 2.1 Massive Device Simulation
```python
# Python script for simulating massive IoT devices
#!/usr/bin/env python3
import subprocess
import time
import threading

def create_massive_ues(num_devices=1000):
    """Create massive number of UE containers for MMTC testing"""
    for i in range(1, num_devices + 1):
        container_name = f"mmtc_ue_{i}"
        cmd = [
            "docker", "run", "-d",
            "--name", container_name,
            "--network", "netflux5g",
            "--cap-add", "NET_ADMIN",
            "-e", "UERANSIM_COMPONENT=ue",
            "-e", f"MSISDN={1000000000 + i}",
            "-e", "APN=mmtc-iot",
            "-e", "SST=3",
            "-e", "SD=0x000003",
            "adaptive/ueransim:latest"
        ]
        
        try:
            subprocess.run(cmd, check=True, capture_output=True)
            if i % 100 == 0:
                print(f"Created {i} MMTC devices")
                time.sleep(1)  # Rate limiting
        except subprocess.CalledProcessError as e:
            print(f"Failed to create device {i}: {e}")

def simulate_iot_traffic(device_id):
    """Simulate low-bandwidth IoT traffic"""
    container_name = f"mmtc_ue_{device_id}"
    
    # Sensor data simulation - small periodic packets
    while True:
        cmd = [
            "docker", "exec", container_name,
            "ping", "-c", "1", "-s", "32",  # Small 32-byte packets
            "-I", "uesimtun0", "10.100.0.1"
        ]
        
        try:
            subprocess.run(cmd, check=True, capture_output=True)
            time.sleep(60)  # Send data every minute
        except:
            break

# Usage example
if __name__ == "__main__":
    # Create 1000 MMTC devices
    create_massive_ues(1000)
    
    # Start traffic simulation for first 100 devices
    threads = []
    for i in range(1, 101):
        t = threading.Thread(target=simulate_iot_traffic, args=(i,))
        t.daemon = True
        t.start()
        threads.append(t)
    
    # Monitor for 1 hour
    time.sleep(3600)
```

#### 2.2 Device Registration Testing
```bash
# Test massive device registration
for i in {1..1000}; do
  echo "Registering MMTC device $i"
  docker exec mn.mongodb mongosh open5gs --eval "
    db.subscribers.insertOne({
      'imsi': '999700$(printf "%010d" $i)',
      'subscribed_rau_tau_timer': NumberInt(12),
      'network_access_mode': NumberInt(2),
      'subscriber_status': NumberInt(0),
      'access_restriction_data': NumberInt(32),
      'slice': [{
        'sst': NumberInt(3),
        'default_indicator': false,
        'session': [{
          'name': 'mmtc-iot',
          'type': NumberInt(1),
          'ambr': {
            'uplink': {'value': NumberInt(1), 'unit': NumberInt(3)},
            'downlink': {'value': NumberInt(1), 'unit': NumberInt(3)}
          }
        }]
      }],
      'security': {
        'k': '465B5CE8B199B49FAA5F0A2EE238A6BC',
        'amf': '8000',
        'opc': 'E8ED289DEBA952E4283B54E88E6183CA'
      }
    })
  "
done
```

### Limitations and Considerations for MMTC

#### CPU Resource Scaling
- **Primary Challenge**: Creating and managing thousands of UE containers requires substantial CPU resources
- **Memory Impact**: Each container consumes memory, limiting total device count
- **Context Switching**: High number of containers increases CPU context switching overhead

#### Container Orchestration Limits
- **Docker Limitations**: Standard Docker has limits on concurrent containers
- **Network Namespace**: Linux network namespace limitations affect massive device simulation
- **File Descriptor Limits**: System limits on open file descriptors impact container scaling

#### Database Performance
- **MongoDB Scaling**: Subscriber database performance degrades with massive device counts
- **Registration Time**: Device registration becomes slower with increased scale
- **Query Performance**: Lookups become slower as subscriber database grows

## System Requirements and Limitations

### Hardware Requirements

#### Minimum System Requirements
- **CPU**: 8-core processor (Intel i7/AMD Ryzen 7 or better)
- **RAM**: 16GB DDR4 (32GB recommended for MMTC)
- **Storage**: 100GB SSD for containers and logs
- **Network**: Gigabit Ethernet interface

#### Recommended System Requirements
- **CPU**: 16-core processor (Intel i9/AMD Ryzen 9 or better)
- **RAM**: 64GB DDR4 (128GB for large-scale MMTC)
- **Storage**: 500GB NVMe SSD
- **Network**: 10 Gigabit Ethernet interface

### Performance Limitations by Use Case

#### EMBB Limitations
1. **CPU Bound Performance**
   - Throughput directly correlates with CPU single-core performance
   - Multi-threading efficiency impacts concurrent UE handling
   - CPU thermal throttling can reduce sustained performance

2. **Memory Bandwidth**
   - High-speed data transfer requires high memory bandwidth
   - NUMA topology affects performance in multi-socket systems

3. **Network Infrastructure**
   - Host network interface becomes the bottleneck
   - Docker bridge networking adds overhead
   - Network congestion impacts results

#### URLLC Limitations
1. **Kernel Scheduling**
   - Standard Linux kernel not optimized for real-time
   - Process scheduling introduces latency variability
   - Container isolation adds latency layers

2. **Hardware Dependencies**
   - Network interface card latency characteristics
   - System interrupt handling efficiency
   - Clock synchronization accuracy

3. **Virtualization Overhead**
   - Container networking stack latency
   - Docker daemon overhead
   - Virtual interface processing time

#### MMTC Limitations
1. **Resource Scaling**
   - Linear increase in CPU usage with device count
   - Memory consumption per container limits scale
   - Network connection table limits

2. **System Limits**
   - Maximum file descriptors per process
   - Maximum processes per user
   - Network namespace limitations

3. **Database Performance**
   - MongoDB performance degradation with scale
   - Index performance with large datasets
   - Connection pool limitations

## Performance Optimization

### CPU Optimization

#### CPU Affinity Configuration
```bash
# Pin containers to specific CPU cores
docker run --cpuset-cpus="0-3" adaptive/ueransim:latest

# NUMA-aware container placement
docker run --cpuset-cpus="0-7" --cpuset-mems="0" adaptive/open5gs:latest
```

#### Governor Settings
```bash
# Set CPU governor for performance
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

# Disable CPU frequency scaling
sudo cpupower frequency-set --governor performance
```

### Memory Optimization

#### Huge Pages Configuration
```bash
# Enable huge pages for better memory performance
echo 1024 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages

# Mount hugepages
sudo mkdir -p /mnt/hugepages
sudo mount -t hugetlbfs none /mnt/hugepages
```

#### Container Memory Limits
```bash
# Set appropriate memory limits for containers
docker run --memory="2g" --memory-swap="2g" adaptive/ueransim:latest
```

### Network Optimization

#### Docker Network Configuration
```bash
# Create optimized bridge network
docker network create --driver bridge \
  --opt com.docker.network.bridge.name=netflux5g-opt \
  --opt com.docker.network.driver.mtu=9000 \
  netflux5g-optimized
```

#### Host Network Settings
```bash
# Optimize kernel network parameters
sudo sysctl -w net.core.rmem_max=134217728
sudo sysctl -w net.core.wmem_max=134217728
sudo sysctl -w net.ipv4.tcp_rmem="4096 87380 134217728"
sudo sysctl -w net.ipv4.tcp_wmem="4096 65536 134217728"
```

### Container Optimization

#### EMBB Container Optimization
```yaml
# High-performance EMBB container configuration
embb_container:
  image: "adaptive/ueransim:latest"
  cpus: "2.0"
  memory: "4g"
  shm_size: "1g"
  privileged: true
  environment:
    - UERANSIM_COMPONENT=ue
    - UE_APN=embb-internet
    - UE_PDU_SESSIONS=4
    - AP_ENABLE_QOS=true
```

#### URLLC Container Optimization
```yaml
# Low-latency URLLC container configuration
urllc_container:
  image: "adaptive/ueransim:latest"
  cpus: "1.0"
  memory: "1g"
  privileged: true
  cap_add:
    - NET_ADMIN
    - SYS_TIME
  environment:
    - UERANSIM_COMPONENT=ue
    - UE_APN=urllc-critical
    - RT_PRIORITY=99
```

#### MMTC Container Optimization
```yaml
# Resource-efficient MMTC container configuration
mmtc_container:
  image: "adaptive/ueransim:latest"
  cpus: "0.1"
  memory: "128m"
  environment:
    - UERANSIM_COMPONENT=ue
    - UE_APN=mmtc-iot
    - POWER_SAVE_MODE=true
```

## Troubleshooting

### Common EMBB Issues

#### Performance Degradation
```bash
# Check CPU utilization
top -p $(pgrep -f "ueransim")

# Monitor network throughput
sar -n DEV 1 10

# Check memory usage
docker stats --format "table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}"
```

#### Solutions
- Increase CPU allocation to containers
- Use SR-IOV for direct hardware access
- Optimize Docker daemon configuration

### Common URLLC Issues

#### High Latency
```bash
# Measure end-to-end latency
docker exec mn.ue1 \
  hping3 -i u100 -c 1000 -I uesimtun0 10.100.0.1 | \
  awk '/time=/ {print $7}' | sort -n
```

#### Solutions
- Use real-time kernel (PREEMPT_RT)
- Configure CPU isolation
- Use DPDK for userspace networking

### Common MMTC Issues

#### Registration Failures
```bash
# Check AMF logs for registration issues
docker logs mn.amf1 | grep -i "registration"

# Monitor database performance
docker exec mn.mongodb mongostat --host localhost:27017
```

#### Solutions
- Increase AMF worker threads
- Optimize MongoDB configuration
- Use database sharding for scale

## Advanced Configuration

### Network Slicing Configuration

#### Multiple Slice Setup
```yaml
# Complete network slicing configuration
network_slices:
  embb_slice:
    sst: 1
    sd: "0x000001"
    characteristics:
      max_bitrate_ul: 20000000000  # 20 Gbps
      max_bitrate_dl: 50000000000  # 50 Gbps
      latency: 10  # 10ms
    
  urllc_slice:
    sst: 2
    sd: "0x000002"
    characteristics:
      max_bitrate_ul: 100000000   # 100 Mbps
      max_bitrate_dl: 100000000   # 100 Mbps
      latency: 1   # 1ms
      reliability: 99.999
    
  mmtc_slice:
    sst: 3
    sd: "0x000003"
    characteristics:
      max_bitrate_ul: 1000000     # 1 Mbps
      max_bitrate_dl: 1000000     # 1 Mbps
      device_density: 1000000     # 1M devices/km²
```

### QoS Configuration

#### Advanced QoS Setup
```yaml
# 5QI-based QoS configuration
qos_profiles:
  embb_video:
    5qi: 1
    priority_level: 20
    packet_delay_budget: 100  # 100ms
    packet_error_rate: 0.0001
    
  urllc_control:
    5qi: 82
    priority_level: 19
    packet_delay_budget: 10   # 10ms
    packet_error_rate: 0.00001
    
  mmtc_sensor:
    5qi: 8
    priority_level: 80
    packet_delay_budget: 300  # 300ms
    packet_error_rate: 0.001
```

### Monitoring and Analytics

#### Performance Monitoring
```python
#!/usr/bin/env python3
import docker
import time
import json
from datetime import datetime

class NetFlux5GMonitor:
    def __init__(self):
        self.client = docker.from_env()
        
    def monitor_use_case_performance(self, use_case):
        """Monitor performance metrics for specific use case"""
        
        if use_case == "EMBB":
            self.monitor_embb_metrics()
        elif use_case == "URLLC":
            self.monitor_urllc_metrics()
        elif use_case == "MMTC":
            self.monitor_mmtc_metrics()
    
    def monitor_embb_metrics(self):
        """Monitor EMBB throughput and bandwidth"""
        containers = self.client.containers.list(
            filters={"label": "use_case=embb"}
        )
        
        for container in containers:
            stats = container.stats(stream=False)
            
            # Calculate network throughput
            network_stats = stats['networks']['netflux5g']
            throughput = {
                'rx_bytes': network_stats['rx_bytes'],
                'tx_bytes': network_stats['tx_bytes'],
                'timestamp': datetime.now().isoformat()
            }
            
            print(f"EMBB Container {container.name}: {throughput}")
    
    def monitor_urllc_metrics(self):
        """Monitor URLLC latency and reliability"""
        # Implementation for URLLC monitoring
        pass
    
    def monitor_mmtc_metrics(self):
        """Monitor MMTC device count and registration"""
        # Implementation for MMTC monitoring
        pass

# Usage
monitor = NetFlux5GMonitor()
monitor.monitor_use_case_performance("EMBB")
```

## Best Practices

### Development Best Practices

1. **Resource Planning**
   - Calculate required resources before deployment
   - Monitor system performance during testing
   - Use resource limits for containers

2. **Network Design**
   - Separate networks for different use cases
   - Use appropriate MTU sizes
   - Configure QoS at network level

3. **Testing Strategy**
   - Start with single UE testing
   - Gradually increase scale
   - Monitor performance at each step

### Production Deployment

1. **High Availability**
   - Deploy redundant core components
   - Use load balancing for gNB components
   - Implement health monitoring

2. **Security Considerations**
   - Use proper authentication keys
   - Implement network isolation
   - Regular security audits

3. **Monitoring and Logging**
   - Centralized log collection
   - Performance metrics dashboard
   - Automated alerting

### Scaling Guidelines

#### EMBB Scaling
- Scale vertically for individual UE performance
- Scale horizontally for concurrent UEs
- Monitor CPU and memory utilization

#### URLLC Scaling
- Focus on latency consistency over throughput
- Use dedicated CPU cores for critical components
- Minimize system jitter and interference

#### MMTC Scaling
- Scale horizontally with multiple gNB instances
- Use efficient container orchestration
- Optimize database for massive device counts

## Conclusion

NetFlux5G provides a powerful platform for implementing and testing 5G use cases. Each use case has specific requirements and limitations:

- **EMBB**: CPU-bound performance, requires high-end hardware for maximum throughput
- **URLLC**: Limited by kernel and virtualization overhead, requires system optimization
- **MMTC**: Constrained by container scaling limits and database performance

Understanding these limitations and following the optimization guidelines in this document will help you successfully implement 5G use cases in your NetFlux5G environment.

For additional support and advanced configurations, refer to the NetFlux5G documentation and community resources.


# NetFlux5G System Limitations and Optimization Guide

## Overview

This document provides detailed information about NetFlux5G's system limitations, resource requirements, and optimization strategies for implementing 5G use cases (EMBB, URLLC, MMTC).

## Table of Contents
1. [System Architecture Limitations](#system-architecture-limitations)
2. [Use Case Specific Limitations](#use-case-specific-limitations)
3. [Resource Requirements Analysis](#resource-requirements-analysis)
4. [Performance Optimization Strategies](#performance-optimization-strategies)
5. [Troubleshooting Common Issues](#troubleshooting-common-issues)
6. [Scalability Guidelines](#scalability-guidelines)
7. [Hardware Recommendations](#hardware-recommendations)

## System Architecture Limitations

### Container Virtualization Overhead

#### Performance Impact
- **CPU Overhead**: 5-15% CPU overhead due to container virtualization
- **Memory Overhead**: 50-100MB base memory per container
- **Network Overhead**: 10-20% throughput reduction due to Docker networking
- **I/O Overhead**: Storage I/O performance reduced by 10-30%

#### Mitigation Strategies
```bash
# Optimize Docker daemon settings
cat > /etc/docker/daemon.json << EOF
{
  "storage-driver": "overlay2",
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "3"
  },
  "default-runtime": "runc",
  "runtimes": {
    "runc": {
      "path": "runc"
    }
  }
}
EOF

# Restart Docker with optimized settings
sudo systemctl restart docker
```

### Linux Kernel Limitations

#### Network Stack Constraints
- **Maximum Connections**: Limited by `net.core.somaxconn` (default: 4096)
- **File Descriptors**: Limited by `ulimit -n` (default: 1024)
- **Network Buffers**: Limited by kernel buffer sizes
- **Scheduling Latency**: Non-real-time kernel introduces latency variability

#### Kernel Parameter Optimization
```bash
#!/bin/bash
# Optimize kernel parameters for NetFlux5G

# Network optimization
sudo sysctl -w net.core.somaxconn=65535
sudo sysctl -w net.core.netdev_max_backlog=5000
sudo sysctl -w net.core.rmem_max=134217728
sudo sysctl -w net.core.wmem_max=134217728
sudo sysctl -w net.ipv4.tcp_rmem="4096 87380 134217728"
sudo sysctl -w net.ipv4.tcp_wmem="4096 65536 134217728"
sudo sysctl -w net.ipv4.tcp_congestion_control=bbr

# File descriptor limits
echo "* soft nofile 65535" | sudo tee -a /etc/security/limits.conf
echo "* hard nofile 65535" | sudo tee -a /etc/security/limits.conf

# Memory management
sudo sysctl -w vm.swappiness=10
sudo sysctl -w vm.dirty_ratio=15
sudo sysctl -w vm.dirty_background_ratio=5

# Make changes persistent
sudo sysctl -p
```

## Use Case Specific Limitations

### EMBB (Enhanced Mobile Broadband) Limitations

#### Primary Bottlenecks
1. **CPU Performance Dependency**
   - Single-core performance affects individual UE throughput
   - Multi-core scaling limited by Docker networking architecture
   - CPU thermal throttling impacts sustained performance

2. **Memory Bandwidth Constraints**
   - High-speed data transfer requires substantial memory bandwidth
   - NUMA topology affects performance in multi-socket systems
   - Memory latency becomes significant at high throughput

3. **Network Interface Limitations**
   - Physical NIC becomes bottleneck for aggregated throughput
   - PCIe bandwidth limitations for high-speed interfaces
   - Interrupt handling overhead at high packet rates

#### Performance Analysis Tool
```python
#!/usr/bin/env python3
# EMBB Performance Analysis Tool

import subprocess
import time
import json
import psutil
from datetime import datetime

class EMBBPerformanceAnalyzer:
    def __init__(self):
        self.baseline_metrics = {}
        self.performance_data = []
    
    def establish_baseline(self):
        """Establish performance baseline without load"""
        print("Establishing performance baseline...")
        
        self.baseline_metrics = {
            'cpu_freq': psutil.cpu_freq().current,
            'memory_available': psutil.virtual_memory().available,
            'network_baseline': self.get_network_baseline(),
            'disk_io_baseline': psutil.disk_io_counters()
        }
        
        print(f"Baseline CPU Frequency: {self.baseline_metrics['cpu_freq']} MHz")
        print(f"Baseline Memory Available: {self.baseline_metrics['memory_available'] / 1024**3:.2f} GB")
    
    def get_network_baseline(self):
        """Get network interface baseline metrics"""
        net_io = psutil.net_io_counters()
        return {
            'bytes_sent': net_io.bytes_sent,
            'bytes_recv': net_io.bytes_recv,
            'packets_sent': net_io.packets_sent,
            'packets_recv': net_io.packets_recv
        }
    
    def analyze_embb_performance(self, test_duration=300):
        """Analyze EMBB performance under load"""
        print(f"Starting EMBB performance analysis for {test_duration} seconds...")
        
        start_time = time.time()
        
        while time.time() - start_time < test_duration:
            timestamp = datetime.now()
            
            # System metrics
            cpu_percent = psutil.cpu_percent(interval=1)
            memory = psutil.virtual_memory()
            cpu_freq = psutil.cpu_freq()
            
            # Network metrics
            net_io = psutil.net_io_counters()
            
            # Docker container metrics
            embb_containers = self.get_embb_container_stats()
            
            # Thermal throttling detection
            thermal_throttling = self.detect_thermal_throttling()
            
            metrics = {
                'timestamp': timestamp.isoformat(),
                'cpu_percent': cpu_percent,
                'cpu_frequency': cpu_freq.current if cpu_freq else 0,
                'memory_percent': memory.percent,
                'memory_available_gb': memory.available / 1024**3,
                'network_throughput_mbps': self.calculate_network_throughput(net_io),
                'embb_containers': embb_containers,
                'thermal_throttling': thermal_throttling
            }
            
            self.performance_data.append(metrics)
            
            if len(self.performance_data) % 10 == 0:
                print(f"Collected {len(self.performance_data)} data points...")
            
            time.sleep(1)
        
        self.generate_embb_report()
    
    def get_embb_container_stats(self):
        """Get statistics for EMBB containers"""
        try:
            cmd = "docker stats --no-stream --format json"
            result = subprocess.run(cmd, shell=True, capture_output=True, text=True)
            
            embb_stats = []
            for line in result.stdout.strip().split('\n'):
                if line and 'embb' in line.lower():
                    try:
                        stats = json.loads(line)
                        embb_stats.append({
                            'name': stats['Name'],
                            'cpu_percent': float(stats['CPUPerc'].rstrip('%')),
                            'memory_usage': stats['MemUsage'],
                            'memory_percent': float(stats['MemPerc'].rstrip('%')),
                            'net_io': stats['NetIO']
                        })
                    except (json.JSONDecodeError, KeyError, ValueError):
                        continue
            
            return embb_stats
        except:
            return []
    
    def calculate_network_throughput(self, current_net_io):
        """Calculate current network throughput"""
        if not hasattr(self, 'last_net_io'):
            self.last_net_io = current_net_io
            self.last_net_time = time.time()
            return 0
        
        time_delta = time.time() - self.last_net_time
        bytes_delta = (current_net_io.bytes_sent + current_net_io.bytes_recv) - \
                     (self.last_net_io.bytes_sent + self.last_net_io.bytes_recv)
        
        throughput_mbps = (bytes_delta * 8) / (time_delta * 1024 * 1024)
        
        self.last_net_io = current_net_io
        self.last_net_time = time.time()
        
        return throughput_mbps
    
    def detect_thermal_throttling(self):
        """Detect CPU thermal throttling"""
        try:
            # Check CPU frequency against baseline
            current_freq = psutil.cpu_freq().current
            baseline_freq = self.baseline_metrics.get('cpu_freq', current_freq)
            
            # Throttling if frequency drops by more than 10%
            if current_freq < baseline_freq * 0.9:
                return True
            
            # Check thermal zone temperatures (Linux specific)
            try:
                temps = psutil.sensors_temperatures()
                for name, entries in temps.items():
                    for entry in entries:
                        if entry.current and entry.critical:
                            if entry.current > entry.critical * 0.85:  # 85% of critical temp
                                return True
            except:
                pass
                
            return False
        except:
            return False
    
    def generate_embb_report(self):
        """Generate comprehensive EMBB performance report"""
        if not self.performance_data:
            print("No performance data collected")
            return
        
        print("\n" + "="*60)
        print("EMBB PERFORMANCE ANALYSIS REPORT")
        print("="*60)
        
        # CPU Analysis
        cpu_percentages = [d['cpu_percent'] for d in self.performance_data]
        cpu_frequencies = [d['cpu_frequency'] for d in self.performance_data if d['cpu_frequency'] > 0]
        
        print(f"\nCPU Performance:")
        print(f"  Average CPU Usage: {sum(cpu_percentages)/len(cpu_percentages):.2f}%")
        print(f"  Peak CPU Usage: {max(cpu_percentages):.2f}%")
        
        if cpu_frequencies:
            print(f"  Average CPU Frequency: {sum(cpu_frequencies)/len(cpu_frequencies):.0f} MHz")
            print(f"  Min CPU Frequency: {min(cpu_frequencies):.0f} MHz")
            
            # Thermal throttling analysis
            throttling_events = sum(1 for d in self.performance_data if d['thermal_throttling'])
            print(f"  Thermal Throttling Events: {throttling_events} ({throttling_events/len(self.performance_data)*100:.1f}%)")
        
        # Memory Analysis
        memory_percentages = [d['memory_percent'] for d in self.performance_data]
        memory_available = [d['memory_available_gb'] for d in self.performance_data]
        
        print(f"\nMemory Performance:")
        print(f"  Average Memory Usage: {sum(memory_percentages)/len(memory_percentages):.2f}%")
        print(f"  Peak Memory Usage: {max(memory_percentages):.2f}%")
        print(f"  Min Available Memory: {min(memory_available):.2f} GB")
        
        # Network Analysis
        network_throughputs = [d['network_throughput_mbps'] for d in self.performance_data if d['network_throughput_mbps'] > 0]
        
        if network_throughputs:
            print(f"\nNetwork Performance:")
            print(f"  Average Throughput: {sum(network_throughputs)/len(network_throughputs):.2f} Mbps")
            print(f"  Peak Throughput: {max(network_throughputs):.2f} Mbps")
        
        # Container Analysis
        container_data = [d['embb_containers'] for d in self.performance_data if d['embb_containers']]
        
        if container_data:
            print(f"\nEMBB Container Performance:")
            
            # Aggregate container CPU usage
            all_container_cpu = []
            for containers in container_data:
                for container in containers:
                    all_container_cpu.append(container['cpu_percent'])
            
            if all_container_cpu:
                print(f"  Average Container CPU: {sum(all_container_cpu)/len(all_container_cpu):.2f}%")
                print(f"  Peak Container CPU: {max(all_container_cpu):.2f}%")
        
        # Performance Recommendations
        print(f"\nPerformance Recommendations:")
        
        avg_cpu = sum(cpu_percentages)/len(cpu_percentages)
        if avg_cpu > 80:
            print("  ⚠️  High CPU usage detected - consider upgrading CPU or reducing UE count")
        
        avg_memory = sum(memory_percentages)/len(memory_percentages)
        if avg_memory > 80:
            print("  ⚠️  High memory usage detected - consider adding more RAM")
        
        throttling_events = sum(1 for d in self.performance_data if d['thermal_throttling'])
        if throttling_events > len(self.performance_data) * 0.1:
            print("  🌡️  Thermal throttling detected - improve cooling or reduce workload")
        
        if network_throughputs and max(network_throughputs) < 1000:  # Less than 1 Gbps
            print("  🌐  Network throughput may be limited by interface capacity")
        
        print("\n" + "="*60)

# Usage example
if __name__ == "__main__":
    analyzer = EMBBPerformanceAnalyzer()
    analyzer.establish_baseline()
    analyzer.analyze_embb_performance(300)  # 5 minutes analysis
```

### URLLC (Ultra-Reliable Low-Latency Communications) Limitations

#### Fundamental Constraints
1. **Kernel Scheduling Limitations**
   - Standard Linux kernel not optimized for real-time operation
   - Process scheduling introduces latency variability (jitter)
   - Container isolation adds additional latency layers

2. **Virtualization Overhead**
   - Docker networking stack adds 0.1-1ms latency
   - Container context switching overhead
   - Virtual network interface processing time

3. **Hardware Dependencies**
   - Network interface card latency characteristics
   - System interrupt handling efficiency
   - Clock synchronization accuracy requirements

#### URLLC Optimization Strategies
```bash
#!/bin/bash
# URLLC System Optimization Script

echo "Optimizing system for URLLC performance..."

# 1. Install real-time kernel (if available)
if apt list --installed | grep -q "linux-image-rt"; then
    echo "Real-time kernel already installed"
else
    echo "Installing real-time kernel..."
    sudo apt update
    sudo apt install -y linux-image-rt-amd64 linux-headers-rt-amd64
    echo "⚠️  Reboot required to use real-time kernel"
fi

# 2. CPU isolation for critical processes
echo "Configuring CPU isolation..."
sudo grubby --update-kernel=ALL --args="isolcpus=2,3 nohz_full=2,3 rcu_nocbs=2,3"

# 3. IRQ affinity optimization
echo "Optimizing IRQ affinity..."
# Bind network interrupts to non-isolated CPUs
for irq in $(grep -E "eth0|enp" /proc/interrupts | cut -d: -f1 | tr -d ' '); do
    echo 1 | sudo tee /proc/irq/$irq/smp_affinity > /dev/null
done

# 4. Disable unnecessary services
echo "Disabling unnecessary services for latency..."
sudo systemctl disable cups
sudo systemctl disable bluetooth
sudo systemctl disable avahi-daemon
sudo systemctl disable ModemManager

# 5. Network interface optimization
echo "Optimizing network interface..."
INTERFACE=$(ip route | grep default | awk '{print $5}' | head -n1)

if [ -n "$INTERFACE" ]; then
    # Disable power saving
    sudo ethtool -s $INTERFACE autoneg off
    
    # Optimize ring buffers
    sudo ethtool -G $INTERFACE rx 4096 tx 4096 2>/dev/null || true
    
    # Disable offloading features that add latency
    sudo ethtool -K $INTERFACE tso off gso off gro off lro off
    
    echo "Network interface $INTERFACE optimized"
fi

# 6. Docker runtime optimization for URLLC
echo "Optimizing Docker for URLLC..."
cat > /tmp/urllc-docker-daemon.json << EOF
{
  "storage-driver": "overlay2",
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "none",
  "default-runtime": "runc",
  "live-restore": false,
  "userland-proxy": false,
  "ip-forward": true,
  "iptables": true,
  "bridge": "none"
}
EOF

sudo cp /tmp/urllc-docker-daemon.json /etc/docker/daemon.json
sudo systemctl restart docker

echo "URLLC optimization complete"
echo "⚠️  System reboot recommended for all optimizations to take effect"
```

#### URLLC Performance Testing Tool
```python
#!/usr/bin/env python3
# URLLC Latency Analysis Tool

import subprocess
import statistics
import time
import json
from datetime import datetime

class URLLCLatencyAnalyzer:
    def __init__(self):
        self.latency_data = []
        self.jitter_data = []
        self.packet_loss_data = []
    
    def measure_urllc_latency(self, container_name, target_ip="10.100.0.1", duration=300):
        """Comprehensive URLLC latency measurement"""
        print(f"Starting URLLC latency analysis for {duration} seconds...")
        
        start_time = time.time()
        packet_count = 0
        lost_packets = 0
        
        while time.time() - start_time < duration:
            try:
                # High-frequency ping test (1000 pings per second)
                cmd = [
                    "docker", "exec", container_name,
                    "ping", "-i", "0.001", "-c", "1000", "-W", "1",
                    "-I", "uesimtun0", target_ip
                ]
                
                result = subprocess.run(cmd, capture_output=True, text=True, timeout=2)
                
                if result.returncode == 0:
                    latencies = self.parse_ping_output(result.stdout)
                    self.latency_data.extend(latencies)
                    packet_count += len(latencies)
                    
                    # Calculate jitter for this batch
                    if len(latencies) > 1:
                        jitter = statistics.stdev(latencies)
                        self.jitter_data.append(jitter)
                else:
                    lost_packets += 1000  # Assume all packets lost in failed batch
                
                packet_count += 1000
                
            except subprocess.TimeoutExpired:
                lost_packets += 1000
                packet_count += 1000
            
            time.sleep(0.1)  # Small delay between batches
        
        # Calculate packet loss rate
        total_sent = packet_count
        total_received = len(self.latency_data)
        packet_loss_rate = (total_sent - total_received) / total_sent if total_sent > 0 else 1.0
        
        self.packet_loss_data.append(packet_loss_rate)
        
        self.analyze_urllc_results()
    
    def parse_ping_output(self, ping_output):
        """Parse ping output to extract latency values"""
        latencies = []
        
        for line in ping_output.split('\n'):
            if 'time=' in line:
                try:
                    time_str = line.split('time=')[1].split(' ')[0]
                    latency = float(time_str)
                    latencies.append(latency)
                except (IndexError, ValueError):
                    continue
        
        return latencies
    
    def analyze_urllc_results(self):
        """Analyze URLLC performance against requirements"""
        if not self.latency_data:
            print("No latency data collected")
            return
        
        print("\n" + "="*60)
        print("URLLC LATENCY ANALYSIS REPORT")
        print("="*60)
        
        # Basic statistics
        avg_latency = statistics.mean(self.latency_data)
        min_latency = min(self.latency_data)
        max_latency = max(self.latency_data)
        median_latency = statistics.median(self.latency_data)
        
        print(f"\nLatency Statistics:")
        print(f"  Total Measurements: {len(self.latency_data)}")
        print(f"  Average Latency: {avg_latency:.3f} ms")
        print(f"  Median Latency: {median_latency:.3f} ms")
        print(f"  Min Latency: {min_latency:.3f} ms")
        print(f"  Max Latency: {max_latency:.3f} ms")
        
        # Jitter analysis
        if self.jitter_data:
            avg_jitter = statistics.mean(self.jitter_data)
            max_jitter = max(self.jitter_data)
            print(f"\nJitter Analysis:")
            print(f"  Average Jitter: {avg_jitter:.3f} ms")
            print(f"  Max Jitter: {max_jitter:.3f} ms")
        
        # Percentile analysis for reliability
        sorted_latencies = sorted(self.latency_data)
        percentiles = [90, 95, 99, 99.9, 99.99, 99.999]
        
        print(f"\nPercentile Analysis:")
        for p in percentiles:
            idx = int(len(sorted_latencies) * p / 100) - 1
            if idx >= 0 and idx < len(sorted_latencies):
                print(f"  {p:6.3f}%: {sorted_latencies[idx]:8.3f} ms")
        
        # URLLC Requirements Check
        print(f"\nURLLC Requirements Assessment:")
        
        # Latency requirement: ≤ 1ms
        latency_target = 1.0
        latency_compliant = sum(1 for l in self.latency_data if l <= latency_target)
        latency_reliability = latency_compliant / len(self.latency_data)
        
        print(f"  Latency Target (≤{latency_target}ms):")
        print(f"    Compliant Packets: {latency_compliant}/{len(self.latency_data)}")
        print(f"    Reliability: {latency_reliability:.6f} ({latency_reliability*100:.4f}%)")
        print(f"    Status: {'✅ PASS' if latency_reliability >= 0.99999 else '❌ FAIL'}")
        
        # Reliability requirement: 99.999%
        reliability_target = 0.99999
        reliability_status = "✅ PASS" if latency_reliability >= reliability_target else "❌ FAIL"
        print(f"  Reliability Target (≥99.999%): {reliability_status}")
        
        # Packet loss analysis
        if self.packet_loss_data:
            avg_packet_loss = statistics.mean(self.packet_loss_data)
            print(f"  Packet Loss Rate: {avg_packet_loss:.6f} ({avg_packet_loss*100:.4f}%)")
            packet_loss_status = "✅ PASS" if avg_packet_loss <= 0.00001 else "❌ FAIL"
            print(f"  Packet Loss Target (≤0.001%): {packet_loss_status}")
        
        # Performance recommendations
        print(f"\nPerformance Recommendations:")
        
        if avg_latency > 1.0:
            print("  ⚠️  Average latency exceeds 1ms target:")
            print("     - Enable real-time kernel")
            print("     - Use CPU isolation")
            print("     - Optimize network stack")
        
        if max_latency > 10.0:
            print("  ⚠️  High maximum latency detected:")
            print("     - Check for thermal throttling")
            print("     - Verify system load")
            print("     - Consider dedicated hardware")
        
        if self.jitter_data and max(self.jitter_data) > 0.5:
            print("  ⚠️  High jitter detected:")
            print("     - Improve clock synchronization")
            print("     - Reduce system interrupts")
            print("     - Use deterministic scheduling")
        
        if latency_reliability < 0.99999:
            print("  ⚠️  Reliability below URLLC requirement:")
            print("     - Review system configuration")
            print("     - Consider hardware upgrades")
            print("     - Implement redundancy")
        
        print("\n" + "="*60)

# Usage example
if __name__ == "__main__":
    analyzer = URLLCLatencyAnalyzer()
    analyzer.measure_urllc_latency("mn.ue_urllc_1", duration=120)  # 2 minutes test
```

### MMTC (Massive Machine Type Communications) Limitations

#### Scale Limitations
1. **Container Resource Overhead**
   - Each container consumes 20-50MB base memory
   - CPU context switching overhead increases with device count
   - File descriptor limits per process

2. **Database Performance Constraints**
   - MongoDB performance degrades with large subscriber counts
   - Index performance impacts with millions of records
   - Connection pool limitations

3. **Network Namespace Limitations**
   - Linux network namespace scaling limits
   - ARP table size limitations
   - Routing table performance

#### MMTC Scaling Analysis Tool
```python
#!/usr/bin/env python3
# MMTC Scaling Analysis Tool

import subprocess
import psutil
import time
import json
import docker
from datetime import datetime
import matplotlib.pyplot as plt

class MMTCScalingAnalyzer:
    def __init__(self):
        self.docker_client = docker.from_env()
        self.scaling_data = []
        self.system_limits = {}
    
    def analyze_system_limits(self):
        """Analyze current system limits for MMTC scaling"""
        print("Analyzing system limits for MMTC scaling...")
        
        # File descriptor limits
        try:
            import resource
            soft_limit, hard_limit = resource.getrlimit(resource.RLIMIT_NOFILE)
            self.system_limits['file_descriptors'] = {
                'soft': soft_limit,
                'hard': hard_limit
            }
        except:
            self.system_limits['file_descriptors'] = {'soft': 1024, 'hard': 4096}
        
        # Memory information
        memory = psutil.virtual_memory()
        self.system_limits['memory'] = {
            'total_gb': memory.total / 1024**3,
            'available_gb': memory.available / 1024**3
        }
        
        # CPU information
        self.system_limits['cpu'] = {
            'cores': psutil.cpu_count(),
            'logical_cores': psutil.cpu_count(logical=True)
        }
        
        # Network limits
        try:
            # Check ARP table size limit
            result = subprocess.run("cat /proc/sys/net/ipv4/neigh/default/gc_thresh3", 
                                  shell=True, capture_output=True, text=True)
            arp_limit = int(result.stdout.strip()) if result.returncode == 0 else 8192
            
            self.system_limits['network'] = {
                'arp_table_limit': arp_limit,
                'max_connections': 65535  # Typical limit
            }
        except:
            self.system_limits['network'] = {
                'arp_table_limit': 8192,
                'max_connections': 65535
            }
        
        # Docker limits
        try:
            docker_info = self.docker_client.info()
            self.system_limits['docker'] = {
                'containers_running': docker_info.get('ContainersRunning', 0),
                'containers_total': docker_info.get('Containers', 0)
            }
        except:
            self.system_limits['docker'] = {
                'containers_running': 0,
                'containers_total': 0
            }
        
        print("System limits analysis complete")
        self.print_system_limits()
    
    def print_system_limits(self):
        """Print current system limits"""
        print("\n" + "="*50)
        print("SYSTEM LIMITS ANALYSIS")
        print("="*50)
        
        print(f"\nFile Descriptors:")
        print(f"  Soft Limit: {self.system_limits['file_descriptors']['soft']}")
        print(f"  Hard Limit: {self.system_limits['file_descriptors']['hard']}")
        
        print(f"\nMemory:")
        print(f"  Total: {self.system_limits['memory']['total_gb']:.2f} GB")
        print(f"  Available: {self.system_limits['memory']['available_gb']:.2f} GB")
        
        print(f"\nCPU:")
        print(f"  Physical Cores: {self.system_limits['cpu']['cores']}")
        print(f"  Logical Cores: {self.system_limits['cpu']['logical_cores']}")
        
        print(f"\nNetwork:")
        print(f"  ARP Table Limit: {self.system_limits['network']['arp_table_limit']}")
        print(f"  Max Connections: {self.system_limits['network']['max_connections']}")
        
        print(f"\nDocker:")
        print(f"  Running Containers: {self.system_limits['docker']['containers_running']}")
        print(f"  Total Containers: {self.system_limits['docker']['containers_total']}")
    
    def calculate_theoretical_limits(self):
        """Calculate theoretical MMTC device limits"""
        print("\nCalculating theoretical MMTC limits...")
        
        # Memory-based limit (assuming 64MB per container)
        memory_limit = int(self.system_limits['memory']['available_gb'] * 1024 / 64)
        
        # File descriptor limit (assuming 10 FDs per container)
        fd_limit = int(self.system_limits['file_descriptors']['soft'] / 10)
        
        # CPU-based limit (assuming 0.1 CPU per container)
        cpu_limit = int(self.system_limits['cpu']['logical_cores'] * 10)
        
        # Network-based limit (ARP table)
        network_limit = self.system_limits['network']['arp_table_limit']
        
        theoretical_limit = min(memory_limit, fd_limit, cpu_limit, network_limit)
        
        print(f"\nTheoretical Device Limits:")
        print(f"  Memory-based limit: {memory_limit} devices")
        print(f"  File descriptor limit: {fd_limit} devices")
        print(f"  CPU-based limit: {cpu_limit} devices")
        print(f"  Network-based limit: {network_limit} devices")
        print(f"  Overall theoretical limit: {theoretical_limit} devices")
        
        return theoretical_limit
    
    def test_mmtc_scaling(self, max_devices=1000, batch_size=50):
        """Test actual MMTC device scaling"""
        print(f"\nTesting MMTC scaling up to {max_devices} devices...")
        
        current_devices = 0
        
        while current_devices < max_devices:
            batch_start = current_devices + 1
            batch_end = min(current_devices + batch_size, max_devices)
            
            print(f"Deploying devices {batch_start}-{batch_end}...")
            
            # Deploy batch of devices
            deployment_start_time = time.time()
            successful_deployments = 0
            
            for device_id in range(batch_start, batch_end + 1):
                if self.deploy_mmtc_device(device_id):
                    successful_deployments += 1
                else:
                    print(f"Failed to deploy device {device_id}")
                    break
            
            deployment_time = time.time() - deployment_start_time
            current_devices += successful_deployments
            
            # Collect system metrics
            metrics = self.collect_system_metrics()
            metrics.update({
                'device_count': current_devices,
                'deployment_time': deployment_time,
                'successful_deployments': successful_deployments,
                'timestamp': datetime.now().isoformat()
            })
            
            self.scaling_data.append(metrics)
            
            print(f"Successfully deployed {successful_deployments}/{batch_size} devices")
            print(f"Total devices: {current_devices}")
            
            # Check if we hit system limits
            if successful_deployments < batch_size:
                print("⚠️  Hit system limits, stopping deployment")
                break
            
            # Small delay between batches
            time.sleep(2)
        
        self.analyze_scaling_results()
    
    def deploy_mmtc_device(self, device_id):
        """Deploy a single MMTC device container"""
        container_name = f"mmtc_device_{device_id}"
        
        try:
            container = self.docker_client.containers.run(
                "adaptive/ueransim:latest",
                name=container_name,
                network="netflux5g",
                cap_add=["NET_ADMIN"],
                mem_limit="64m",
                cpu_period=100000,
                cpu_quota=5000,  # 0.05 CPU
                environment={
                    "UERANSIM_COMPONENT": "ue",
                    "UE_APN": "mmtc-iot",
                    "UE_SST": "3",
                    "UE_SD": "0x000003",
                    "MSISDN": str(5000000000 + device_id),
                    "MCC": "999",
                    "MNC": "70",
                    "UE_POWER": "5"
                },
                detach=True
            )
            return True
        except Exception as e:
            print(f"Failed to deploy device {device_id}: {e}")
            return False
    
    def collect_system_metrics(self):
        """Collect current system performance metrics"""
        # CPU metrics
        cpu_percent = psutil.cpu_percent(interval=1)
        
        # Memory metrics
        memory = psutil.virtual_memory()
        
        # Network metrics
        net_connections = len(psutil.net_connections())
        
        # Docker metrics
        try:
            running_containers = len(self.docker_client.containers.list())
        except:
            running_containers = 0
        
        return {
            'cpu_percent': cpu_percent,
            'memory_percent': memory.percent,
            'memory_available_gb': memory.available / 1024**3,
            'network_connections': net_connections,
            'running_containers': running_containers
        }
    
    def analyze_scaling_results(self):
        """Analyze MMTC scaling test results"""
        if not self.scaling_data:
            print("No scaling data collected")
            return
        
        print("\n" + "="*60)
        print("MMTC SCALING ANALYSIS REPORT")
        print("="*60)
        
        max_devices = max(d['device_count'] for d in self.scaling_data)
        final_metrics = self.scaling_data[-1]
        
        print(f"\nScaling Results:")
        print(f"  Maximum Devices Deployed: {max_devices}")
        print(f"  Final CPU Usage: {final_metrics['cpu_percent']:.2f}%")
        print(f"  Final Memory Usage: {final_metrics['memory_percent']:.2f}%")
        print(f"  Final Memory Available: {final_metrics['memory_available_gb']:.2f} GB")
        print(f"  Final Network Connections: {final_metrics['network_connections']}")
        print(f"  Running Containers: {final_metrics['running_containers']}")
        
        # Deployment performance analysis
        total_deployment_time = sum(d['deployment_time'] for d in self.scaling_data)
        avg_deployment_time = total_deployment_time / len(self.scaling_data)
        
        print(f"\nDeployment Performance:")
        print(f"  Total Deployment Time: {total_deployment_time:.2f} seconds")
        print(f"  Average Batch Time: {avg_deployment_time:.2f} seconds")
        print(f"  Devices per Second: {max_devices/total_deployment_time:.2f}")
        
        # Resource utilization analysis
        cpu_usage = [d['cpu_percent'] for d in self.scaling_data]
        memory_usage = [d['memory_percent'] for d in self.scaling_data]
        
        print(f"\nResource Utilization:")
        print(f"  Peak CPU Usage: {max(cpu_usage):.2f}%")
        print(f"  Peak Memory Usage: {max(memory_usage):.2f}%")
        
        # Scalability recommendations
        print(f"\nScalability Recommendations:")
        
        if max(cpu_usage) > 80:
            print("  ⚠️  High CPU usage - consider more CPU cores or reducing device density")
        
        if max(memory_usage) > 80:
            print("  ⚠️  High memory usage - consider more RAM or optimizing containers")
        
        if max_devices < 1000:
            print("  ⚠️  Limited scalability - check system limits and optimization")
        
        # Calculate cost per device
        memory_per_device = (self.system_limits['memory']['total_gb'] * 1024 * 
                           final_metrics['memory_percent'] / 100) / max_devices
        
        print(f"\nResource Efficiency:")
        print(f"  Memory per Device: {memory_per_device:.2f} MB")
        print(f"  CPU per Device: {final_metrics['cpu_percent']/max_devices:.4f}%")
        
        print("\n" + "="*60)

# Usage example
if __name__ == "__main__":
    analyzer = MMTCScalingAnalyzer()
    analyzer.analyze_system_limits()
    theoretical_limit = analyzer.calculate_theoretical_limits()
    
    # Test with conservative limit
    test_limit = min(theoretical_limit, 1000)
    analyzer.test_mmtc_scaling(max_devices=test_limit, batch_size=25)
```

## Resource Requirements Analysis

### Hardware Specifications by Use Case

#### EMBB Requirements
```yaml
Minimum Requirements:
  CPU: Intel i7-9700K / AMD Ryzen 7 3700X (8 cores)
  RAM: 16 GB DDR4-3200
  Storage: 256 GB NVMe SSD
  Network: 1 Gbps Ethernet
  
Recommended Requirements:
  CPU: Intel i9-11900K / AMD Ryzen 9 5900X (12+ cores)
  RAM: 32 GB DDR4-3600
  Storage: 512 GB NVMe SSD (PCIe 4.0)
  Network: 10 Gbps Ethernet

Optimal Requirements:
  CPU: Intel Xeon W-11955M / AMD Threadripper 3970X (32+ cores)
  RAM: 64 GB DDR4-3600 ECC
  Storage: 1 TB NVMe SSD (PCIe 4.0)
  Network: 25 Gbps Ethernet with SR-IOV support
```

#### URLLC Requirements
```yaml
Minimum Requirements:
  CPU: Intel i7-9700K / AMD Ryzen 7 3700X (8 cores)
  RAM: 16 GB DDR4-3200
  Storage: 256 GB NVMe SSD
  Network: 1 Gbps Ethernet (low-latency NIC preferred)
  
Recommended Requirements:
  CPU: Intel i9-11900K / AMD Ryzen 9 5900X (12+ cores)
  RAM: 32 GB DDR4-3600
  Storage: 512 GB NVMe SSD
  Network: 10 Gbps Ethernet with hardware timestamping
  Additional: Real-time capable system
  
Optimal Requirements:
  CPU: Intel Xeon Scalable / AMD EPYC (with real-time features)
  RAM: 64 GB DDR4-3600 ECC
  Storage: 1 TB NVMe SSD
  Network: Dedicated low-latency NIC (Intel X710, Mellanox)
  Additional: Real-time OS, dedicated hardware
```

#### MMTC Requirements
```yaml
Minimum Requirements:
  CPU: Intel i7-9700K / AMD Ryzen 7 3700X (8 cores)
  RAM: 32 GB DDR4-3200
  Storage: 512 GB NVMe SSD
  Network: 1 Gbps Ethernet
  
Recommended Requirements:
  CPU: Intel Xeon W-2295 / AMD Threadripper 3970X (18+ cores)
  RAM: 128 GB DDR4-3600
  Storage: 1 TB NVMe SSD
  Network: 10 Gbps Ethernet
  
Optimal Requirements:
  CPU: Dual Intel Xeon Platinum / AMD EPYC 7742 (64+ cores)
  RAM: 256 GB DDR4-3600 ECC
  Storage: 2 TB NVMe SSD (RAID configuration)
  Network: 25 Gbps Ethernet with multiple interfaces
```

### Resource Monitoring and Alerting Script
```python
#!/usr/bin/env python3
# Resource Monitoring and Alerting System

import psutil
import docker
import time
import json
import smtplib
from email.mime.text import MimeText
from datetime import datetime
import logging

class ResourceMonitor:
    def __init__(self, config_file="monitor_config.json"):
        self.docker_client = docker.from_env()
        self.config = self.load_config(config_file)
        self.alerts_sent = set()
        
        # Setup logging
        logging.basicConfig(
            level=logging.INFO,
            format='%(asctime)s - %(levelname)s - %(message)s',
            handlers=[
                logging.FileHandler('resource_monitor.log'),
                logging.StreamHandler()
            ]
        )
        self.logger = logging.getLogger(__name__)
    
    def load_config(self, config_file):
        """Load monitoring configuration"""
        default_config = {
            "thresholds": {
                "cpu_percent": 80,
                "memory_percent": 85,
                "disk_percent": 90,
                "container_count": 1000
            },
            "alerts": {
                "email_enabled": False,
                "email_smtp": "smtp.gmail.com",
                "email_port": 587,
                "email_user": "",
                "email_password": "",
                "email_recipients": []
            },
            "monitoring": {
                "interval_seconds": 60,
                "use_case_specific": True
            }
        }
        
        try:
            with open(config_file, 'r') as f:
                config = json.load(f)
                # Merge with defaults
                for key in default_config:
                    if key not in config:
                        config[key] = default_config[key]
                return config
        except FileNotFoundError:
            self.logger.info(f"Config file {config_file} not found, using defaults")
            return default_config
    
    def check_system_resources(self):
        """Check current system resource usage"""
        # CPU usage
        cpu_percent = psutil.cpu_percent(interval=1)
        
        # Memory usage
        memory = psutil.virtual_memory()
        
        # Disk usage
        disk = psutil.disk_usage('/')
        
        # Network statistics
        net_io = psutil.net_io_counters()
        
        # Container count
        try:
            container_count = len(self.docker_client.containers.list())
        except:
            container_count = 0
        
        # Load average
        load_avg = psutil.getloadavg()
        
        resource_data = {
            'timestamp': datetime.now().isoformat(),
            'cpu_percent': cpu_percent,
            'memory_percent': memory.percent,
            'memory_available_gb': memory.available / 1024**3,
            'disk_percent': disk.percent,
            'disk_free_gb': disk.free / 1024**3,
            'container_count': container_count,
            'load_average_1m': load_avg[0],
            'load_average_5m': load_avg[1],
            'load_average_15m': load_avg[2],
            'network_bytes_sent': net_io.bytes_sent,
            'network_bytes_recv': net_io.bytes_recv
        }
        
        return resource_data
    
    def check_use_case_specific_resources(self):
        """Check resources for specific 5G use cases"""
        use_case_data = {}
        
        # EMBB resource check
        embb_containers = [c for c in self.docker_client.containers.list() 
                          if 'embb' in c.name.lower()]
        if embb_containers:
            embb_cpu = sum(float(c.stats(stream=False)['cpu_stats']['cpu_usage']['total_usage']) 
                          for c in embb_containers if c.stats(stream=False))
            use_case_data['embb'] = {
                'container_count': len(embb_containers),
                'total_cpu_usage': embb_cpu
            }
        
        # URLLC resource check
        urllc_containers = [c for c in self.docker_client.containers.list() 
                           if 'urllc' in c.name.lower()]
        if urllc_containers:
            use_case_data['urllc'] = {
                'container_count': len(urllc_containers)
            }
        
        # MMTC resource check
        mmtc_containers = [c for c in self.docker_client.containers.list() 
                          if 'mmtc' in c.name.lower()]
        if mmtc_containers:
            use_case_data['mmtc'] = {
                'container_count': len(mmtc_containers)
            }
        
        return use_case_data
    
    def check_thresholds(self, resource_data):
        """Check if any thresholds are exceeded"""
        alerts = []
        thresholds = self.config['thresholds']
        
        if resource_data['cpu_percent'] > thresholds['cpu_percent']:
            alerts.append(f"High CPU usage: {resource_data['cpu_percent']:.1f}%")
        
        if resource_data['memory_percent'] > thresholds['memory_percent']:
            alerts.append(f"High memory usage: {resource_data['memory_percent']:.1f}%")
        
        if resource_data['disk_percent'] > thresholds['disk_percent']:
            alerts.append(f"High disk usage: {resource_data['disk_percent']:.1f}%")
        
        if resource_data['container_count'] > thresholds['container_count']:
            alerts.append(f"High container count: {resource_data['container_count']}")
        
        # Load average check (rough heuristic)
        cpu_cores = psutil.cpu_count()
        if resource_data['load_average_5m'] > cpu_cores * 0.8:
            alerts.append(f"High load average: {resource_data['load_average_5m']:.2f}")
        
        return alerts
    
    def send_alert(self, alerts, resource_data):
        """Send alert notifications"""
        alert_key = "_".join(sorted(alerts))
        
        # Avoid duplicate alerts within 5 minutes
        current_time = time.time()
        if alert_key in self.alerts_sent:
            last_sent = self.alerts_sent[alert_key]
            if current_time - last_sent < 300:  # 5 minutes
                return
        
        self.alerts_sent[alert_key] = current_time
        
        # Log alert
        self.logger.warning(f"Resource alerts: {'; '.join(alerts)}")
        
        # Send email if configured
        if self.config['alerts']['email_enabled']:
            self.send_email_alert(alerts, resource_data)
    
    def send_email_alert(self, alerts, resource_data):
        """Send email alert"""
        try:
            smtp_config = self.config['alerts']
            
            subject = "NetFlux5G Resource Alert"
            body = f"""
NetFlux5G Resource Alert - {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}

ALERTS:
{chr(10).join(f"- {alert}" for alert in alerts)}

CURRENT RESOURCE USAGE:
- CPU: {resource_data['cpu_percent']:.1f}%
- Memory: {resource_data['memory_percent']:.1f}% ({resource_data['memory_available_gb']:.1f} GB available)
- Disk: {resource_data['disk_percent']:.1f}% ({resource_data['disk_free_gb']:.1f} GB free)
- Containers: {resource_data['container_count']}
- Load Average: {resource_data['load_average_1m']:.2f}, {resource_data['load_average_5m']:.2f}, {resource_data['load_average_15m']:.2f}

Please check the system and take appropriate action.
            """
            
            msg = MimeText(body)
            msg['Subject'] = subject
            msg['From'] = smtp_config['email_user']
            msg['To'] = ', '.join(smtp_config['email_recipients'])
            
            with smtplib.SMTP(smtp_config['email_smtp'], smtp_config['email_port']) as server:
                server.starttls()
                server.login(smtp_config['email_user'], smtp_config['email_password'])
                server.send_message(msg)
            
            self.logger.info("Email alert sent successfully")
            
        except Exception as e:
            self.logger.error(f"Failed to send email alert: {e}")
    
    def run_monitoring(self):
        """Run continuous resource monitoring"""
        self.logger.info("Starting NetFlux5G resource monitoring...")
        
        try:
            while True:
                # Check system resources
                resource_data = self.check_system_resources()
                
                # Check use-case specific resources if enabled
                if self.config['monitoring']['use_case_specific']:
                    use_case_data = self.check_use_case_specific_resources()
                    resource_data['use_cases'] = use_case_data
                
                # Check thresholds
                alerts = self.check_thresholds(resource_data)
                
                if alerts:
                    self.send_alert(alerts, resource_data)
                else:
                    self.logger.info(f"System healthy - CPU: {resource_data['cpu_percent']:.1f}%, "
                                   f"Memory: {resource_data['memory_percent']:.1f}%, "
                                   f"Containers: {resource_data['container_count']}")
                
                time.sleep(self.config['monitoring']['interval_seconds'])
                
        except KeyboardInterrupt:
            self.logger.info("Monitoring stopped by user")
        except Exception as e:
            self.logger.error(f"Monitoring error: {e}")

# Usage example and configuration
if __name__ == "__main__":
    # Create sample configuration
    sample_config = {
        "thresholds": {
            "cpu_percent": 80,
            "memory_percent": 85,
            "disk_percent": 90,
            "container_count": 1000
        },
        "alerts": {
            "email_enabled": False,
            "email_smtp": "smtp.gmail.com",
            "email_port": 587,
            "email_user": "your_email@gmail.com",
            "email_password": "your_app_password",
            "email_recipients": ["admin@your-domain.com"]
        },
        "monitoring": {
            "interval_seconds": 60,
            "use_case_specific": True
        }
    }
    
    # Save sample configuration
    with open('monitor_config.json', 'w') as f:
        json.dump(sample_config, f, indent=2)
    
    # Start monitoring
    monitor = ResourceMonitor()
    monitor.run_monitoring()
```

This comprehensive guide provides detailed information about NetFlux5G's limitations, resource requirements, and optimization strategies for implementing 5G use cases. The included tools and scripts help users understand their system's capabilities and optimize performance for their specific use case requirements.