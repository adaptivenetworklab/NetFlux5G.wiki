# NetFlux5G SDN Controllers Documentation

## Overview

NetFlux5G provides integrated Software-Defined Networking (SDN) controller support through two popular SDN controllers: **Ryu** and **ONOS**. These controllers enable centralized network management, traffic control, and programmable network behavior for your 5G network topologies.

## Supported Controllers

### 1. Ryu Controller
A component-based SDN framework written in Python that provides a well-defined API for creating custom network applications.

### 2. ONOS Controller
Open Network Operating System - a carrier-grade SDN controller designed for high availability, performance, and scale-out.

---

## Features

### Common Features
- **Containerized Deployment**: Both controllers run in Docker containers for isolation and portability
- **Network Integration**: Automatic integration with NetFlux5G network topology
- **Conflict Prevention**: Automatic detection and resolution of controller conflicts
- **Status Monitoring**: Real-time status monitoring and container management
- **One-Click Deployment**: Simple GUI-based deployment and management

### Ryu Controller Features
- **Simple Learning Switch**: Default application with STP (Spanning Tree Protocol) support
- **OpenFlow Support**: OpenFlow 1.3 protocol support
- **Python-based**: Easy to extend and customize with Python applications
- **REST API**: Built-in REST API for network management
- **Lightweight**: Minimal resource footprint

### ONOS Controller Features
- **High Availability**: Designed for carrier-grade deployments
- **Distributed Architecture**: Clustering support for scalability
- **Rich GUI**: Web-based graphical user interface
- **CLI Access**: Command-line interface for advanced management
- **Application Ecosystem**: Rich set of built-in applications
- **Multi-Protocol Support**: OpenFlow, OVSDB, and other southbound protocols

---

## Architecture

### Network Architecture
```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   NetFlux5G     │    │   SDN Controller │    │    Network      │
│   Topology      │◄──►│  (Ryu or ONOS)   │◄──►│   Switches      │
│   Manager       │    │                  │    │   (OpenFlow)    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Docker        │    │   netflux5g      │    │   Mininet       │
│   Container     │    │   Network        │    │   Topology      │
│   Runtime       │    │   (Bridge)       │    │   Execution     │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

### Container Architecture
- **Base Images**: 
  - Ryu: `adaptive/ryu:latest` (Python 3.9 + Ryu framework)
  - ONOS: `adaptive/onos:latest` (Ubuntu 20.04 + ONOS 2.7.0 + OpenJDK 11)
- **Network**: All containers connect to `netflux5g` Docker bridge network
- **Port Mapping**: Exposed ports for external access and inter-container communication

---

## API Reference

### ControllerManager Class

The main interface for controller operations in NetFlux5G.

#### Constructor
```python
controller_manager = ControllerManager(main_window)
```

#### Ryu Controller Methods

##### `deployRyuController()`
Deploys the Ryu SDN controller container.

**Features:**
- Checks for existing controller conflicts (stops ONOS if running)
- Builds `adaptive/ryu:latest` image if not present
- Creates container with proper network configuration
- Maps OpenFlow ports (6633, 6653)

**Container Configuration:**
- **Image**: `adaptive/ryu:latest`
- **Container Name**: `netflux5g-ryu-controller`
- **Network**: `netflux5g`
- **Exposed Ports**: 
  - `6633:6633` - OpenFlow 1.0 (legacy)
  - `6653:6653` - OpenFlow 1.3+ (standard)
- **Default Application**: `ryu.app.simple_switch_stp_13`

**Usage:**
```python
# GUI Access
automation_menu -> Deploy Ryu Controller

# Programmatic Access
main_window.controller_manager.deployRyuController()
```

##### `stopRyuController()`
Stops and removes the Ryu controller container.

**Features:**
- Graceful container shutdown
- Container removal and cleanup
- Network disconnection

**Usage:**
```python
# GUI Access
automation_menu -> Stop Ryu Controller

