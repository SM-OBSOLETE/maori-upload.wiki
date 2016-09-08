## Software 

Thermo ImageQuest v.1.1.0

## Notes

This requires .raw file and either .MALDIPos or .udp spatial file 

## Steps

1. open dataset into imageQuest
2. File -> Export -> imzml <br/>
![](images/thermo-imzml-export.png)
3. Tick ‘Export centroids only’. 32 bit-float is sufficient for centroids, nothing bad will happen using 64 bit, but files will be larger
4. Additional experiment meta data should be entered after clicking on the ‘More details’ button
5. Click ‘OK’ and choose destination

