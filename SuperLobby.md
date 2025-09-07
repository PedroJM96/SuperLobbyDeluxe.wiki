It is a plugin for your Hub/Lobby, that allows you to customize many features of the light server lobby powerful and free for all.


## **FEATURES**
* Disable Hunger
* Disable Damage
* DisableRain
* DisableBlockBreak
* DisableBlockPlace
* DisableBlockBurn
* DisableDropItem
* DisableItemMove
* DisableItemDamage
* DisablePickUpItems
* DisableExplode
* DisableDeathMessage
* ClearDropsOnDeath
* JoinClearInventory
* JoinClearChat
* Custom LobbyItems
* VoidTP to Spawn
* Join MotdMessage
* Silent StaftJoin
* Disable JoinMessage
* Custom JoinMessage
* JoinTitle
* JoinSubtitle.
* JoinSpawn.
* Multiple spawn.
* Command Spawn.
* Join Header,and Footer.
* Multiple command lines in menu and item.
* Different types of commands in menu and item.
* JoinGameMode.
* AlwaysDay.
* JoinBossBar.
* JoinFirework.
* Server Selector.
* CommandsBlacklist.
* InfoCommands.
* CustomEvents.
* Multiple Menus.
* Menu by world.
* JoinActionBar.
* Custom prefix.
* Images of Skull in menu and item.
* MessageAnnouncer.
* TitlesAnnouncer.
* BossBarAnnouncer.
* ActionBarAnnouncer.
* Animated Scoreboard.
* ChatFormat.
* DisableCreatureSpawn.
* FarmProtect.
* FrameProtect.
* Items EnchantGlow.
* Items skull textures and url.
* JumpPads.
* BossBar Native without dependencies.
* Join Command.
* Disable Tab Complete.
* Tab Complete Whitelist.
* Define exclusive spawn for rank users.
* Spawn protection by block radio.
* 100% Customizable.

