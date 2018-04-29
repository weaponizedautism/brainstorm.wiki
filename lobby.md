### Basics for 1.0
* Steam OAuth login
  * Read Steam Friends?
* 5v5 premades only, with team "manager" selecting users
  * steamids are transmitted to server upon deployment
  * random or predefined "captain" for vote depending on premade or pug
* Websocket chatbox, allowing channels for teams, players and alltalk
  * Proper logging of public chatboxes?
* Map votes (ban system)
  * selected map transmitted to server upon deployment
* Automated server deployment (server location vote?)
* Match statistics collection and display
* When match is fully setup, provide each user with a valid steam connect url including ip, port and password (`steam://connect/ip:port/password`) and a copyable `connect ip:port; password password` string _after_ server has responded that it is prepared for players

## Extras we want
* Solo queues
* Arbitrary groups for PUG/solo
  * Randomized captains pick teams for PUG