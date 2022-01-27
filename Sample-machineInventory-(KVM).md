```
apiVersion: rancheros.cattle.io/v1
kind: MachineInventory
metadata:
  creationTimestamp: "2022-01-25T14:23:08Z"
  finalizers:
  - wrangler.cattle.io/machine-inventory-remove
  generateName: m-qemu-standard-pc-q35-ich9-2009-not-specified-
  generation: 2
  managedFields:
  - apiVersion: rancheros.cattle.io/v1
    fieldsType: FieldsV1
    fieldsV1:
      f:metadata:
        f:finalizers:
          .: {}
          v:"wrangler.cattle.io/machine-inventory-remove": {}
        f:generateName: {}
      f:spec:
        .: {}
        f:config:
          .: {}
          f:labels: {}
        f:smbios:
          .: {}
          f:BIOS Information: {}
          f:Chassis Information: {}
          f:Memory Array Mapped Address: {}
          f:Memory Device: {}
          f:Physical Memory Array: {}
          f:Processor Information: {}
          f:System Boot Information: {}
          f:System Information: {}
        f:tpmHash: {}
    manager: ros-operator
    operation: Update
    time: "2022-01-25T14:23:08Z"
  - apiVersion: rancheros.cattle.io/v1
    fieldsType: FieldsV1
    fieldsV1:
      f:spec:
        f:clusterName: {}
        f:config:
          f:role: {}
    manager: rancher
    operation: Update
    time: "2022-01-25T15:04:13Z"
  name: m-qemu-standard-pc-q35-ich9-2009-not-specified-qnvkd
  namespace: default
  resourceVersion: "84938"
  uid: fb36f249-faa3-432b-8176-a2dba4e2f2d6
spec:
  clusterName: local
  config:
    labels: null
    role: server
  smbios:
    BIOS Information:
      Address: "0xE8000"
      BIOS Revision: "0.0"
      'Characteristics:':
      - BIOS characteristics not supported
      - Targeted content distribution is supported
      ROM Size: 64 kB
      Release Date: 04/01/2014
      Runtime Size: 96 kB
      Vendor: SeaBIOS
      Version: rel-1.15.0-0-g2dd4b9b-rebuilt.opensuse.org
    Chassis Information:
      Asset Tag: Not Specified
      Boot-up State: Safe
      Contained Elements: "0"
      Height: Unspecified
      Lock: Not Present
      Manufacturer: QEMU
      Number Of Power Cords: Unspecified
      OEM Information: "0x00000000"
      Power Supply State: Safe
      SKU Number: Not Specified
      Security Status: Unknown
      Serial Number: Not Specified
      Thermal State: Safe
      Type: Other
      Version: pc-q35-6.2
    Memory Array Mapped Address:
      Ending Address: "0x0007FFFFFFF"
      Partition Width: "1"
      Physical Array Handle: "0x1000"
      Range Size: 2 GB
      Starting Address: "0x00000000000"
    Memory Device:
      Array Handle: "0x1000"
      Asset Tag: Not Specified
      Bank Locator: Not Specified
      Configured Memory Speed: Unknown
      Configured Voltage: Unknown
      Data Width: Unknown
      Error Information Handle: Not Provided
      Form Factor: DIMM
      Locator: DIMM 0
      Manufacturer: QEMU
      Maximum Voltage: Unknown
      Minimum Voltage: Unknown
      Part Number: Not Specified
      Rank: Unknown
      Serial Number: Not Specified
      Set: None
      Size: 2048 MB
      Speed: Unknown
      Total Width: Unknown
      Type: RAM
      Type Detail: Other
    Physical Memory Array:
      Error Correction Type: Multi-bit ECC
      Error Information Handle: Not Provided
      Location: Other
      Maximum Capacity: 2 GB
      Number Of Devices: "1"
      Use: System Memory
    Processor Information:
      Asset Tag: Not Specified
      Characteristics: None
      Core Count: "1"
      Core Enabled: "1"
      Current Speed: 2000 MHz
      External Clock: Unknown
      Family: Other
      ID: E3 06 05 00 FF FB 8B 0F
      L1 Cache Handle: Not Provided
      L2 Cache Handle: Not Provided
      L3 Cache Handle: Not Provided
      Manufacturer: QEMU
      Max Speed: 2000 MHz
      Part Number: Not Specified
      Serial Number: Not Specified
      Socket Designation: CPU 1
      Status: Populated, Enabled
      Thread Count: "1"
      Type: Central Processor
      Upgrade: Other
      Version: pc-q35-6.2
      Voltage: Unknown
    System Boot Information:
      Status: No errors detected
    System Information:
      Family: Not Specified
      Manufacturer: QEMU
      Product Name: Standard PC (Q35 + ICH9, 2009)
      SKU Number: Not Specified
      Serial Number: Not Specified
      UUID: b3bc1007-712b-4399-a28a-197a7b75f0bd
      Version: pc-q35-6.2
      Wake-up Type: Power Switch
  tpmHash: 2a06cb34f5d01136d8d63abf924cdd215bc05b02b9d82c6e7a6e0798c66dab97
```