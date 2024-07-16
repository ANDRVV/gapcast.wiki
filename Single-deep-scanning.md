<h1 align="center">Single Deep Scanning Info</h1>
<img src="https://github.com/ANDRVV/gapcast/blob/main/images/wiki/structure/scfull.png?raw=true" align="right" width="475" alt="single deep scanning Example.">

<p align="left">Adding the <code>-sc &#60;target's mac&#62;</code> parameter enables the deep scan functionality on a single target.</p>

<p align="left"><strong>[OPTIONAL]</strong> Adding the <a href="https://github.com/ANDRVV/gapcast/wiki#-dbi-tx">radar misc parameters</a> like <code>-dbi-tx</code>, <code>-dbi-rx</code>, <code>-dbm</code>, another response information appears, called <strong>[CUSTOM-CONF]</strong> which returns the approximate meters of distance by applying modified parameters.</p>

> [!NOTE]
> Using this feature however discards all the other parameters, except for `-i <iface>` and the band selection such as `-5g` or `-2.4+5g`.

<h2 align="center">Loading details</h2>

<p><strong>Stage 1</strong> of loading, Gapcast tries to locate the target by analyzing the channels.</p>

<p><strong>Stage 2</strong> is the most important one, to collect all the information that's part of the target it need to send any packet, if the target is a station it could take more time (>=20 seconds).</p>

<p><strong>Stage 3</strong> is the fastest one, here the approximate distances are calculated based on the RX antenna (own antenna) and the organization of some information.</p>

<h2 align="center">Response info</h2>

<p><strong>[ESSID]</strong> -> The name of the ACCESS POINT.</p>
<p><strong>[BSSID]</strong> -> The MAC address of ACCESS POINT.</p>
<p><strong>[CHANNEL]</strong> -> The communication channel.</p>
<p><strong>[VENDOR]</strong> -> The target manufacturer.</p>
<p><strong>[SENDED-PKT]</strong> -> The packets sent by the target.</p>
<p><strong>[RECEVD-PKT]</strong> -> The received packets of the target.</p>
<p><strong>[ACK]</strong> -> The ack packets sent/received.</p>
<p><strong>[RECEVD-DBM]</strong> -> RSSI expressed in dBm of the target (The median of all received RSSI parameters).</p>
<p><strong>[ANT-2DBI]</strong> -> The approximate distance between your device and the target, using an antenna (own antenna) with a power of 2 dBi.</p>
<p><strong>[ANT-3DBI]</strong> -> The approximate distance between your device and the target, using an antenna (own antenna) with a power of 3 dBi.</p>
<p><strong>[ANT-5DBI]</strong> -> The approximate distance between your device and the target, using an antenna (own antenna) with a power of 5 dBi.</p>
<p><strong>[CUSTOM-CONF]</strong> -> The approximate distance between your device and the target, with custom parameters (OPTIONAL).</p>
</p><strong>[DEVICE-TYPE]</strong> -> The device type, between STATION and ACCESS POINT.</p>