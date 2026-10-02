# Prerequisites:
Make sure `dwc2` (or `dwc3`) driver is **previously loaded** on capable device, **and** configuration is set to **OTG peripheral** mode: depending on devices, this may be driven by hardware (including cable) and/or software.\
(e.g., on supporting Pi devices, just add `dtoverlay=dwc2,dr_mode=peripheral` in `usercfg.txt` to force both by software)

# OpenRC service / Alpine install
## Installing & configuring:
On Alpine, package can be installed from `community` repository (`edge` branch if not available in specific release):  
`apk add xg_multi`  
Alternatively files may be installed manually:
```
install -m755 xg_multi /usr/bin/xg_multi
install -m755 services/openrc/xg_multi.initd /etc/init.d/xg_multi
install -m644 services/openrc/xg_multi.confd /etc/conf.d/xg_multi
```

After device is connected to host via USB cable, `xg_multi` may be run from command-line (check [options](https://github.com/macmpi/xg_multi#setup-procedure)) with admin privileges:  
`xg_multi`

Network settings for the interface (typically `usb0`) can then be configured with `setup-interfaces` (or `setup-alpine`) on Alpine, or manually (exemple below with static IPv4):
```
cat <<-EOF1 >>/etc/network/interfaces && cat <<-EOF2 >/etc/resolv.conf
	auto usb0
	iface usb0 inet static
	    address 10.42.0.2/24
	    gateway 10.42.0.1

EOF1
	nameserver 1.1.1.1
	nameserver 1.0.0.1
EOF2
rc-service networking restart
```
>[!WARNING]
>On some low-end CPU devices like PiZeroW, some [race condition may generate conflicts](https://github.com/raspberrypi/linux/issues/7188#issuecomment-4893596915) if mass-storage is enabled and interface is not brough-in first: it is recommended to always keep `usb0` as first interface after local `lo`.

## Running as a boot service:
Eventually set default parameters editing [`/etc/conf.d/xg_multi`](https://github.com/macmpi/xg_multi/blob/main/services/openrc/xg_multi.confd)

Start service:  
`rc-service xg_multi start`

Enable service at boot:  
`rc-update add xg_multi boot`

To leverage serial connection for console login at boot, user may choose to either:
- modify `/etc/inittab` and add `ttyGS0::respawn:/sbin/getty -L 115200 ttyGS0 vt100`
- install `agetty` as follows:
```
apk add agetty agetty-openrc
ln -s /etc/init.d/agetty /etc/init.d/agetty.ttyGS0
cp /etc/conf.d/agetty /etc/conf.d/agetty.ttyGS0
rc-update add agetty.ttyGS0 boot
```
and edit conf.d file as follows:
```
> cat /etc/conf.d/agetty.ttyGS0
# make agetty quiet
#quiet="yes"

# Set the baud rate of the terminal line
baud="115200"

# set the terminal type
term_type=vt100

# extra options to pass to agetty for this port
agetty_options="-L -w"
```

# Systemd service
## Installing & configuring:
Files may be installed manually:
```
install -m755 xg_multi /usr/bin/xg_multi
install -m644 services/systemd/xg_multi.service /usr/lib/systemd/system/xg_multi.service
install -m644 services/systemd/xg_multi.default /etc/default/xg_multi
systemctl daemon-reload
```

After device is connected to host via USB cable, `xg_multi` may be run from command-line (check [options](https://github.com/macmpi/xg_multi#setup-procedure)) with admin privileges:  
`xg_multi`

Network settings for the interface (typically `usb0`) can be configured (exemple below with static IPv4):
```
nmcli connection add type ethernet ifname usb0 con-name "gadget" ipv4.method manual ipv4.address 10.42.0.2/24 ipv4.gateway 10.42.0.1
nmcli connection mod "gadget" ipv4.dns "1.1.1.1,1.0.0.1"
nmcli connection up "gadget"
```

>[!WARNING]
>On some low-end CPU devices like PiZeroW, some [race condition may generate conflicts](https://github.com/raspberrypi/linux/issues/7188#issuecomment-4893596915) if mass-storage is enabled and interface is not brough-in first: it is recommended to always keep `usb0` as first interface after local `lo`.

## Running as a boot service:
Eventually set default parameters editing [`/etc/default/xg_multi`](https://github.com/macmpi/xg_multi/blob/main/services/systemd/xg_multi.default)

Start service:  
`service xg_multi start`

Enable services at boot:  
`systemctl enable xg_multi`  
and eventually for console:  
`systemctl enable serial-getty@ttyGS0`

On distros relying on `network-manager`, gadget interface may be unmanaged by default (on Debian & derivatives, like PiOS for instance):
```
$ grep "NM_UNMANAGED" /usr/lib/udev/rules.d/85-nm-unmanaged.rules
ENV{INTERFACE}=="vboxnet[0-9]*", ENV{NM_UNMANAGED}="1"
ATTR{address}=="00:50:56:*", ENV{INTERFACE}=="vmnet[0-9]*", ENV{NM_UNMANAGED}="1"
ATTR{address}=="00:1c:42:*", ENV{INTERFACE}=="vnic[0-9]*", ENV{NM_UNMANAGED}="1"
ENV{ID_NET_DRIVER}=="veth", ENV{INTERFACE}!="eth[0-9]*", ENV{NM_UNMANAGED}="1"
ENV{DEVTYPE}=="gadget", ENV{NM_UNMANAGED}="1"
```
It can be overriden by adding the following rule:  
`echo "ENV{DEVTYPE}==\"gadget\", ENV{NM_UNMANAGED}=\"0\"" | sudo tee -a /etc/udev/rules.d/99-gadget-managed.rules`

