### Player commands
| Command     | Arguments   | Permission | Description                  |
|-------------|-------------|------------|------------------------------|
| /register   | password    |            | Register a new account       |
| /login      | password    |            | Log in to your account       |
| /changepass | oldpw newpw |            | Change your current password |
| /logout     |             |            | Log out of your account      |

### Admin commands
| Command       | Arguments         | Permission          | Description                     |
|---------------|-------------------|---------------------|---------------------------------|
| /lac help     |                   | loginsecurity.admin | View command help               |
| /lac dbimport | source [params]   | loginsecurity.admin | Import data from another plugin |
| /lac rmpass   | player            | loginsecurity.admin | Reset a player's password       |
| /lac update   |                   | loginsecurity.admin | Update the plugin               |
