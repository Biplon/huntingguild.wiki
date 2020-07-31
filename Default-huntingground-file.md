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
    coords: -156,80,-222
  '1':
    coords: -136,80,-216
playerspawnpoints:
  '0':
    coords: -140,76,-200
waves:
  '0':
    cooldown: 0.0
    autostart: true
    monster:
      '0':
        name: skelett
        amount: 1
        spawnpoint: 0
      '1':
        name: zombie
        amount: 10
        spawnpoint: 1
  '1':
    cooldown: 5.0
    autostart: true
    monster:
      '0':
        name: zombie
        amount: 1
        spawnpoint: 0
</pre>
