<pre>
general:
  huntinggroundname: hgtest
  world: wurst
  dungeonmode: false
inventory:
  keepplayerinventory: false
group:
  maxplayer: 1
  minplayer: 1
  grouplives: 5
  leavedeath: false
  visitsperhour: 0
commands:
  playerjoin:
    '0': 'start give %player% diamond_axe 1 '
  playerleavewin:
    '0': 'win give %player% iron_shovel 2 '
  playerleavelose:
    '0': 'lose give %player% iron_shovel 2 '
spawnpoints:
  '0':
    coords: -7206,65,1110
  '1':
    coords: -7208,65,1131
playerspawnpoints:
  '0':
    coords: -7180,64,1134
waves:
  '0':
    cooldown: 0.0
    autostart: true
    monster:
      '0':
        name: zombie
        amount: 1
        spawnpoint: 0
      '1':
        name: zombie
        amount: 2
        spawnpoint: 1
  '1':
    cooldown: 5.0
    autostart: true
</pre>
