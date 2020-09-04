## How to create new items?
To create new items simply follow the following format:
```yaml
Items:
  #Create as many items you want. REMEMBER EACH ITEM MUST HAVE A UNIQUE SLOT.
  #IN CASE YOU ADD MORE THAN 1 ITEM FOR THE SAME SLOT.
  #It will be read in order. SO MAKE SURE YOU ADD THE ITEM with higher priority first here. (The one that requires the highest permission)
  player:
    Slot: 22
    #Set to "none" to not require permission.
    Permission: "none" #Example: "betterprofiles.item.profile"
    #Available materials are normal materials plus special materials:
    # CUSTOM_HEAD => Requires a texture.
    # PROFILE_OWNER => Profile owner head.
    Material: "PROFILE_OWNER"
    #Available placeholder: {OWNER} replaced by profile owner name.
    # {PLAYER} replaced by player that is viewing the profile.
    #PlaceholderAPI supported if available.
    Displayname: "&8%vault_prefix% {OWNER}"
    #Available placeholder: {OWNER} replaced by profile owner name.
    # {PLAYER} replaced by player that is viewing the profile.
    #PlaceholderAPI supported if available.
    Lore:
    - "&7 Network level: &a%alonsolevels_level% &8(&7%alonsolevels_progress_percent_format%&8)"
    - "&7 Progress: &7%alonsolevels_progress_format%"
    - "&7 %alonsolevels_progress_bar_format%"
    - "&7 Health: &c%player_health_rounded%&7/&c%player_max_health_rounded%"
    - "&7 Food: &e%player_food_level%"
    - "&7 Ping: &f%player_colored_ping%ms"
    #If true the profile will be closed before running the commands.
    Close-on-click: false
    #These commands will be run AS the player. Available placeholders:
    # {PLAYER} the player that is clicking.
    # {TARGET} the profile owner.
    # {PLAYER_WORLD} the world of the player that is clicking.
    # {PLAYER_UUID} the uuid of the player that is clicking.
    # {TARGET_UUID} the uuid of the profile owner.
    #Set to " Commands: [] " to disable commands.
    Commands: []
```