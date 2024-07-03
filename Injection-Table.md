<h1 align="center">Injection Table Info</h1>
<img src="https://github.com/ANDRVV/gapcast/blob/main/images/wiki/structure/injection-beacon.gif?raw=true" align="right" width="475" alt="Beacon INJ Example.">

<p align="left">The injection table is an information selection table to perform an injection with statistics and information, the current injection types are:</p>
<ul>
<li>Deauth: </li>
<strong>-></strong> <code>Seq: (Broadcast: 128, Selective: 64)</code>
<br>
<strong>-></strong> <code>Pkts/s (for one mac): 320</code> 
<br>
<strong>-></strong> <code>PktDelay: 2ms</code>
<br>
<strong>-></strong> <code>SeqDelay: 180ms</code></p>
<li>Beacon: </li>
<strong>-></strong> <code>Seq: 64</code>
<br>
<strong>-></strong> <code>Pkts/s (for one mac): 8</code> 
<br>
<strong>-></strong> <code>PktDelay: 102.4ms</code>
<br>
<strong>-></strong> <code>SeqDelay: 0ms</code></p>
</ul>
<h2 align="center">Injection View Structure</h2>
<p align="center">
<img src="https://github.com/ANDRVV/gapcast/blob/main/images/wiki/structure/tableinj-inj.png?raw=true" alt="Deauth Injection Example.">
</p>
<p>When you perform an injection you can collect the following statistics and data:</p>
<ul>
<li>Victim [GREEN n.1]</li>
<li>Injection type [RED n.1]</li>
<li>Injection specs [PURPLE]</li>
<li>Sequence [ORANGE]</li>
<li>Enumeration of the <i>SRC</i> or <i>DST</i> [YELLOW n.1]</li>
<li>Address list length whichever is greater between <i>SRC</i> and <i>DST</i> [YELLOW n.2]</li>
<li>Succeeded injections [GREEN n.2]</li>
<li>Failed injections [RED n.2]</li>
</ul>