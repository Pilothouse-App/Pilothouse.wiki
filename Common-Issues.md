### Error `Cannot start service {service}: Mounts denied`

This error occurs when the Pilothouse sites directory is in a location not included in the Docker File Sharing settings.

By default Pilothouse uses the `Sites` directory in your home directory (`/Users/{user}/Sites`), and by default this location is whitelisted by Docker. However, if you have changed the Docker defaults or have configured a non-default sites directory in Pilothouse, you may run into this issue.

To resolve it, make sure the [sites directory configured in Pilothouse](https://github.com/Pilothouse-App/Pilothouse/wiki/Configuring-Pilothouse-Settings) is whitelisted in the Docker File Sharing settings, or is located in a Directory that is whitelisted.