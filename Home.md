<head></head>

<h1 align="center">Usage of Gapcast</h1>

<p>With <code>./gapcast -h</code></p>

```
Usage of gapcast:

Interfaces & band misc:
   -show-i
        Shows available network interfaces.
   -i <interface> : string
        Select network interface.
   -5g
        Start with 5 Ghz band.
   -2.4+5g
        Start with 2.4/5 Ghz band.
   -nm-restart
	Restart Network Manager. (Only for Linux)

Filter misc:
   -c <channel> : int
   -c <channels> : int,int,int...
        Select working channel.
   -b <BSSID> : string
        Select BSSID filter.
   -p <BSSID PREFIX> : string
        Select BSSID prefix filter.
   -beacon
	Shows only beacons.
   -d
        Disable inactive devices hider.
   -radar
        Enable RadarRSSI.

Work with pcap:
    -w <file>.pcap
        Write to pcap file.
    -l <file>.pcap
        Load pcap file.

Features:
    -sc <BSSID> : string
        Scan a single target carefully.

Radar misc:
    -dbi-tx <int (or float)>
        Set TX antenna dBi.
    -dbi-rx <int (or float)>
	Set RX antenna dBi.
    -dbm <int (or float)>
	Set TX power.
```

<h2 align="center">Description & explanations</h2>

<p align="center">Gapcast is an IEEE 802.11 packet injection and analyzer software.</p> 
<p align="center">The purpose of gapcast is to accurately detect each router's clients, analyze, capture and inject packets. Gapcast adds more and more parameters for filters and functionality during releases. <strong>Gapcast therefore requires good documentation to use the software to its fullest</strong>.</p>

<p align="center">Supported platform: <strong>GNU/Linux, Windows 8.1+</strong></p>
<hr>

<h2 align="center">Parameters</h2>
<ul>
      <li><a href="https://github.com/ANDRVV/gapcast/wiki#-show-i">-show-i</a> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Shows available network interfaces.</li>
      <li><a href="https://github.com/ANDRVV/gapcast/wiki#-i">-i</a> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Select network interface.</li>
      <li><a href="https://github.com/ANDRVV/gapcast/wiki#-5g">-5g</a> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Start with 5 Ghz band.</li>
      <li><a href="https://github.com/ANDRVV/gapcast/wiki#-245g">-2.4+5g</a> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Start with 2.4/5 Ghz band.</li>
      <li><a href="https://github.com/ANDRVV/gapcast/wiki#-c">-c</a> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Select working channel.</li>
      <li><a href="https://github.com/ANDRVV/gapcast/wiki#-b">-b</a> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Select BSSID filter.</li>
      <li><a href="https://github.com/ANDRVV/gapcast/wiki#-p">-p</a> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Select BSSID prefix filter.</li>
      <li><a href="https://github.com/ANDRVV/gapcast/wiki#-beacon">-beacon</a> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Shows only beacons.</li>
      <li><a href="https://github.com/ANDRVV/gapcast/wiki#-d">-d</a> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Disable inactive devices hider.</li>
      <li><a href="https://github.com/ANDRVV/gapcast/wiki#-radar">-radar</a> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Enable RadarRSSI.</li>
      <li><a href="https://github.com/ANDRVV/gapcast/wiki#-w">-w</a> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Write to pcap file.</li>
      <li><a href="https://github.com/ANDRVV/gapcast/wiki#-l">-l</a> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Load pcap file.
      <li><a href="https://github.com/ANDRVV/gapcast/wiki#-sc">-sc</a> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Scan a single target carefully.</li>
      <li><a href="https://github.com/ANDRVV/gapcast/wiki#-nm-restart">-nm-restart</a> &nbsp;&nbsp;Restart Network Manager. (Only for Linux)</li>
      <li><a href="https://github.com/ANDRVV/gapcast/wiki#-dbi-tx">-dbi-tx</a> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set TX antenna dBi.</li>
      <li><a href="https://github.com/ANDRVV/gapcast/wiki#-dbi-rx">-dbi-rx</a> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set RX antenna dBi.</li>
      <li><a href="https://github.com/ANDRVV/gapcast/wiki#-dbm">-dbm</a> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set TX power.</li>