# Programmatic Access
main_window.controller_manager.stopRyuController()
```

#### ONOS Controller Methods

##### `deployOnosController()`
Deploys the ONOS SDN controller container.

**Features:**
- Checks for existing controller conflicts (stops Ryu if running)
- Builds `adaptive/onos:latest` image if not present
- Creates container with comprehensive port mapping
- Configures default applications and cluster settings

**Container Configuration:**
- **Image**: `adaptive/onos:latest`
- **Container Name**: `netflux5g-onos-controller`
- **Network**: `netflux5g`
- **Exposed Ports**:
  - `6653:6653` - OpenFlow (Southbound)
  - `6640:6640` - OVSDB (Database)
  - `8181:8181` - Web GUI
  - `8101:8101` - CLI/SSH
  - `9876:9876` - Inter-cluster communication
- **Default Applications**: GUI, drivers, forwarding, host discovery, LLDP, OpenFlow

**Usage:**
```python
# GUI Access
automation_menu -> Deploy ONOS Controller

# Programmatic Access
main_window.controller_manager.deployOnosController()
```

##### `stopOnosController()`
Stops and removes the ONOS controller container.

**Usage:**
```python
# GUI Access
automation_menu -> Stop ONOS Controller

# Programmatic Access
main_window.controller_manager.stopOnosController()
```

#### Status Methods

##### `getOnosControllerStatus()`
Returns the current status of the ONOS controller.

**Returns:**
```python
{
    'status': 'running|stopped|not_deployed|unknown',
    'container_name': 'netflux5g-onos-controller',
    'details': 'Detailed status string'
}
```

**Usage:**
```python
status = main_window.controller_manager.getOnosControllerStatus()
if status['status'] == 'running':
    print(f"ONOS is running: {status['details']}")
```

### Internal Worker Classes

#### `ControllerDeploymentWorker`
Background thread worker for controller operations.

**Signals:**
- `progress_updated(int)` - Progress percentage (0-100)
- `status_updated(str)` - Current operation status
- `operation_finished(bool, str)` - Completion signal (success, message)

**Operations:**
- `'deploy'` - Deploy controller container
- `'stop'` - Stop and remove controller container

---

## Configuration

### Ryu Controller Configuration

#### Dockerfile Configuration
```dockerfile
FROM python:3.9-bullseye
WORKDIR /usr/src/app

# Install system dependencies
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    net-tools iputils-ping gcc python-dev libffi-dev \
    libssl-dev libxml2-dev libxslt1-dev zlib1g-dev git

# Clone and install Ryu
RUN git clone https://github.com/faucetsdn/ryu.git
WORKDIR /usr/src/app/ryu
RUN pip install .

# Expose OpenFlow ports
EXPOSE 8080 6633 6653

# Default application
CMD ["ryu-manager", "ryu.app.simple_switch_stp_13"]
```

#### Default Applications
- **simple_switch_stp_13**: Learning switch with Spanning Tree Protocol support
- **REST API**: Available on port 8080 for external integration

### ONOS Controller Configuration

#### Dockerfile Configuration
```dockerfile
FROM ubuntu:20.04

# Install Java 11 and dependencies
RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt install \
    wget git zip curl unzip openjdk-11-jdk -y

# Install ONOS 2.7.0
ENV ONOS_VERSION=2.7.0
WORKDIR /opt/
RUN wget -c https://repo1.maven.org/maven2/org/onosproject/onos-releases/$ONOS_VERSION/onos-$ONOS_VERSION.tar.gz && \
    tar xzf onos-$ONOS_VERSION.tar.gz && \
    mv onos-$ONOS_VERSION onos

# Configure default applications
ENV ONOS_APPS=org.onosproject.gui2,org.onosproject.drivers,org.onosproject.proxyarp,org.onosproject.fwd,org.onosproject.hostprovider,org.onosproject.lldpprovider,org.onosproject.optical-model,org.onosproject.openflow

# Expose required ports
EXPOSE 6653 6640 8181 8101 9876

CMD ["/opt/onos/bin/onos-service", "start"]
```

#### Default Applications
- **GUI2**: Modern web-based graphical interface
- **Drivers**: Device drivers for various network equipment
- **ProxyARP**: ARP proxy functionality
- **Forward**: Reactive forwarding application
- **Host Provider**: Host discovery and tracking
- **LLDP Provider**: Link Layer Discovery Protocol support
- **Optical Model**: Support for optical networks
- **OpenFlow**: OpenFlow protocol support

---

## Usage Examples

### Basic Controller Deployment

#### Deploy Ryu Controller
```python
# Check if controller is needed
if not main_window.controller_manager._is_controller_running("netflux5g-ryu-controller"):
    # Deploy Ryu controller
    main_window.controller_manager.deployRyuController()
    
    # Wait for deployment to complete
    while not main_window.controller_manager._is_controller_running("netflux5g-ryu-controller"):
        time.sleep(1)
    
    print("Ryu controller is now running")
