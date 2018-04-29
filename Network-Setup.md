* primary API server (master server)
* Slave servers (running on Droplets)
  * Initial slave setup caches docker images required for srcds locally, then contacts API
  * periodically poll API for commands
  * communicate back to master via API
  * run CS:GO server containers and save the configuration files for the match
    * Wait for it to start, then send the connection information back to the API
    * Report back result, statistics, etc when the match has ended
    * Upload the demo to storage server (backblaze b2) using credentials provided by API
* CS:GO servers
  * docker image based on srcds
  * No communication to API itself, everything handled by slave server