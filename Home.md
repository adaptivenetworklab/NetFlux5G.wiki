# NetFlux5G GUI User Documentation

## Table of Contents

1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
3. [Main Interface Overview](#main-interface-overview)
4. [Component Panel](#component-panel)
5. [Canvas Operations](#canvas-operations)
6. [Tools and Navigation](#tools-and-navigation)
7. [File Operations](#file-operations)
8. [Network Topology Design](#network-topology-design)
9. [5G Components](#5g-components)
10. [Automation and Deployment](#automation-and-deployment)
11. [Monitoring and Analysis](#monitoring-and-analysis)
12. [Keyboard Shortcuts](#keyboard-shortcuts)
13. [Advanced Features](#advanced-features)
14. [Troubleshooting](#troubleshooting)

---

## Introduction

NetFlux5G is a comprehensive graphical network topology editor designed specifically for 5G network simulation and testing. It provides an intuitive drag-and-drop interface for designing complex network topologies, deploying 5G core components, and running network simulations using Mininet and Docker containers.

### Key Features
- Visual 5G network topology design
- Real-time deployment and monitoring
- Integration with Mininet for network simulation
- Docker-based 5G core components
- SDN controller support (ONOS and Ryu)
- Packet capture and analysis
- Automated testing and challenges
- Export capabilities for various formats

---

## Getting Started

### Installation and Launch

1. **System Requirements:**
   - Linux-based operating system (Ubuntu recommended)
   - Python 3.8+
   - Docker and Docker Compose
   - Mininet
   - Containernet (for advanced container networking)

2. **Launching the Application:**
   ```bash
   cd NetFlux5G/netflux5g-editor/src
   python3 main.py
   ```

3. **Command Line Options:**
   - `--no-welcome`: Skip the welcome screen and open main interface directly
   - `--update-templates`: Update template configuration paths only
   - `--skip-cature`: Skip the default capture traffic for each components

### Welcome Screen

When you first launch NetFlux5G, you'll see a welcome screen with the following options:

- **New Topology**: Start with a blank canvas
- **Open Topology**: Load an existing `.nf5g` file
- **Load Example**: Choose from pre-built example topologies:
  - Basic gNB Core topology
  - Multi-RAN deployment
  - SDN topology examples
- **Documentation Links**: Access online resources and tutorials

---

## Main Interface Overview

The NetFlux5G main interface consists of several key areas:

### 1. Menu Bar
- **File**: New, Open, Save, Save As, Export operations
- **Edit**: Cut, Copy, Paste, Undo operations
- **Tools**: Pick, Link, Delete tools
- **View**: Grid toggle, zoom controls
- **Automation**: Run/Stop topology, component management
- **Services**: Database, monitoring, controller deployment
- **Debug**: Debug mode toggle, diagnostic tools

### 2. Toolbar
Quick access buttons for commonly used tools:
- Pick Tool (P)
- Link Tool (L) 
- Delete Tool (D)
- Grid Toggle (G)
- Zoom In/Out (+/-)
- Reset Zoom (0)

### 3. Component Panel (Left Side)
Contains all available network components organized by category:
- **Network Infrastructure**: Host, Router, Switch
- **5G Components**: UE (User Equipment), gNB (Base Station), 5G Core
- **Wireless**: STA (Station), AP (Access Point)
- **Containers**: Docker Host
- **Control**: SDN Controller

### 4. Canvas (Center)
The main design area where you build your network topology:
- Drag and drop components
- Create connections between components
- Zoom and pan for detailed editing
- Grid overlay for precise alignment

### 5. Status Bar (Bottom)
Displays current status, tool information, and helpful messages.

---

## Component Panel

### Available Components

#### Network Infrastructure
- **Host**: Standard network host/client
- **Router**: Network routing device
- **Switch**: Network switching device

#### 5G Network Components
- **UE (User Equipment)**: 5G mobile devices/terminals
- **gNB (Next-Generation NodeB)**: 5G base stations
- **5G Core (VGcore)**: Virtualized 5G core network functions

#### Wireless Components
- **STA (Station)**: WiFi client devices
- **AP (Access Point)**: WiFi access points

#### Container Components
- **Docker Host**: Containerized network functions

#### Control Components
- **Controller**: SDN controllers (ONOS/Ryu)
- **Links**: Network connections between components

### Using Components

1. **Adding Components**: Click on any component in the panel to enter placement mode
2. **Placement**: Click on the canvas where you want to place the component
3. **Configuration**: Double-click on placed components to configure properties
4. **Connecting**: Use the Link Tool to create connections between components

---

## Canvas Operations

### Navigation
- **Pan**: Middle-click and drag to move around the canvas
- **Zoom**: Ctrl + Mouse wheel to zoom in/out
- **Reset View**: Press '0' to reset zoom to default

### Grid System
- **Toggle Grid**: Press 'G' or use the grid button
- **Alignment**: Components snap to grid points for precise placement
- **Spacing**: 35-pixel grid spacing for optimal component layout

### Selection and Manipulation
- **Select**: Use Pick Tool (P) and click on components
- **Move**: Drag selected components to new positions
- **Delete**: Use Delete Tool (D) and click on components to remove
- **Multi-select**: Ctrl+click to select multiple components

### Context Menus
Right-click on components for context-sensitive options:
- Configure properties
- Copy/Cut/Paste
- Delete
- View connections

---

## Tools and Navigation

### Tool Modes

#### Pick Tool (P)
- **Purpose**: Select and move components
- **Usage**: Default tool for general interaction
- **Features**: 
  - Single and multi-selection
  - Drag to move components
  - Access to component properties

#### Link Tool (L)
- **Purpose**: Create connections between components
- **Usage**: 
  1. Select Link Tool
  2. Click on source component
  3. Click on destination component
  4. Link is automatically created
- **Features**:
  - Visual feedback during linking
  - Automatic routing optimization
  - Link property configuration

#### Delete Tool (D)
- **Purpose**: Remove components and links
- **Usage**: Click on any item to delete it
- **Safety**: Automatically cleans up broken connections

### Zoom and View Controls
- **Zoom In**: '+' key or Ctrl+Mouse wheel up
- **Zoom Out**: '-' key or Ctrl+Mouse wheel down
- **Reset Zoom**: '0' key to return to 100%
- **Fit to Window**: Automatically scale to fit all components

---

## File Operations

### File Formats
NetFlux5G uses the `.nf5g` format for saving topologies, which includes:
- Component positions and properties
- Link configurations
- 5G core settings
- Export configurations

### File Menu Operations

#### New Topology
- Creates a blank canvas
- Resets all configurations
- Prompts to save current work if modified

#### Open Topology
- Loads existing `.nf5g` files
- Supports drag-and-drop opening
- Recent files list for quick access

#### Save/Save As
- **Save**: Quick save to current file (Ctrl+S)
- **Save As**: Save with new name/location (Ctrl+Shift+S)
- **Auto-save**: Periodically saves work to prevent data loss

#### Export Options
- **Mininet Scripts**: Export topology as Python Mininet scripts
- **Configuration Files**: Export 5G core configurations
- **Documentation**: Generate topology documentation

---

## Network Topology Design

### Best Practices

#### Component Placement
1. **Logical Grouping**: Group related components together
2. **Layer Separation**: Keep different network layers visually separated
3. **Clear Pathways**: Ensure connection paths are clear and uncluttered
4. **Naming Conventions**: Use consistent, descriptive names for components

#### Connection Design
1. **Minimize Crossings**: Avoid unnecessary link crossings
2. **Logical Flow**: Follow data flow patterns in your design
3. **Redundancy**: Plan for backup connections where needed
4. **Performance**: Consider bandwidth and latency requirements

### Topology Types

#### Basic 5G Topology
- **Components**: UE → gNB → 5G Core
- **Use Case**: Simple 5G connectivity testing
- **Features**: Basic authentication and data connectivity

#### Multi-RAN Deployment
- **Components**: Multiple gNBs, multiple UEs, centralized core
- **Use Case**: Coverage area simulation
- **Features**: Handover testing, load balancing

#### SDN-Enabled Topology
- **Components**: SDN Controller + switches/routers
- **Use Case**: Programmable network testing
- **Features**: Dynamic flow control, network slicing

---

## 5G Components

### User Equipment (UE)

#### Configuration Properties
- **IMSI**: International Mobile Subscriber Identity
- **IP Address**: Network interface configuration
- **APN Settings**: Access Point Name configuration
- **Security**: Authentication parameters
- **QoS**: Quality of Service settings

#### Use Cases
- Mobile device simulation
- IoT device testing
- Performance benchmarking

### gNB (Next-Generation NodeB)

#### Configuration Properties
- **Cell ID**: Unique cell identifier
- **Frequency Bands**: 5G NR frequency configuration
- **Power Settings**: Transmission power levels
- **Coverage Area**: Cell coverage parameters
- **Backhaul**: Core network connectivity

#### Features
- Multiple UE connections
- Beamforming simulation
- Handover support

### 5G Core (VGcore)

#### Core Functions Included
- **AMF**: Access and Mobility Management Function
- **SMF**: Session Management Function
- **UPF**: User Plane Function
- **UDM**: Unified Data Management
- **PCF**: Policy Control Function
- **NRF**: Network Repository Function

#### Configuration
- Network slice definitions
- Policy rules
- User data management
- Service orchestration

---

## Automation and Deployment

### Run All Components

The "Run All" feature provides comprehensive deployment automation:

1. **Controller Deployment**: 
   - Choose between ONOS or Ryu SDN controller
   - Automatic configuration and startup

2. **Database Deployment**:
   - MongoDB for user data storage
   - WebUI for subscriber management

3. **Monitoring Stack**:
   - Prometheus for metrics collection
   - Grafana for visualization

4. **Topology Deployment**:
   - Export to Mininet scripts
   - Container orchestration
   - Network configuration

### Deployment Steps

#### Phase 1: Infrastructure Setup
```
1. Create Docker networks
2. Deploy database containers
3. Deploy monitoring stack
4. Deploy SDN controller
```

#### Phase 2: Core Network Deployment
```
1. Configure 5G core components
2. Start core network functions
3. Establish inter-component communication
4. Validate core network readiness
```

#### Phase 3: RAN Deployment
```
1. Configure gNB parameters
2. Establish backhaul connections
3. Register with core network
4. Enable user plane connectivity
```

#### Phase 4: UE Attachment
```
1. Configure UE parameters
2. Perform network registration
3. Establish data sessions
4. Validate end-to-end connectivity
```

### Manual Component Control

Individual component management:
- **Start/Stop**: Individual component control
- **Restart**: Component restart functionality
- **Logs**: Real-time log viewing
- **Status**: Component health monitoring

---

## Monitoring and Analysis

### Deployment Monitor

After successful topology deployment, the monitoring panel provides:

#### Real-time Metrics
- **Container Status**: Running/stopped state of all containers
- **Resource Usage**: CPU, memory, network utilization
- **Network Connectivity**: Link status and throughput
- **Error Rates**: Packet loss, connection failures

#### Log Viewer
- **Centralized Logging**: Aggregated logs from all components
- **Filtering**: Filter by component, log level, or time range
- **Search**: Full-text search across log entries
- **Export**: Save logs for offline analysis

### Packet Capture

#### Wireshark Integration
- **Live Capture**: Real-time packet monitoring
- **Protocol Analysis**: 5G protocol dissection
- **Traffic Patterns**: Identify communication flows
- **Performance Analysis**: Latency and throughput measurement

#### Capture Configuration
- **Interface Selection**: Choose monitoring interfaces
- **Filter Rules**: Apply capture filters
- **File Output**: Save captures for later analysis

### Performance Monitoring

#### Grafana Dashboard
- **Network Topology View**: Visual network status
- **Time-series Metrics**: Historical performance data
- **Alerting**: Automated threshold-based alerts
- **Custom Dashboards**: Create application-specific views

---

## Keyboard Shortcuts

### General Navigation
| Shortcut | Action |
|----------|--------|
| P | Pick Tool |
| L | Link Tool |
| D | Delete Tool |
| G | Toggle Grid |
| ESC | Cancel current operation/Pick Tool |

### Zoom and View
| Shortcut | Action |
|----------|--------|
| + | Zoom In |
| - | Zoom Out |
| 0 | Reset Zoom |
| Ctrl + Mouse Wheel | Zoom In/Out |
| Middle Click + Drag | Pan Canvas |

### File Operations
| Shortcut | Action |
|----------|--------|
| Ctrl + N | New Topology |
| Ctrl + O | Open Topology |
| Ctrl + S | Save |
| Ctrl + Shift + S | Save As |

### Edit Operations
| Shortcut | Action |
|----------|--------|
| Ctrl + X | Cut |
| Ctrl + C | Copy |
| Ctrl + V | Paste |
| Delete | Delete Selected |

### Automation
| Shortcut | Action |
|----------|--------|
| F5 | Run Topology |
| F6 | Stop Topology |
| Ctrl + F5 | Run All Components |
| Ctrl + F6 | Stop All Components |

### Debug Mode
| Shortcut | Action |
|----------|--------|
| Ctrl + Shift + D | Toggle Debug Mode |
| Ctrl + Shift + C | Clear Debug Output |
| Ctrl + Shift + I | Show Debug Info |

---

## Advanced Features

### Template System

#### Pre-built Templates
NetFlux5G includes several ready-to-use templates:
- **Basic 5G**: Simple UE-gNB-Core topology
- **Multi-Cell**: Multiple gNB deployment
- **Edge Computing**: MEC-enabled topology
- **Network Slicing**: Multiple slice configuration

#### Custom Templates
Create your own templates by:
1. Designing the topology
2. Configuring all components
3. Saving as template
4. Sharing with team members

### Challenge System

#### Educational Challenges
Built-in challenges for learning:
- **Basic Connectivity**: Establish UE-to-Internet connectivity
- **Handover Testing**: Implement seamless handover
- **QoS Configuration**: Configure different service levels
- **Security Setup**: Implement 5G security features

#### Challenge Modes
- **Guided**: Step-by-step instructions
- **Assessment**: Automatic validation
- **Sandbox**: Free exploration mode

### Export Capabilities

#### Mininet Export
Export topologies as executable Mininet scripts:
- **Python Scripts**: Complete runnable topology
- **Configuration Files**: 5G core configurations
- **Helper Scripts**: Automation and testing scripts

#### Documentation Export
Generate comprehensive documentation:
- **Network Diagrams**: Visual topology representation
- **Configuration Tables**: Component parameter lists
- **Test Procedures**: Validation step documentation

### Docker Integration

#### Container Management
- **Automated Building**: Build custom container images
- **Version Control**: Manage different component versions
- **Resource Allocation**: Configure CPU and memory limits
- **Network Isolation**: Separate container networks

#### Service Orchestration
- **Docker Compose**: Multi-container application deployment
- **Health Checks**: Automatic service health monitoring
- **Scaling**: Horizontal service scaling
- **Load Balancing**: Traffic distribution across instances

---

## Troubleshooting

### Common Issues

#### Application Startup Problems

**Issue**: Application fails to start
**Solutions**:
1. Check Python dependencies: `pip install -r requirements.txt`
2. Verify Qt5 installation: `sudo apt-get install python3-pyqt5`
3. Check file permissions in the installation directory
4. Run with debug mode: `python3 main.py` and check console output

**Issue**: UI elements not loading correctly
**Solutions**:
1. Verify all `.ui` files are present in `gui/ui/` directory
2. Check icon files in `gui/Icon/` directory
3. Restart application with `--no-welcome` flag
4. Clear Python cache: `rm -rf __pycache__/`

#### Component Placement Issues

**Issue**: Components not placing on canvas
**Solutions**:
1. Ensure Pick Tool is selected before placing components
2. Check if canvas is properly initialized
3. Try resizing the main window
4. Toggle grid on/off to refresh canvas

**Issue**: Components appear outside visible area
**Solutions**:
1. Use Reset Zoom (0) to center view
2. Pan with middle-click to find components
3. Check scene boundaries in debug mode
4. Restart application if scene is corrupted

#### Connection Problems

**Issue**: Links not creating between components
**Solutions**:
1. Verify Link Tool is selected
2. Ensure both components are valid connection endpoints
3. Check that components are not overlapping
4. Try creating connection from different anchor points

**Issue**: Broken links after moving components
**Solutions**:
1. Use automatic link cleanup feature
2. Manually recreate broken connections
3. Check component positioning
4. Validate link endpoints

#### Deployment Issues

**Issue**: Docker containers not starting
**Solutions**:
1. Check Docker service status: `sudo systemctl status docker`
2. Verify user permissions: `sudo usermod -aG docker $USER`
3. Check available disk space
4. Restart Docker service: `sudo systemctl restart docker`

**Issue**: 5G core components failing to communicate
**Solutions**:
1. Verify network configuration
2. Check firewall settings
3. Validate container network connectivity
4. Review component logs for specific errors

**Issue**: Mininet topology export fails
**Solutions**:
1. Check Mininet installation: `sudo mn --test pingall`
2. Verify topology validity before export
3. Check component configurations
4. Ensure no conflicting processes are running

### Debug Mode

Enable debug mode for detailed troubleshooting:

1. **Activation**: Press `Ctrl+Shift+D` or use Debug menu
2. **Console Output**: Monitor terminal for detailed messages
3. **Component Status**: View internal component states
4. **Network Debugging**: Trace network communications
5. **Performance Metrics**: Monitor resource usage

### Log Files

Application logs are stored in:
- **Application Logs**: `logs/netflux5g.log`
- **Container Logs**: Available through monitoring panel
- **Mininet Logs**: `logs/mininet/`
- **Export Logs**: `logs/export/`

### Getting Help

#### Built-in Help
- **Tooltips**: Hover over buttons and components for help
- **Status Messages**: Monitor status bar for guidance
- **Context Menus**: Right-click for context-sensitive options

#### Online Resources
- **Documentation**: Official documentation portal
- **Community Forum**: User community and support
- **Issue Tracker**: Report bugs and request features
- **Video Tutorials**: Step-by-step usage guides

#### Support Channels
- **Email Support**: Technical support team
- **Live Chat**: Real-time assistance during business hours
- **Training Sessions**: Scheduled group training sessions
- **Consultation**: Custom deployment assistance

---

## Conclusion

NetFlux5G provides a comprehensive platform for 5G network design, simulation, and testing. This documentation covers the essential features and workflows needed to effectively use the application. For advanced usage scenarios and custom integrations, refer to the developer documentation and API reference guides.

The application continues to evolve with new features and improvements based on user feedback and technological advances in 5G networking. Regular updates ensure compatibility with the latest standards and tools in the networking ecosystem.

For the most current information and updates, always refer to the official NetFlux5G documentation portal and community resources.

---

*This documentation is current as of the latest NetFlux5G release. Features and interfaces may vary in different versions.*
