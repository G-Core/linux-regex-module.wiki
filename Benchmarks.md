# System under test

**CPU:** 2x Intel(R) Xeon(R) Gold 6348 CPU @ 2.60GHz  
**NIC:** 2x Intel(R) E810-2cqda2 (100G 2 ports)  
**PCIe:** 4th gen  
**Total network bandwidth:** 400 Gbps  
**Distro:** Ubuntu 20.04 LTS  
**Kernel:** 5.17  
**Driver:** ice-1.9.11  

# Traffic generators

**CPU:** 2x Intel(R) Xeon(R) Gold 6242R CPU @ 3.10GHz  
**NIC:** 2x Intel(R) E810 (100G 1 of 2 ports connected)  
**PCIe:** 3rd gen  
**Total network bandwidth:** 200 Gbps  
**Distro:** Ubuntu 20.04 LTS  
**Kernel:** 5.17  
**Generator:** Cisco T-Rex  

We use 2 servers for the generation.

# Traffic patterns

- **Line rate** - maximum practical throughput
- **Base** - base performance of XDP action, no regular expressions attached
- **Literal** - lookup for a constant sub-string inside of payload. Regex: `/private/s`; Corpus: printable characters
- **Full payload scan** - search with access to the whole payload. Regex `/pri.*ate/sH`; Corpus: printable characters
- **Real-life** - Our real-life regular expressions. 10 regexes in parallel, backtracking, search from the payload beginning.

We have evaluated `XDP_DROP` and `XDP_TX` actions as primerally used in our network.