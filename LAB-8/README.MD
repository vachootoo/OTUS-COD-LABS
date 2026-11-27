# VxLAN. Routing.

## 1. Цель работы

Нам необходимо:
1. Создать два независимых VRF: A и B.
2. Разместить клиентов в разных vrf 
4. Подключить внешний маршрутизатор GW к Leaf-3.
5. Настроить маршрутизацию между клиентами через GW, без прямого Route Leaking между VRF.
6. Проверить изоляцию VRF и прохождение межклиентского трафика.

## 2. Адресное пространство
### Loopback адреса

Каждому устройству назначается уникальный `/32` адрес на интерфейсе `Loopback0`. Так же назначаем номер автономной системы ASN.

| Device | Interface | IP address | ASN |
|---|---|---|---|
| Spine-1 | Loopback0 | `10.255.0.1/32` | ASN 65000 |
| Spine-2 | Loopback0 | `10.255.0.2/32` | ASN 65000 |
| Leaf-1 | Loopback0 | `10.255.0.11/32` | ASN 65101 |
| Leaf-2 | Loopback0 | `10.255.0.12/32` | ASN 65102 |
| Leaf-3 | Loopback0 | `10.255.0.13/32` | ASN 65103 |

---

### Point-to-Point сети

Для соединений между Spine и Leaf используются сети `/31`.

Это позволяет использовать только два IP-адреса для каждого point-to-point соединения.

| Соединение | Network | Spine IP | Leaf IP |
|---|---|---|---|
| Spine-1 ↔ Leaf-1 | `10.0.1.0/31` | `10.0.1.0` | `10.0.1.1` |
| Spine-1 ↔ Leaf-2 | `10.0.1.2/31` | `10.0.1.2` | `10.0.1.3` |
| Spine-1 ↔ Leaf-3 | `10.0.1.4/31` | `10.0.1.4` | `10.0.1.5` |
| Spine-2 ↔ Leaf-1 | `10.0.2.0/31` | `10.0.2.0` | `10.0.2.1` |
| Spine-2 ↔ Leaf-2 | `10.0.2.2/31` | `10.0.2.2` | `10.0.2.3` |
| Spine-2 ↔ Leaf-3 | `10.0.2.4/31` | `10.0.2.4` | `10.0.2.5` |

point-to-point между Leaf-3 и GW

| vrf | Соединение | Network | Spine IP | Leaf IP |
|---|---|---|---|---|
| vrf A | Leaf-3 ↔ GW | `10.0.100.0/30` | `10.0.100.1` | `10.0.100.2` |
| vrf B | Leaf-3 ↔ GW | `10.0.200.0/30` | `10.0.200.1` | `10.0.200.2` |

---

### Пользовательские сети и VNI

| VLAN | L2VNI | Подсеть | Gateway |
|---|---|---|---|
| `VLAN 10` | `VNI 10010` | `172.16.10.0/24` | `172.16.10.254` |
| `VLAN 20` | `VNI 10020` | `172.16.20.0/24` | `172.16.20.254` |

| Имя хоста | ip address | vrf |
|---|---|---|
| Host-A-1 | 172.16.10.100 | vrf A |
| Host-B-1 | 172.16.20.100 | vrf B |
| Host-A-2 | 172.16.10.101 | vrf A |
| Host-B-3 | 172.16.20.102 | vrf B |

Для VRF используется отдельный L3VNI:

vrf A

```
L3VNI: 50010
```
vrf B

```
L3VNI: 50020
```

## 3. Схема сети

![схема сети](scheme_evpn_type-5.PNG)


## 5. Конфигурация устройств

<details>
<summary>Spine-1</summary>

```
Spine-1#sh run
! Command: show running-config
! device: Spine-1 (vEOS-lab, EOS-4.33.1.1F)
!
! boot system flash:/vEOS-lab.swi
!
no aaa root
!
no service interface inactive port-id allocation disabled
!
transceiver qsfp default-mode 4x10G
!
service routing protocols model multi-agent
!
hostname Spine-1
!
spanning-tree mode mstp
!
 system l1
   unsupported speed action error
   unsupported error-correction action error
!
interface Ethernet1
   mtu 9000
   no switchport
   ip address 10.0.1.0/31
!
interface Ethernet2
   mtu 9000
   no switchport
   ip address 10.0.1.2/31
!
interface Ethernet3
   mtu 9000
   no switchport
   ip address 10.0.1.4/31
!
interface Ethernet4
!
interface Ethernet5
!
interface Ethernet6
!
interface Ethernet7
!
interface Ethernet8
!
interface Loopback0
   ip address 10.255.0.1/32
!
interface Management1
!
ip routing
!
router bgp 65000
   router-id 10.255.0.1
   timers bgp 3 9
   maximum-paths 2
   neighbor EVPN peer group
   neighbor EVPN next-hop-unchanged
   neighbor EVPN update-source Loopback0
   neighbor EVPN ebgp-multihop 3
   neighbor EVPN send-community extended
   neighbor 10.0.1.1 remote-as 65101
   neighbor 10.0.1.1 description Leaf-1
   neighbor 10.0.1.3 remote-as 65102
   neighbor 10.0.1.3 description Leaf-2
   neighbor 10.0.1.5 remote-as 65103
   neighbor 10.0.1.5 description Leaf-3
   neighbor 10.255.0.11 peer group EVPN
   neighbor 10.255.0.11 remote-as 65101
   neighbor 10.255.0.12 peer group EVPN
   neighbor 10.255.0.12 remote-as 65102
   neighbor 10.255.0.13 peer group EVPN
   neighbor 10.255.0.13 remote-as 65103
   !
   address-family evpn
      neighbor EVPN activate
   !
   address-family ipv4
      no neighbor EVPN activate
      network 10.255.0.1/32
!
router multicast
   ipv4
      software-forwarding kernel
   !
   ipv6
      software-forwarding kernel
!
end

```

