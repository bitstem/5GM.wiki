## v0.9.2
* **Potentially breaking change**: the sample offset parameter in the UDP packet header now behaves the same way for all sample rates: it indicates the offset of the first sample in the packet within the millisecond.
To restore the previous behaviour (sample offset scaled x 4 for 15 PRBs and scaled x 2 f 25 PRBs), please set config parameter output.iq.udp.scale_sample_offset = true
* CMAS message creation: corrected handling of segments to fit SIB12s into available maximum TBS (2216) for DCI format 1A
* Honor transmission repetition period from WRITE-REPLACE WARNING MESSAGE for CMAS messages
* Added log lines for config and license file location, and for UDP sender sample rate

## v0.9.1
* Corrected library search path for installed 5gm binary

## v0.9.0
* First feature complete version