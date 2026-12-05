# Application

<!-- markdownlint-disable MD033 -->

> [!WARNING]
> **This image is being retired.** The binhex VPN images are being archived and
> the images will be removed from the registry three months later. Your existing
> container keeps running, but it will not be updated again.
>
> [Read the archiving announcement for what this means and how to migrate.](https://github.com/binhex/documentation/blob/master/docker/various/ARCHIVE.md)

[Privoxy](http://www.privoxy.org/)

[OpenVPN](https://openvpn.net/)

[WireGuard](https://www.wireguard.com/)

## Description

Privoxy is a non-caching web proxy with filtering capabilities for enhancing
privacy, manipulating cookies and modifying web page data and HTTP headers
before the page is rendered by the browser. Privoxy is a "privacy enhancing
proxy", filtering Web pages and removing advertisements.

OpenVPN is an open-source software application that implements virtual private
network (VPN) techniques for creating secure point-to-point or site-to-site
connections in routed or bridged configurations and remote access facilities. It
uses a custom security protocol that utilizes SSL/TLS for key exchange.

WireGuard is an extremely simple yet fast and modern VPN that utilizes
state-of-the-art cryptography. It aims to be faster, simpler, leaner, and more
useful than IPsec, while avoiding the massive headache. It intends to be
considerably more performant than OpenVPN. WireGuard is designed as a general
purpose VPN for running on embedded interfaces and super computers alike, fit
for many different circumstances. Initially released for the Linux kernel, it is
now cross-platform (Windows, macOS, BSD, iOS, Android) and widely deployable. It
is currently under heavy development, but already it might be regarded as the
most secure, easiest to use, and simplest VPN solution in the industry.

## Build notes

This is an intermediate Docker image which is used as a base image for other
Docker images which require the OpenVPN client.

## Usage

N/A, intermediate image used as a base for *VPN Docker Images.

## Access application

N/A

## Example

N/A, intermediate image used as a base for *VPN Docker Images.

## Docker Configuration

This image does not require `--privileged`. The minimum Docker options for each
VPN client are:

**WireGuard**

```bash
--cap-add=NET_ADMIN \
--sysctl="net.ipv4.conf.all.src_valid_mark=1"
```

**OpenVPN**

```bash
--cap-add=NET_ADMIN \
--device=/dev/net/tun
```

`--privileged=true` remains fully supported for backward compatibility.

### USERSPACE_WIREGUARD

Controls which WireGuard implementation is used. Accepted values:

| Value  | Behavior |
|--------|----------|
| `auto` | (default) Auto-detect kernel WireGuard support, fall back to boringtun-cli if unavailable |
| `yes`  | Force userspace implementation (boringtun-cli) |
| `no`   | Force kernel implementation (requires kernel 5.6+ or wireguard-dkms) |

## Notes

N/A
___
If you appreciate my work, then please consider buying me a beer  :D

[![PayPal donation](https://www.paypal.com/en_US/i/btn/btn_donate_SM.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=MM5E27UX6AUU4)

[Documentation](https://github.com/binhex/documentation) | [Support forum](http://forums.unraid.net/index.php?topic=45811.0)
