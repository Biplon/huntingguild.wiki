commands:
  hgeditgrouplive:
    description: change/get groupe live
    usage: /hgeditgrouplive <huntingroundname> [lives]
    perm: hg.hgeditgrouplive
  hgeditcommands:
    description: add/remove hunting ground commands. Playervariable in Command %player%. Commands without /
    usage: /hgeditcommands <huntingroundname> <win/lose/equip> [command] [remove]
    perm: hg.hgeditcommands
  hgcreate:
    description: create a new hunting ground
    usage: /hgcreate <huntingroundname> <world>
    perm: hg.hgcreate
  hgowninv:
    description: set player own inventory for huntingground
    usage: /hgowninv <huntingroundname> <true/false>
    perm: hg.hgowninv
  hgsetmsp:
    description: add/remove Spawnpoint for Mobs
    usage: /hgsetmsp <huntingroundname> <x> <y> <z> [remove]
    perm: hg.hgsetmsp
  hgsetpsp:
    description: add/remove Spawnpoint for Player
    usage: /hgsetpsp <huntingroundname> <x> <y> <z> [remove]
    perm: hg.hgsetpsp
  hgsetwave:
    description: add/remove wave for Mobs
    usage: /hgsetwave <huntingroundname> <starttimer> <autostart> [remove]
    perm: hg.hgsetwave
  hgsetwavemo:
    description: add/remove Mobs for wave
    usage: /hgsetwavemo <huntingroundname> <waveid> <spawnpointname> <mobname> <amout> [remove]
    perm: hg.hgsetwavemo
  hgcreateg:
    description: add group for hunting ground
    usage: /hgcreateg <huntingroundname> <size>
    perm: hg.hgcreateg
  hgsave:
    description: save hunting ground
    usage: /hgsave <huntingroundname>
    perm: hg.hgsave
  hgmode:
    description: change the hunting ground mode (live/build)
    usage: /hgmode <huntingroundname>
    perm: hg.hgmode
  hgstartwave:
    description: start wave
    usage: /hgstartwave <huntingroundname>
    perm: hg.hgstartwave
  hgstart:
    description: start hg
    usage: /hgstart <huntingroundname>
    perm: hg.hgstart
  hgjoin:
    description: join hg
    usage: /hgjoin <huntingroundname>
    perm: hg.hgjoin
  hgleave:
    description: leave hg
    usage: /hgleave <huntingroundname>
    perm: hg.hgleave
  hgplready:
    description: set player ready for hg
    usage: /hgplready <huntingroundname>
    perm: hg.hgplready
  hgchangerespawn:
    description: change the player respawnpoint in the hunting ground on runtime (only over console command)
    usage: /hgplready <huntingroundname> <playerspawnpointid>
    perm: hg.hgchangerespawn