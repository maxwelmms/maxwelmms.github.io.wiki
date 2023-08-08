# Root/unrestricted shell HMC

Ref: [pesh command](https://www.ibm.com/docs/en/power8/8335-GCA?topic=HW4L4/p8edm/pesh.htm)

**pesh** provides full shell access to the HMC for product engineering and support personnel. pesh takes the serial number of the HMC machine or unique ID of the virtual HMC where full shell access is requested, then prompts the user for a one day password obtained from the support organization. If the password is valid, the user is granted full shell access. Only the hscpe user can run this command. 


To obtain full shell access to a Hardware Management Console (HMC): 
**pesh** serial-number-of-HMC-machine 

To obtain full shell access to a virtual HMC: 
**pesh** unique-ID-of-virtual-HMC


On an HMC machine, run the lshmc -v command to list the Vital Product Data (VPD) information: 
**lshmc -v**

Pass the serial number following the SE tag to the pesh command: 
**pesh 10DA45C** 
You will be prompted for a password. 

On a virtual HMC, run the lshmc -v command to list the Vital Product Data (VPD) information: 
**lshmc -v** 

Pass the unique ID following the UVMID tag with or without the : 
separators to the pesh command: 
**pesh 4c7f:459c:4980:bef5** 
or 
**pesh 4c7f459c4980bef5** 
You will be prompted for a password. 