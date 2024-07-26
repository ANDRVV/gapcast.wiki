<h1 align="center">🌐Evil-Twin with Captive Portal</h1>

<a align="right" href="https://github.com/ANDRVV/gapcast/wiki/Evil-Twin"><img src="https://github.com/ANDRVV/gapcast/blob/main/images/injtype-eviltwin2.png?raw=true" alt="Evil Twin Example" align="right" width="600"></a>
<p align="left">This manual walks you through the process of configuring and executing an Evil Twin attack with a captive portal. This attack is designed to impersonate a legitimate Wi-Fi access point in order to trick users into connecting to it.</p>

<hr>

<p>Aside from 📚<a href="https://github.com/ANDRVV/gapcast#Dependencies">dependencies</a>, the most important requirement is the NIC (Network Interface Card).</p>
<ul>
<li><p>The <strong>first NIC</strong> selected during gapcast startup (from parameter <code>-i &lt;iface&gt;</code>) is used to run AP.</p></li>
<li><p>The <strong>secondary NIC</strong> (selected during attack startup) is used to deauthenticate the victim AP (optional but highly recommended).</p></li>
</ul>
<br>
<p>⚠️It's important that both these NICs <u>support monitor mode</u>.</p>

<hr>

<h2>🚀How to start Evil-Twin environment</h2>
<ol>
<li>Open the <a href="https://github.com/ANDRVV/gapcast/wiki/Evil-Twin">INJ Table</a>.</li>
<li>Select the third available attack option, which is <strong>Evil-Twin</strong>.</li>
<li>Upon selection, an input bar will appear, After selection, an input bar will appear to fill in the victim AP.</li>
</ol>
<br>
<p>🔧Alternatively, you can bypass this <strong>step 3</strong> by using the <code>-b &lt;BSSID&gt;</code> parameter to specify the BSSID directly.</p>

<h1 align="center">🗞Setup steps</h1>

<p>➡️As a <u>first step</u> there is the selection of the web template for the Captive Portal, in version <code>1.0.3</code> there are 2 templates available:</p>
<ul>
<li><strong><a href="https://github.com/ANDRVV/gapcast/tree/main/EvilTwin/models/GoogleLogIn">GoogleLogIn</a></strong>: GoogleLogIn model is a clone of Google page login.</li>
<li><strong><a href="https://github.com/ANDRVV/gapcast/tree/main/EvilTwin/models/CustomVideo">CustomVideo</a></strong>: CustomVideo model open a video in full-screen automatically.</li>
</ul>
<br>
In the case of login pages, the input that the user will give will be <strong>reported in the Gapcast log</strong>.</p>
<p>📝If these templates do not meet the requirements, <strong>you can create a template from scratch</strong> using this <a href="https://github.com/ANDRVV/gapcast/wiki/Evil-Twin#How-to-create-custom-web-model">guide</a>.

<p>➡️As a <u>second step</u> there is the selection in the NIC, the secondary NIC that will be selected will be used for deauthentication. In the selection the NIC in use will be discarded (for running the AP) and in case it is not present or you do not need to use it, just do not select anything.</p>

<h1 align="center">📜Logs</h1>

<p>🔍<strong>[LOG]</strong> log: Indicates preliminary commands before Evil Twin operation and termination.</p>
<p>🔍<strong>[AP-INFO]</strong> log:</p>
    <ul>
        <li>Provides details of the fake AP:</li>
        <ul>
            <li>Name. (prefixed with a blank character to prevent AP substitution issues)</li>
            <li>MAC Address. (with the last byte of the last octet modified)</li>
            <li>Transmission channel.</li>
        </ul>
    </ul>

<p>🔍<strong>[HOSTAPD-LOG]</strong> log: Logs related to <code>hostapd</code> software.</p>
<p>🔍<strong>[INJ-LOG]</strong> log:</p>
    <ul>
        <li>Logs related to injection, detailing:</li>
        <ul>
            <li>Start of deauthentication.</li>
            <li>Any errors of deauthentication.</li>
            <li>Conclusion of injection.</li>
        </ul>
    </ul>

<p>🔍<strong>[INFO-GRABBED]</strong> log:</p>
    <ul>
        <li>Interpreter for <code>apache2</code> logs. (Connections, GET/POST requests with ACTION spec)</li>
        <li>Grabbed information from user inputs.</li>
    </ul>

<h1 align="center">✨How to create custom web model</h1>

<p>To create a custom web model, you must first create a folder with the name of the model in the <code>gapcast/EvilTwin/models</code> path.</p>
<p>In this folder you need to add a file called <code>DESCRIPTION</code> <strong>without extensions</strong> and you need to insert 2 lines with this syntax (replace <...> with your preferences):</p>
<ol>
<li>&TITLE: &lt;model name&gt;</li>
<li>&DESCRIPTION: &lt;model description&gt;</li>
</ol>
<p>Always in this folder you have to add a folder called <code>HTML</code> and an <code>index.html</code> file which will be the main file started by the web server.</p>

<p>If the model is used to take user information then it will be essential to use a PHP (or Javascript) file started from an html form that will write the content to the <code>infograbbed.txt</code> file with the append method. Here is an example:</p>

```php
<?php
header('Location:http://10.1.1.1/passwd.html');

$handle = fopen("infograbbed.txt", "a");
$counter = 0;

foreach($_POST as $variable => $value) {
   if ($variable == "submit") {
      continue;
   }
   fwrite($handle, $variable);
   fwrite($handle, ": ");
   fwrite($handle, $value); 
   $counter++; 
}

fwrite($handle, "\n");
fclose($handle);
exit;
?>
```

> [!IMPORTANT]
> The information taken at a time must be written in a single line, if you want to save this information over time `it's better to save it separately` because Gapcast when starting Evil Twin resets the `infograbbed.txt` file.
