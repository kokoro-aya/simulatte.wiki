> The following 4 test cases have been updated to be conform to version 3.3. Several of them make use of new features such as `gamingCondition` and `userCollision`.

```json
{
   "type": "default",
   "code": "val a = Player()\nval b = Player()\nval c = Specialist()\nfor (i in 1 .. 3) {\n    a.moveForward()\n    b.moveForward()\n    c.moveForward()\n}",
   "grid": [
     [{"block": "OPEN", "level": 1, "biome": "PLAINS"},{"block": "OPEN", "level": 1, "biome": "PLAINS"},{"block": "OPEN", "level": 1, "biome": "PLAINS"}],
     [{"block": "OPEN", "level": 1, "biome": "PLAINS"},{"block": "OPEN", "level": 1, "biome": "PLAINS"},{"block": "OPEN", "level": 1, "biome": "PLAINS"}],
     [{"block": "OPEN", "level": 1, "biome": "PLAINS"},{"block": "OPEN", "level": 1, "biome": "PLAINS"},{"block": "OPEN", "level": 1, "biome": "PLAINS"}],
     [{"block": "OPEN", "level": 1, "biome": "PLAINS"},{"block": "OPEN", "level": 1, "biome": "PLAINS"},{"block": "OPEN", "level": 1, "biome": "PLAINS"}]
   ],
   "gems": [{"x": 2, "y": 3}],
   "beepers": [{"x": 1, "y": 1}],
   "switches": [],
   "platforms": [],
   "portals": [],
   "monsters": [],
   "locks": [],
   "stairs": [],
   "players": [
     {"id": 1, "x": 0, "y": 0, "dir": "DOWN", "role": "PLAYER", "stamina": 90 },
     {"id": 2, "x": 1, "y": 0, "dir": "DOWN", "role": "SPECIALIST", "stamina": 120 },
     {"id": 3, "x": 2, "y": 0, "dir": "DOWN", "role": "PLAYER", "stamina": 100 }
   ],
   "gamingCondition": {
      "endGameAfter": 7
   }
 }
```

```json
{
  "type": "default",
  "code": "val p = Player()\nfor (i in 1 .. 3) {\n    p.moveForward()\n}\n\n",
  "players": [{
    "id": 1, "x": 2, "y": 0, "dir": "DOWN", "role": "PLAYER", "stamina": 1000
  }],
  "portals": [],
  "locks": [],
  "grid": [
    [{"block": "OPEN", "level": 2, "biome": "PLAINS"},
    {"block": "OPEN", "level": 2, "biome": "PLAINS"},
    {"block": "OPEN", "level": 2, "biome": "PLAINS"},
    {"block": "OPEN", "level": 2, "biome": "PLAINS"},
    {"block": "OPEN", "level": 2, "biome": "PLAINS"}
    ],
    [{"block": "OPEN", "level": 1, "biome": "PLAINS"},
    {"block": "OPEN", "level": 1, "biome": "PLAINS"},
    {"block": "STAIR", "level": 2, "biome": "PLAINS"},
    {"block": "OPEN", "level": 1, "biome": "PLAINS"},
    {"block": "OPEN", "level": 1, "biome": "PLAINS"}
    ],
    [{"block": "OPEN", "level": 1, "biome": "PLAINS"},
    {"block": "OPEN", "level": 1, "biome": "PLAINS"},
    {"block": "STAIR", "level": 2, "biome": "PLAINS"},
    {"block": "OPEN", "level": 1, "biome": "PLAINS"},
    {"block": "OPEN", "level": 1, "biome": "PLAINS"}
    ],
    [{"block": "OPEN", "level": 1, "biome": "PLAINS"},
    {"block": "OPEN", "level": 1, "biome": "PLAINS"},
    {"block": "STAIR", "level": 2, "biome": "PLAINS"},
    {"block": "OPEN", "level": 1, "biome": "PLAINS"},
    {"block": "OPEN", "level": 1, "biome": "PLAINS"}
    ]
  ],
  "gems": [{"x": 4, "y": 3}],
  "beepers": [],
  "switches": [],
  "monsters": [],
  "platforms": [],
  "stairs": [{
    "coo": { "x": 2, "y": 1 }, "dir": "LEFT"
  }, {
    "coo": { "x": 2, "y": 2 }, "dir": "RIGHT"
  }, {
    "coo": { "x": 2, "y": 3 }, "dir": "DOWN"
  }]
}
```