```

#### Deploy ONOS Controller
```python
# Deploy ONOS with status monitoring
main_window.controller_manager.deployOnosController()

# Monitor deployment status
def check_status():
    status = main_window.controller_manager.getOnosControllerStatus()
    print(f"ONOS Status: {status['status']}")
    if status['status'] == 'running':
        print("ONOS Web GUI available at: http://localhost:8181/onos/ui")
        print("ONOS CLI available at: ssh -p 8101 onos@localhost")
```

### Integration with Network Topology

#### Configure Switches for Controller
```python
# Configure OpenFlow switches to connect to controller
def configure_mininet_for_controller(controller_ip="127.0.0.1", controller_port="6653"):
    # This is handled automatically by NetFlux5G's Mininet export
    # The exporter configures switches with:
    # - Controller IP: container IP in netflux5g network
    # - Controller Port: 6653 (OpenFlow 1.3)
    # - Protocol: OpenFlow 1.3
    pass
```

### Controller Switching

#### Switch from Ryu to ONOS
```python
# NetFlux5G automatically handles controller conflicts
# When deploying ONOS while Ryu is running:

# 1. User confirms controller switch
# 2. Ryu controller is automatically stopped
# 3. ONOS controller is deployed
# 4. Existing topology maintains connectivity

main_window.controller_manager.deployOnosController()
# Will prompt to stop Ryu if running
```

---

## Access Information

### Ryu Controller Access

#### OpenFlow Endpoints
- **Controller IP**: Container IP in `netflux5g` network
- **OpenFlow 1.0 Port**: 6633
- **OpenFlow 1.3+ Port**: 6653
- **REST API Port**: 8080

#### REST API Examples
```bash
# Get switch list
curl -X GET http://localhost:8080/stats/switches

# Get flow entries
curl -X GET http://localhost:8080/stats/flow/1

# Get port statistics
curl -X GET http://localhost:8080/stats/port/1
```

### ONOS Controller Access

#### Web GUI Access
- **URL**: `http://localhost:8181/onos/ui`
- **Default Credentials**: `onos/rocks`
- **Features**: Topology view, flow management, device management

#### CLI Access
```bash
# SSH to ONOS CLI
ssh -p 8101 onos@localhost

# Common CLI commands
onos> apps -a                    # List all applications
onos> devices                    # List connected devices
onos> links                      # List discovered links
onos> hosts                      # List discovered hosts
onos> flows                      # List flow rules
```

#### REST API Access
- **Base URL**: `http://localhost:8181/onos/v1/`
- **Authentication**: Basic auth (onos/rocks)

```bash
# Get devices
curl -u onos:rocks http://localhost:8181/onos/v1/devices

# Get topology
curl -u onos:rocks http://localhost:8181/onos/v1/topology

# Get applications
curl -u onos:rocks http://localhost:8181/onos/v1/applications
```

---

## Troubleshooting

### Common Issues

#### Controller Not Starting
**Symptoms**: Container starts but controller is not accessible
**Solutions**:
1. Check container logs: `docker logs netflux5g-ryu-controller`
2. Verify port availability: `netstat -tlnp | grep 6653`
3. Check Docker network: `docker network inspect netflux5g`

#### Port Conflicts
**Symptoms**: Cannot start controller, port already in use
**Solutions**:
1. Stop conflicting services: `sudo netstat -tlnp | grep :6653`
2. Use different ports in container mapping
3. Restart Docker daemon if needed

#### Network Connectivity Issues
**Symptoms**: Switches cannot connect to controller
**Solutions**:
1. Verify netflux5g network exists: `docker network ls`
2. Check container IP: `docker inspect netflux5g-ryu-controller`
3. Test connectivity: `docker exec netflux5g-ryu-controller ping <switch_ip>`

