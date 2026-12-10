# Network VXLAN-EVPN Role

Author: Brad House<br/>
License: MIT<br/>
Original Repository: https://github.com/bradh352/ansible-role-network-vxlanevpn

## Overview

This role is used to configure a Linux host for networking.  It has a base
expectation that it is controlling the entirety of the network configuration.
Any manual configuartion will be removed.

This role supports all the various common networking setup you might expect such
as network interfaces, vlans, bonds, and bridges.  In addition, it supports
VXLAN EVPN for those wanting to participate in a pure Layer3 VXLAN EVPN network.

When using VXLAN EVPN, the underlay can be provisioned using BGP Unnnumbered
(using only link-local ip addresses) when the upstream switch is participating
in the VXLAN network. Otherwise specific peers may be specified by referencing
the ansible groups for which participating members are a part of. The BGP stack
in use is FRR.

When using VXLAN EVPN, it is strongly recommended to use a network card that
supports VXLAN offloading such as Mellanox/Nvidia Connect-X4 or better.

This role is initially targeting Ubuntu, and tested on 24.04LTS.  This generates
systemd-networkd configuration directly, so should be portable to any modern
systemd system with minimal effort.

## Backup and restore

Every run starts by installing `/usr/local/sbin/network-vxlanevpn-backup` and
taking a snapshot of the network configuration the role manages, before
changing anything:

* `/etc/systemd/network/` and `/etc/systemd/networkd.conf`
* `/etc/NetworkManager/system-connections/`, `/etc/netplan/`
* `/etc/networkd-dispatcher/configuring.d/`
* `/etc/frr/frr.conf`, `/etc/frr/daemons`,
  `/etc/systemd/system/frr.service.d/`
* `/etc/sysctl.d/99-frr.conf`,
  `/etc/cloud/cloud.cfg.d/50-curtin-networking.cfg`

A snapshot is kept only if it differs from the newest one, so each snapshot is
a configuration the host actually had.  They are kept in
`/var/backups/network-vxlanevpn/`, the newest `network_vxlanevpn_backup_keep`
of them.  UFW rules are not included: the role only ever adds them.

The script needs no network, Ansible or Python, so it can be run from a serial
or BMC console on a host whose new configuration did not come up:

```
network-vxlanevpn-backup list      # the snapshots, and which matches the live config
network-vxlanevpn-backup show      # what a restore would change
network-vxlanevpn-backup restore   # restore it and reboot
```

With no ID, `show` and `restore` use the newest snapshot that differs from
the live configuration, which is the state before the last change.  `restore`
snapshots the live configuration first, so running it a second time returns to
the configuration you restored from.  It reboots by default.  Pass
`--no-reboot` to apply it yourself, and `-y` to skip the prompt.

Combined with `network_vxlanevpn_apply: false`, this lets you stage a
configuration that only works once the host is recabled.  The run writes the
new configuration without applying it, and the previous one is the snapshot
`restore` picks by default.  Then power off, recable and power on.  If the
host doesn't come up, run `restore` from the console.

## Variables used by this role

* `network_vtep_ip`: Required when using VXLAN-EVPN. IPv4 address and subnet
  used by the underlay network for VXLAN tunnel endpoints.  This IP address is
  exchanged using BGP to facilitate communication, it must be unique across the
  underlay.  A subnet mask must be specified for the firewall to know what
  address ranges are allowed, however only a `/32` will be advertised.
  e.g. `172.17.0.2/24`
* `network_vtep_sources`: List of subnets whose VTEPs may send VXLAN to this
  host.  Defaults to the subnet of `network_vtep_ip`.  Add the switches' VTEP
  subnet when they terminate VNIs this host also carries, e.g.
  `["172.17.0.0/24", "172.16.1.0/24"]`.
* `network_underlay_asn`: Required when using VXLAN-EVPN. Autonomous System
   Number to use for the underlay. This should be unique across the underly.
   The private ASN range is `64512` to `65534` and `4200000000` to `4294967294`.