</details>

<details>
<summary>Spine-2</summary>

```
Spine-2#sh run
! Command: show running-config
! device: Spine-2 (vEOS-lab, EOS-4.33.1.1F)
!
! boot system flash:/vEOS-lab.swi
!
no aaa root
!
no service interface inactive port-id allocation disabled
!
transceiver qsfp default-mode 4x10G
!
service routing protocols model multi-agent
!
hostname Spine-2
!
spanning-tree mode mstp
!
system l1
   unsupported speed action error
   unsupported error-correction action error
!
interface Ethernet1
   mtu 9000
   no switchport
   ip address 10.0.2.0/31
!
interface Ethernet2
   mtu 9000
   no switchport
   ip address 10.0.2.2/31
!
interface Ethernet3
   mtu 9000
   no switchport
   ip address 10.0.2.4/31
!
interface Ethernet4
!
interface Ethernet5
!
interface Ethernet6
!
interface Ethernet7
!
interface Ethernet8
!
interface Loopback0
   ip address 10.255.0.2/32
!
interface Management1
!
ip routing
!
router bgp 65000
   router-id 10.255.0.2
   timers bgp 3 9
   maximum-paths 2
   neighbor EVPN peer group
   neighbor EVPN next-hop-unchanged
   neighbor EVPN update-source Loopback0
   neighbor EVPN ebgp-multihop 3
   neighbor EVPN send-community extended
   neighbor 10.0.2.1 remote-as 65101
   neighbor 10.0.2.1 description Leaf-1
   neighbor 10.0.2.3 remote-as 65102
   neighbor 10.0.2.3 description Leaf-2
   neighbor 10.0.2.5 remote-as 65103
   neighbor 10.0.2.5 description Leaf-3
   neighbor 10.255.0.11 peer group EVPN
   neighbor 10.255.0.11 remote-as 65101
   neighbor 10.255.0.12 peer group EVPN
   neighbor 10.255.0.12 remote-as 65102
   neighbor 10.255.0.13 peer group EVPN
   neighbor 10.255.0.13 remote-as 65103
   !
   address-family evpn
      neighbor EVPN activate
   !
   address-family ipv4
      no neighbor EVPN activate
      network 10.255.0.2/32
!
router multicast
   ipv4
      software-forwarding kernel
   !
   ipv6
      software-forwarding kernel
!
end

```
</details>

<details>
<summary>Leaf-1</summary>

