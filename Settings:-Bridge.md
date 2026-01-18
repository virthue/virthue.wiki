<p align="center">
    <img alt="Bridge Settings" src="https://raw.githubusercontent.com/virthue/virthue/refs/heads/main/docs/screenshots/Settings_Bridge.png" />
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
			<h2>General</h2>
		</td>
	</tr>
	<tr>
		<td>
			<strong>Model</strong>
		</td>
		<td>
			<code>BSB001</code>, <code>BSB002</code> or <code>BSB003</code>
		</td>
		<td>
			<code>BSB003</code>
		</td>
		<td>
			Set the model of the presented hue bridge.
		</td>
	</tr>
	<tr>
		<td>
			<strong>Name</strong>
		</td>
		<td>
			<code>String</code>
		</td>
		<td>
			<code>My virthue</code>
		</td>
		<td>
			Set the name of the presented hue bridge.
		</td>
	</tr>
	<tr>
		<td>
			<strong>ID</strong>
		</td>
		<td>
			<code>16-HEX String</code>
		</td>
		<td>
			<code>Random</code>
		</td>
		<td>
			Set the id of the presented hue bridge. With the "refresh"-Button, you can randomly create a new bridge id.
		</td>
	</tr>
	<tr>
		<td colspan="4">
			<h2>Network Settings</h2>
		</td>
	</tr>
	<tr>
		<td>
			<strong>MAC</strong>
		</td>
		<td>
			<code>MAC Address</code>
		</td>
		<td>
			<code>Random</code>
		</td>
		<td>
			Set the mac address of the presented hue bridge. With the "refresh"-Button, you can randomly create a new mac address.
		</td>
	</tr>
	<tr>
		<td>
			<strong>IP-Address</strong>
		</td>
		<td>
			<code>IP Address</code> or <code>auto</code>
		</td>
		<td>
			<code>auto</code>
		</td>
		<td>
			Set the ip address of the presented hue bridge. Can be a <kbd>IPv4</kbd> or <kbd>IPv6</kbd> addresss, if the value is <kbd>auto</kbd>, the current local ip address will be resolved.
		</td>
	</tr>
	<tr>
		<td>
			<strong>Server-Ports</strong>
		</td>
		<td>
			<code>Number</code>
		</td>
		<td>
			<code>80</code> and <code>443</code> for TLS
		</td>
		<td>
			Set the API ports of the presented hue bridge. <kbd>HTTPS</kbd> is only available, if you set the Flag "Secured Connections"!
		</td>
	</tr>
</table>