</ul>

<h3 align="center">--show-i</h3>

<p>The -show-i parameter it is used to see all available network interfaces and see their information, such as mode, mac, channel, driver, vendor. It is used to suggest the network interface to use with the <a href="https://github.com/ANDRVV/gapcast/wiki#-i">-i</a> parameter.</p>

<p>Syntax:</p>

```bash
-show-i
```

<p>Example:</p>

```bash
./gapcast -show-i
```

<h3 align="center">-i</h3>

<p>The -i parameter is used to select the network interface that gapcast will use. Gapcast will check during initialization to make sure that <strong>monitor mode</strong> is enabled on the network card, so it is important to insert a network interface that supports it.</p>

<p>Syntax:</p>

```bash
-i <interface>
```

<p>Example:</p>

```bash
./gapcast -i wlan0

./gapcast -i "Wi-Fi 2"
```

<h3 align="center">-5g</h3>

<p>The -5g parameter is used to select the work band, some channels between 36 and 173 (line 24 from <a href="https://github.com/ANDRVV/gapcast/blob/main/libs/libs.go">gapcast/libs/libs.go</a>).</p>

<p>If it is not specified the default band is 2.4 Ghz, from channel 1 to 14 (line 23 from <a href="https://github.com/ANDRVV/gapcast/blob/main/libs/libs.go">gapcast/libs/libs.go</a>).</p>

<p>Syntax:</p>

```bash
-5g
```

<p>Example:</p>

```bash
./gapcast -i wlan0 -5g
```

<h3 align="center">-2.4+5g</h3>

<p>The -2.4+5g parameter is used to select the work band, some channels between 1 and 173 (line 25 from <a href="https://github.com/ANDRVV/gapcast/blob/main/libs/libs.go">gapcast/libs/libs.go</a>).</p>

<p>Syntax:</p>

```bash
-2.4+5g
```

<p>Example:</p>

```bash
./gapcast -i wlan0 -2.4+5g
```

<h3 align="center">-c</h3>

<p>The -c parameter is used to select the work channel, you can select 1 or more channels that gapcast will scan.</p>

<p>If it is not specified the default band is 2.4 Ghz, from channel 1 to 14 (line 18 from <a href="https://github.com/ANDRVV/gapcast/blob/main/libs/libs.go">gapcast/libs/libs.go</a>).</p>

<p>Syntax:</p>

```bash
-c <channel>

-c <channel,channel,channel...>
```

<p>Example:</p>

<p>With 2.4 Ghz:</p>

```bash
./gapcast -i wlan0 -c 4

./gapcast -i wlan0 -c 5,12,7,3
```

<p>With 5 Ghz:</p>

```bash
./gapcast -i wlan0 -5g -c 36

./gapcast -i wlan0 -5g -c 50,100,60,126
```

<p>With 2.4/5 Ghz:</p>

```bash
./gapcast -i wlan0 -2.4+5g -c 2,6,132,7,40
```

<h3 align="center">-b</h3>

<p>The -b parameter is used to filter the bssid, to use this parameter you must first specify a single channel. The bssid must be written separated between ":" as in the example.</p>

<p>Syntax:</p>

```bash
-b <BSSID>
```

<p>Example:</p>

```bash
./gapcast -i wlan0 -c 12 -b 70:4e:24:d3:f2:9b

./gapcast -i wlan0 -5g -c 36 -b 90:a2:57:b1:f4:f3
```

<h3 align="center">-p</h3>

<p>The -p parameter is used to filter the BSSID with a prefix. All BSSIDs with that prefix will be shown.</p>

<p>Syntax:</p>

```bash
-p <BSSID PREFIX>
```

<p>Example:</p>