```
Leaf-1#sh run
! Command: show running-config
! device: Leaf-1 (vEOS-lab, EOS-4.33.1.1F)
!
! boot system flash:/vEOS-lab.swi
!
no aaa root
!
no service interface inactive port-id allocation disabled
!
transceiver qsfp default-mode 4x10G
!
service routing protocols model multi-agent
!
hostname Leaf-1
!
spanning-tree mode mstp
!
system l1
   unsupported speed action error
   unsupported error-correction action error
!
vlan 10
   name vxlan10010
!
vlan 20
   name vxlan10020
!
vlan 30
   name vxlan10030
!
vrf instance A
!
vrf instance B
!
interface Ethernet1
   mtu 9000
   no switchport
   ip address 10.0.1.1/31
!
interface Ethernet2
   mtu 9000
   no switchport
   ip address 10.0.2.1/31
!
interface Ethernet3
   switchport access vlan 10
!
interface Ethernet4
   switchport access vlan 20
!
interface Ethernet5
!
interface Ethernet6
   description Host-1
!
interface Ethernet7
!
interface Ethernet8
   switchport access vlan 10
!
interface Loopback0
   ip address 10.255.0.11/32
!
interface Management1
!
interface Vlan10
   vrf A
   ip address virtual 172.16.10.254/24
!
interface Vlan20
   vrf B
   ip address virtual 172.16.20.254/24
!
interface Vxlan1
   vxlan source-interface Loopback0
   vxlan udp-port 4789
   vxlan vlan 10 vni 10010
   vxlan vlan 20 vni 10020
   vxlan vrf A vni 50010
   vxlan vrf B vni 50020
!
ip virtual-router mac-address 00:1c:73:00:00:01
!
ip routing
ip routing vrf A
ip routing vrf B
!
router bgp 65101
   router-id 10.255.0.11
   timers bgp 3 9
   maximum-paths 2
   neighbor SPINE_EVPN peer group
   neighbor SPINE_EVPN remote-as 65000
   neighbor SPINE_EVPN update-source Loopback0
   neighbor SPINE_EVPN ebgp-multihop 3
   neighbor SPINE_EVPN send-community extended
   neighbor 10.0.1.0 remote-as 65000
   neighbor 10.0.1.0 description Spine-1
   neighbor 10.0.2.0 remote-as 65000
   neighbor 10.0.2.0 description Spine-2
   neighbor 10.255.0.1 peer group SPINE_EVPN
   neighbor 10.255.0.2 peer group SPINE_EVPN
   !
   vlan 10
      rd 10.255.0.11:10010
      route-target both 65000:10010
      redistribute learned
   !
   vlan 20
      rd 10.255.0.11:10020
      route-target both 65000:10020
      redistribute learned
   !
   address-family evpn
      neighbor SPINE_EVPN activate
   !
   address-family ipv4
      no neighbor SPINE_EVPN activate
      network 10.255.0.11/32
   !
   vrf A
      rd 10.255.0.11:50010
      route-target import evpn 65000:50010
      route-target export evpn 65000:50010
      redistribute connected
   !
   vrf B
      rd 10.255.0.11:50020
      route-target import evpn 65000:50020
      route-target export evpn 65000:50020
      redistribute connected
!
router multicast
   ipv4
      software-forwarding kernel
   !
   ipv6
      software-forwarding kernel
!
end


```
</details>

<details>
<summary>Leaf-2</summary>

```
Leaf-2#sh run
! Command: show running-config
! device: Leaf-2 (vEOS-lab, EOS-4.33.1.1F)
!
! boot system flash:/vEOS-lab.swi
!
no aaa root
!
no service interface inactive port-id allocation disabled
!
transceiver qsfp default-mode 4x10G
!
service routing protocols model multi-agent
!
hostname Leaf-2
!
spanning-tree mode mstp
!
system l1
   unsupported speed action error
   unsupported error-correction action error
!
vlan 10
   name vxlan10010
!
vlan 20
   name vxlan10020
!
vrf instance A
!
vrf instance B
!
interface Port-Channel6
   description Host-1
   switchport access vlan 10
   !
   evpn ethernet-segment
      identifier 0000:0000:0000:0000:0010
      route-target import 00:00:00:00:00:10
   lacp system-id 0200.0000.0010
!
interface Ethernet1
   mtu 9000
   no switchport
   ip address 10.0.1.3/31
!
interface Ethernet2
   mtu 9000
   no switchport
   ip address 10.0.2.3/31
!
interface Ethernet3
   switchport access vlan 10
!
interface Ethernet4
   switchport access vlan 20
!
interface Ethernet5
   description Host-2
!
interface Ethernet6
   description Host-1
   channel-group 6 mode active
!
interface Ethernet7
!
interface Ethernet8
   switchport access vlan 20
!
interface Loopback0
   ip address 10.255.0.12/32
!
interface Management1
!
interface Vlan10
   vrf A
   ip address virtual 172.16.10.254/24
!
interface Vlan20
   vrf B
   ip address virtual 172.16.20.254/24
!
interface Vlan30
!
interface Vxlan1
   vxlan source-interface Loopback0
   vxlan udp-port 4789
   vxlan vlan 10 vni 10010
   vxlan vlan 20 vni 10020
   vxlan vrf A vni 50010
   vxlan vrf B vni 50020
!
ip virtual-router mac-address 00:1c:73:00:00:01
!
ip routing
ip routing vrf A
ip routing vrf B
!
router bgp 65102
   router-id 10.255.0.12
   timers bgp 3 9
   maximum-paths 2
   neighbor SPINE_EVPN peer group
   neighbor SPINE_EVPN remote-as 65000
   neighbor SPINE_EVPN update-source Loopback0
   neighbor SPINE_EVPN ebgp-multihop 3
   neighbor SPINE_EVPN send-community extended
   neighbor 10.0.1.2 remote-as 65000
   neighbor 10.0.1.2 description Spine-1
   neighbor 10.0.2.2 remote-as 65000
   neighbor 10.0.2.2 description Spine-2
   neighbor 10.255.0.1 peer group SPINE_EVPN
   neighbor 10.255.0.2 peer group SPINE_EVPN
   !
   vlan 10
      rd 10.255.0.12:10010
      route-target both 65000:10010
      redistribute learned
   !
   vlan 20
      rd 10.255.0.12:10020
      route-target both 65000:10020
      redistribute learned
   !
   address-family evpn
      neighbor SPINE_EVPN activate
   !
   address-family ipv4
      no neighbor SPINE_EVPN activate
      network 10.255.0.12/32
   !
   vrf A
      rd 10.255.0.12:50010
      route-target import evpn 65000:50010
      route-target export evpn 65000:50010
      redistribute connected
   !
   vrf B
      rd 10.255.0.12:50020
      route-target import evpn 65000:50020
      route-target export evpn 65000:50020
      redistribute connected
!
router multicast
   ipv4
      software-forwarding kernel
   !
   ipv6
      software-forwarding kernel
!
end


```
</details>

