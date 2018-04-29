* primary API server (master server)
* Slave servers (running on Droplets)
  * periodically poll API for commands
  * communicate back to master via API
  * run CS:GO server containers, passing it the MatchID
    * Wait for it to start, then send the connection information back to the API
* CS:GO servers
  * docker image based on srcds
  * Custom entrypoint that saves the configuration files for the match based on matchid and then starts srcds