* primary API server (master server)
* Slave servers (running on Droplets)
  * periodically poll API for commands
  * communicate back to master via API
  * run CS:GO server containers and save the configuration files for it
    * Wait for it to start, then send the connection information back to the API
* CS:GO servers
  * docker image based on srcds
  * No communication to API itself, everything handled by slave server