* `network_underlay_interfaces`: List of interfaces to use for the underlay
  network.  These are BGP unnumbered interfaces that cannot be used for
  any other purpose.  These interfaces may be an ethernet interface, a
  configured bond, a configured bridge, or a configured vlan interface.  If not
  using this option, then `network_underlay_srcip` and at least one of
  `network_underlay_peergroups` or `network_underlay_peers` must be specified
  when using VXLAN-EVPN.  When set, `network_underlay_peergroups`,
  `network_underlay_peers` and `network_underlay_srcip` are ignored for this
  host, and other hosts leave it out of their peers, so a group can move to
  BGP Unnumbered one host at a time.  This
  configuration must specify only ***one*** of `iface`, `pattern`, `macaddr`,
  or `driver` below.
    * `ifname`: exact interface name, e.g. `ens1`, `enp7s0f0np0`.  This is also
      used if specifying a bond, bridge, or vlan interface created by this role.
    * `pattern`: Regex pattern to match on interface name.  This can add more
      than one interface at a time. e.g. `ens.*`, `ens[23]`
    * `macaddr`: Mac address of interface
    * `driver`: Driver module to match on.  This can add more than one interface
      at a time.  e.g. `mlx5_core`, `ixgbe`
    * `speed`: To set a specific speed in Mb/s, e.g. `10000`, `25000`, `100000`.
      Defaults to whatever the NIC default is.
    * `autonegotiation`: Boolean. Whether or not to enable autonegotiation.
      Default is `true`.
    * `fec`: The FEC type to use. Valid values are: `auto`, `off`, `rs`, `baser`,
      `llrs`.
* `network_underlay_peergroups`: If using VXLAN-EVPN but not using BGP
  Unnumbered, specify a *list* of groups that contain members to be peered with.
  Each member of the specified groups must contain `network_underlay_srcip` or
  an error will be thrown, except members using `network_underlay_interfaces`,
  which are skipped.
* `network_underlay_peers`: If using VXLAN-EVPN but not using BGP Unnumbered,
  a *list* of peer IP addresses to peer with in addition to any members of
  `network_underlay_peergroups`.  Use this for peers that are not hosts in the
  inventory, such as a pair of switches participating in the VXLAN fabric.
  e.g. `["10.10.0.253", "10.10.0.254"]`
* `network_underlay_bfd_interval`: BFD transmit and receive interval, in
  milliseconds, for the underlay BGP sessions.  Default `1000`.
* `network_underlay_bfd_multiplier`: Number of missed BFD packets before a peer
  is declared down.  Default `3`, so with the default interval a peer must be
  unreachable for 3 seconds before its BGP session is torn down.  BFD runs at
  the slower of the two ends' timers, so a peer with shorter timers, such as a
  switch, still waits this long for this host.
* `network_underlay_srcip`: If using VXLAN-EVPN but not using BGP
  Unnumbered, this is the source ip address for BGP peering which is required
  for this use-case.
* `network_vxlanevpn_apply`: Default `true`.  Set to `false` to write the
  configuration without applying it: no network restart, FRR reload or reboot.
  It takes effect at the next reboot.  Use it to stage a configuration that
  only works once the host is recabled, e.g.
  `-e network_vxlanevpn_apply=false`.
