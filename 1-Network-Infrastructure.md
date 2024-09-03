[[1.1 Switched campus]]  
[[1.2 Routing concepts]]  


### 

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