<details>
<summary>Leaf-3</summary>

```
Leaf-3#sh run
! Command: show running-config
! device: Leaf-3 (vEOS-lab, EOS-4.33.1.1F)
!
! boot system flash:/vEOS-lab.swi
!
no aaa root
!
no service interface inactive port-id allocation disabled
!
transceiver qsfp default-mode 4x10G
!
service routing protocols model multi-agent
!
hostname Leaf-3
!
spanning-tree mode mstp
!
system l1
   unsupported speed action error
   unsupported error-correction action error
!
vlan 10
   name vxlan10010
!
vlan 20
   name vxlan10020
!
vlan 100,200
!
vrf instance A
!
vrf instance B
!
vrf instance TENANT
!
interface Ethernet1
   description Spine-2
   mtu 9000
   no switchport
   ip address 10.0.1.5/31
!
interface Ethernet2
   description Spine-2
   mtu 9000
   no switchport
   ip address 10.0.2.5/31
!
interface Ethernet3
   switchport trunk allowed vlan 100,200
   switchport mode trunk
!
interface Ethernet4
   switchport access vlan 20
!
interface Ethernet5
   description Host-1
!
interface Ethernet6
!
interface Ethernet7
   switchport access vlan 30
!
interface Ethernet8
   switchport access vlan 10
!
interface Loopback0
   ip address 10.255.0.13/32
!
interface Management1
!
interface Vlan10
   vrf A
   ip address virtual 172.16.10.254/24
!
interface Vlan20
   vrf B
   ip address virtual 172.16.20.254/24
!
interface Vlan100
   vrf A
   ip address 10.0.100.1/30
!
interface Vlan200
   vrf B
   ip address 10.0.200.1/30
!
interface Vxlan1
   vxlan source-interface Loopback0
   vxlan udp-port 4789
   vxlan vlan 10 vni 10010
   vxlan vlan 20 vni 10020
   vxlan vlan 30 vni 10030
   vxlan vrf A vni 50010
   vxlan vrf B vni 50020
!
ip virtual-router mac-address 00:1c:73:00:00:01
!
ip routing
ip routing vrf A
ip routing vrf B
no ip routing vrf TENANT
!
router bgp 65103
   router-id 10.255.0.13
   timers bgp 3 9
   maximum-paths 2
   neighbor SPINE_EVPN peer group
   neighbor SPINE_EVPN remote-as 65000
   neighbor SPINE_EVPN update-source Loopback0
   neighbor SPINE_EVPN ebgp-multihop 3
   neighbor SPINE_EVPN send-community extended
   neighbor 10.0.1.4 remote-as 65000
   neighbor 10.0.1.4 description Spine-1
   neighbor 10.0.2.4 remote-as 65000
   neighbor 10.0.2.4 description Spine-2
   neighbor 10.255.0.1 peer group SPINE_EVPN
   neighbor 10.255.0.2 peer group SPINE_EVPN
   !
   vlan 10
      rd 10.255.0.13:10010
      route-target both 65000:10010
      redistribute learned
   !
   vlan 20
      rd 10.255.0.13:10020
      route-target both 65000:10020
      redistribute learned
   !
   address-family evpn
      neighbor SPINE_EVPN activate
   !
   address-family ipv4
      no neighbor SPINE_EVPN activate
      network 10.255.0.13/32
   !
   vrf A
      rd 10.255.0.13:50010
      route-target import evpn 65000:50010
      route-target export evpn 65000:50010
      neighbor 10.0.100.2 remote-as 65200
      redistribute connected
      !
      address-family ipv4
         neighbor 10.0.100.2 activate
   !
   vrf B
      rd 10.255.0.13:50020
      route-target import evpn 65000:50020
      route-target export evpn 65000:50020
      neighbor 10.0.200.2 remote-as 65200
      redistribute connected
      !
      address-family ipv4
         neighbor 10.0.200.2 activate
!
router multicast
   ipv4
      software-forwarding kernel
   !
   ipv6
      software-forwarding kernel
!
end


```
</details>

