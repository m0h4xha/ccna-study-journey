# Module 2 - Basic Switch and End Device Configuration

## 2.1 Cisco IOS Access

Cisco Internetwork Operating System (IOS) manages the operation and configuration of Cisco networking devices.

### Operating System Components

- **Hardware:** Physical components of a device.
- **Kernel:** Manages hardware resources and software interaction.
- **Shell:** Provides an interface between the user and the operating system.

Users interact with an OS through a CLI or GUI.

### Access Methods

| Method | Description |
| --- | --- |
| Console | Direct, out-of-band management access. |
| SSH | Secure, encrypted remote access over a network. |
| Telnet | Unencrypted remote access; not recommended. |
| AUX | Legacy out-of-band access through a modem. |

Terminal emulation programs include PuTTY, Tera Term, and SecureCRT.

## 2.2 IOS Navigation

Cisco IOS provides different command modes based on administrative privileges and configuration requirements.

| Mode | Prompt | Purpose |
| --- | --- | --- |
| User EXEC | `Switch>` | Basic monitoring |
| Privileged EXEC | `Switch#` | Advanced monitoring and administration |
| Global Configuration | `Switch(config)#` | Device-wide settings |
| Line Configuration | `Switch(config-line)#` | Management access settings |
| Interface Configuration | `Switch(config-if)#` | Interface settings |

### Navigation Commands

| Command | Function |
| --- | --- |
| `enable` | Enter privileged EXEC mode. |
| `disable` | Return to user EXEC mode. |
| `configure terminal` | Enter global configuration mode. |
| `exit` | Return to the previous mode. |
| `end` | Return to privileged EXEC mode from configuration mode. |

## 2.3 The Command Structure

IOS commands consist of a command followed by any required keywords and arguments.

Example:

```ios
show ip interface brief
```

- **Keyword:** A predefined element of the command syntax.
- **Argument:** A value supplied by the administrator.

### Help and Shortcuts

| Shortcut | Function |
| --- | --- |
| `?` | Display context-sensitive help. |
| Tab | Complete a uniquely identifiable command. |
| Up / Down Arrow | Navigate command history. |
| Ctrl+C | Cancel the current operation. |
| Ctrl+Z | Return to privileged EXEC mode. |
| Ctrl+Shift+6 | Interrupt an IOS operation. |

IOS reports invalid, incomplete, or ambiguous commands to help identify syntax errors.

## 2.4 Basic Device Configuration

Initial configuration includes identifying the device, restricting administrative access, and displaying an access warning.

```ios
enable
configure terminal
hostname S1

enable secret LabSecret

line console 0
 password LabPassword
 login
 exit

service password-encryption
banner motd #Authorized access only.#
end
```

### Password Security

- `enable password` protects privileged EXEC access but uses weaker protection.
- `enable secret` stores a hashed password and takes precedence over `enable password`.
- `login` enables password checking on the configured line.
- `service password-encryption` obscures plaintext passwords using reversible encryption.

Password obfuscation is not a substitute for strong password protection or SSH.

The MOTD banner displays an administrative access warning.

## 2.5 Save Configurations

| Configuration | Storage | Description |
| --- | --- | --- |
| Running Configuration | RAM | Active configuration; lost after a restart if unsaved. |
| Startup Configuration | NVRAM | Saved configuration loaded during startup. |

### Configuration Commands

```ios
show running-config
show startup-config
copy running-config startup-config
erase startup-config
reload
```

Configuration changes take effect in the running configuration immediately.

Unsaved changes can be discarded by restarting the device without saving. Configuration output can also be captured in a text file for documentation or backup.

## 2.6 Ports and Addresses

IP addresses logically identify network interfaces.

- **IPv4:** 32-bit address written in dotted-decimal notation.
- **IPv6:** 128-bit address written in hexadecimal notation.
- **Subnet Mask:** Identifies the network and host portions of an IPv4 address.
- **Default Gateway:** Provides access to destinations outside the local network.

Network interfaces connect devices through copper, fiber-optic, or wireless media.

## 2.7 Configure IP Addressing

End devices can receive IP settings through:

- **Static Configuration:** Addresses are assigned manually.
- **Dynamic Configuration:** A DHCP server automatically provides network settings.

A Layer 2 switch does not require an IP address to forward Ethernet frames.

A Switch Virtual Interface (SVI) provides a logical interface for IP-based switch management.

### SVI Configuration Example

```ios
enable
configure terminal
interface vlan 1
 ip address 192.168.1.253 255.255.255.0
 no shutdown
 exit
end
copy running-config startup-config
```

An SVI requires an active VLAN and an operational associated Layer 2 port to become fully operational.

A default gateway is required when managing the switch from a different IP network.

```ios
ip default-gateway 192.168.1.1
```

## 2.8 Verify Connectivity

| Command | Purpose |
| --- | --- |
| `show ip interface brief` | Display interface IP addresses and operational status. |
| `show running-config` | Verify the active configuration. |
| `show startup-config` | Verify the saved configuration. |
| `show version` | Display IOS and hardware information. |
| `ipconfig` | Display end-device IP configuration. |
| `ping` | Test IP reachability using ICMP. |

An interface displaying `up/up` indicates that both its status and line protocol are operational.

A successful ping confirms IP reachability to the destination at the time of testing.

Initial ping requests may time out while ARP resolves the destination MAC address.