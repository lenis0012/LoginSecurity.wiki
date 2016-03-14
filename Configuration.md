Once you have install LoginSecurity, you need to configure it.  
This page will tell you everything you need to know in order to configure LoginSecurity 2.1

### Basic settings
**password-required:**  
If this option is enabled, players are required to register in order to be able to play.  
This is very useful on offline-mode servers.

**blindness:**  
If this option is enables, players will get the blindness potione effect when they join.  
This effect will be removed once the player has logged in.

**location:**  
The location mode allows you to spawn the player in a different location when they log in.  
Once the player is logged in, they will be teleported back to where they originally were.  
* DEFAULT: Don't modify spawn location
* SPAWN: Spawn player at main world spawn location
* RANDOM: Spawn player at a random position in their current world

**session-timeout:**  
Session timeout allows you to set a session expiry for the player.  
When this is enabled, if players log in within [ARGUMENT] seconds after they logged out with the same IP, they dont have to log in again.  
Set to -1 to disable.  

**login-timeout:**  
Login timeout allows you to set a timeout on player logins.  
If the player does not log in with the correct password before [ARGUMENT] seconds, they are kicked for taking too long.  
Set to -1 to disable.  

**max-login-tries:**  
Max login times allows you to limit the amount of tries a player has to try and log in to an account.  
Set to -1 to disable.