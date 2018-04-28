## Users - stored in DB
* steamid64 primary key (collected via OAuth)
* Steam friends for relationships? <= not sure about this one
* Statistics pointer -> Stats table :: Individual performance
  * Matches won
  * Damage dealt
  * MVPs
  * Numeric score
  * RWS?
* Friends table
* Bans table, disallows access to queues, potentially to shoutbox if muted
  * steamid64 primary key
  * time: 0=perm
  * reason (predefined or custom)
  * type (in-game, 5v5, shoutbox mute)

## Matches
* MatchID
* status enum(not started, running, done)
* team1 (list of 5 sorted steamid64s) OR teamID
* team2 (list of 5 sorted steamid64s) OR teamID
* captains (list of 2 sorted steamid64s with relation to teams)
* connect ip:port:password
* time of match stored in UTC

## Premade Teams
* teamID
* members