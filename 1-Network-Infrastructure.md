## 1.1 Switched campus                     
### 1.1.a            Switch administration  
#### 1.1.a.i                Managing MAC address table  
1.1.a.ii                Errdisable recovery  
1.1.a.iii                L2 MTU  
### 1.1.b            Layer 2 protocols  
1.1.b.i                CDP, LLDP  
1.1.b.ii                UDLD  
1.1.c            VLAN technologies  
1.1.c.i                Access ports  
1.1.c.ii                Trunk ports (802.1Q)  
1.1.c.iii                Native VLAN  
1.1.c.iv                Manual VLAN pruning  
1.1.c.v                Normal range and extended range VLANs  
1.1.c.vi                Voice VLAN  
1.1.d            EtherChannel  
1.1.d.i                LACP, static  
1.1.d.ii                Layer 2, Layer 3  
1.1.d.iii                Load balancing  
1.1.d.iv                EtherChannel Misconfiguration Guard  
1.1.d.v                Identify Multi-chassis EtherChannel use cases  
1.1.e            Spanning-Tree Protocol  
1.1.e.i                PVST+, Rapid PVST+, MST  
1.1.e.ii                Switch priority, port priority, tuning port/path cost, STP timers  
1.1.e.iii                PortFast, BPDU guard, BPDU filter  
1.1.e.iv                Loop guard, root guard  
                
### 1.2 Routing concepts
1.2.a            Administrative distance  
1.2.b            Static routing (unicast, multicast)  
1.2.c            Policy-based routing  
1.2.d            VRF-Lite  
1.2.e            VRF-aware routing with BGP, EIGRP, OSPF and static  
1.2.f            Route leaking between VRFs using route maps and VASI  
1.2.g            Route filtering with BGP, EIGRP, OSPF, and static  
1.2.h            Redistribution between BGP, EIGRP, OSPF, and static  
1.2.i            Routing protocol authentication  
1.2.j            Bidirectional Forwarding Detection  
1.2.k            L3 MTU  

### 1.3 EIGRP
1.3.a            Adjacencies  
1.3.b            Best path selection  
1.3.b.i                Reported distance, computed distance, feasible distance, feasibility condition, successor, feasible successor  
1.3.b.ii                Classic metrics and wide metrics  
1.3.c            Operations  
1.3.c.i                General operations  
1.3.c.ii                Topology table  
1.3.c.iii                Packet types  
1.3.c.iv                Stuck in active  
1.3.c.v                Graceful shutdown  
1.3.d            EIGRP named mode  
1.3.e            Optimization, convergence, and scalability  
1.3.e.i                Query propagation boundaries  
1.3.e.ii                Leak-map with summary routes  
1.3.e.iii                EIGRP stub with leak map

### 1.4 OSPF (v2 and v3)        
1.4.a            Adjacencies  
1.4.b            OSPFv3 address family support  
1.4.c            Network types, area types  
1.4.d            Path preference  
1.4.e            Operations  
1.4.e.i                General operations  
1.4.e.ii                Graceful shutdown  
1.4.e.iii                GTSM (Generic TTL Security Mechanism)  
1.4.f            Optimization, convergence, and scalability  
1.4.f.i                Metrics  
1.4.f.ii                LSA throttling, SPF tuning  
1.4.f.iii                Stub router  
1.4.f.iv                Prefix suppression  
                
### 1.5 BGP         
1.5.a            IBGP and EBGP peer relations  
1.5.a.i                Peer groups, templates  
1.5.a.ii                Active, passive  
1.5.a.iii                Timers  
1.5.a.iv                Dynamic neighbors  
1.5.a.v                4-byte AS numbers  
1.5.a.vi                Private AS numbers  
1.5.b            Path selection  
1.5.b.i                Attributes  
1.5.b.ii                Best path selection algorithm  
1.5.b.ii                Load balancing  
1.5.c            Routing policies  
1.5.c.i                Attribute manipulation  
1.5.c.ii                Conditional advertisement  
1.5.c.iii                Outbound route filtering  
1.5.c.iv                Standard and extended communities  
1.5.c.v                Multihoming  
1.5.d            AS path manipulations  
1.5.d.i                local-as, allowas-in, remove-private-as  
1.5.d.ii                AS path prepending  
1.5.d.iii                Regular expressions  
1.5.e            Convergence and scalability  
1.5.e.i                Route reflectors  
1.5.e.ii                Aggregation, as-set  
1.5.f            Other BGP features such as soft reconfiguration and route refresh  

### 1.6 Multicast
1.6.a            Layer 2 multicast  
1.6.a.i                IGMPv2, IGMPv3  
1.6.a.ii                IGMP snooping, PIM snooping  
1.6.a.iii                IGMP querier  
1.6.a.iv                IGMP filters  
1.6.a.v                MLD  
1.6.b            Reverse path forwarding check  
1.6.c            PIM  
1.6.c.i                Sparse mode  
1.6.c.ii                Static RP, BSR, Auto-RP  
1.6.c.iii                Group-to-RP mapping  
1.6.c.iv                Source Specific Multicast  
1.6.c.v                Multicast boundary, RP announcement filter  
1.6.c.vi                PIMv6 anycast RP  
1.6.c.vii                IPv4 anycast RP using MSDP  
1.6.c.viii                Multicast multipath