<h1 align="center">Structure</h1>
<p align="center">This is the page describing the graphic structure of Gapcast in detail.</p>
<p align="center">
        <img src="https://github.com/ANDRVV/gapcast/blob/main/images/gapcast-scan.png?raw=true" alt="Scan Example">
</p>

<h2 align="center">First row</h2>
<p align="center">
    <img src="https://github.com/ANDRVV/gapcast/blob/main/images/wiki/structure/first-row.png?raw=true" alt="First Row">
</p>
<p>The first row shows between 2/3 information:</p>
<ul>
<li>Channel</li>
<li>Elapsed Time</li>
<li>WPA 4-Way-Handshake captured</li>
</ul>
<p><strong>[CHANNEL]</strong> -> The channel shown is the one Gapcast is sniffing or injecting.</p>
<p><strong>[ELAPSED TIME]</strong> -> Is the time elapsed from the first to the last packet.</p>
<p><strong>[WPA-4HANDSHAKE]</strong> -> If present, displays a list of all handshakes captured with the <code>BSSID<-STATION</code> syntax.</p>

<h2 align="center">BSSID row</h2>
<p align="center">
    <img src="https://github.com/ANDRVV/gapcast/blob/main/images/wiki/structure/ap-row.png?raw=true" alt="BSSID Row">
</p>
<p>The BSSID row shows all <i>Access Points</i> with 9 information:</p>
<ul>
<li>Encryptation, Cipher, AuthKey</li>
<li>RSSI</li>
<li>Beacons</li>
<li>Data</li>
<li>Channel</li>
<li>ESSID</li>
<li>Manufacturer</li>
</ul>
<p><strong>ENC</strong> -> Shows the security protocol, cipher and AuthKey type.</p>
<p><strong>PWR</strong> -> Shows the power expressed in dBm.</p>
<p><strong>BEACONS</strong> -> Shows the received beacon counter of that BSSID.</p>
<p><strong>DATA</strong> -> Shows the counter of data (MainLayer) exchanged with that BSSID.</p>
<p><strong>CH</strong> -> Shows the associated channel.</p>
<p><strong>ESSID</strong> -> Shows the name of the BSSID.</p>
<p><strong>MANUFACTURER</strong> -> Shows the device manufacturer.</p>

<h2 align="center">STATION row</h2>
<p align="center">
    <img src="https://github.com/ANDRVV/gapcast/blob/main/images/wiki/structure/sta-row.png?raw=true" alt="STATION Row">
</p>
<p>The STATION row shows all <i>Access Points</i> with 5 information:</p>
<ul>
<li>BSSID</li>
<li>RSSI</li>
<li>Data</li>
<li>ESSID</li>
<li>Manufacturer</li>
</ul>
<p><strong>BSSID</strong> -> Shows the bssid with which station exchanges information.</p>
<p><strong>PWR</strong> -> Shows the power expressed in dBm.</p>
<p><strong>DATA</strong> -> Shows the counter of data (MainLayer) exchanged with its BSSID.</p>
<p><strong>ESSID</strong> -> Shows the name of the BSSID.</p>
<p><strong>MANUFACTURER</strong> -> Shows the device manufacturer.</p>

<h2 align="center">Last rows</h2>
<p align="center">
    <img src="https://github.com/ANDRVV/gapcast/blob/main/images/wiki/structure/last-row.png?raw=true" alt="Last Rows">
</p>
<p>The last rows shows between 3 options:</p>
<ul>
<li>Injection Table opener</li>
<li>Pause or fix error</li>
<li>Exit with managed mode</li>
</ul>
<p><strong>[CTRL-T]</strong> -> Opens the injection table, for information <a href="https://github.com/ANDRVV/gapcast/wiki/Injection-Table">click here</a>.</p>
<p><strong>[CTRL-E]</strong> -> Puts the program on pause, useful for copying <i>mac addresses</i> without closing the program. Or it can be used to reset the scan, pausing and unpausing, which can be useful if there has been a disconnection from the adapter or something else.</p>
<p><strong>[CTRL-C]</strong> -> Closes the program instantly, enabling managed mode.</p>



