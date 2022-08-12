# Predefined views
* [System view (default)](#System-view)
* [InfiniBand view](#InfiniBand-view)
* [RoCE view](#RoCE-view)
* [Cable view](#Cable-view)
* [Traffic view](#Traffic-view)
* [LLDP view](#LLDP-view)
* [DPU view](#DPU-view)


# Supported non standard HCAs and/or configurations
* [Socket direct HCA](#Socket-direct-HCA)
* [ROCE LAG (bond)](#ROCE-LAG-bond)
* [SR-IOV](#SR-IOV)

# Use cases and special features
* [Clusters debugging](#Clusters-debugging)
* [Elastic output](#Elastic-output)

***
# System view
In this view parameters shown that are at most interest from the system point of view<br>
In below example you can see 2 interfaces, where firs one configured as IB and the second one as Etherenet<br>
Both of them have ipv4 address configured and both connected at 100Gbit/s<br>
In addition, there is an error shown: The CX5 HCA requires 16 PCI lanes, however only 8 PCI lanes available in this slot.

```
#lshca
---------------------------------------------------------------------------------------------------
Dev #1
 Desc: Mellanox Technologies MT27800 Family [ConnectX-5]
 PN: MCX556A-ECAT  rev. A3
 PSID: MT_0000000008
 SN: MT.............
 FW: 16.28.2006
 Tempr: 45
---------------------------------------------------------------------------------------------------
  PCI_addr   |  RDMA  | Net  | Numa | IpStat  | Link | Rate | LnkCapWidth | LnkStaWidth | HCA_Type
---------------------------------------------------------------------------------------------------
0000:81:00.0 | mlx5_2 | ib2  |  1   | up_ip4  |  IB  | 100  |   x16 G3    |   x8 >!<    |  MT4119
0000:81:00.1 | mlx5_3 | p2p2 |  1   | up_ip46 | Eth  | 100  |   x16 G3    |   x8 >!<    |  MT4119
---------------------------------------------------------------------------------------------------

```

# InfiniBand view
In this view InfiniBand parameters shown.<br>
Mainly showing information about self and directly connected device<br>
*Note*: second port on below output is Ethernet<br>
*Note2*: if deeper understanding of connected IB fabric required - use `ibnetdiscover`
```
#lshca -w ib
------------------------------------------------------------------------------------------------------------------------------------------------------------
Dev #2
 Desc: Mellanox Technologies MT27800 Family [ConnectX-5]
 PN: MCX556A-ECAT  rev. A3
 PSID: MT_0000000008
 SN: MT..........
 FW: 16.28.2006
------------------------------------------------------------------------------------------------------------------------------------------------------------
 RDMA  | Net  | Numa | IpStat  | VrtHCA | PLid |      PGuid       |    IbNetPref     |      SMGuid      |      SwGuid      |         SwDescription
------------------------------------------------------------------------------------------------------------------------------------------------------------
mlx5_2 | ib2  |  1   | up_ip4  |  Phys  | 960  | ec0d9a0300c04a34 | fe800000000000c5 | f452140300187fb0 | ec0d9a0300b41a50 | SwitchIB Mellanox Technologies
mlx5_3 | p2p2 |  1   | up_ip46 |  N/A   |  0   | ee0d9afffec04a35 | fe80000000000000 |      =N/A=       |      =N/A=       |             =N/A=
------------------------------------------------------------------------------------------------------------------------------------------------------------

```

# RoCE view
In this view RoCE parameters shown.<br>
Currently the only RoCE specific parameter is lossless configuration. See [this document](https://community.mellanox.com/s/article/lossless-roce-configuration-for-linux-drivers-in-dscp-based-qos-mode) for configuration details<br>
If one of the lossless configuration components is miss configured, bitmap used to show the issue. See [[extended help|Extended-help]] for more information

```
#lshca -ow Dev=#2 -w roce
----------------------------------------------------------
Dev #2
 Desc: Mellanox Technologies MT27800 Family [ConnectX-5]
 PN: MCX556A-ECAT  rev. A3
 PSID: MT_0000000008
 SN: MT.........
 FW: 16.28.2006
----------------------------------------------------------
  PCI_addr   |  RDMA  | Net  | Numa | IpStat  | RoCEstat
----------------------------------------------------------
0000:81:00.0 | mlx5_2 | ib2  |  1   | up_ip4  |   N/A
0000:81:00.1 | mlx5_3 | p2p2 |  1   | up_ip46 | Lossless
----------------------------------------------------------
```

# Cable view
_from ver. 3.5_<br>
In this view cable related parameters shown.<br>
Output based on `mlxcables` and `mlxlink` commands. If more information required, use them directly.<br>
MST device name of each interface showed to ease further investigation.
```
#lshca  -w cable
-----------------------------------------------------------------------------------------------------------------------------------------------
Dev #1
 Desc: Mellanox Technologies MT28908 Family [ConnectX-6]
 PN: MCX654106A-HCAT  rev. A5
 PSID: MT_0000000228
 SN: MT.........
 FW: 20.28.2006
-----------------------------------------------------------------------------------------------------------------------------------------------
 RDMA  | Net  |         MST_device         |      CblPN      |     CblSN     | CblLng |    PhyLinkStat    | PhyLnkSpd |       PhyAnalisys
-----------------------------------------------------------------------------------------------------------------------------------------------
mlx5_0 | ib0  |  /dev/mst/mt4123_pciconf0  | MCP1650-H01AE30 | MT1830VS08155 |   1m   |      LinkUp       |  IB-HDR   |        No_issue
mlx5_1 | ib1  | /dev/mst/mt4123_pciconf0.1 |                 |               |        | ETH_AN_FSM_ENABLE |    N/A    | The_cable_is_unplugged.
-----------------------------------------------------------------------------------------------------------------------------------------------
Dev #2
 Desc: Mellanox Technologies MT27800 Family [ConnectX-5]
 PN: MCX556A-ECAT  rev. A3
 PSID: MT_0000000008
 SN: MT.............
 FW: 16.28.2006
-----------------------------------------------------------------------------------------------------------------------------------------------
 RDMA  | Net  |         MST_device         |      CblPN      |     CblSN     | CblLng |    PhyLinkStat    | PhyLnkSpd
-----------------------------------------------------------------------------------------------------------------------------------------------
mlx5_2 | ib2  |  /dev/mst/mt4119_pciconf0  |  MCP1600-E01A   | MT1729VS03711 |   2m   |      LinkUp       |  IB-EDR
mlx5_3 | p2p2 | /dev/mst/mt4119_pciconf0.1 |  MCP1600-E01A   | MT1729VS03778 |   2m   |      LinkUp       |  100GbE
-----------------------------------------------------------------------------------------------------------------------------------------------

```

# Traffic view
_from ver. 3.6_<br>
In this view traffic related parameters shown.<br>
K = 1000bit/s
```
#lshca -w traffic
----------------------------------------------------------
Dev #1
 Desc: Mellanox Technologies MT27800 Family [ConnectX-5]
 PN: MCX556A-ECAT  rev. A2
 PSID: MT_0000000008
 SN: MT..........
 FW: 16.28.2006
----------------------------------------------------------
 RDMA  | Net  | TX_bps | RX_bps
----------------------------------------------------------
mlx5_2 | ib2  |  1.2M  | 45.1G
mlx5_3 | p2p2 |  0.0   |  0.0
----------------------------------------------------------
```

# LLDP view
_from ver. 3.7_<br>
In this view one can see [LLDP](https://en.wikipedia.org/wiki/Link_Layer_Discovery_Protocol) information sent by directly connected Ethernet device.<br>
**NOTE**: LLDP is a passive protocol, it send packets every 30 sec. It might take up to `30_sec x num_of_eth_interfaces` to run<br>
**NOTE2**: Requires Python3 or lshca binary<br>
**NOTE3**: Doesn't works on DPUs, correct  for _ver 3.8_
```
#lshca -w lldp
-----------------------------------------------------------------------------------------------------------------------
Dev #1
 Desc: Mellanox Technologies MT27800 Family [ConnectX-5]
 PN: MCX556A-ECAT  rev. A3
 PSID: MT_0000000008
 SN: MT1..........
 FW: 16.33.1048
 Driver: mlnx_ofed-5.6-1.0.3.3
-----------------------------------------------------------------------------------------------------------------------
  PCI_addr   |  RDMA  | Net  | Numa | IpStat  | LLDPportId | LLDPsysName | LLDPmgmtAddr |         LLDPsysDescr
-----------------------------------------------------------------------------------------------------------------------
0000:81:00.0 | mlx5_2 | ib2  |  1   | up_ip4  |            |             |              |
0000:81:00.1 | mlx5_3 | p2p2 |  1   | up_ip46 |   Eth1/5   |   sw-eth    | 192.168.1.28 | MSN2700,Onyx,SWv3.9.3302-001
-----------------------------------------------------------------------------------------------------------------------
```

# DPU view
_from ver. 3.8_<br>
In this view DPU related parameters shown, main use from DPU operating system (ARM)<br>
See following articles for better understanding of the output
- [Modes of Operation](https://docs.nvidia.com/networking/display/BlueFieldDPUOSLatest/Modes+of+Operation)
- [Kernel Representors Model](https://docs.nvidia.com/networking/display/BlueFieldDPUOSLatest/Kernel+Representors+Model)

Also this view allows to see only active RDMA ports, thus greatly reduces info overload. 8 lines instead of 136

**NOTE**: Requires Python3 or lshca binary
```
root@d....2-bf2:~# lshca  -w dpu
-------------------------------------------------------------------------------------------------
Dev #1
 Desc: Mellanox Technologies MT42822 BlueField-2 integrated ConnectX-6 Dx network controller
 PN: MBF2H332A-AENOT  rev. A1
 PSID: MT_0000000539
 SN: MT.........
 FW: 24.34.1002
 Driver: mlnx_ofed-5.7-1.0.2.0
 DPUmode: ECPF
 BFBver: DOCA_1.4.0_BSP_3.9.2_Ubuntu_20.04-4
-------------------------------------------------------------------------------------------------
 RDMA  | Port |     Net     | OvsBrdg | LnkStat |  IpStat  | UplnkRepr | PfRepr | VfRepr | SRIOV
-------------------------------------------------------------------------------------------------
mlx5_0 |  1   | en3f0pf0sf0 | ovsbr1  |  actv   | up_noip* |    p0     | pf0hpf |        | PF
mlx5_2 |  1   | enp3s0f0s0  |         |  actv   | up_ip46  |           |        |        |   SF
mlx5_0 |  2   |             |         |  actv   |          |           |        |        | PF
mlx5_0 |  67  |             |         |  actv   |          |           |        |        | PF
mlx5_1 |  1   | en3f1pf1sf0 | ovsbr2  |  actv   | up_noip* |    p1     | pf1hpf |        | PF
mlx5_3 |  1   | enp3s0f1s0  |         |  actv   |  up_ip6  |           |        |        |   SF
mlx5_1 |  2   |             |         |  actv   |          |           |        |        | PF
mlx5_1 |  67  |             |         |  actv   |          |           |        |        | PF
-------------------------------------------------------------------------------------------------
```

# Socket direct HCA
See [this document](https://www.nvidia.com/en-us/networking/ethernet/socket-direct/) for technology overview

Below you can see 2 CX6 socket direct HCAs, each of them consists of 2 physicals PCI board connected to different PCI slots<br>
First HCA has one PCI board in 04:00.0 slot (attached to Numa 0) and another PCI board in 82:00 slot (attached to Numa 1)<br>
AFAK, there is no other tool that can aggregate PCI boards to single SD HCA. For now it's a manual task of analyzing `ibstat` output<br>
It's even more complicated if there are several SD HCAs in same server.
```
#lshca
---------------------------------------------------------------------------------------------------
Dev #1
 Desc: Mellanox Technologies MT28908 Family [ConnectX-6]
 PN: MCX654106A-HCAT  rev. A5
 PSID: MT_0000000228
 SN: MT...........
 FW: 20.28.2006
 Tempr: 55
---------------------------------------------------------------------------------------------------
  PCI_addr   |  RDMA  | Net  | Numa | LnkStat | IpStat  | Link | Rate | LnkCapWidth | HCA_Type
---------------------------------------------------------------------------------------------------
0000:04:00.0 | mlx5_0 | ib0  |  0   |  actv   | up_ip4  |  IB  | 200  |   x16 G3    |  MT4123
0000:04:00.1 | mlx5_1 | ib1  |  0   |  down   |  down   |  IB  | 10*  |   x16 G3    |  MT4123
0000:82:00.0 | mlx5_4 | ib3  |  1   |  actv   | up_ip4  |  IB  | 200  |   x16 G3    |  MT4123
0000:82:00.1 | mlx5_5 | ib4  |  1   |  down   |  down   |  IB  | 10*  |   x16 G3    |  MT4123
---------------------------------------------------------------------------------------------------
Dev #2
 Desc: Mellanox Technologies MT28908 Family [ConnectX-6]
 PN: MCX654106A-HCAT  rev. A3
 PSID: MT_0000000228
 SN: MT..............
 FW: 20.28.2006
 Tempr: 73
-------------------------------------------------------------------------------------
  PCI_addr   |  RDMA  | Net | Numa |  IpStat  | Link | Rate | LnkCapWidth | HCA_Type
-------------------------------------------------------------------------------------
0000:06:00.0 | mlx5_2 | ib2 |  0   | up_ip46  |  IB  | 200  |   x16 G1    |  MT4123
0000:06:00.1 | mlx5_3 | ib3 |  0   | down >!< |  IB  | 200  |   x16 G1    |  MT4123
0000:81:00.0 | mlx5_4 | ib4 |  1   | down >!< |  IB  | 200  |   x16 G1    |  MT4123
0000:81:00.1 | mlx5_5 | ib5 |  1   | down >!< |  IB  | 200  |   x16 G1    |  MT4123
-------------------------------------------------------------------------------------
```


# ROCE LAG (bond)
See [this document](https://community.mellanox.com/s/article/How-to-Configure-RoCE-over-LAG-ConnectX-4-ConnectX-5-ConnectX-6) for technology overview

Below you can see 2 HCA interfaces aggregated in to single `bond0` LAG. All interfaces status can be easily seen with addition of bond configurations and status. This eases bond issues debugging, especially in cases where one of the interfaces misconfigured on the switch side  
```
#lshca
-------------------------------------------------------------------------------------------------------------------------------------
Dev #1
 Desc: Mellanox Technologies MT27710 Family [ConnectX-4 Lx]
 PN: MCX4121A-ACAT  rev. A8
 PSID: MT_2420110034
 SN: MT........
 FW: 14.28.2006
 Tempr: 59
-------------------------------------------------------------------------------------------------------------------------------------
  PCI_addr   |    RDMA     |    Net     | Numa | IpStat | Link | Rate  | LnkCapWidth | HCA_Type | Bond  |  BondState   | BondMiiStat
-------------------------------------------------------------------------------------------------------------------------------------
rdma_bond_0  | mlx5_bond_0 |   bond0    |  0   | up_ip4 | Eth  | 25/25 |    x8 G3    |  MT4117  |       | 802.3ad/l3+4 |
0000:18:00.0 |             | enp24s0f0  |  0   |   up   | Eth  |  25   |    x8 G3    |  MT4117  | bond0 |    active    |     up
0000:18:00.1 |             | enp24s0f1  |  0   |   up   |      |       |    x8 G3    |          | bond0 |    active    |     up
-------------------------------------------------------------------------------------------------------------------------------------
```

# SR-IOV
See [this document](https://docs.mellanox.com/pages/viewpage.action?pageId=19798214) for technology and configuration overview<br>
If SR-IOV VF interfaces exists (see [elastic output](#Elastic-output) section), `Parent_addr` will appear and VFs will be displayed below their parent PFs<br>
In the example below you see:
* 2 port HCA with 2 VFs per port configured.
* second VF of second port attached to the VM (driver information is missing from LSHCA)
```
#lshca
--------------------------------------------------------------------------------------------------------------
Dev #1
 Desc: Mellanox Technologies MT27800 Family [ConnectX-5]
 PN: MCX556A-ECAT  rev. A1
 PSID: MT_0000000008
 SN: MT...........
 FW: 16.27.1016
 Tempr: 56
--------------------------------------------------------------------------------------------------------------
  PCI_addr   |  RDMA   | Net  | Numa |  IpStat  | Link | Rate | SRIOV | Parent_addr  | LnkCapWidth | HCA_Type
--------------------------------------------------------------------------------------------------------------
0000:5e:00.0 | mlx5_0  | ib0  |  0   |  up_ip4  |  IB  | 100  | PF    |      -       |   x16 G3    |  MT4119
0000:5e:00.2 | mlx5_3  | ib3  |  0   | down >!< |  IB  | 100  |   VF  | 0000:5e:00.0 |             |  MT4120
0000:5e:00.3 | mlx5_2  | ib2  |  0   |  up_ip6  |  IB  | 100  |   VF  | 0000:5e:00.0 |             |  MT4120
0000:5e:00.1 | mlx5_1  | ib1  |  0   |  up_ip4  |  IB  | 100  | PF    |      -       |   x16 G3    |  MT4119
0000:5e:00.4 | mlx5_5  | ib5  |  0   |  up_ip46 |  IB  | 100  |   VF  | 0000:5e:00.1 |             |  MT4120
0000:5e:00.5 |         |      |  0   |          |      |      |   VF  | 0000:5e:00.1 |             |   
--------------------------------------------------------------------------------------------------------------
```

# Clusters debugging

When one configures/debugs cluster of multiple homogeneous servers `lshca` can ease identification of abnormalities<br>
Please see example below:
* [`pdsh`](https://linux.die.net/man/1/pdsh) used to issue `lshca` on 4 "rain" servers and [`clubak`](https://clustershell.readthedocs.io/en/latest/tools/clubak.html) used to identify the difference
* `lshca` output is filtered:
   * excluding HCA unique fields (serial number for example) 
   * shows only first HCA on the server

As it can be seen, rain-03 rdma interface has different name
```
$ pdsh -w rain-[01-04] ' lshca -onot PN,SN,Tempr -ow Dev=#1 -w roce' | clubak --diff
--- rain-[01-02,04] (3)
+++ rain-03
@@ -6,7 +6,7 @@
  ------------------------------------------------------------------
    PCI_addr   |    RDMA     |    Net    | Numa | IpStat | RoCEstat
  ------------------------------------------------------------------
- rdma_bond_0  | mlx5_bond_0 |   bond0   |  0   | up_ip4 | Lossless
+ rdma_bond_1  | mlx5_bond_1 |   bond0   |  0   | up_ip4 | Lossless
  0000:18:00.0 |             | enp24s0f0 |  0   |   up   | Lossless
  0000:18:00.1 |             | enp24s0f1 |  0   |   up   | Lossless
  ------------------------------------------------------------------
``` 

# Elastic output
Elastic output goal is to reduce irrelevant output to ease human readability<br>
For example:
* don't show SRIOV related column if SRIOV not configured
* don't show ip status if this interface has link down

For more elastic rules see [[extended help|Extended-help]]

Output with elastic output enabled (default)
```
#lshca -ow Dev=#2
---------------------------------------------------------------------------------------------------
Dev #2
 Desc: Mellanox Technologies MT27800 Family [ConnectX-5]
 PN: MCX556A-ECAT  rev. A3
 PSID: MT_0000000008
 SN: MT........
 FW: 16.28.2006
 Tempr: 46
---------------------------------------------------------------------------------------------------
  PCI_addr   |  RDMA  | Net  | Numa | IpStat  | Link | Rate | LnkCapWidth | LnkStaWidth | HCA_Type
---------------------------------------------------------------------------------------------------
0000:81:00.0 | mlx5_2 | ib2  |  1   | up_ip4  |  IB  | 100  |   x16 G3    |   x8 >!<    |  MT4119
0000:81:00.1 | mlx5_3 | p2p2 |  1   | up_ip46 | Eth  | 100  |   x16 G3    |   x8 >!<    |  MT4119
---------------------------------------------------------------------------------------------------

```

Output with elastic output disabled
```
#lshca -ow Dev=#2 --non-elastic
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Dev #2
 Desc: Mellanox Technologies MT27800 Family [ConnectX-5]
 PN: MCX556A-ECAT  rev. A3
 PSID: MT_0000000008
 SN: MT.........
 FW: 16.28.2006
 Tempr: 46
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  PCI_addr   |  RDMA  | Net  | Port | Numa | LnkStat | IpStat  | Link | Rate | SRIOV | Parent_addr | LnkCapWidth | LnkStaWidth | HCA_Type | Bond  | BondState | BondMiiStat
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
0000:81:00.0 | mlx5_2 | ib2  |  1   |  1   |  actv   | up_ip4  |  IB  | 100  | PF    |      -      |   x16 G3    |   x8 >!<    |  MT4119  | =N/A= |           |
0000:81:00.1 | mlx5_3 | p2p2 |  1   |  1   |  actv   | up_ip46 | Eth  | 100  | PF    |      -      |   x16 G3    |   x8 >!<    |  MT4119  | =N/A= |           |
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

```


```

```
