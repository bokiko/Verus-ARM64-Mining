<div align="center">

# Verus ARM64 Mining (pie setups)

<h3>Complete setup guide for mining Verus (VRSC) on ARM64 single board computers.</h3>

<p>
  <img src="https://img.shields.io/badge/Platform-ARM64-blue?style=for-the-badge" alt="ARM64" />
  <img src="https://img.shields.io/badge/Coin-Verus-3165D4?style=for-the-badge" alt="Verus" />
  <img src="https://img.shields.io/badge/Chipset-RK3588-green?style=for-the-badge" alt="RK3588" />
</p>

<p>
  <img src="https://img.shields.io/badge/OS-Ubuntu-E95420" alt="Ubuntu" />
  <img src="https://img.shields.io/badge/Type-Guide-blue" alt="Guide" />
</p>

</div>

---

## What is This?

A step-by-step guide to set up **Verus (VRSC)** cryptocurrency mining on ARM64 single board computers with Rockchip RK3588/RK3588S chips. Turn your low-power ARM device into a mining node.

---

## Who is This For?

| User Type | Use Case |
|-----------|----------|
| **Crypto Miners** | Looking for energy-efficient mining solutions |
| **SBC Enthusiasts** | Want to put their ARM64 devices to work |
| **Verus Community** | Supporting the network with additional hashrate |
| **Hobbyists** | Learning about cryptocurrency mining |

---

## Compatible Devices

### Radxa Rock Series
- Rock 5A (RK3588S)
- Rock 5B (RK3588)
- Rock 5C (RK3588S2)

### Orange Pi Series
- Orange Pi 5 (RK3588S)
- Orange Pi 5 Plus (RK3588)

### Other Devices
- Khadas Edge2 (RK3588S)
- Firefly ROC-RK3588S-PC
- Banana Pi BPI-M7 (RK3588)
- Any ARM64 device with RK3588/RK3588S chipset

---

## Requirements

### Hardware
| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **Device** | ARM64 with RK3588/RK3588S | - |
| **RAM** | 4GB | 8GB+ |
| **Storage** | 32GB microSD | 64GB+ |
| **Power** | 5V/3A adapter | Quality PSU |
| **Cooling** | Passive | Heatsink |

