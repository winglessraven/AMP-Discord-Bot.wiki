### Error launching on Windows - Fixed in release 1.3.1
If the plugin fails to load on Windows copy `Newtonsoft.Json.dll` from your root instance directory into the DiscordBotPlugin folder and start your instance again.

### AMP Developer Licence in Docker Containers
Applying the developer licence to an instance within a Docker container does not work as expected currently.  Licences need to be applied outside of docker, then convert the instance to a container.