<details>
<summary>GW</summary>

```
GW#sh run
! Command: show running-config
! device: GW (vEOS-lab, EOS-4.33.1.1F)
!
! boot system flash:/vEOS-lab.swi
!
no aaa root
!
no service interface inactive port-id allocation disabled
!
transceiver qsfp default-mode 4x10G
!
service routing protocols model multi-agent
!
hostname GW
!
spanning-tree mode mstp
!
system l1
   unsupported speed action error
   unsupported error-correction action error
!
vlan 100,200
!
interface Ethernet1
   switchport trunk allowed vlan 100,200
   switchport mode trunk
!
interface Ethernet2
   no switchport
!
interface Ethernet3
!
interface Ethernet4
!
interface Ethernet5
!
interface Ethernet6
!
interface Ethernet7
!
interface Ethernet8
!
interface Loopback8
   ip address 8.8.8.8/32
!
interface Management1
!
interface Vlan100
   ip address 10.0.100.2/30
!
interface Vlan200
   ip address 10.0.200.2/30
!
ip routing
!
ip prefix-list PL-A-IN seq 10 permit 172.16.10.0/24
ip prefix-list PL-B-IN seq 10 permit 172.16.20.0/24
ip prefix-list PL-DEFAULT-OUT seq 10 permit 0.0.0.0/0
!
router bgp 65200
   router-id 10.0.100.2
   neighbor 10.0.100.1 remote-as 65103
   neighbor 10.0.200.1 remote-as 65103
   !
   address-family ipv4
      neighbor 10.0.100.1 activate
      neighbor 10.0.100.1 prefix-list PL-A-IN in
      neighbor 10.0.100.1 prefix-list PL-DEFAULT-OUT out
      neighbor 10.0.100.1 default-originate
      neighbor 10.0.200.1 activate
      neighbor 10.0.200.1 prefix-list PL-B-IN in
      neighbor 10.0.200.1 prefix-list PL-DEFAULT-OUT out
      neighbor 10.0.200.1 default-originate
!
router multicast
   ipv4
      software-forwarding kernel
   !
   ipv6
      software-forwarding kernel
!
end

```
</details>

## 6. Проверка

Проверяем BGP соседство для шлюза, который будет осуществлять маршрутизацию между vrf A и vrf B

```
Leaf-3#show ip bgp summary vrf A
BGP summary information for VRF A
Router identifier 172.16.10.254, local AS number 65103
Neighbor Status Codes: m - Under maintenance
  Neighbor   V AS           MsgRcvd   MsgSent  InQ OutQ  Up/Down State   PfxRcd                                PfxAcc
  10.0.100.2 4 65200           4930      5028    0    0 00:01:22 Estab   1    
```
```
Leaf-3#show ip bgp summary vrf B
BGP summary information for VRF B
Router identifier 172.16.20.254, local AS number 65103
Neighbor Status Codes: m - Under maintenance
  Neighbor   V AS           MsgRcvd   MsgSent  InQ OutQ  Up/Down State   PfxRcd PfxAcc
  10.0.200.2 4 65200           4996      5102    0    0 00:05:47 Estab   1      1
```

