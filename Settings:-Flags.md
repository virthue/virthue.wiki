<p align="center">
    <img alt="Bridge Flags" src="https://raw.githubusercontent.com/virthue/virthue/refs/heads/main/docs/screenshots/Settings_Flags.png" />
</p>

> [!NOTE]
> Please note that some apps (including the **official Hue app** from Philips) currently do **not allow connections** to virthue. [More information](https://github.com/virthue/virthue/wiki/Connection:-TLS)

<table width="100%">
	<tr>
		<td>
			Name
		</td>
		<td>
			Value
		</td>
		<td>
			Default
		</td>
		<td>
			Description
		</td>
	</tr>
	<tr>
		<td colspan="4">
			<h2>Support-Flags</h2>
		</td>
	</tr>
	<tr>
		<td>
			<strong>QR-Code</strong>
		</td>
		<td>
			<code>Boolean</code>
		</td>
		<td>
			<code>true</code>
		</td>
		<td>
			This bridge has an QR-Code. When enabled, the "QR"-Button will be shown at the Bridge.
		</td>
	</tr>
	<tr>
		<td>
			<strong>Old Device-Description</strong>
		</td>
		<td>
			<code>Boolean</code>
		</td>
		<td>
			<code>true</code>
		</td>
		<td>
			The bridge identifies itself as an old bridge that provides a <code>http://&lt;bridge-ip&gt;/Description.xml</code> file with device information.
			Some apps explicitly check this path to detect (old) bridges.
			Only old models such as <kbd>BSB001</kbd> and <kbd>BSB002</kbd> officially have this file; the <kbd>BSB003</kbd> model no longer contains this file.
		</td>
	</tr>
	<tr>
		<td>
			<strong>Certified device</strong>
		</td>
		<td>
			<code>Boolean</code>
		</td>
		<td>
			<code>true</code>
		</td>
		<td>
			Pretends to be a certified device. Caution: May have (possible) problems with the MAC address.
		</td>
	</tr>
	<tr>
		<td>
			<strong>Secured Connections</strong>
		</td>
		<td>
			<code>Boolean</code>
		</td>
		<td>
			<code>true</code>
		</td>
		<td>
			The device offers secure connections via <kbd>TLS</kbd>. It opens the <kbd>TLS</kbd> port as specified under <kbd>HTTPS</kbd> in the bridge settings and also connects <strong>ServerSide Events</strong> (<kbd>SSE</kbd>) here.
		</td>
	</tr>
</table>