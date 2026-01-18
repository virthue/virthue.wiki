> [!NOTE]
> Please note that some apps (including the **official Hue app** from Philips) currently **do not allow connections** to virthue.

TLS connections from Philips Hue Bridges are encrypted with a certificate from a certification authority (CA) created by Signify/Philips.

The problem here is that the official Philips Hue smartphone app strictly verifies these certificates. The app finds virthue, but then attempts to establish a connection via `https://` to retrieve the link button status, which fails.

Unfortunately, there is no way to work around this by:
- rooting your smartphone (experienced users)
- decompiling/modifying the app

More informations about the Certificates on [Using HTTPS](https://developers.meethue.com/develop/application-design-guidance/using-https/).