Проверяем EVPN Type-5
```
Leaf-1#show bgp evpn route-type ip-prefix ipv4
BGP routing table information for VRF default
Router identifier 10.255.0.11, local AS number 65101
Route status codes: * - valid, > - active, S - Stale, E - ECMP head, e - ECMP
                    c - Contributing to ECMP, % - Pending best path selection
Origin codes: i - IGP, e - EGP, ? - incomplete
AS Path Attributes: Or-ID - Originator ID, C-LST - Cluster List, LL Nexthop - Link Local Nexthop

          Network                Next Hop              Metric  LocPref Weight  Path
 * >Ec    RD: 10.255.0.13:50010 ip-prefix 0.0.0.0/0
                                 10.255.0.13           -       100     0       65000 65103 65200 ?
 *  ec    RD: 10.255.0.13:50010 ip-prefix 0.0.0.0/0
                                 10.255.0.13           -       100     0       65000 65103 65200 ?
 * >Ec    RD: 10.255.0.13:50020 ip-prefix 0.0.0.0/0
                                 10.255.0.13           -       100     0       65000 65103 65200 ?
 *  ec    RD: 10.255.0.13:50020 ip-prefix 0.0.0.0/0
                                 10.255.0.13           -       100     0       65000 65103 65200 ?
 * >Ec    RD: 10.255.0.13:50010 ip-prefix 10.0.100.0/30
                                 10.255.0.13           -       100     0       65000 65103 i
 *  ec    RD: 10.255.0.13:50010 ip-prefix 10.0.100.0/30
                                 10.255.0.13           -       100     0       65000 65103 i
 * >Ec    RD: 10.255.0.13:50020 ip-prefix 10.0.200.0/30
                                 10.255.0.13           -       100     0       65000 65103 i
 *  ec    RD: 10.255.0.13:50020 ip-prefix 10.0.200.0/30
                                 10.255.0.13           -       100     0       65000 65103 i
 * >      RD: 10.255.0.11:50010 ip-prefix 172.16.10.0/24
                                 -                     -       -       0       i
 * >Ec    RD: 10.255.0.12:50010 ip-prefix 172.16.10.0/24
                                 10.255.0.12           -       100     0       65000 65102 i
 *  ec    RD: 10.255.0.12:50010 ip-prefix 172.16.10.0/24
                                 10.255.0.12           -       100     0       65000 65102 i
 * >Ec    RD: 10.255.0.13:50010 ip-prefix 172.16.10.0/24
                                 10.255.0.13           -       100     0       65000 65103 i
 *  ec    RD: 10.255.0.13:50010 ip-prefix 172.16.10.0/24
                                 10.255.0.13           -       100     0       65000 65103 i
 * >      RD: 10.255.0.11:50020 ip-prefix 172.16.20.0/24
                                 -                     -       -       0       i
 * >Ec    RD: 10.255.0.12:50020 ip-prefix 172.16.20.0/24
                                 10.255.0.12           -       100     0       65000 65102 i
 *  ec    RD: 10.255.0.12:50020 ip-prefix 172.16.20.0/24
                                 10.255.0.12           -       100     0       65000 65102 i
 * >Ec    RD: 10.255.0.13:50020 ip-prefix 172.16.20.0/24
                                 10.255.0.13           -       100     0       65000 65103 i
 *  ec    RD: 10.255.0.13:50020 ip-prefix 172.16.20.0/24
                                 10.255.0.13           -       100     0       65000 65103 i

```

```
Leaf-2#show bgp evpn route-type ip-prefix ipv4
BGP routing table information for VRF default
Router identifier 10.255.0.12, local AS number 65102
Route status codes: * - valid, > - active, S - Stale, E - ECMP head, e - ECMP
                    c - Contributing to ECMP, % - Pending best path selection
Origin codes: i - IGP, e - EGP, ? - incomplete
AS Path Attributes: Or-ID - Originator ID, C-LST - Cluster List, LL Nexthop - Link Local Nexthop

          Network                Next Hop              Metric  LocPref Weight  Path
 * >Ec    RD: 10.255.0.13:50010 ip-prefix 0.0.0.0/0
                                 10.255.0.13           -       100     0       65000 65103 65200 ?
 *  ec    RD: 10.255.0.13:50010 ip-prefix 0.0.0.0/0
                                 10.255.0.13           -       100     0       65000 65103 65200 ?
 * >Ec    RD: 10.255.0.13:50020 ip-prefix 0.0.0.0/0
                                 10.255.0.13           -       100     0       65000 65103 65200 ?
 *  ec    RD: 10.255.0.13:50020 ip-prefix 0.0.0.0/0
                                 10.255.0.13           -       100     0       65000 65103 65200 ?
 * >Ec    RD: 10.255.0.13:50010 ip-prefix 10.0.100.0/30
                                 10.255.0.13           -       100     0       65000 65103 i
 *  ec    RD: 10.255.0.13:50010 ip-prefix 10.0.100.0/30
                                 10.255.0.13           -       100     0       65000 65103 i
 * >Ec    RD: 10.255.0.13:50020 ip-prefix 10.0.200.0/30
                                 10.255.0.13           -       100     0       65000 65103 i
 *  ec    RD: 10.255.0.13:50020 ip-prefix 10.0.200.0/30
                                 10.255.0.13           -       100     0       65000 65103 i
 * >Ec    RD: 10.255.0.11:50010 ip-prefix 172.16.10.0/24
                                 10.255.0.11           -       100     0       65000 65101 i
 *  ec    RD: 10.255.0.11:50010 ip-prefix 172.16.10.0/24
                                 10.255.0.11           -       100     0       65000 65101 i
 * >      RD: 10.255.0.12:50010 ip-prefix 172.16.10.0/24
                                 -                     -       -       0       i
 * >Ec    RD: 10.255.0.13:50010 ip-prefix 172.16.10.0/24
                                 10.255.0.13           -       100     0       65000 65103 i
 *  ec    RD: 10.255.0.13:50010 ip-prefix 172.16.10.0/24
                                 10.255.0.13           -       100     0       65000 65103 i
 * >Ec    RD: 10.255.0.11:50020 ip-prefix 172.16.20.0/24
                                 10.255.0.11           -       100     0       65000 65101 i
 *  ec    RD: 10.255.0.11:50020 ip-prefix 172.16.20.0/24
                                 10.255.0.11           -       100     0       65000 65101 i
 * >      RD: 10.255.0.12:50020 ip-prefix 172.16.20.0/24
                                 -                     -       -       0       i
 * >Ec    RD: 10.255.0.13:50020 ip-prefix 172.16.20.0/24
                                 10.255.0.13           -       100     0       65000 65103 i
 *  ec    RD: 10.255.0.13:50020 ip-prefix 172.16.20.0/24
                                 10.255.0.13           -       100     0       65000 65103 i


```
Проверяем наш Border Leaf (Leaf3)