### Software
- [Balena Etcher](https://www.balena.io/etcher/) for flashing
- Your Verus wallet address
- Mining pool of choice

> ⚠️ **Important**: Use a quality power supply! Cheap adapters cause random reboots.

---

# Technical Documentation

<details>
<summary><b>📥 Installation Guide</b></summary>

### Download Ubuntu Image

Choose your device:
- [Radxa Rock 5C](https://joshua-riek.github.io/ubuntu-rockchip-download/boards/rock-5c.html)
- [Radxa Rock 5A](https://joshua-riek.github.io/ubuntu-rockchip-download/boards/rock-5a.html)
- [Radxa Rock 5B](https://joshua-riek.github.io/ubuntu-rockchip-download/boards/rock-5b.html)
- [Orange Pi 5](https://joshua-riek.github.io/ubuntu-rockchip-download/boards/orangepi-5.html)
- [Orange Pi 5 Plus](https://joshua-riek.github.io/ubuntu-rockchip-download/boards/orangepi-5-plus.html)

### Flash Ubuntu to SD Card

1. Download and install [Balena Etcher](https://www.balena.io/etcher/)
2. Insert your microSD card
3. Open Balena Etcher
4. Select the Ubuntu image file
5. Select your SD card
6. Click "Flash" and wait

### Boot Your Device

1. Insert the SD card into your ARM64 device
2. Connect ethernet cable (recommended)
3. Connect power adapter
4. Wait 2-3 minutes for first boot

</details>

<details>
<summary><b>⚙️ System Setup</b></summary>

### Initial Login
```
Username: ubuntu
Password: ubuntu
```
You'll be prompted to change the password on first login.

> 🔒 **Security**: Set a strong password and consider disabling SSH password login (`sudo passwd -l ubuntu` after setting up SSH keys) to prevent unauthorized access to your miner.

### Change Hostname
```bash
sudo nano /etc/hostname
# Delete everything and type your preferred hostname
# Save with Ctrl+X, Y, Enter
```

### Update Hosts File
```bash
sudo nano /etc/hosts
# Add after "127.0.0.1 localhost":
# 127.0.1.1 your-hostname
```

### Update System
```bash
sudo apt update && sudo apt upgrade -y
```

### Install Essential Packages
```bash
sudo apt install lm-sensors nano screen htop build-essential tree unzip zip net-tools curl wget git -y
```

### Setup Temperature Monitoring
```bash
sudo sensors-detect
# Press Enter to accept defaults
sensors
# Verify temperature readings
```

### Reboot
```bash
sudo reboot
```

</details>

<details>
<summary><b>⛏️ Mining Software Installation</b></summary>

### Install Miner
```bash
curl -o- https://raw.githubusercontent.com/Oink70/Android-Mining/main/install.sh | bash
```

This installs [Oink70's](https://github.com/Oink70/Android-Mining) optimized ccminer for ARM64.

### Navigate to Miner
```bash
cd ccminer/
```

### Configure Mining Pool
Visit [Mining Pool Stats](https://miningpoolstats.stream/veruscoin) to choose a pool.

Popular pools:
- Pool.veruscoin.io
- Luckpool.net
- Zergpool.com

### Edit Configuration
```bash
nano config.json
```

Configure:
- Pool URL and port
- Your wallet address
- Worker name (format: `wallet-address.worker-name`)

</details>

<details>
<summary><b>🚀 Running the Miner</b></summary>

### Start Mining
```bash
~/ccminer/start.sh
```

### Check Mining Status
```bash
screen -x CCminer
```

### Monitor System
```bash
htop      # CPU and memory
sensors   # Temperature
```

### Detach from Session
Press `Ctrl+A`, then `D` to leave miner running in background.

</details>

<details>
<summary><b>🔄 Auto-Start Setup</b></summary>

### Edit Crontab
```bash
crontab -e
# Choose option 1 (nano editor)
```

### Add Auto-Start Command
Add this line at the end:
```
@reboot ~/ccminer/start.sh
```

### Test Auto-Start
```bash
sudo reboot
# After reboot:
screen -x CCminer
```

</details>

<details>
<summary><b>🔧 Troubleshooting</b></summary>

### Random Reboots
- Check power supply quality
- Use 5V/3A adapter
- Monitor temperature with `sensors`

### Mining Not Starting on Boot
```bash
crontab -l                    # Verify entry exists
chmod +x ~/ccminer/start.sh   # Make executable
```

### Low Hashrate
```bash
sudo apt install cpufrequtils
sudo cpufreq-set -g performance
```

### Screen Session Issues
```bash
screen -ls                    # List sessions
screen -X -S CCminer quit     # Kill stuck session
```

### High Temperature
- Install heatsink on CPU
- Ensure proper ventilation
- Keep under 80°C

</details>

---

## Quick Commands

| Command | Description |
|---------|-------------|
| `~/ccminer/start.sh` | Start mining |
| `pkill ccminer` | Stop mining |
| `screen -x CCminer` | View mining status |
| `htop` | System monitor |
| `sensors` | Temperature readings |

---

## Resources

- [Ubuntu for Rockchip](https://github.com/Joshua-Riek/ubuntu-rockchip)
- [Android Mining Tools](https://github.com/Oink70/Android-Mining)
- [Verus Official](https://verus.io)

---

## Contributing

Contributions welcome! Feel free to submit issues or pull requests.

---

## Disclaimer

> ⚠️ Cryptocurrency mining consumes significant power and generates heat. Ensure proper cooling and power supply. Mining profitability varies with network difficulty and electricity costs. Use at your own risk.

---

<div align="center">

Built by [@bokiko](https://github.com/bokiko)

*Mine Verus on ARM64*

</div>
