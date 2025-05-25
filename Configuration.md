## Metadata

Edit the configuration and navigate to the **Advanced** tab and click the **Metadata** link. In the pop-up dialog box, enter the key and value pairs.

## Convert INI to TOML

TOML is the default format when you create a blank configuration. However, if you import a configuration from an external source, the final format is the same as the original.

If you want to upgrade your legacy format, edit the configuration and navigate to the **Advanced** tab and deselect the "**Use legacy format config file**" option.

## Disable auto-start

Auto-start is the default behavior for all launched configurations. If you want to disable auto-start for a configuration, edit the configuration and navigate to the **Advanced** tab and select the "**Disable auto-start at boot**" option. If the operation is successful, the text color of the configuration name changes to **blue**.

## Self-destructing configuration

A self-destructing configuration is a special configuration that is automatically deleted after a certain amount of time, including process and logs, and is suitable for temporary use.

There're two deletion modes:

- **Absolute:** The configuration will be deleted on a specific date.
- **Relative:** The configuration will be deleted after a certain number of days from the file modification date.

To create a self-destructing configuration, edit the configuration and navigate to the **Admin** tab and select your preferred mode in the **Auto Delete** option. Enter a specific date or a certain number of days and press OK to complete the configuration.

## Connect via proxy

Edit the configuration and navigate to the **Connection** tab and click the **Advanced Options** link. In the pop-up dialog box, enter the proxy url (e.g., socks5://127.0.0.1:8080) in the **Proxy URL** field.