```
show ip bgp vrf A
BGP routing table information for VRF A
Router identifier 172.16.10.254, local AS number 65103
Route status codes: s - suppressed contributor, * - valid, > - active, E - ECMP head, e - ECMP
                    S - Stale, c - Contributing to ECMP, b - backup, L - labeled-unicast
                    % - Pending best path selection
Origin codes: i - IGP, e - EGP, ? - incomplete
RPKI Origin Validation codes: V - valid, I - invalid, U - unknown
AS Path Attributes: Or-ID - Originator ID, C-LST - Cluster List, LL Nexthop - Link Local Nexthop

          Network                Next Hop              Metric  AIGP       LocPref Weight  Path
 * >      0.0.0.0/0              10.0.100.2            0       -          100     0       65200 ?
 * >      10.0.100.0/30          -                     -       -          -       0       i
 * >      172.16.10.0/24         -                     -       -          -       0       i
 *  Ec    172.16.10.0/24         10.255.0.11           0       -          100     0       65000 65101 i
 *  ec    172.16.10.0/24         10.255.0.11           0       -          100     0       65000 65101 i
 *  ec    172.16.10.0/24         10.255.0.12           0       -          100     0       65000 65102 i
 *  ec    172.16.10.0/24         10.255.0.12           0       -          100     0       65000 65102 i

```
```
Leaf-3#show ip bgp vrf B
BGP routing table information for VRF B
Router identifier 172.16.20.254, local AS number 65103
Route status codes: s - suppressed contributor, * - valid, > - active, E - ECMP head, e - ECMP
                    S - Stale, c - Contributing to ECMP, b - backup, L - labeled-unicast
                    % - Pending best path selection
Origin codes: i - IGP, e - EGP, ? - incomplete
RPKI Origin Validation codes: V - valid, I - invalid, U - unknown
AS Path Attributes: Or-ID - Originator ID, C-LST - Cluster List, LL Nexthop - Link Local Nexthop

          Network                Next Hop              Metric  AIGP       LocPref Weight  Path
 * >      0.0.0.0/0              10.0.200.2            0       -          100     0       65200 ?
 * >      10.0.200.0/30          -                     -       -          -       0       i
 * >      172.16.20.0/24         -                     -       -          -       0       i
 *  Ec    172.16.20.0/24         10.255.0.11           0       -          100     0       65000 65101 i
 *  ec    172.16.20.0/24         10.255.0.11           0       -          100     0       65000 65101 i
 *  ec    172.16.20.0/24         10.255.0.12           0       -          100     0       65000 65102 i
 *  ec    172.16.20.0/24         10.255.0.12           0       -          100     0       65000 65102 i
```

Проверим таблицу маршрутизации

```
Leaf-3#show ip route vrf A

VRF: A
Source Codes:
       C - connected, S - static, K - kernel,
       O - OSPF, IA - OSPF inter area, E1 - OSPF external type 1,
       E2 - OSPF external type 2, N1 - OSPF NSSA external type 1,
       N2 - OSPF NSSA external type2, B - Other BGP Routes,
       B I - iBGP, B E - eBGP, R - RIP, I L1 - IS-IS level 1,
       I L2 - IS-IS level 2, O3 - OSPFv3, A B - BGP Aggregate,
       A O - OSPF Summary, NG - Nexthop Group Static Route,
       V - VXLAN Control Service, M - Martian,
       DH - DHCP client installed default route,
       DP - Dynamic Policy Route, L - VRF Leaked,
       G  - gRIBI, RC - Route Cache Route,
       CL - CBF Leaked Route

Gateway of last resort:
 B E      0.0.0.0/0 [200/0]
           via 10.0.100.2, Vlan100

 C        10.0.100.0/30
           directly connected, Vlan100
 C        172.16.10.0/24
           directly connected, Vlan10
```
```
Leaf-3#show ip route vrf B

VRF: B
Source Codes:
       C - connected, S - static, K - kernel,
       O - OSPF, IA - OSPF inter area, E1 - OSPF external type 1,
       E2 - OSPF external type 2, N1 - OSPF NSSA external type 1,
       N2 - OSPF NSSA external type2, B - Other BGP Routes,
       B I - iBGP, B E - eBGP, R - RIP, I L1 - IS-IS level 1,
       I L2 - IS-IS level 2, O3 - OSPFv3, A B - BGP Aggregate,
       A O - OSPF Summary, NG - Nexthop Group Static Route,
       V - VXLAN Control Service, M - Martian,
       DH - DHCP client installed default route,
       DP - Dynamic Policy Route, L - VRF Leaked,
       G  - gRIBI, RC - Route Cache Route,
       CL - CBF Leaked Route

Gateway of last resort:
 B E      0.0.0.0/0 [200/0]
           via 10.0.200.2, Vlan200

 C        10.0.200.0/30
           directly connected, Vlan200
 C        172.16.20.0/24
           directly connected, Vlan20

```
Проверки для GW

