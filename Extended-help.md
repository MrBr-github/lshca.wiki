```
#lshca -hh

--== Detailed fields description ==--
Note: BDF is a Bus-Device-Function PCI address. Each HCA port/vf has unique BDF.

HCA header:
  Dev   - Device number. Enumerated value padded with #
  Desc  - HCA description as appears in lspci output
  FW    - HCA currently running firmware version
  PN    - HCA part number including revision
  SN    - HCA serial number
  PSID  - HCA PSID number (Parameter Set ID)
  Tempr - HCA temperature. Based on mget_temp utility from MFT

BDF devices:
 Generic
  Net       - Network interface name, as appears in "ip link show"
  Numa      - NUMA affinity
  PCI_addr  - PCI address (BDF)
  Port      - Channel Adapter (ca_port, not related to physical port). On most mlx5 devices port is 1
  RDMA      - Channel Adapter name (ca_name)
  LnkStat   - Port state as provided by driver. Possible values:
                       State/Physical State
                actv - active/linkup
                init - initializing/linkup
                poll - down/polling
                down - down/disabled
  IpStat    - Port IP address configuration state as provided by kernel. Possible values:
                       Operstate/IP address configured
                down    - down/no ip addr. configured
                up_noip - up/no ip addr. configured
                up_ip4  - up/ipv4 addr. configured
                up_ip6  - up/ipv6 addr. configured
                up_ip46 - up/both ipv4 and ipv6 addr. configured

 System view
  HCA_Type      - Channel Adapter type, as appears in "ibstat"
  Link          - Link type. Possible values:
                    IB  - InfiniBand
                    Eth - Ethernet
  LnkCapWidth   - PCI width capability. Number of PCI lanes required by HCA. PF only.
  LnkStaWidth   - PCI width status. Number of PCI lanes avaliable for HCA in current slot. PF only.
  Parent_addr   - BDF address of SRIOV parent Physical Function for this Virtual Function
  Rate          - Link rate in Gbit/s
                  On bond master, will show all slave speeds delimited by /
  SRIOV         - SRIOV function type. Possible values:
                    PF - Physical Function
                    VF - Virtual Function
  Bond          - Name of Bond parent
  BondState     - On slave interface - status in a bond
                  On master interface - bonding policy appended by xmit hash policy if relevant
                  Search for bonding.txt in kernel.org for detailed information
  BondMiiStat   - Interface mii status in a bond. Search for bonding.txt in kernel.org for detailed information

 IB view
  IbNetPref     - IB network preffix
  PGuid         - Port GUID
  PLid          - Port LID
  SMGuid        - OpenSM GUID
  SwDescription - Switch description. As appears in "ibnetdiscover"
  SwGuid        - Switch GUID
  VrtHCA        - Is this a Virtual HCA port. Possible values:
                    Phys - Physical HCA port. For example, you could run openSM this ports
                    Virt - Virtual HCA port.
                    NA   - IB link - not supported with mlx4 driver OR non IB link

 Cable view   (use source utils for more info)
  MST_device    - MST device name. Source mst
  CblPN         - Part number of the connected cable. Source mlxcable
  CblSN         - Serial number of the connected cable. Source mlxcable
  CblLng        - Length of the connected cable. Source mlxcable
  PhyAnalisys   - If something goes wrong, some analisys will be shown to assist in issue resolution. Source mlxlink
  PhyLinkStat   - Status of the physical link. May differ from its logical state. Source mlxlink
  PhyLnkSpd     - Speed of the physical link. I.e protocol used for communication. Source mlxlink

 RoCE view
  RoCEstat      - RoCE status. Possible values:
                    Lossless       - Port configured with Lossless port configurations.
                    Lossy[:bitmap] - Port configured with Lossy port configurations
                           XXXXX     Bitmap will appear if lossless configuration is partial
                           ││││└─ rdma_cm_tos - expected "106"
                           │││└── tcp_ecn  - expected "1"
                           ││└─── gtclass - expected "Global tclass=106"
                           │└──── pfc - expected "00010000"
                           └───── trust - expected "dscp"

--== Elastic output rules ==--
Elastic output comes to reduce excessive information in human readable output.
Following will be removed per HCA if the condition is True
SRIOV, Parent_addr
             - if there is no SRIOV VF
LnkStaWidth  - if LnkStaWidth matches LnkCapWidth
Port         - if all Port values are 1
LnkStat      - if all LnkStat valuse are "actv"
IpStat       - if all LnkStat valuse are "down"
Bond, BondState, BondMiiStat
             - if no bond device configured
PhyAnalisys  - if no issue detected
```