```json
{
    "type": "default",
    "code": "val totalGem = 7\nvar collected = 0\nval p = Player()\nfun Player.turnRight() {\n    p.turnLeft()\n    p.turnLeft()\n    p.turnLeft()\n}\n\nwhile (collected < totalGem) {\n    if (p.isOnGem) {\n        print(\"Collected gem!\")\n        p.collectGem()\n        collected += 1\n    }\n    if (p.isOnClosedSwitch) {\n        print(\"Toggled switch!\")\n        p.toggleSwitch()\n    }\n    if (!p.isBlockedRight) {\n        p.turnRight()\n        p.moveForward()\n    } else {\n        if (p.isBlocked) {\n            while (p.isBlocked) {\n                p.turnLeft()\n            }\n        }\n        p.moveForward()\n    }\n}",
    "grid": [
        [{"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "BLOCKED", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "BLOCKED", "level": 1, "biome": "PLAINS"}, 
         {"block": "BLOCKED", "level": 1, "biome": "PLAINS"}, 
         {"block": "BLOCKED", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}],

        [{"block": "BLOCKED", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}],

        [{"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "BLOCKED", "level": 1, "biome": "PLAINS"}, 
         {"block": "BLOCKED", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "BLOCKED", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "BLOCKED", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}],

        [{"block": "BLOCKED", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "BLOCKED", "level": 1, "biome": "PLAINS"}, 
         {"block": "BLOCKED", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "BLOCKED", "level": 1, "biome": "PLAINS"}, 
         {"block": "BLOCKED", "level": 1, "biome": "PLAINS"}],

        [{"block": "BLOCKED", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "BLOCKED", "level": 1, "biome": "PLAINS"}, 
         {"block": "BLOCKED", "level": 1, "biome": "PLAINS"}, 
         {"block": "BLOCKED", "level": 1, "biome": "PLAINS"}, 
         {"block": "BLOCKED", "level": 1, "biome": "PLAINS"}, 
         {"block": "OPEN", "level": 1, "biome": "PLAINS"}, 
         {"block": "BLOCKED", "level": 1, "biome": "PLAINS"}, 
         {"block": "BLOCKED", "level": 1, "biome": "PLAINS"}]
    ],
    "gems": [
        {"x": 0, "y": 2}, {"x": 4, "y": 2}, {"x": 8, "y": 2}, {"x": 2, "y": 3}, {"x": 5, "y": 3}, {"x": 1, "y": 4}, {"x": 6, "y": 4}
    ],
    "beepers": [],
    "switches": [
        {"coo": {"x": 3, "y": 0}, "on": true}, {"coo": {"x": 1, "y": 1}, "on": false}, {"coo": {"x": 3, "y": 1}, "on": false}, {"coo": {"x": 5, "y": 1}, "on": false}, {"coo": {"x": 1, "y": 3}, "on": true}, {"coo": {"x": 6, "y": 3}, "on": false}
    ],
    "platforms": [],
    "monsters": [],
    "portals": [],
    "locks": [],
    "stairs": [],
    "players": [{
        "id": 1, "x": 0, "y": 0, "dir": "RIGHT", "role": "PLAYER", "stamina": 500
    }],
    "gamingCondition": {
        "collectGemsBy": 7, "switchesOnBy": 6
    },
    "userCollision": true
}
```

```json
{
   "type": "default",
   "code": "console.log(\"Hello\", 27, 299, \"World\", '!')",
   "grid": [
     [{"block": "OPEN", "level": 1, "biome": "PLAINS"},{"block": "OPEN", "level": 1, "biome": "PLAINS"},{"block": "OPEN", "level": 1, "biome": "PLAINS"}],
     [{"block": "OPEN", "level": 1, "biome": "PLAINS"},{"block": "OPEN", "level": 1, "biome": "PLAINS"},{"block": "OPEN", "level": 1, "biome": "PLAINS"}],
     [{"block": "OPEN", "level": 1, "biome": "PLAINS"},{"block": "OPEN", "level": 1, "biome": "PLAINS"},{"block": "OPEN", "level": 1, "biome": "PLAINS"}],
     [{"block": "OPEN", "level": 1, "biome": "PLAINS"},{"block": "OPEN", "level": 1, "biome": "PLAINS"},{"block": "OPEN", "level": 1, "biome": "PLAINS"}]
   ],
   "gems": [],
   "beepers": [],
   "switches": [],
   "platforms": [],
   "portals": [],
   "monsters": [{"x": 1, "y": 1}, {"x": 1, "y": 2}],
   "locks": [],
   "stairs": [],
   "players": [
     {"id": 2, "x": 1, "y": 0, "dir": "DOWN", "role": "PLAYER", "stamina": 120 }
   ],
   "gamingCondition": {
        "monstersKilled": 1
    }
 }
```