```
GW#sh ip bgp
BGP routing table information for VRF default
Router identifier 10.0.100.2, local AS number 65200
Route status codes: s - suppressed contributor, * - valid, > - active, E - ECMP head, e - ECMP
                    S - Stale, c - Contributing to ECMP, b - backup, L - labeled-unicast
                    % - Pending best path selection
Origin codes: i - IGP, e - EGP, ? - incomplete
RPKI Origin Validation codes: V - valid, I - invalid, U - unknown
AS Path Attributes: Or-ID - Originator ID, C-LST - Cluster List, LL Nexthop - Link Local Nexthop

          Network                Next Hop              Metric  AIGP       LocPref Weight  Path
 * >      172.16.10.0/24         10.0.100.1            0       -          100     0       65103 i
 * >      172.16.20.0/24         10.0.200.1            0       -          100     0       65103 i
```
```
GW#sh ip route bgp

VRF: default
Source Codes:
       C - connected, S - static, K - kernel,
       O - OSPF, IA - OSPF inter area, E1 - OSPF external type 1,
       E2 - OSPF external type 2, N1 - OSPF NSSA external type 1,
       N2 - OSPF NSSA external type2, B - Other BGP Routes,
       B I - iBGP, B E - eBGP, R - RIP, I L1 - IS-IS level 1,
       I L2 - IS-IS level 2, O3 - OSPFv3, A B - BGP Aggregate,
       A O - OSPF Summary, NG - Nexthop Group Static Route,
       V - VXLAN Control Service, M - Martian,
       DH - DHCP client installed default route,
       DP - Dynamic Policy Route, L - VRF Leaked,
       G  - gRIBI, RC - Route Cache Route,
       CL - CBF Leaked Route

 B E      172.16.10.0/24 [200/0]
           via 10.0.100.1, Vlan100
 B E      172.16.20.0/24 [200/0]
           via 10.0.200.1, Vlan200
```

Проверка связности клиентов между двумы разными vrf

```
Host-A-1> ping 172.16.20.100

84 bytes from 172.16.20.100 icmp_seq=1 ttl=59 time=37.832 ms
84 bytes from 172.16.20.100 icmp_seq=2 ttl=59 time=37.515 ms
84 bytes from 172.16.20.100 icmp_seq=3 ttl=59 time=38.349 ms
84 bytes from 172.16.20.100 icmp_seq=4 ttl=59 time=44.898 ms
84 bytes from 172.16.20.100 icmp_seq=5 ttl=59 time=35.995 ms
```
Убеждаемся что связь осуществляется через шлюз

```
Host-A-1> trace 172.16.20.100
trace to 172.16.20.100, 8 hops max, press Ctrl+C to stop
 1     *  *  *
 2   172.16.10.254   15.922 ms  14.595 ms  13.251 ms
 3   10.0.100.2   16.559 ms  15.796 ms  16.050 ms
 4   10.0.200.1   16.681 ms  21.635 ms  19.343 ms
 5   172.16.20.254   35.460 ms  34.862 ms  37.388 ms
 6   *172.16.20.100   30.810 ms 
```
Погасим соседство на GW
```
GW(config)#router bgp 65200
GW(config-router-bgp)#neighbor 10.0.100.1 shutdown

```
Связь между vrf A и vrf B нарушена

```
Host-A-1> ping 172.16.20.100

*172.16.10.254 icmp_seq=1 ttl=64 time=5.172 ms (ICMP type:3, code:0, Destination network unreachable)
*172.16.10.254 icmp_seq=2 ttl=64 time=8.442 ms (ICMP type:3, code:0, Destination network unreachable)
*172.16.10.254 icmp_seq=3 ttl=64 time=5.334 ms (ICMP type:3, code:0, Destination network unreachable)
*172.16.10.254 icmp_seq=4 ttl=64 time=3.359 ms (ICMP type:3, code:0, Destination network unreachable)
*172.16.10.254 icmp_seq=5 ttl=64 time=3.445 ms (ICMP type:3, code:0, Destination network unreachable)

```

