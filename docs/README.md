# V-Contour Dual-Therapy System

A sophisticated **Automated Vacuum Stimulation Device** - an electromechanical system that applies controlled vacuum pressure to the vulva/clitoris for inducing sexual arousal and orgasm. Designed as a "hands-free" device that automatically brings a user to climax through precisely controlled vacuum patterns.

---

## 📖 [**View Full Documentation →**](https://morrisraybrooks.github.io/apps/V-Contour_System_Documentation.html)

The complete system documentation is available as an interactive webpage with:
- Detailed hardware specifications and diagrams
- Complete 7-phase Automated Orgasm Pattern breakdowns
- Safety systems and pressure monitoring
- Software architecture and GPIO configuration
- Pattern customization and creation guides

---

## Quick Overview

Built with Qt on Raspberry Pi 4 with a 50-inch HDMI display and modern **libgpiod v2.2.1** for reliable, future-proof GPIO control.

![V-Contour system overview: Raspberry Pi, drivers, sensors, cup](images/system-overview.svg)

## 🔑 Critical Differentiator: Active Engorgement

> **Commercial air-pulse toys (Womanizer, Satisfyer, LELO) only provide oscillating pressure waves for stimulation—they CANNOT create sustained vacuum for tissue engorgement.** They rely on natural arousal (5-15 minutes) to engorge the clitoris before/during use.

**The A-Contour dual-chamber system separates these functions:**

| Chamber | Valve Control | Capability |
|---------|---------------|------------|
| **Outer A-seal (A-legs)** | SOL1/SOL2 | Sustained vacuum (30-50 mmHg) for vulva/labia engorgement |
| **Clitoral cylinder (A-apex)** | SOL4/SOL5 | Sustained vacuum for clitoral engorgement **OR** oscillating air-pulse (5-13 Hz) for stimulation |

**This allows the A-Contour to actively induce clitoral erection/engorgement in 15-30 seconds, rather than waiting for natural arousal to occur.**

### Active Engorgement Benefits:
1. **Faster arousal**: Engorge the clitoris BEFORE beginning air-pulse stimulation
2. **Maintained engorgement**: Sustained outer vacuum keeps tissue engorged throughout the session
3. **Faster orgasm**: Optimal clitoral erection from the start reduces time to climax
4. **Enhanced sensitivity**: Engorged tissue has ~8,000 nerve endings more exposed
5. **Consistent response**: Does not rely on the user's natural arousal state
6. **Dual-mode flexibility**: Can switch between engorgement and stimulation dynamically

## 🔺 A-Contour Cup Design

The current cup is the **two-part cup** — design files in
[`hardware/cup/`](../hardware/cup/), design repo
<https://github.com/morrisraybrooks/VacuumCup_Design>.

It is **two parts**: a horseshoe **shell** that seals on the labia majora, and an
**interchangeable clitoral insert** that drops through a bore at the front apex.
Both parts share one bore, seat and collar, so the clitoral part can be swapped
without remaking the shell. Two separate vacuum zones, as before.

![Two-part cup, clear](../hardware/cup/renders/clear_hero.png)