```bash
./gapcast -i wlan0 -p 70:4e:24:d3:f2:9

./gapcast -i wlan0 -2.4+5g -p 23:5
```

<h3 align="center">-beacon</h3>

<p>The -beacon parameter is used to show and record beacon packets only.</p>

<p>Syntax:</p>

```bash
-beacon
```

<p>Example:</p>

```bash
./gapcast -i wlan0 -2.4+5g -beacon

./gapcast -i wlan0 -beacon -c 10 -radar
```

<h3 align="center">-d</h3>

<p>The -d parameter is used to disable shifting of inactive devices. Is the <strong>movement of devices to an inactive section not visible in the terminal</strong>. This movement is enabled when a device is inactive for <strong>30 seconds</strong>, if the device shows up after 30 seconds it becomes "active" and restores all data. If you want to deactivate the process of moving devices to the inactive section, add the <code>-d</code> parameter.</p>

<p>Syntax:</p>

```bash
-d
```

<p>Example:</p>

```bash
./gapcast -i wlan0 -p 80:3e:3 -d

./gapcast -i wlan0 -2.4+5g -d
```

<h3 align="center">-radar</h3>

<p>The -radar parameter is used to enable <a href="https://github.com/ANDRVV/RadarRSSI">RadarRSSI</a>.</p>

<p>This library has an Auto-DBPathLoss system where the Path Loss is chosen via an algorithm, it was created through research and has been tested many times with excellent results.</p>
<p>For power dBm, antenna dBi, these parameters are editable on the <a href="https://github.com/ANDRVV/gapcast/blob/main/config/radarconf.json">radarconf.json</a> file</p>

<p>Syntax:</p>

```bash
-radar
```

<p>Example:</p>

```bash
./gapcast -i wlan0 -5g -radar

./gapcast -i wlan0 -c 13 -b 70:12:a3:f8:e4:36 -radar
```

<h3 align="center">-w</h3>

<p>The -w parameter is used to record and write all the filtered packets in a pcap file, it can be important both for subsequently doing a <a href="https://github.com/ANDRVV/gapcast/wiki#-l">load</a> or for saving the EAPOL keys.</p>

