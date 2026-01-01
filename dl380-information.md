* iostat
```
$ sudo iostat -h -x 1 /dev/sda /dev/sdf 
Linux 4.15.0-213-generic (dl380) 	2026年01月01日 	_x86_64_	(40 CPU)

avg-cpu:  %user   %nice %system %iowait  %steal   %idle
           1.6%    0.0%    0.9%    3.9%    0.0%   93.5%

Device            r/s     w/s     rkB/s     wkB/s   rrqm/s   wrqm/s  %rrqm  %wrqm r_await w_await aqu-sz rareq-sz wareq-sz  svctm  %util
sda
               637.30  164.50     62.8M     20.0M    24.20   120.82   3.7%  42.3%    2.60  216.42  37.26   100.8k   124.6k   1.00  80.6%
sdf
               223.46  183.53      2.9M     44.5M     2.34   203.16   1.0%  52.5%    1.78  137.29  25.60    13.3k   248.1k   0.74  30.0%

avg-cpu:  %user   %nice %system %iowait  %steal   %idle
           2.0%    0.0%    1.1%    6.0%    0.0%   91.0%

Device            r/s     w/s     rkB/s     wkB/s   rrqm/s   wrqm/s  %rrqm  %wrqm r_await w_await aqu-sz rareq-sz wareq-sz  svctm  %util
sda
               892.00  260.00    108.3M    127.7M    14.00     0.00   1.5%   0.0%    3.09  246.75  67.42   124.3k   503.1k   0.87 100.0%
sdf
                 0.00    0.00      0.0k      0.0k     0.00     0.00   0.0%   0.0%    0.00    0.00   0.00     0.0k     0.0k   0.00   0.0%
```

* ssacli package
  * https://www.jimmdenton.com/hp-raid-tools-ubuntu/
  * https://wiki.phoenixlzx.com/page/ssacli/
  * https://downloads.linux.hpe.com/SDR/project/mcp/