Every drawing below is sliced from the real `Shell.stl`, `Chamber.stl` and
`LegCavity.stl` (the leg zone's air as a solid), so the shapes, the sizes and the
coloured air regions are the model's, not drawn by hand.

![Two-part cup — footprint on the body](images/cup-footprint.svg)

![Side cuts: along a leg, and on the middle line](images/cup-side-cut.svg)

![Cuts across the legs and through the insert](images/cup-cross-cuts.svg)

### Where it sits on the body

The cup rendered in acrylic standing on an anatomy illustration. The picture is
a textured plane in the scene at the skin plane, not a backdrop pasted on
afterwards, so the acrylic genuinely refracts it — the tissue bends where it
passes under the rim, through 3.5 mm of wall at IOR 1.52.

The glass is lightly tinted on purpose. Rendered perfectly clear, the cup was
nearly invisible: a 3.5 mm wall and an empty gap transmit the same, so there
were no edges to see. The tint is a volume absorption inside the solid, so how
dark a region goes depends on how far light travels through it — the wall, the
rim and every curved edge come out darker than the open middle. The outline is
therefore the geometry's own, not a drawn-on edge.

![The cup in clear acrylic, standing on the anatomy](images/cup-on-anatomy.png)

Scale is 5.20 px/mm, fixed by laying the cup's own 124 mm apex-to-tip length
between the clitoral glans and the posterior commissure. The flat overlay below
shows the same fit measured: leg centres 76 mm apart, and the 15.5 mm open
channel running clear of the urethra and the vaginal opening.

![The cup's footprint measured against the anatomy](images/cup-fit-outline.jpg)

This shows the cup's parts landing where they are meant to. It does not prove
the cup fits a person: the illustration is a teaching drawing and is not to
scale with itself. One tape measure across the labia majora, and from the glans
to the vaginal opening, replaces the assumption. The background illustration is
watermarked *3D Anatomy Studio* and is not our artwork; it is used here as
design reference.

More angles, the shell on its own, and the size ladder that fixed the scale are
in [`hardware/cup/renders/on_anatomy/`](../hardware/cup/renders/on_anatomy/) and
[`hardware/cup/overlays/`](../hardware/cup/overlays/).

Where the shape came from — the concept art, the closed design that was
abandoned, and the commercial pumps it had to beat — is in
[design-history.md](design-history.md).

### Physical specifications (two-part cup)

| Parameter | Value | Notes |
|---|---|---|
| Shell | 120.2 × 147.4 × 55.8 mm | 4.73 × 5.80 × 2.20 in |
| Leg zone air volume | 330.2 cm³ | both legs connected around the arch |
| Clitoral insert — corona chamber | 38.0 × 38.0 × 75.8 mm, 30.2 cm³ inside | glans form: shaft, sulcus, corona ring, tapered tip |
| Clitoral insert — plain cylinder | 30.0 × 30.0 × 61.8 mm, 16.0 cm³ inside | straight tube, domed top |
| Shell wall | 3.5 mm | |
| Bore / seat | 25.4 mm outside, 20.0 mm clear bore | identical on both inserts, so they interchange |
| Open channel, rear mouth | 32.4 mm clear | measured off the model at the skin |
| Open channel, at the middle | 15.5 mm clear | narrows to about 10 mm near the apex |
| Gap between the swept leg bands | 47.6 mm | at 11° leg swing. This is the build report's "rear gap": it is band to band and ignores the bulge at the leg tips, so the real opening is the 32.4 mm above |
| Watertight | Shell, cylinder and chamber all pass | 0 non-manifold edges, checked every build |

### Two things it adds

- **Rim height curve.** The sealing rim no longer has to lie in a flat plane; it
  can drop at the rear and rise at the apex to follow the body.
- **A measured seal check.** `anatomy.py` builds a soft-tissue reference and the
  Blender sidebar reports the gap under the rim on every rebuild:

  | Rim | Mean gap | Worst | Off the tissue |
  |---|---|---|---|
  | Flat | 1.83 mm | 6.23 mm | 72% of its length |
  | Curved to fit | 0.71 mm | 3.74 mm | 28% |

  The tissue reference dimensions are assumptions, not measurements, so treat
  this as a way to compare one rim against another rather than an absolute.

### Still outstanding

**Neither zone has a port yet**, so the two-part cup holds no vacuum as it
stands — see [`hardware/cup/PORTS.md`](../hardware/cup/PORTS.md) for the
lumen and barb sizes it has to meet. It also has no vent flaps and no silicone
seal lip; the rim is rigid. The retired one-piece cup_020 had all three; it has
been removed from the repository, so what it did is recorded in
[`hardware/cup/PORTS.md`](../hardware/cup/PORTS.md) and in
[cup cleaning & entrapment safety](cup-cleaning-and-entrapment-safety.md).

### Problems with Traditional Dome Cups

| Problem | Description |
|---------|-------------|
| **Poor Anatomical Fit** | Generic dome shape doesn't match vulva anatomy |
| **Single Chamber Limitation** | Cannot provide both attachment AND targeted clitoral stimulation |
| **Fluid Trapping** | Closed design traps fluids (urine, vaginal secretions, ejaculate) inside |
| **No Access** | Blocks urethra and vaginal opening, preventing simultaneous play |
| **Uniform Suction** | Cannot replicate localized oral stimulation sensations |

### The Three Parts of the A

| Part | Where | Valves | What it does |
|------|-------|--------|--------------|
| **Leg chamber** (blue) | The two legs of the "A", joined over the top | SOL1 vacuum / SOL2 vent | Steady 30–50 mmHg on the labia: swells them (engorgement) and holds the cup on. The AVL sensor on this line watches for the cup coming loose. |
| **Clitoral chamber** (orange) | At the apex, shaped like a glans + shaft | SOL4 vacuum / SOL5 vent | Its own vacuum: steady to engorge the clitoris, **or** 5–13 Hz air pulses to stimulate it. |
| **Open channel** (green) | Between the legs | none | No vacuum and no plastic over it. The urethra and vaginal opening stay out of the suction, and fluids drain out. |

The clitoral insert is a **30 mm shaft** with a **38 mm corona** above it, **75.8 mm**
tall and **30.2 cm³** inside, swapped for a **plain 30 mm cylinder** when the corona
is not wanted. It is a separate part passing through a 25.4 mm bore at the apex,
so the leg air wraps right around its base. The hood retractor ridge the old
one-piece cup carried has not been built on it yet.

### Open-Channel Design Benefits

| Benefit | Description |
|---------|-------------|
| **Hygiene** | Fluids (urine, vaginal lubrication, ejaculate) drain away from vacuum system |
| **Squirting-Compatible** | Female ejaculation doesn't contaminate vacuum lines or components |
| **Urethral Access** | Enables simultaneous urethral sounding while vacuum is active |
| **Vaginal Access** | Allows insertable toys (vibrators, dildos) during vacuum therapy |
| **Easy Cleanup** | Vacuum hoses remain dry; only the cup needs cleaning |

### Materials

Not yet chosen for the two-part cup; these are the targets carried over.

- **Shell and insert**: clear, so placement can be seen — the renders above are acrylic
- **Seal lip**: platinum-cure silicone. **Not built yet**: the rim is rigid
- **Compliance targets**: ISO 10993 biocompatible materials, ISO 80369-7 Luer connections
- **Pressure**: controller hard cap 75 mmHg. The two-part cup has **not** been pressure tested, because it has no ports to test through

### Safety

- **The corona is wider than the shaft (an undercut)**, 38 mm over 30 mm. Before removing the cup, vent **both** zones, wait for the swelling to go down, and never pull it off under vacuum. **There is no manual vent on this cup yet**, so there is at present no way to do that without the controller. The **plain cylinder insert has no undercut** and is the safer of the two.
- **Pulling the insert out of the shell is not a release.** The tissue is held by the insert, not by the shell.
- **Deep chamber.** How far the clitoris is drawn in depends on vacuum **and time** — start low and short.
- Details: [cup cleaning & entrapment safety](cup-cleaning-and-entrapment-safety.md) and [clitoral chamber sizing research](clitoral-chamber-sizing-research.md).

### Why A-Shape vs. Commercial Air-Pulse Toys

| Feature | Commercial Toys (Womanizer, Satisfyer) | A-Contour System |
|---------|----------------------------------------|------------------|
| **Engorgement** | Passive only (relies on natural arousal) | **Active** (sustained vacuum induces engorgement in 15-30s) |
| **Vacuum Type** | Oscillating only (cannot sustain) | Sustained AND oscillating (independent control) |
| **Chambers** | Single chamber | Dual chamber (leg + clitoral) |
| **Fluid Handling** | Trapped inside nozzle | Drains through open channel |
| **Vaginal Access** | Blocked | Open for simultaneous use |

> **Key Advantage**: The A-Contour's dual-chamber design provides sustained vacuum in the leg chamber for vulva/labia engorgement while independently controlling the clitoral chamber—something commercial air-pulse toys cannot do.

More: [cup explanation](cup%20explination.md) · [all system drawings](askii%20drawings.md)
## Overview

This system provides a complete GUI solution for controlling a vacuum therapy device with the following key features:

- **Real-time pressure monitoring** with graphical displays and live data visualization
- **19+ vacuum patterns** including pulse, wave, air pulse, milking, automated orgasm cycles, and specialized therapeutic patterns
- **Automated Orgasm Patterns** with physiological progression cycles for complete arousal-to-climax sequences
- **🔑 Active Engorgement Technology** - Unlike commercial toys that only oscillate, sustained vacuum actively induces clitoral erection
- **Dual-Chamber A-Contour Design** - Separate outer A-seal/A-legs (engorgement) and clitoral cylinder/A-apex (air-pulse) chambers
- **Safety-critical anti-detachment system** that prevents cup detachment during therapy
- **Emergency stop functionality** with immediate system shutdown and safe state recovery
- **Touch-optimized embedded widgets** designed for 50-inch medical displays with optimal scaling
- **Complete pattern storage system** with embedded pattern creation and editing (no modal dialogs)
- **Scrollable interface panels** for optimal content management and clinical workflow
- **Comprehensive safety systems** with overpressure protection and sensor monitoring
- **Modern libgpiod v2.2.1 integration** replacing deprecated wiringPi for reliable GPIO control
- **Graceful shutdown** with proper thread cleanup and hardware safety state

## 🏗️ Industry-Standard Development Practices

This project implements comprehensive industry-standard practices for embedded safety-critical systems:

### Build System & Quality
- **Modern CMake**: Multi-configuration, cross-platform build system with Raspberry Pi optimizations
- **Static Analysis**: Integrated clang-tidy, cppcheck, and clang-format
- **Code Coverage**: lcov integration with automated CI reporting
- **Sanitizers**: AddressSanitizer and UndefinedBehaviorSanitizer for debug builds
- **Comprehensive Testing**: Unit, integration, and system tests with Qt Test Framework

### CI/CD & Automation
- **GitHub Actions**: Multi-platform builds (x86_64, ARM64) with automated testing
- **Package Generation**: Native Debian packages with proper dependencies
- **Documentation**: Automated Doxygen API docs deployed to GitHub Pages
- **Version Management**: Semantic versioning with automated changelog generation
- **Cross-compilation**: ARM64 packages for Raspberry Pi deployment

### Security & Distribution
- **System Integration**: systemd service with security hardening
- **Hardware Permissions**: Automatic udev rules and GPIO/SPI group setup
- **Package Management**: Professional .deb packages with installation scripts
- **Service Management**: Automatic startup, logging, and monitoring integration

## 🎯 Latest Release: v1.5.0 - Automated Orgasm Patterns & Production Installation

### ✅ **Major Improvements in v1.5.0**
- **Automated Orgasm Patterns**: Complete physiological arousal-to-climax cycles with intelligent progression
- **Continuous Orgasm Marathon**: Infinite cycling pattern for extended sessions with optimized 4-minute cycles
- **Production Installation**: Full system installation with proper library paths and configuration management
- **Graceful Shutdown**: Fixed thread cleanup for clean application exit without manual termination
- **Enhanced Pattern Loading**: Intelligent config file discovery for both development and production environments
- **System Integration**: Professional launcher script with hardware access and Wayland display support
- **Thread Safety**: Improved data acquisition and GUI update thread management with proper cleanup

### ✅ **Previous Major Improvements (v1.4.0)**
- **Embedded Widget Architecture**: Replaced modal dialogs with embedded widgets for seamless medical device UX
- **libgpiod v2.2.1 Integration**: Modern GPIO control replacing deprecated wiringPi for enhanced reliability
- **Touch-Optimized Interface**: Embedded pattern editing eliminates modal interruptions in clinical workflow
- **Enhanced Medical Device Compliance**: Always-visible controls optimized for 50-inch touch displays
- **Future-Proof GPIO**: Modern libgpiod ensures compatibility with current and future Raspberry Pi OS versions

### 🚀 **System Status**
- **Hardware Integration**: MCP3008 ADC, modern libgpiod v2.2.1 GPIO, SPI communication fully operational
- **Safety Systems**: Anti-detachment monitoring, emergency controls, pressure limits active
- **Pattern Engine**: 19 built-in patterns + unlimited custom pattern support with embedded editing
- **Automated Orgasm Patterns**: Complete physiological cycles with intelligent progression
- **Real-time Monitoring**: Live pressure charts, diagnostics, data logging working
- **Multi-threading**: Separate threads for GUI, data acquisition, safety monitoring with graceful shutdown
- **GPIO Architecture**: Modern libgpiod v2.2.1 replaces deprecated wiringPi for enhanced reliability

## 🌟 Automated Orgasm Patterns

The vacuum controller now includes advanced **Automated Orgasm Patterns** that provide complete physiological arousal-to-climax cycles:

### **Available Automated Patterns**
1. **Single Automated Orgasm** (~6.5 minutes)
   - Complete 7-phase arousal-to-climax-to-recovery cycle
   - Phases: Engorgement → Sensitivity → Adaptation → Build-up → Pre-Climax → Climax → Recovery
   - Intelligent intensity ramping based on natural response patterns
   - Automatic climax detection via contraction band power (0.8-1.2 Hz)
   - Post-orgasm recovery phase with gentle cooldown

2. **Triple Automated Orgasm** (~20 minutes)
   - Three complete 7-phase orgasm cycles with recovery periods
   - Progressive intensity increase across cycles (35% → 40% → 45% start)
   - Extended final climax phase (75s vs 30s standard)
   - Optimized timing for multiple climax experiences

3. **Continuous Orgasm Marathon** (Infinite)
   - **Endless cycling pattern** for extended sessions
   - Optimized 4-minute cycles with enhanced anti-detachment monitoring
   - Minimal 30-second recovery between cycles
   - Runs continuously until manually stopped
   - Perfect for extended pleasure sessions

### **Key Features**
- **🔑 Active Engorgement Phase**: Unlike commercial toys (Womanizer, Satisfyer) that only oscillate, the A-Contour uses sustained vacuum to actively engorge the clitoris BEFORE stimulation begins
- **Dual-Chamber Architecture**: Independent outer A-seal/A-legs (SOL1/SOL2) for engorgement + clitoral cylinder/A-apex (SOL4/SOL5) for air-pulse stimulation
- **Physiological Progression**: Patterns follow natural arousal curves with Phase 0 engorgement
- **Intelligent Timing**: Based on research showing 8-13 Hz as the optimal orgasm frequency
- **Safety Integration**: Enhanced monitoring during automated cycles
- **One-Click Activation**: Simple touch interface for complete automation
- **Customizable Parameters**: Adjust intensity, timing, and sensitivity thresholds

### **Why Active Engorgement Matters**
> Commercial air-pulse toys rely on natural arousal (5-15 minutes) to engorge the clitoris. The A-Contour's sustained vacuum actively induces clitoral erection in 15-30 seconds, significantly reducing time to orgasm.

See [AUTOMATED_ORGASM_PATTERNS.md](AUTOMATED_ORGASM_PATTERNS.md) for detailed technical specifications.

## 🔧 Current Build Status

**✅ COMPLETE**: All development tasks finished - 100% production-ready system
**🔧 BUILD STATUS**: CMake configures successfully, ready for Raspberry Pi 4 deployment
**📋 NEXT STEPS**: See [BUILD_STATUS.md](BUILD_STATUS.md) and [PI4_SETUP.md](PI4_SETUP.md) for complete Pi 4 setup guide

## 🚀 Production Installation (Recommended)

### **System Installation**
```bash
# Install dependencies (includes modern libgpiod v2.2.1)
sudo apt update && sudo apt install -y qtbase5-dev qtcharts5-dev libqt5charts5-dev libgpiod-dev pkg-config

# Clone and build
git clone https://github.com/morrisraybrooks/apps.git
cd apps && mkdir build && cd build
cmake .. -DRASPBERRY_PI_BUILD=ON && make -j3  # Use -j3 for Pi 4 memory optimization

# Install system-wide
sudo make install
sudo ldconfig  # Update library cache

# Run from anywhere
vacuum-controller-launcher
```

### **Installation Locations**
- **Executable**: `/usr/local/bin/VacuumController`
- **Launcher**: `/usr/local/bin/vacuum-controller-launcher`
- **Config Files**: `/usr/local/share/vacuum-controller/`
- **Libraries**: `/usr/local/lib/libVacuumControllerLib.so`
- **Documentation**: `/usr/local/share/doc/VacuumController/`

### **Development Mode (Alternative)**
```bash
# For development/testing without system installation
git clone https://github.com/morrisraybrooks/apps.git
cd apps && mkdir build && cd build
cmake .. -DRASPBERRY_PI_BUILD=ON && make -j3
sudo ./VacuumController  # Run from build directory
```

## 🚀 Quick Start for Developers

### 1. Development Environment Setup
```bash
# Clone the repository
git clone https://github.com/morrisraybrooks/apps.git
cd apps

# Set up development environment (installs all tools and dependencies)
./setup-dev-environment.sh

# Build with enhanced build script
./build.sh -c -r  # Clean build with tests
```

### 2. Build Options
```bash
# Development builds
./build.sh -t Debug -c -r --enable-coverage    # Debug with coverage
./build.sh -t Release -c -i                    # Release build and install
./build.sh --enable-static-analysis            # With static analysis

# Package generation
cd build && cpack -G DEB                       # Create .deb package
```

### 3. Development Tools
```bash
# Code formatting
find src -name "*.cpp" -o -name "*.h" | xargs clang-format -i

# Static analysis
cppcheck --enable=all --std=c++17 src/

# Memory checking
valgrind --tool=memcheck ./build/VacuumController

# Version management
./scripts/version.sh bump minor               # Bump version
./scripts/version.sh release 1.2.0           # Full release process
```

### 4. Testing & Quality
```bash
# Run all tests
cd build && ctest --output-on-failure

# Generate coverage report
./build.sh -t Debug --enable-coverage -r
cd build && lcov --capture --directory . --output-file coverage.info

# Generate documentation
cd build && make docs
```

## Hardware Requirements

### Core Components
- **Raspberry Pi 4 (8GB RAM)** - Main controller
- **50-inch HDMI Display** - User interface display
- **MCP3008 ADC** - 8-channel analog-to-digital converter
- **3x MPX5010DP Pressure Sensors** - Differential pressure sensors (AVL, Tank, Clitoral)
- **5x Solenoid Valves** - Dual-chamber vacuum control and venting
- **3X L293D Motor Driver** - Vacuum pump control and solenoid valve control
- **DC Vacuum Pump** - Main vacuum source

### Vacuum Plumbing

![Vacuum plumbing: pump, tank, valves SOL1–SOL5, sensors and the two cup chambers](images/vacuum-plumbing.svg)

### GPIO Pin Assignments

BCM numbering. Every pin has exactly one job (checked 2026-11-16).

| GPIO | Job | Defined in |
|------|-----|-----------|
| 2, 3 | I²C bus 1 — heart rate (MAX30102), motion (MPU6050) | MotionSensor.h, HeartRateSensor.h |
| 4 | Urethral TENS fault input *(was 21)* | HardwareManager.h |
| 5 | Clitoral TENS enable | HardwareManager.h |
| 6 | Clitoral TENS polarity | HardwareManager.h |
| 8, 9, 10, 11 | SPI to MCP3008 ADC (CS, MISO, MOSI, SCK) | HardwareManager.h |
| 12 | Clitoral TENS amplitude PWM (hardware PWM channel 0) | HardwareManager.h |
| 13 | Urethral TENS amplitude PWM (hardware PWM channel 1) | HardwareManager.h |
| 14 | HX711 scale clock *(was 19)* — keep the serial port off | FluidSensor.h |
| 15 | Clitoral pulser motor PWM (software PWM) — keep the serial port off | ActuatorControl.h |
| 16 | Clitoral TENS fault input | HardwareManager.h |
| 17 | SOL1 — leg chamber vacuum | ActuatorControl.h |
| 18 | Pump PWM | ActuatorControl.h |
| 19 | Urethral TENS enable | HardwareManager.h |
| 20 | Urethral TENS polarity | HardwareManager.h |
| 21 | Emergency stop button | EmergencyStop.h |
| 22 | SOL3 — tank vent | ActuatorControl.h |
| 23 | SOL4 — clitoral chamber vacuum | ActuatorControl.h |
| 24 | SOL5 — clitoral chamber vent | ActuatorControl.h |
| 25 | Pump enable (L293D) | ActuatorControl.h |
| 26 | HX711 scale data | FluidSensor.h |
| 27 | SOL2 — leg chamber vent | ActuatorControl.h |

> Hardware PWM: GPIO 12 and 18 share **channel 0**, so real hardware PWM can't drive the TENS amplitude (12) and the
> pump (18) separately. One of them will need software PWM or a different pin when real PWM is implemented.

### Pressure Specifications by Chamber

| Parameter | Outer A-Seal Chamber (A-legs) | Clitoral Cylinder (A-apex) |
|-----------|---------------------|-------------------|
| **Purpose** | Attachment + engorgement | Air-pulse stimulation |
| **Operating Range** | 30-60 mmHg | 20-75 mmHg |
| **Attachment Threshold** | 35 mmHg minimum | N/A |
| **Maximum Safe Limit** | 75 mmHg | 80 mmHg |
| **Typical Operating** | 40-55 mmHg (constant) | 30-70 mmHg (pulsing 5-13 Hz) |

### SPI Connections (MCP3008)
```
GPIO 11 (SCK)  → CLK
GPIO 10 (MOSI) → DIN
GPIO 9 (MISO)  → DOUT
GPIO 8 (CS)    → CS
```

### ADC Channel Assignments
| Sensor | ADC Channel | Purpose | Update Rate |
|--------|-------------|---------|-------------|
| AVL (Outer) | CH0 | A-seal pressure (A-legs), anti-detachment | 50 Hz |
| Tank | CH1 | Reservoir monitoring | 50 Hz |
| Clitoral | CH2 | Clitoral cylinder pressure (A-apex) | 100 Hz |

> **📝 Important**: This system uses the modern **libgpiod v2.2.1** library for GPIO control instead of the deprecated `wiringPi`. This ensures compatibility with current and future Raspberry Pi OS versions and provides better security, performance, and reliability. The new request-based API offers improved resource management and enhanced safety for medical device applications.

## 🔧 Modern libgpiod v2.2.1 Integration

This project uses **libgpiod v2.2.1**, the modern Linux GPIO interface that replaces the deprecated wiringPi library. This provides significant advantages for medical device applications:

### **Key Benefits of libgpiod v2.2.1**
- **Future-Proof**: Official Linux GPIO interface, actively maintained and developed
- **Enhanced Security**: Character device interface with proper permissions and access control
- **Better Performance**: Request-based API with bulk operations and efficient resource management
- **Improved Reliability**: Robust error handling and automatic resource cleanup
- **Medical Device Ready**: Strict resource management ideal for safety-critical applications

### **GPIO Command Reference**
```bash
# List all GPIO chips and lines (replaces 'gpio readall')
gpioinfo

# Detect available GPIO chips
gpiodetect

# Read GPIO state (replaces 'gpio read')
gpioget gpiochip0 17

# Set GPIO state (replaces 'gpio write')
gpioset gpiochip0 17=1

# Monitor GPIO changes
gpiomon gpiochip0 17

# Test vacuum controller GPIO pins
gpioget gpiochip0 17 27 22 25  # Read SOL1, SOL2, SOL3, PUMP pins
```

### **Migration from wiringPi**
If you're familiar with wiringPi, here are the key differences:
- **wiringPi**: `gpio readall` → **libgpiod**: `gpioinfo`
- **wiringPi**: `gpio read 0` → **libgpiod**: `gpioget gpiochip0 17`
- **wiringPi**: `gpio write 0 1` → **libgpiod**: `gpioset gpiochip0 17=1`
- **wiringPi**: `gpio mode 0 out` → **libgpiod**: Handled in application code with request-based API

## Software Architecture

### Core Components

1. **VacuumController** - Main system coordinator
2. **HardwareManager** - Hardware abstraction layer
3. **SafetyManager** - Safety monitoring and emergency stop
4. **PatternEngine** - Vacuum pattern execution
5. **MainWindow** - Primary GUI interface
6. **PressureMonitor** - Real-time pressure visualization

### Safety Features

- **Overpressure Protection** - Maximum 100 mmHg limit
- **Anti-detachment Monitoring** - Prevents cup detachment
- **Sensor Error Detection** - Automatic error handling
- **Emergency Stop System** - Immediate shutdown capability
- **Hardware Interlocks** - Safe state on power loss

## Building the Application

### Prerequisites

Install required dependencies on Raspberry Pi:

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Qt5 and development tools
sudo apt install -y qtbase5-dev qtcharts5-dev cmake build-essential pkg-config

# Install modern libgpiod v2.2.1 for GPIO control (replaces deprecated wiringPi)
sudo apt install -y libgpiod-dev libgpiod2 gpiod

# Verify libgpiod installation
gpioinfo  # Should list all GPIO chips and lines
gpiodetect  # Should show available GPIO chips

# Install additional development tools
sudo apt install -y doxygen graphviz clang-format clang-tidy cppcheck valgrind lcov
```

### Build Process

1. Clone or copy the project to your Raspberry Pi
2. Navigate to the project directory
3. Run the build script:

```bash
./build.sh
```

The build script will:
- Detect the platform (Raspberry Pi vs development)
- Configure CMake appropriately
- Build the application
- Provide installation instructions

### Manual Build

If you prefer to build manually:

```bash
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DRASPBERRY_PI_BUILD=ON
make -j3  # Use -j3 for Raspberry Pi 4 memory optimization
```

## Running the Application

### On Raspberry Pi

The application requires root privileges to access GPIO pins:

```bash
sudo ./VacuumController
```

### Development/Testing

For development on non-Raspberry Pi systems:

```bash
./VacuumController
```

Note: Hardware features will be simulated on non-ARM platforms.

## Configuration

### Pattern Configuration

Vacuum patterns are defined in `config/patterns.json`. The file includes:

- **15+ predefined patterns** with different speeds and characteristics
- **Safety limits** and pressure constraints
- **Pattern categories** for organized selection
- **Customizable parameters** for each pattern type

### System Settings

System configuration is stored in `config/settings.json`:

- **Safety parameters** (pressure limits, thresholds)
- **Hardware configuration** (GPIO pins, SPI settings)
- **UI preferences** (display settings, themes)
- **Calibration data** for pressure sensors
- **Logging and maintenance settings**

## Safety Considerations

⚠️ **IMPORTANT SAFETY INFORMATION** ⚠️

This is a medical device controller with safety-critical features:

1. **Always test thoroughly** before clinical use
2. **Verify all safety systems** are functioning properly
3. **Ensure emergency stop** is easily accessible
4. **Monitor pressure limits** continuously
5. **Follow proper calibration procedures**
6. **Maintain system logs** for safety compliance

### Anti-detachment System

The anti-detachment feature is **CRITICAL** for patient safety:
- Monitors Applied Vacuum Line (AVL) pressure continuously
- Automatically increases vacuum if cup detachment is detected
- Adjustable threshold settings
- Immediate response capability

## User Interface

### Main Features

- **Large Touch-Friendly Buttons** - Optimized for 50-inch medical display with proper touch targets
- **Real-time Pressure Charts** - Historical pressure visualization with live data streaming
- **Embedded Pattern Editor** - Seamless pattern creation and editing without modal interruptions
- **Safety Panel** - Emergency controls and system status with immediate response
- **Embedded Settings Panel** - System configuration and calibration integrated into main interface
- **Diagnostics Panel** - System health monitoring and maintenance tools
- **libgpiod v2.2.1 Integration** - Modern, reliable GPIO control for all hardware interfaces

### Navigation

- **F1** - Main Control Panel
- **F2** - Safety Panel
- **F3** - Settings
- **F4** - Diagnostics
- **Escape** - Emergency Stop

## Development

### Project Structure

```
src/
├── main.cpp                 # Application entry point
├── VacuumController.*       # Main system controller
├── hardware/               # Hardware abstraction layer
│   ├── HardwareManager.*   # Hardware coordination
│   ├── SensorInterface.*   # Pressure sensor interface
│   ├── ActuatorControl.*   # Valve and pump control
│   └── MCP3008.*          # ADC communication
├── safety/                 # Safety systems
│   ├── SafetyManager.*     # Core safety monitoring
│   ├── AntiDetachmentMonitor.* # Anti-detachment system
│   └── EmergencyStop.*     # Emergency stop handling
├── gui/                    # User interface
│   ├── MainWindow.*        # Main application window
│   ├── PressureMonitor.*   # Pressure visualization
│   ├── PatternSelector.*   # Pattern selection widget
│   ├── SafetyPanel.*       # Safety control panel
│   └── SettingsDialog.*    # Configuration dialog
└── patterns/               # Pattern execution
    ├── PatternEngine.*     # Pattern execution engine
    └── PatternDefinitions.* # Pattern definitions
```

### Adding New Patterns

1. Define pattern in `config/patterns.json`
2. Implement pattern logic in `PatternEngine`
3. Add UI controls in `PatternSelector`
4. Test thoroughly with safety systems

## Troubleshooting

### Common Issues

1. **Permission Denied (GPIO with libgpiod)**
   - Run with `sudo` for GPIO access: `sudo ./VacuumController`
   - Check user is in `gpio` group: `sudo usermod -a -G gpio $USER`
   - Verify libgpiod installation: `gpioinfo` should list GPIO chips

2. **libgpiod Not Found**
   - Install libgpiod v2.x: `sudo apt install -y libgpiod-dev libgpiod2 gpiod`
   - Verify installation: `gpiodetect` should show gpiochip0
   - Check version: `gpioinfo --version` (should show v2.x)

3. **SPI Communication Errors**
   - Verify SPI is enabled: `sudo raspi-config` → Interface Options → SPI → Enable
   - Check wiring connections to MCP3008
   - Confirm MCP3008 power supply (3.3V)
   - Test SPI devices: `ls /dev/spi*` should show spidev0.0, spidev0.1

4. **Qt Application Won't Start**
   - Install Qt5 development packages: `sudo apt install qtbase5-dev qtcharts5-dev`
   - Check display configuration and Wayland support
   - **For SSH with Wayland**: Use `ssh user@raspberry-pi` and configure Wayland forwarding

5. **Pressure Readings Invalid**
   - Check sensor calibration in settings
   - Verify ADC connections and SPI communication
   - Test with multimeter and `gpioinfo` for GPIO states
   - Verify MCP3008 is receiving proper 3.3V power

6. **GPIO Control Issues (migrating from wiringPi)**
   - Remove any old wiringPi references: `sudo apt remove wiringpi`
   - Ensure libgpiod v2.x is installed: `sudo apt install libgpiod-dev`
   - Use new GPIO commands: `gpioget`, `gpioset`, `gpiomon` instead of `gpio`
   - Check GPIO chip access: `ls -la /dev/gpiochip*`

### Logging

System logs are written to `/var/log/vacuum-controller.log` (configurable).
Enable debug logging in `config/settings.json` for detailed troubleshooting.

## 🖥️ Wayland Display Configuration

This system is designed for modern Wayland-based environments. All display configurations use Wayland protocols.

### Running on Local Display (Raspberry Pi)

#### Production Mode (Recommended for Medical Use)
```bash
# Wayland: Modern compositor with excellent performance
# Best for clinical deployment on dedicated 50-inch display
QT_QPA_PLATFORM=wayland ./VacuumController

# Enable high-DPI scaling for 50-inch displays
QT_SCALE_FACTOR=1.5 QT_QPA_PLATFORM=wayland ./VacuumController

# Auto-detect platform (defaults to Wayland if available)
./VacuumController
```

#### Fallback Mode (If Wayland Issues)
```bash
# EGLFS: Direct framebuffer rendering as fallback only
QT_QPA_PLATFORM=eglfs ./VacuumController
```

#### Platform Advantages
- **Wayland**: Modern architecture, remote access, better debugging, future-proof
- **EGLFS**: Fallback option for embedded systems without Wayland support

### SSH with Wayland Support

For remote access using SSH with Wayland forwarding:

#### Option 1: VNC over Wayland (Recommended)
```bash
# On the Raspberry Pi, install Wayland VNC server
sudo apt install -y wayvnc

# Start VNC server
wayvnc 0.0.0.0 5900

# From your client machine, connect with VNC viewer
# Then run the application on the Pi desktop
./VacuumController
```

#### Option 2: Wayland Socket Forwarding
```bash
# SSH to the Pi without display forwarding
ssh user@raspberry-pi-ip

# On the Pi, ensure Wayland is running
echo $WAYLAND_DISPLAY  # Should show wayland-0

# Run with Wayland platform
QT_QPA_PLATFORM=wayland ./VacuumController
```

#### Option 3: Remote Desktop with Wayland
```bash
# Install RDP server for Wayland
sudo apt install -y xrdp-wayland

# Configure and start RDP service
sudo systemctl enable xrdp-wayland
sudo systemctl start xrdp-wayland

# Connect from client using RDP
# Run application in the remote session
```

### Qt Platform Configuration

#### Wayland Configuration (Primary Platform)
```bash
# Set Wayland as default Qt platform
export QT_QPA_PLATFORM=wayland

# High-DPI configuration for 50-inch medical displays
export QT_SCALE_FACTOR=1.5
export QT_AUTO_SCREEN_SCALE_FACTOR=1
export QT_FONT_DPI=120

# Enable Wayland-specific features for medical device
export QT_WAYLAND_DISABLE_WINDOWDECORATION=1
export QT_WAYLAND_FORCE_DPI=120

# Optimize for touch interface
export QT_IM_MODULE=qtvirtualkeyboard

# Run the application
./VacuumController
```

#### EGLFS Configuration (Fallback Only)
```bash
# Direct framebuffer rendering as fallback
export QT_QPA_PLATFORM=eglfs

# High-DPI configuration
export QT_SCALE_FACTOR=1.5
export QT_FONT_DPI=120

# Disable cursor for touch-only interface
export QT_QPA_EGLFS_HIDECURSOR=1

# Run the application
./VacuumController
```

#### Why Wayland is Recommended

**Wayland Advantages:**
- ✅ **Modern architecture** - Future-proof display protocol
- ✅ **Excellent performance** - Hardware-accelerated compositing
- ✅ **Remote access support** - SSH with VNC for maintenance
- ✅ **Better security** - Isolated application rendering
- ✅ **Multi-application** - Can run diagnostic tools alongside
- ✅ **Development friendly** - Remote debugging and testing
- ✅ **Touch optimization** - Native touch and gesture support
- ✅ **High-DPI support** - Perfect for 50-inch medical displays

**EGLFS as Fallback:**
- ⚠️ **Use only if** Wayland is not available or has issues
- ⚠️ **Limited functionality** - No remote access, single application
- ⚠️ **Legacy approach** - Being phased out in favor of Wayland

### Wayland Environment Setup

Ensure proper Wayland environment:

```bash
# Check Wayland session
echo $XDG_SESSION_TYPE  # Should show 'wayland'
echo $WAYLAND_DISPLAY   # Should show 'wayland-0'

# Install Wayland development packages
sudo apt install -y libwayland-dev wayland-protocols

# Install Qt Wayland support
sudo apt install -y qtwayland5
```

### Troubleshooting Wayland Issues

1. **"Cannot connect to Wayland display" error**:
   ```bash
   echo $WAYLAND_DISPLAY  # Should show wayland-0
   ls -la /run/user/$(id -u)/wayland-*  # Check socket exists
   ```

2. **Qt Wayland platform not found**:
   ```bash
   sudo apt install -y qtwayland5
   export QT_QPA_PLATFORM=wayland
   ```

3. **Application debugging with Wayland**:
   ```bash
   QT_LOGGING_RULES="qt.qpa.wayland.*=true" ./VacuumController
   ```

4. **EGLFS issues (black screen, no display)**:
   ```bash
   # Check framebuffer device
   ls -la /dev/fb*

   # Test with specific framebuffer
   QT_QPA_EGLFS_FB=/dev/fb0 ./VacuumController

   # Debug EGLFS initialization
   QT_LOGGING_RULES="qt.qpa.eglfs.*=true" ./VacuumController
   ```

5. **Platform switching for debugging**:
   ```bash
   # Primary: Use Wayland (recommended)
   QT_QPA_PLATFORM=wayland ./VacuumController

   # Fallback: Use EGLFS only if Wayland fails
   QT_QPA_PLATFORM=eglfs ./VacuumController

   # Force software rendering if GPU issues
   QT_QUICK_BACKEND=software ./VacuumController
   ```

6. **High-DPI display configuration**:
   ```bash
   # For 50-inch displays with EGLFS
   export QT_SCALE_FACTOR=1.5
   export QT_FONT_DPI=120
   export QT_QPA_EGLFS_HIDECURSOR=1
   ./VacuumController
   ```

## License

This project is developed for medical device applications. Ensure compliance with relevant medical device regulations and safety standards before clinical use.

## Support

For technical support or questions about this vacuum controller system, please refer to the project documentation or contact the development team.

---

**⚠️ Medical Device Warning**: This system is designed for medical/therapeutic applications. Proper testing, validation, and regulatory compliance are required before clinical use.