* `network_vxlanevpn_backup_keep`: Number of configuration snapshots to keep.
  Default `20`.  See [Backup and restore](#backup-and-restore).
* `network_underlay_mtu`: MTU to use for all underlay interfaces.  Defaults
  to `9100` if not specified.  This must be at least 54 bytes greater than
  the largest `network_vxlans` mtu.
* `network_vxlans`: List of vxlan VNIs to associate with the host.  These must
  be attached to a bridge for the host to use them.
  * `vni`: VXLAN vni (`1` to `16777215`). Required.
  * `ifname`: Bridge to attach vlan to. Required.
  * `vlan`: VLAN to assign to local bridge. Required if bridge is vlan aware.
    ***NOTE***: Currently using vlan aware bridges to attach VXLAN devices does
    not work, this is a WIP.  Please create a non-vlan-aware bridge per vxlan
    for now.  Likely requires SystemD v258+ (not released as of this writing).
  * `mtu`: MTU. Must be at least 54 bytes less than `network_underlay_mtu` or
    the MTU of the interfaces involved in the BGP EVPN sessions. Defaults to
    `1500`.  Recommended `9000` for Jumbo Frames.
* `network_interfaces`: These are interfaces which do not participate in vxlan,
  bond, or bridge networks. Must specify one (and only one) of `ifname`,
  `pattern`, `macaddr`, or `driver` for interface matching.  Ip address
  and routing information may be associated with a bridge if desired (mostly
  useful for non-vlan-aware bridges).  VLAN interfaces must
  * `name`: Name to assign network interface.  Must be specified if not using
    `ifname`.
  * `ifname`: exact interface name, e.g. `ens1`, `enp7s0f0np0`
  * `pattern`: Regex pattern to match on interface name. e.g. `ens.*`, `ens[23]`.
    Care must be taken not to match more than one interface or an error will
    be thrown.
  * `macaddr`: Mac address of interface
  * `driver`: Driver module to match on. e.g. `mlx5_core`, `ixgbe`. Care must be
    taken to not match more than one interface or an error will be thrown.
  * `mtu`: MTU. Defaults to `1500`.  Recommended `9000` for Jumbo Frames.
  * `dhcp`: Default `false`. Set to true to use dhcp (also enables ipv6 RA).
    Cannot be used with `addresses`.
  * `dhcp_allow_learning`: If dhcp is enabled, this is whether to allow learning
    of things like routes (including default route), dns, and ntp.  The default
    is `true`.
  * `addresses`: List of ip (v4 or v6) addresses with subnet mask.  Cannot be
    used with `dhcp`.  e.g.: `10.23.45.2/24`, `2600:1234::2/64`
  * `routes`: List of routes.  If none specified will only be able to access
    other machines in the same subnet.  Typically not used with `dhcp`.
    * `to`: Subnet to add route for.  Use `0.0.0.0/0` or `::/0` for default
      route for ipv4 or ipv6, respectively.
    * `via`: Gateway to use to access specified subnet. e.g. `10.23.45.1` or
      `2600:1234::1`
  * `nameservers`: Dictionary of values for DNS configuration. Typically not
    used with `dhcp`.
    * `addresses`: List of addresses for nameservers,
      e.g. `8.8.8.8` or `2001:4860:4860::8888`
    * `search`: List of search domains, e.g. `internal.example.com`
  * `speed`: To set a specific speed in Mb/s, e.g. `10000`, `25000`, `100000`.
    Defaults to whatever the NIC default is.
  * `autonegotiation`: Boolean. Whether or not to enable autonegotiation.
    Default is `true`.
  * `fec`: The FEC type to use. Valid values are: `auto`, `off`, `rs`, `baser`,
    `llrs`.
* `network_bonds`: Create LACP network bonds. Multiple interfaces may be
   specified in a bond, and when using pattern matching or driver matching
   those too may resolve to multiple interfaces.
  * `name`: Interface name to assign for bond.
  * `interfaces`: List of interfaces in the bond. Must specify one (and only
    one of) `ifname`, `pattern`, `macaddr`, or `driver` for interface matching.
    * `ifname`: exact interface name, e.g. `ens1`, `enp7s0f0np0`
    * `pattern`: Regex pattern to match on interface name. e.g. `ens.*`, `ens[23]`.
      Care must be taken not to match more than one interface or an error will
      be thrown.
    * `macaddr`: Mac address of interface
    * `driver`: Driver module to match on. e.g. `mlx5_core`, `ixgbe`. Care must be
      taken to not match more than one interface or an error will be thrown.
    * `speed`: To set a specific speed in Mb/s, e.g. `10000`, `25000`, `100000`.
      Defaults to whatever the NIC default is.
    * `autonegotiation`: Boolean. Whether or not to enable autonegotiation.
      Default is `true`.
    * `fec`: The FEC type to use. Valid values are: `auto`, `off`, `rs`, `baser`,
      `llrs`.
  * `mtu`: MTU. Defaults to `1500`.  Recommended `9000` for Jumbo Frames.
  * `dhcp`: Default `false`. Set to true to use dhcp (also enables ipv6 RA).
    Cannot be used with `addresses`.
  * `dhcp_allow_learning`: If dhcp is enabled, this is whether to allow learning
    of things like routes (including default route), dns, and ntp.  The default
    is `true`.
  * `addresses`: List of ip (v4 or v6) addresses with subnet mask.  Cannot be
    used with `dhcp`.  e.g.: `10.23.45.2/24`, `2600:1234::2/64`
  * `routes`: List of routes.  If none specified will only be able to access
    other machines in the same subnet.  Typically not used with `dhcp`.
    * `to`: Subnet to add route for.  Use `0.0.0.0/0` or `::/0` for default
      route for ipv4 or ipv6, respectively.
    * `via`: Gateway to use to access specified subnet. e.g. `10.23.45.1` or
      `2600:1234::1`
  * `nameservers`: Dictionary of values for DNS configuration. Typically not
    used with `dhcp`.
    * `addresses`: List of addresses for nameservers,
      e.g. `8.8.8.8` or `2001:4860:4860::8888`
    * `search`: List of search domains, e.g. `internal.example.com`
* `network_bridges`: Create a network bridge.
  * `name`: Interface name to assign for bridge.
  * `interfaces`: List of interfaces in the bridge. Must specify one of (and
    only one of) `ifname`, `pattern`, `macaddr`, or `driver` for interface
    matching.
    ***NOTE***: It is not recommended to reference an interface that is also
      referenced under `network_interfaces`, and not allowed for interfaces
      under listed under `network_bonds`.  The only reason one might reference
      the same interface under this section *and* `network_interfaces` might
      be if breaking out VLANs on the raw interface, but then adding the base
      untagged interface to a non-vlan-aware bridge.  This is a highly unusual
      usecase and other options should be evaluated if at all possible (for
      instance, the MTU will be inherited from the interfaces regardless of what
      is specified here).
    * `ifname`: exact interface name, e.g. `ens1`, `enp7s0f0np0`.  May also
      include the name of a bond or vlan created.
    * `pattern`: Regex pattern to match on interface name. e.g. `ens.*`, `ens[23]`.
      Care must be taken not to match more than one interface or an error will
      be thrown.
    * `macaddr`: Mac address of interface
    * `driver`: Driver module to match on. e.g. `mlx5_core`, `ixgbe`. Care must be
      taken to not match more than one interface or an error will be thrown.
    * `speed`: To set a specific speed in Mb/s, e.g. `10000`, `25000`, `100000`.
      Defaults to whatever the NIC default is.
    * `autonegotiation`: Boolean. Whether or not to enable autonegotiation.
      Default is `true`.
    * `fec`: The FEC type to use. Valid values are: `auto`, `off`, `rs`, `baser`,
      `llrs`.
    * `vlans`: List of vlans.  May be either a single vlan or a range, e.g. `10-20`.
    * `pvid`: Primary vlan id of interface.  Untagged ingress packets shall have
      this tag set, and egress packets in this vlan shall be sent out untagged.
  * `stp`: Boolean. Whether or not to enable Spanning Tree Protocol. Default `true`.
  * `vlan_aware`: Boolean. Whether or not the bridge is VLAN aware. Default `true`.
  * `vlans`: List of vlans for the bridge to support.  Should be inclusive of all
    interface vlans. May be either a single vlan or a range, e.g. `10-20`.  If not
    specified on a vlan-aware bridge, will use `1-4094`.
  * `pvid`: When `vlan_aware`, this is the default vlan id.  Required if
    assigning IP addresses to bridge directly.  Default is unset.
  * `mtu`: MTU. Defaults to `9000`.
  * `dhcp`: Default `false`. Set to true to use dhcp (also enables ipv6 RA).
    Cannot be used with `addresses`.
  * `dhcp_allow_learning`: If dhcp is enabled, this is whether to allow learning
    of things like routes (including default route), dns, and ntp.  The default
    is `true`.
  * `addresses`: List of ip (v4 or v6) addresses with subnet mask.  Cannot be
    used with `dhcp`.  e.g.: `10.23.45.2/24`, `2600:1234::2/64`
  * `routes`: List of routes.  If none specified will only be able to access
    other machines in the same subnet.  Typically not used with `dhcp`.
    * `to`: Subnet to add route for.  Use `0.0.0.0/0` or `::/0` for default
      route for ipv4 or ipv6, respectively.
    * `via`: Gateway to use to access specified subnet. e.g. `10.23.45.1` or
      `2600:1234::1`
  * `nameservers`: Dictionary of values for DNS configuration. Typically not
    used with `dhcp`.
    * `addresses`: List of addresses for nameservers,
      e.g. `8.8.8.8` or `2001:4860:4860::8888`
    * `search`: List of search domains, e.g. `internal.example.com`
* `network_vlans`: Create a vlan interface attached to a vlan-aware bridge
  in order for the host to be able to participate in the VLAN.
  * `name`: Interface name to assign for vlan. Required.
  * `ifname`: Ethernet Interface, Bridge, or Bond to attach vlan to. Required.
  * `vlan`: VLAN id to associate with interface.
  * `mtu`: MTU. Defaults to `1500`.  Recommended `9000` for Jumbo Frames.
  * `dhcp`: Default `false`. Set to true to use dhcp (also enables ipv6 RA).
    Cannot be used with `addresses`.
  * `dhcp_allow_learning`: If dhcp is enabled, this is whether to allow learning
    of things like routes (including default route), dns, and ntp.  The default
    is `true`.
  * `addresses`: List of ip (v4 or v6) addresses with subnet mask.  Cannot be
    used with `dhcp`.  e.g.: `10.23.45.2/24`, `2600:1234::2/64`
  * `routes`: List of routes.  If none specified will only be able to access
    other machines in the same subnet.  Typically not used with `dhcp`.
    * `to`: Subnet to add route for.  Use `0.0.0.0/0` or `::/0` for default
      route for ipv4 or ipv6, respectively.
    * `via`: Gateway to use to access specified subnet. e.g. `10.23.45.1` or
      `2600:1234::1`
  * `nameservers`: Dictionary of values for DNS configuration. Typically not
    used with `dhcp`.
    * `addresses`: List of addresses for nameservers,
      e.g. `8.8.8.8` or `2001:4860:4860::8888`
    * `search`: List of search domains, e.g. `internal.example.com`

* `network_vxlanevpn_apt_repo`: Optional. URL of an apt repository (unsigned,
  `[trusted=yes]`) with the pinned builds below, e.g.
  `http://apt.example.com/ubuntu-noble-evpn`.
  `network_vxlanevpn_apt_suite` defaults to the release codename,
  `network_vxlanevpn_apt_component` to `main`.
* `network_vxlanevpn_systemd_version`: Optional. Pin and install this systemd
  version, e.g. `255.4-1ubuntu8.19+local1`. See "Pinned packages".
* `network_vxlanevpn_kernel_version`: Optional. Pin and install this kernel
  version, e.g. `7.0.0-43.43~24.04.1+local1`. Needs `network_vxlanevpn_kernel_abi`
  (e.g. `7.0.0-43`) and `network_vxlanevpn_kernel_source` (e.g. `linux-hwe-7.0`).
  `network_vxlanevpn_kernel_flavour` defaults to `generic`.
* `network_vxlanevpn_frr_version`: Optional. Pin and install this FRR version,
  e.g. `8.4.4-1.1ubuntu6.8+local1`. See "Pinned packages".

### Pinned packages

EVPN needs fixes Ubuntu noble doesn't ship yet. For multihoming, FRR installs
MACs behind a remote Ethernet Segment as vxlan fdb entries that point to fdb
nexthop groups; separately, FRR 8.4.4's zebra can keep a moved MAC on its old
VTEP:

| Package | Problem | Bug |
|---|---|---|
| systemd | networkd 255 aborts on fdb nexthops, and ignores `ManageForeignNextHops=` | [LP: #2174541](https://bugs.launchpad.net/ubuntu/+source/systemd/+bug/2174541) |
| kernel | vxlan rejects dynamic fdb entries with a nexthop ID (CVE-2026-98023 fix) | [LP: #2174656](https://bugs.launchpad.net/ubuntu/+source/linux/+bug/2174656) |
| frr | zebra ignores a lower MAC-mobility sequence number from bgpd after a MAC moves, and keeps forwarding to the old VTEP | [LP: #2178228](https://bugs.launchpad.net/ubuntu/+source/frr/+bug/2178228) |

With the versions set, the role adds the repository, pins those exact versions
(priority 1001, so they win over newer Ubuntu updates), installs them without
restarting anything, and reboots (`network_vxlanevpn_reboot`, one host at a
time). For the kernel it also blocks Ubuntu's signed image of the same ABI,
which conflicts with the unsigned build, and the HWE kernel metas, which would
pull in a newer ABI without the fix. That stops kernel updates until the pin
is removed.

The repository must carry builds with the fixes above. The kernel image is
unsigned, so Secure Boot must be off.

To go back once Ubuntu ships the fixes: unset the variables (the role then
removes the pins), reinstall the HWE meta
(`apt-get install linux-generic-hwe-24.04`), upgrade, and reboot.

***NOTE***: Typically variables will be placed in the host vars, it is
recommended to create a file like `host_vars/host-fqdn.yml` that contains
these settings.

### Example

#### Single Interface
```
network_interfaces:
  - name: "mgmt"
    macaddr: "ac:1f:6b:2d:85:83"
    addresses:
      - "192.168.1.81/24"
    mtu: 1500
    routes:
      - to: 0.0.0.0/0
        via: 192.168.1.1
    nameservers:
      addresses:
        - 8.8.8.8
        - 2001:4860:4860::8888
      search:
        - testenv.bradhouse.dev
```

#### VXLAN EVPN BGP Unnumbered
```
network_vtep_ip: "172.17.0.2"
network_underlay_asn: 4201000002
network_underlay_interfaces:
  - driver: "mlx5_core"
    speed: 25000
    fec: rs
network_underlay_mtu: 9100
network_vxlans:
  - vni: 100
    mtu: 9000
    ifname: "hypervisor"
  - vni: 200
    mtu: 9000
    ifname: "ceph"
  - vni: 2
    mtu: 1500
    ifname: "public"
network_bridges:
  - name: "hypervisor"
    stp: false
    vlan_aware: false
    mtu: 9000
    addresses:
      - "10.10.100.2/24"
      - "2620:1234:100::2/64"
  - name: "ceph"
    stp: false
    vlan_aware: false
    mtu: 9000
    addresses:
      - "10.10.200.2/24"
      - "2620:1234:200::2/64"
  - name: "public"
    stp: false
    vlan_aware: false
    mtu: 1500
    addresses:
      - "10.10.1.2/24"
      - "2620:1234:1::2/64"
    routes:
      - to: "0.0.0.0/0"
        via: "10.10.1.1"
      - to: "::/0"
        via: "2620:1234:1::1/64"
    nameservers:
      addresses:
        - 8.8.8.8
        - 2001:4860:4860::8888
      search:
        - "sn1.example.com"
        - "sn2.example.com"
```

#### VXLAN EVPN via VLAN on Bridge with STP
```
network_vtep_ip: "172.17.0.2"
network_underlay_asn: 4201000002
network_underlay_srcip: "172.18.0.2"
network_underlay_peergroups:
  - "cloudstack_mgmt"
  - "cloudstack_kvm"
network_bridges:
  # Vlan-aware bridge with spanning tree with specified interfaces being trunk ports
  - name "br0"
    interfaces:
      - driver: "mlx5_core"
        speed: 25000
        fec: rs
    mtu: 9100
    stp: true
    vlan_aware: true
  # The rest are VXLAN-specific bridges where various vxlans attach
  - name: "hypervisor"
    stp: false
    vlan_aware: false
    mtu: 9000
    addresses:
      - "10.10.100.2/24"
      - "2620:1234:100::2/64"
  - name: "ceph"
    stp: false
    vlan_aware: false
    mtu: 9000
    addresses:
      - "10.10.200.2/24"
      - "2620:1234:200::2/64"
  - name: "public"
    stp: false
    vlan_aware: false
    mtu: 1500
    addresses:
      - "10.10.1.2/24"
      - "2620:1234:1::2/64"
    routes:
      - to: "0.0.0.0/0"
        via: "10.10.1.1"
      - to: "::/0"
        via: "2620:1234:1::1/64"
    nameservers:
      addresses:
        - 8.8.8.8
        - 2001:4860:4860::8888
      search:
        - "sn1.example.com"
        - "sn2.example.com"
network_vlans:
  - name: "vxlanbgp"
    vlan: 123
    addresses:
      - "172.18.0.2/24" # This matches `network_underlay_srcip` above
    mtu: 9100
    ifname: "br0"
network_vxlans:
  - vni: 100
    mtu: 9000
    ifname: "hypervisor"
  - vni: 200
    mtu: 9000
    ifname: "ceph"
  - vni: 2
    mtu: 1500
    ifname: "public"
```

#### VXLAN EVPN via VLAN on Bridge using a Bond as uplink, public interface is a vlan
```
network_vtep_ip: "172.17.0.2"
network_underlay_asn: 4201000002
network_underlay_srcip: "172.18.0.2"
network_underlay_peergroups:
  - "cloudstack_mgmt"
  - "cloudstack_kvm"
network_bonds:
  - name: "uplink"
    interfaces:
      - driver: "mlx5_core"
        speed: 25000
        fec: rs
    mtu: 9100
network_bridges:
  # Vlan-aware bridge with spanning tree with specified interfaces being trunk ports
  - name "br0"
    interfaces:
      - ifname: "uplink"
    mtu: 9100
    stp: true
    vlan_aware: true
  # The rest are VXLAN-specific bridges where various vxlans attach
  - name: "hypervisor"
    stp: false
    vlan_aware: false
    mtu: 9000
    addresses:
      - "10.10.100.2/24"
      - "2620:1234:100::2/64"
  - name: "ceph"
    stp: false
    vlan_aware: false
    mtu: 9000
    addresses:
      - "10.10.200.2/24"
      - "2620:1234:200::2/64"
network_vlans:
  - name: "vxlanbgp"
    vlan: 123
    mtu: 9100
    addresses:
      - "172.18.0.2/24" # This matches `network_underlay_srcip` above
    ifname: "br0"
  - name: "public"
    vlan: 2
    mtu: 1500
    addresses:
      - "10.10.1.2/24"
      - "2620:1234:1::2/64"
    routes:
      - to: "0.0.0.0/0"
        via: "10.10.1.1"
      - to: "::/0"
        via: "2620:1234:1::1/64"
    nameservers:
      addresses:
        - 8.8.8.8
        - 2001:4860:4860::8888
      search:
        - "sn1.example.com"
        - "sn2.example.com"
network_vxlans:
  - vni: 100
    mtu: 9000
    ifname: "hypervisor"
  - vni: 200
    mtu: 9000
    ifname: "ceph"
```
