# Quick Start Guide

Get up and running with the Hyperloop UPV Control Station in just a few minutes! This guide covers the fastest path to having a working development environment.

## ⚡ Super Quick Start

Choose your platform and run the setup:

### Windows (PowerShell)
```powershell
# Clone the repository
git clone https://github.com/HyperloopUPV-H8/software.git
cd software

# Allow script execution (one-time setup)
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# Setup and run
.\scripts\dev.ps1 setup
.\scripts\dev.ps1 all
```

### macOS/Linux
```bash
# Clone the repository
git clone https://github.com/HyperloopUPV-H8/software.git
cd software

# Setup and run
chmod +x scripts/dev.sh
./scripts/dev.sh setup
./scripts/dev.sh all
```

## ✅ Prerequisites (5 minutes)

Ensure you have these installed:

| Requirement | Windows | macOS | Linux |
|-------------|---------|-------|-------|
| **Go 1.21+** | [Download](https://golang.org/doc/install) | `brew install go` | `sudo apt install golang-go` |
| **Node.js 18+** | [Download](https://nodejs.org/) | `brew install node` | `sudo apt install nodejs npm` |
| **Git** | [Download](https://git-scm.com/) | `brew install git` | `sudo apt install git` |

### Platform-Specific Requirements

**Windows**: 
- PowerShell 5.1+ (included in Windows 10+)
- Visual C++ Build Tools (auto-installed by Node.js)

**macOS**: 
- Xcode Command Line Tools: `xcode-select --install`
- libpcap: `brew install libpcap`

**Linux**: 
- libpcap dev headers: `sudo apt install libpcap-dev`

## 🚀 What Happens During Setup

The setup script will:

1. **📦 Install Dependencies**
   - Downloads Go modules for backend services
   - Installs npm packages for all React applications

2. **🔨 Build Common Library**
   - Builds the shared frontend component library
   - Creates necessary build artifacts

3. **✅ Verify Installation**
   - Checks all tools are properly installed
   - Validates environment configuration

## 🌐 Access Your Applications

After running `all`, you can access:

| Application | URL | Purpose |
|-------------|-----|---------|
| **Control Station** | http://localhost:5173 | Main pod control interface |
| **Ethernet View** | http://localhost:5174 | Network monitoring and debugging |
| **Backend API** | http://localhost:8080 | Backend services and WebSocket |

## 🎯 Success Indicators

You'll know everything is working when:

- ✅ All services start without errors
- ✅ Control Station loads at http://localhost:5173
- ✅ Ethernet View loads at http://localhost:5174
- ✅ Backend API responds at http://localhost:8080
- ✅ No console errors in browser developer tools

## 🔄 Individual Services

Run services separately during development:

```bash
# Run one service at a time
./scripts/dev.sh backend      # Go backend server
./scripts/dev.sh ethernet     # Ethernet view frontend
./scripts/dev.sh control      # Control station frontend
./scripts/dev.sh packet       # Packet sender tool
```

## ⚙️ Basic Configuration

### Backend Configuration
Edit `backend/cmd/config.toml`:

```toml
[network]
# Set your machine's IP (must match ADJ specs)
backend_ip = "192.168.0.9"

[vehicle.boards]
# Enable/disable boards as needed
VCU = true
PCU = true
TCU = true
```

### ADJ Specifications
- Board definitions: `backend/cmd/adj/boards/[BOARD_NAME]/`
- Auto-updates from main branch by default
- Leave `adj/branch` blank in config for local ADJ

## 🆘 Troubleshooting

### Common Issues

**Services won't start**
```bash
# Re-run setup
./scripts/dev.sh setup

# Check ports aren't in use
netstat -an | grep ':5173\|:5174\|:8080'
```

**Build failures**
- Verify Go and Node.js versions: `go version && node --version`
- Check internet connectivity for downloads
- Review specific error messages

**Permission errors (Unix)**
```bash
chmod +x scripts/dev.sh
```

**PowerShell execution errors (Windows)**
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Need More Help?

- **[[Installation Guide|Installation-Guide]]** - Detailed setup instructions
- **[[Common Issues|Common-Issues]]** - Known problems and solutions
- **[[System Requirements|System-Requirements]]** - Detailed requirements
- **[GitHub Issues](https://github.com/HyperloopUPV-H8/software/issues)** - Report problems

## 🎉 Next Steps

### For New Users
1. **[[First-Time Setup|First-Time-Setup]]** - Complete configuration walkthrough
2. **[[Control Station Interface|Control-Station-Interface]]** - Learn the interface
3. **[[Safety Procedures|Safety-Procedures]]** - Important safety information

### For Developers
1. **[[Development Environment Setup|Development-Environment-Setup]]** - Advanced dev setup
2. **[[System Architecture|System-Architecture]]** - Understand the system design
3. **[[Contributing Guide|Contributing-Guide]]** - How to contribute

### For Operators
1. **[[Operator Manual|Operator-Manual]]** - Complete operational guide
2. **[[Configuration Guide|Configuration-Guide]]** - System configuration
3. **[[Simulation Mode|Simulation-Mode]]** - Practice without hardware

---

**🎊 Congratulations!** You now have a working Hyperloop UPV Control Station. Welcome to the team! 🚄