#### Controller Conflicts
**Symptoms**: Cannot deploy second controller
**Solutions**:
- NetFlux5G automatically resolves conflicts
- Always stop one controller before starting another
- Use the GUI prompts to confirm controller switching

### Debug Commands

#### Container Debugging
```bash
# Check container status
docker ps | grep controller

# View container logs
docker logs netflux5g-ryu-controller -f
docker logs netflux5g-onos-controller -f

# Execute commands in container
docker exec -it netflux5g-ryu-controller bash
docker exec -it netflux5g-onos-controller bash

# Check network connectivity
docker exec netflux5g-ryu-controller netstat -tlnp
docker exec netflux5g-onos-controller ss -tlnp
```

#### Network Debugging
```bash
# Inspect netflux5g network
docker network inspect netflux5g

# Check container IP addresses
docker exec netflux5g-ryu-controller hostname -I
docker exec netflux5g-onos-controller hostname -I

# Test OpenFlow connectivity
telnet <controller_ip> 6653
```

### Log Analysis

#### Ryu Controller Logs
```bash
# Monitor Ryu application logs
docker logs netflux5g-ryu-controller -f

# Common log patterns:
# - "loading app ryu.app.simple_switch_stp_13" - Application loaded
# - "connected socket" - Switch connected
# - "hello ev" - OpenFlow handshake
```

#### ONOS Controller Logs
```bash
# Monitor ONOS logs
docker logs netflux5g-onos-controller -f

# Access detailed logs inside container
docker exec -it netflux5g-onos-controller tail -f /opt/onos/log/karaf.log

# Common log patterns:
# - "ApplicationManager - Application org.onosproject.* has been activated"
# - "OpenFlowControllerImpl - Switch connected"
# - "DeviceManager - Device added"
```

---

## Integration with NetFlux5G

### Topology Export Integration
- Controllers are automatically configured as the control plane for exported Mininet topologies
- OpenFlow switches in the topology automatically connect to the active controller
- Controller IP and port information is embedded in generated scripts

### Automation Integration
- Controllers can be deployed as part of the "Run All" automation sequence
- Status monitoring integration with NetFlux5G's deployment monitor
- Automatic cleanup when stopping all services

### GUI Integration
- Menu items: **Automation** → **Deploy/Stop Ryu Controller** / **Deploy/Stop ONOS Controller**
- Progress dialogs with real-time status updates
- Conflict resolution dialogs for controller switching
- Status indicators in the main interface

---

## Best Practices

### Development Workflow
1. **Design Topology**: Create your network topology in NetFlux5G
2. **Choose Controller**: Select Ryu for simple scenarios or ONOS for complex deployments
3. **Deploy Controller**: Use GUI to deploy the chosen controller
4. **Export Topology**: Generate Mininet script with controller integration
5. **Test and Monitor**: Use controller interfaces to monitor and manage traffic

### Production Considerations
- **Resource Management**: ONOS requires more memory and CPU than Ryu
- **Scalability**: ONOS supports clustering for large deployments
- **Security**: Change default passwords for production use
- **Monitoring**: Use controller logs and NetFlux5G monitoring for health checks
- **Backup**: Export controller configurations for disaster recovery

### Performance Optimization
- **Container Resources**: Allocate appropriate CPU/memory limits
- **Network Tuning**: Use dedicated networks for control traffic
- **Application Selection**: Enable only required ONOS applications
- **Flow Table Optimization**: Monitor and optimize flow rule installations

---

## Version Information

- **Ryu Version**: Latest from GitHub (faucetsdn/ryu)
- **ONOS Version**: 2.7.0
- **OpenFlow Support**: 1.0, 1.3, 1.4, 1.5
- **Java Version**: OpenJDK 11 (ONOS)
- **Python Version**: 3.9 (Ryu)

---

## Contributing

To extend controller functionality:
1. Modify Dockerfiles in `src/automation/ryu-controller/` or `src/automation/onos-controller/`
2. Update `ControllerManager` class for new features
3. Add new applications or configurations as needed
4. Test with NetFlux5G topology integration

For more information, refer to:
- [Ryu Documentation](https://ryu.readthedocs.io/)
- [ONOS Documentation](https://docs.onosproject.org/)
- [OpenFlow Specification](https://opennetworking.org/software-defined-standards/specifications/)
