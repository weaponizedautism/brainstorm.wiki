* primary api server (master server)
* slave servers
  * periodically poll api for commands
  * communicate back to master via api
  * slave servers run CS:GO servers via docker