```
$ sudo ssacli ctrl slot=2 show config detail

Smart Array P420 in Slot 2
   Bus Interface: PCI
   Slot: 2
   Serial Number: PBKTU0ARH3F0PO
   Cache Serial Number: PBKUC0BRH3U613
   Controller Status: OK
   Hardware Revision: B
   Firmware Version: 3.04-0
   Firmware Supports Online Firmware Activation: False
   Rebuild Priority: High
   Expand Priority: Medium
   Surface Scan Delay: 3 secs
   Surface Scan Mode: Idle
   Parallel Surface Scan Supported: No
   Queue Depth: Automatic
   Monitor and Performance Delay: 60  min
   Elevator Sort: Enabled
   Degraded Performance Optimization: Disabled
   Wait for Cache Room: Disabled
   Surface Analysis Inconsistency Notification: Disabled
   Post Prompt Timeout: 15 secs
   Cache Board Present: True
   Cache Status: OK
   Cache Ratio: 50% Read / 50% Write
   Drive Write Cache: Enabled
   Total Cache Size: 1.0
   Total Cache Memory Available: 0.8
   No-Battery Write Cache: Disabled
   Cache Backup Power Source: Capacitors
   Battery/Capacitor Count: 1
   Battery/Capacitor Status: OK
   SATA NCQ Supported: True
   Spare Activation Mode: Activate on physical drive failure (default)
   Controller Temperature (C): 75
   Cache Module Temperature (C): 41
   Capacitor Temperature  (C): 27
   Number of Ports: 2 Internal only
   Encryption: Not Set
   Driver Name: hpsa
   Driver Version: 3.4.20
   Driver Supports SSD Smart Path: True
   PCI Address (Domain:Bus:Device.Function): 0000:07:00.0
   Port Max Phy Rate Limiting Supported: False
   Host Serial Number: 6CU430GD77
   Sanitize Erase Supported: False
   Primary Boot Volume: None
   Secondary Boot Volume: None



   Gen8 ServBP 12+2 at Port 2I, Box 1, OK

      Power Supply Status: Not Redundant
      Vendor ID: HP
      Serial Number: FZ46BP0509
      Firmware Version: 3.14
      Drive Bays: 14
      Port: 2I
      Box: 1
      Location: Internal

   Expander 380 
      Device Number: 380
      Firmware Version: 3.14
      WWID: 5001438030D5AD00
      Port: 2I
      Box: 1
      Vendor ID: HP

   Enclosure SEP (Vendor ID HP, Model Gen8 ServBP 12+2) 378 
      Device Number: 378
      Firmware Version: 3.14
      WWID: 5001438030D5AD19
      Port: 2I
      Box: 1
      Vendor ID: HP
      Model: Gen8 ServBP 12+2

   Physical Drives
      physicaldrive 2I:1:1 (port 2I:box 1:bay 1, SAS HDD, 6 TB, OK)
      physicaldrive 2I:1:12 (port 2I:box 1:bay 12, SAS HDD, 2 TB, OK)


   Port Name: 1I
         Port ID: 1
         Port Connection Number: 1
         SAS Address: 500143802397E0C4
         Port Location: Internal

   Port Name: 2I
         Port ID: 0
         Port Connection Number: 0
         SAS Address: 500143802397E0C0
         Port Location: Internal

   Array: A
      Interface Type: SAS
      Unused Space: 11446269 MB (66.67%)
      Used Space: 5.46 TB (33.33%)
      Status: OK
      Array Type: Data 
      Smart Path: disable


      Logical Drive: 1
         Size: 5.46 TB
         Fault Tolerance: 0
         Heads: 255
         Sectors Per Track: 32
         Cylinders: 65535
         Strip Size: 256 KB
         Full Stripe Size: 768 KB
         Status: OK
         Caching:  Enabled
         Unique Identifier: 600508B1001C46523A03F72A67FECCCF
         Disk Name: /dev/sda 
         Mount Points: / 5.5 TB Partition Number 2
         OS Status: LOCKED
         Logical Drive Label: 0268E4B9001438029EC77906104
         Drive Type: Data
         LD Acceleration Method: Controller Cache


      physicaldrive 2I:1:1
         Port: 2I
         Box: 1
         Bay: 1
         Status: OK
         Drive Type: Data Drive
         Interface Type: SAS
         Size: 6 TB
         Drive exposed to OS: False
         Logical/Physical Block Size: 512/4096
         Rotational Speed: 7200
         Firmware Revision: MS84
         Serial Number: S4D13WMP
         WWID: 5000C50097ED5785
         Model: SEAGATE ST6000NM0034
         PHY Count: 2
         PHY Transfer Rate: 6.0Gbps, Unknown
         PHY Physical Link Rate: Unknown, Unknown
         PHY Maximum Link Rate: Unknown, Unknown
         Drive Authentication Status: Not Applicable
         Sanitize Erase Supported: True
         Unrestricted Sanitize Supported: True
         Shingled Magnetic Recording Support: None


   Array: C
      Interface Type: SAS
      Unused Space: 0 MB (0.00%)
      Used Space: 1.82 TB (100.00%)
      Status: OK
      Array Type: Data 
      Smart Path: disable


      Logical Drive: 3
         Size: 1.82 TB
         Fault Tolerance: 0
         Heads: 255
         Sectors Per Track: 32
         Cylinders: 65535
         Strip Size: 256 KB
         Full Stripe Size: 256 KB
         Status: OK
         Caching:  Enabled
         Unique Identifier: 600508B1001CD55EEB2D1CA816053A1C
         Disk Name: /dev/sdc 
         Mount Points: None
         Logical Drive Label: 08840ED8PBKTU0ARH3F0POB784
         Drive Type: Data
         LD Acceleration Method: Controller Cache


      physicaldrive 2I:1:12
         Port: 2I
         Box: 1
         Bay: 12
         Status: OK
         Drive Type: Data Drive
         Interface Type: SAS
         Size: 2 TB
         Drive exposed to OS: False
         Logical/Physical Block Size: 512/512
         Rotational Speed: 7200
         Firmware Revision: 0002
         Serial Number: Z1P3BZJ60000C331DW0Z
         WWID: 5000C500562C4D79
         Model: SEAGATE ST2000NM0001
         PHY Count: 2
         PHY Transfer Rate: 6.0Gbps, Unknown
         PHY Physical Link Rate: Unknown, Unknown
         PHY Maximum Link Rate: Unknown, Unknown
         Drive Authentication Status: Not Authenticated. Smart Array will not control drive LEDs.
         Sanitize Erase Supported: False
         Shingled Magnetic Recording Support: None



   Enclosure SEP (Vendor ID HP, Model Gen8 ServBP 12+2) 378 
      Device Number: 378
      Firmware Version: 3.14
      WWID: 5001438030D5AD19
      Port: 2I
      Box: 1
      Vendor ID: HP
      Model: Gen8 ServBP 12+2

   Expander 380 
      Device Number: 380
      Firmware Version: 3.14
      WWID: 5001438030D5AD00
      Port: 2I
      Box: 1
      Vendor ID: HP

   SEP (Vendor ID PMCSIERA, Model SRCv8x6G) 379 
      Device Number: 379
      Firmware Version: RevB
      WWID: 500143802397E0CF
      Vendor ID: PMCSIERA
      Model: SRCv8x6G

$ 
```