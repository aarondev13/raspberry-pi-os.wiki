# Custom Cyberdeck Hardware Terminal v1.0 Layout

This manual maps out the low-level physical layout, power delivery paths, and diagnostic breakout channels constructed inside the custom 3D-printed chassis terminal.

## 1. Power Distribution Matrix (Battery-to-Board)
To ensure autonomous operations away from standard grid lines, the power system is isolated via an internal battery assembly:
* **Source Delivery Input:** High-capacity cells configured for structural portability.
* **Step-Down Regulation Node:** Bridges cell output down to a clean, stable 5.1V at 5A to completely satisfy the peak current demands of the Broadcom BCM2712 processor under heavy cross-compilation execution loads.
* **Rail Delivery:** Routed via custom solder pads directly onto the Pi 5's internal power management IC (PMIC) test traces to bypass loose external USB-C connector strain.

## 2. Onboard Debug Header Pin Routing
The following map defines the structural connections required to route diagnostic bitstreams off the single-board computer using a 3.3V USB-to-TTL serial adapter (CP2102 chipset driver line):

| Raspberry Pi 5 Debug Pin | Target UART Adapter Pin | Signal Purpose |
| :--- | :--- | :--- |
| **Pin 1 (TXD)** | RXD Pin on Adapter | Streams internal kernel strings (`printk`) down the wire |
| **Pin 2 (RXD)** | TXD Pin on Adapter | Receives incoming terminal command bytes |
| **Pin 3 (GND)** | GND Pin on Adapter | Common ground link to prevent data frame noise or corruption |

## 3. Peripheral Interfacing
* **MIPI DSI Interface:** A specialized high-speed ribbon cable links the Broadcom video output line directly to the Waveshare 5-inch mobile screen.
* **HDMI 0 Line:** Adapted out to a solid chassis-mounted port to connect the HP 27mq 1440p monitor for desk-based systems testing.
