# Packet Header

All packets are prepended with an 8 byte header containing flags and timing information, followed by the I/Q samples for the frame in big-endian Int16 format.

Each packet carries a fixed number of 320 samples.

<table>
  <tr>
    <th>Octet</th>
<th colspan="8">0</th>
<th colspan="8">1</th>
<th colspan="8">2</th>
<th colspan="8">3</th>
  </tr>
<tr>
    <th>Bit</th>
<th>0</th>
<th>1</th>
<th>2</th>
<th>3</th>
<th>4</th>
<th>5</th>
<th>6</th>
<th>7</th>
<th>0</th>
<th>1</th>
<th>2</th>
<th>3</th>
<th>4</th>
<th>5</th>
<th>6</th>
<th>7</th>
<th>0</th>
<th>1</th>
<th>2</th>
<th>3</th>
<th>4</th>
<th>5</th>
<th>6</th>
<th>7</th>
<th>0</th>
<th>1</th>
<th>2</th>
<th>3</th>
<th>4</th>
<th>5</th>
<th>6</th>
<th>7</th>
  </tr>
  <tr>
<td/>
    <td colspan="2">V</td>
<td colspan="3">Reserved</td>
<td>N</td>
<td colspan="10" center>Millisecond within second</td>
<td colspan="16">Sample offset within millisecond</td>
  </tr>
  <tr>
<td/>
<td colspan="32" >Seconds since GPS epoch</td>
</tr>
  <tr>
<td/>
<td colspan="8" style="text-align:center;">Sample 0 Q MSB</td>
<td colspan="8" >Sample 0 Q LSB</td>
<td colspan="8" >Sample 0 I MSB</td>
<td colspan="8" >Sample 0 I LSB</td>
</tr>
<tr>
<td/>
<td colspan="32" >...</td>
</tr>
  <tr>
<td/>
<td colspan="8" >Sample 319 Q MSB</td>
<td colspan="8" >Sample 319 Q LSB</td>
<td colspan="8" >Sample 319 I MSB</td>
<td colspan="8" >Sample 319 I LSB</td>
</tr>
</table>

| Field | Description |
| ---- | ----------- |
| **V** | Version = 00 |
| **N** |  set on frames the modulator did not receive incoming data packets for, and for which 3GPP specs ask that the transmitter be muted |

The timing information for transmission of the first sample in the packet is provided as *seconds since GPS epoch* + *milliseconds within that second* + offset within that millisecond.

The offset value is calculated as follows:
| Sample Rate | Offset Value | Values |
| ----------- | ------------ | ----------- |
| 3.84 (15 PRBs) | Index of first sample in packet * 4 | 0, 1280, 2560, ..., 15360 |
| 7.68 (25 PRBs) | Index of first sample in packet * 2 | 0, 640, 1280, ..., 15360 |
| all others | Index of first sample in packet | 0, 320, 640, ..., (packets/ms * 320) |

# Packet Sizes and Data Rates

* Each packet carries a fixed number of 320 samples (4 bytes each = 1280 bytes payload).
* Total IPv4 length is 1316 bytes: 20 (IP header) + 8 (UDP header) + 8 (Protocol header) + 1280 (payload)
* Total Ethernet packet length is 1342 bytes: 22 (Header) + 1316 (IPv4) + 4 (FCS)

Channel Bandwidth (MHz) | Nr of RBs | Sample Rate [MS/s] | Occupied Bandwidth [kHz] | Packet rate [packets/ms] | Network data rate [Mbit/s]
-- | -- | -- | -- | -- | --
1.4 | 6 | 1.92 | 1080 | 6 | 64.42
3 | 15 | 3.84 | 2700 | 12 | 128.83
5 | 25 | 7.68 | 4500 | 24 | 257.66
6 | 30 | 9.60 | 5400 | 30 | 322.08
7 | 35 | 11.52 | 6300 | 36 | 386.50
8 | 40 | 13.44 | 7200 | 42 | 450.91
10 | 50 | 15.36 | 9000 | 48 | 515.33
15 | 75 | 23.04 | 13500 | 72 | 772.99
20 | 100 | 30.72 | 18000 | 96 | 1030.66