> **Note**
> The [-d](https://github.com/ANDRVV/gapcast/wiki#-d) and [-radar](https://github.com/ANDRVV/gapcast/wiki#-radar) parameters do not affect writing of the pcap file.

<p>Syntax:</p>

```bash
-w <file>.pcap
```

<p>Example:</p>

```bash
./gapcast -i wlan0 -5g 36 -b 32:4e:24:14:f2:9e -w out-eapol.pcap

./gapcast -i wlan0 -2.4+5g -w out1.pcap
```

<h3 align="center">-l</h3>

<p>The -l parameter is used to load a pcap file and restore data, can you continue scan by adding <a href="https://github.com/ANDRVV/gapcast/wiki#-i">-i</a>.
<p>If you want to update a pcap file, then load it and scan it, with the information from the previous pcap file and the new information, just set both <a href="https://github.com/ANDRVV/gapcast/wiki#-w">-w</a> and <a href="https://github.com/ANDRVV/gapcast/wiki#-l">-l</a>. <a href="https://github.com/ANDRVV/gapcast#restore-data">More info</a>.</p>


> **Note**
> The [-d](https://github.com/ANDRVV/gapcast/wiki#-d) and [-radar](https://github.com/ANDRVV/gapcast/wiki#-radar) parameters do not affect writing of the pcap file.
>
> If you had previously specified these parameters they will not have any effect on the load, the [RadarRSSI](https://github.com/ANDRVV/gapcast/wiki#-radar) data will not be loaded and inactive devices will be loaded automatically.

<p>Syntax:</p>

```bash
-l <file>.pcap
```

<p>Example:</p>

```bash
./gapcast -l out.pcap

./gapcast -l out.pcap -i wlan0

./gapcast -i wlan0 -2.4+5g -c 10,50,36,2,172 -w updated.pcap -l out.pcap
```

<h3 align="center">-sc</h3>

<p>The -sc parameter it's used to scan a single target receiving multiple information, for detailed information <a href="https://github.com/ANDRVV/gapcast/single-deep-scanning">click here</a>.</p>

> **Note**
> When using -sc all parameters except [-i](https://github.com/ANDRVV/gapcast/wiki#-i) and the parameters to change the band such as [-5g](https://github.com/ANDRVV/gapcast/wiki#-5g) or [-2.4+5g](https://github.com/ANDRVV/gapcast/wiki#-2.4+5g) they are discarded.

<p>Syntax:</p>

```bash
-sc <mac's target>
```

<p>Example:</p>

```bash
./gapcast -i wlan0 -sc 32:4e:24:14:f2:9e -5g

./gapcast -i wlan0 -sc 32:4e:33:a7:bb:3f
```

<h3 align="center">-nm-restart</h3>

<p>The -nm-restart parameter is used to restart Network Manager on Linux systems.</p>

<p>Syntax:</p>

```bash
-nm-restart
```

<p>Example:</p>

```bash
./gapcast -nm-restart
```
<h3 align="center">-dbi-tx</h3>

<p>The -dbi-tx parameter is used to set TX antenna dBi, it's useful for radar system with <a href="https://github.com/ANDRVV/gapcast/wiki#-radar">-radar</a> parameter.</p>

> **Note**
> This parameter applies only with the [-radar](https://github.com/ANDRVV/gapcast/wiki#-radar) or [-sc](https://github.com/ANDRVV/gapcast/wiki#-sc) parameters.

<p>Syntax:</p>

```bash
-dbi-tx <int (or float)>
```

<p>Example:</p>

```bash
./gapcast -i wlan0 -radar -dbi-tx 6

./gapcast -i wlan0 -radar -dbi-tx 4.5 -dbm 22

./gapcast -i wlan0 -radar -dbi-tx 3 -dbi-tx 4

./gapcast -i wlan0 -radar -dbm 24.5 -dbi-rx 3 -dbi-tx 2
```

<h3 align="center">-dbi-rx</h3>

<p>The -dbi-rx parameter is used to set RX antenna dBi, it's useful for radar system with <a href="https://github.com/ANDRVV/gapcast/wiki#-radar">-radar</a> parameter.</p>

> **Note**
> This parameter applies only with the [-radar](https://github.com/ANDRVV/gapcast/wiki#-radar) or [-sc](https://github.com/ANDRVV/gapcast/wiki#-sc) parameters.

<p>Syntax:</p>

```bash
-dbi-rx <int (or float)>
```

<p>Example:</p>

```bash
./gapcast -i wlan0 -radar -dbi-rx 3

./gapcast -i wlan0 -radar -dbi-rx 4 -dbm 22

./gapcast -i wlan0 -radar -dbi-rx 3.5 -dbi-tx 2

./gapcast -i wlan0 -radar -dbm 24.5 -dbi-tx 4 -dbi-rx 6
```

<h3 align="center">-dbm</h3>

<p>The -dbi-rx parameter is used to set TX power, it's useful for radar system with <a href="https://github.com/ANDRVV/gapcast/wiki#-radar">-radar</a> parameter.</p>

> **Note**
> This parameter applies only with the [-radar](https://github.com/ANDRVV/gapcast/wiki#-radar) or [-sc](https://github.com/ANDRVV/gapcast/wiki#-sc) parameters.

<p>Syntax:</p>

```bash
-dbm <int (or float)>
```

<p>Example:</p>

```bash
./gapcast -i wlan0 -radar -dbm 23.4

./gapcast -i wlan0 -radar -dbm 19

./gapcast -i wlan0 -radar -dbm 22 -dbi-rx 3

./gapcast -i wlan0 -radar -dbm 24.5 -dbi-tx 2 -dbi-rx 6
```

<hr>
<p align="center">Examples and more detailed explanations can be found on the <a href="https://github.com/ANDRVV/gapcast">main page</a>.</p>