## **INSTALLATION**
* Copy the JAR file in the directory of plugins.
* Restart the server to install.
* (Optional) Install the Plugin [DeluxePlayerOptions](https://web.archive.org/web/20240313173409/https://www.spigotmc.org/resources/deluxeplayeroptions.33033/) To have many more options.
* (Optional) Install the [ReferralSystem](https://web.archive.org/web/20240313173409/https://www.spigotmc.org/resources/referralsystem.29709/) plugin to have more users to your server.
* (Optional) Install the [DeluxeMaintenance](https://web.archive.org/web/20240313173409/https://www.spigotmc.org/resources/deluxemaintenance.38418/) plugin To manage the maintenance of your server.
* And enjoy the plugin!.

## **PLACEHOLDER**
This plugin use the following variables:

* <playername> – Name of the player
* <displayname> – Nick of ehe player
* <world> – World in which the player is
* <ucode%> – Replace % with the unicode code ([http://unicode-table.com/en/](https://web.archive.org/web/20240313173409/http://unicode-table.com/en/))
* <1> – ✖
* <2> – ♥
* <3> – ★
* <4> – ●
* <5> – ♦
* <6> – ☻
* <7> – ►
* <8> – ◄
* <9> – ▬
* <10> – ✪
* <11> – ✔
* <12> – ❉
* <13> – ■
* <14> – ▀
* <15> – ▄
* <16> – ☠
* <17> – ☭
* <18> – ™
* <19> – ◢
* <20> – ◣
* <21> – ❣
* <22> – ☀
* <23> – ❀
* <24> – ☪
* <25> – ☣
* <26> – ☒
* <27> – ☎
* <28> – ░
* <29> – ☑
* <30> – »
* <31> – «
* <a> – á
* <e> – é
* <i> – í
* <o> – ó
* <u> – ú

For more Placeholders use [PlaceholderAPI](https://web.archive.org/web/20240313173409/https://www.spigotmc.org/resources/placeholderapi.6245/)
PlaceholderAPI placeholders

## **COMMANDS**
<table>
  <tr>
    <th>Commands</th>
    <th>Permissions</th>
    <th>Info</th>
  </tr>
  <tr>
    <td>sl setspawn <spanwname></td>
    <td>superlobby.admin</td>
    <td>Set the lobby spawn.</td>
  </tr>
  <tr>
    <td>sl setspawnpermission <spanwname> <permissionnode></td>
    <td>superlobby.admin</td>
    <td>To set a specific permission for a spawn that only ranked users can use.</td>
  </tr>
  <tr>
    <td>sl setspawnradius <spanwname> <radius></td>
    <td>superlobby.admin</td>
    <td>To establish the radius of protection of a spawn.</td>
  </tr>
  <tr>
    <td>sl remspawn</td>
    <td>superlobby.admin</td>
    <td>Remove spawn from lobby.</td>
  </tr>
  <tr>
    <td>sl reload</td>
    <td>superlobby.admin</td>
    <td>Reload the config.</td>
  </tr>
</table>

## **PERMISSIONS**
<table>
  <tr>
    <th>Permissions</th>
    <th>Info</th>
  </tr>
  <tr>
    <td>superlobby.use</td>
    <td>To use the plugin.n</td>
  </tr>
  <tr>
    <td>superlobby.admin</td>
    <td>To use administrative commands (/SL Reload, /SL remSpawn, /SL setSpawn).</td>
  </tr>
  <tr>
    <td>superlobby.staff</td>
    <td>Used to bypass protection plugin.(BlockBreak,BlockPlace,DropItem,ItemMove, etc).</td>
  </tr>
  <tr>
    <td>superlobby.menu</td>
    <td>To be able to use the menu.</td>
  </tr>
  <tr>
    <td>superlobby.chat.color</td>
    <td>To use colors in the chat.</td>
  </tr>
  <tr>
    <td>superlobby.chat.magic</td>
    <td>To use matrix format in the chat.</td>
  </tr>
</table>

## **CONFIGURATION**
* Main configuration
> * The main configuration file is located in the archive config.yml.
> * Guide: [Config](https://web.archive.org/web/20240313173409/https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/config/)
> * Example: [https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/sl-config-yml](https://web.archive.org/web/20240313173409/https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/sl-config-yml)
* Announcer
> * Announcer settings are in the file announcer.yml
> * Guide: [Announcer](https://web.archive.org/web/20240313173409/https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/announcer/)
> * Example: [https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/sl-announcer-yml](https://web.archive.org/web/20240313173409/https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/sl-announcer-yml)
* Chat
> * Chat settings are in the file chat.yml
> * Guide: [Chat](https://web.archive.org/web/20240313173409/https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/chat/)
> * Example: [https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/sl-chat-yml](https://web.archive.org/web/20240313173409/https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/sl-chat-yml)
* Customevents
> * Customevents settings are in the file customevents.yml
> * Guide: [Customevents](https://web.archive.org/web/20240313173409/https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/customevents/)
> * Example: [https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/sl-customevents-yml](https://web.archive.org/web/20240313173409/https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/sl-customevents-yml)
* Infocommands
> * Infocommands settings are in the file infocommands.yml
> * Guide: [Infocommands](https://web.archive.org/web/20240313173409/https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/infocommands/)
> * Example: [https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/sl-infocommands-yml](https://web.archive.org/web/20240313173409/https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/sl-infocommands-yml)
* Menus
> * Menus settings are in the file menus.yml
> * Guide: [Menus](https://web.archive.org/web/20240313173409/https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/menus/)
> * Example: [https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/sl-menus-yml/](https://web.archive.org/web/20240313173409/https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/sl-menus-yml/)
* Items
> * Items settings are in the file items.yml
> * Guide: [Items](https://web.archive.org/web/20240313173409/https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/items/)
> * Example: [https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/sl-items-yml](https://web.archive.org/web/20240313173409/https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/sl-items-yml)
* Board
> * Board settings are in the file board.yml
> * Guide: [Board](https://web.archive.org/web/20240313173409/https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/board/)
> * Example: [https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/sl-board-yml](https://web.archive.org/web/20240313173409/https://pedrojm96.com/minecraft-plugin/superlobbydeluxe/sl-board-yml)

