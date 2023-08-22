# Data collect

- [HMCScanner](https://www.ibm.com/support/pages/hmc-scanner-power-server-config-and-performance-stats): HMC Scanner is a Java program that uses SSH to connect to an HMC. It downloads the system configuration
and produces a single Excel spreadsheet that contains the configuration of servers and LPARs.
- [PART](https://www.ibm.com/support/pages/vios-performance-advisor-called-part): Provides performance reports with suggestions for making configuration changes to the environment and helps to
identify areas for further investigation. The reports are based on the key performance metrics of various partition
resources that are collected from the Virtual I/O Server (VIOS) environment.
- [INVSCOUT](https://www.ibm.com/docs/pt-br/power8?topic=commands-invscout-command): A Microcode Survey gathers data from the host system on currently installed microcode for supported
systems, devices and adapters.
- [PCAT](https://www.ibm.com/docs/en/aix/7.2?topic=p-pcat-command): Takes the current configuration of the operating system to compare with best practices parameters.
- [NMON](https://www.ibm.com/docs/en/aix/7.2?topic=n-nmon-command): System performance tool for measurement analysis.

**Ref:**
- [MDS (Microcode Discovery Service)](https://esupport.ibm.com/customercare/mds/)
- [FLRT (Fix Level Recommendation Tool)](https://esupport.ibm.com/customercare/flrt/home)



# Profile types and architecture

## CPU
- **Dedicated** -> The PU is assigned to the LPAR in the Shared Processor Pool.
- **Dedicated Donating** -> Flexibility to donate idle or spare processors owned by a dedicated LPAR to a shared processor pool.
- **Shared Uncapped:**
	- Processing Units (PU):
		- Configure the desired number of Processing Units (PUs) to support average off-peak utilization +20%.
	- Virtual Processor (VP):
		- Configure enough Virtual Processors (VPs) to handle processing spikes.
- **Shared Capped:**
	- Processing Units (PU):
		- Configure the number of Processing Units (PU) for peak times + 20%.
	- Virtual Processor (VP):
		- Set desired Virtual Processors (VPs) to the next integer after the number of Processing Units (PUs).
- **Both:**
	- The EC/VP ratio should be around 0.6 and 0.7.
