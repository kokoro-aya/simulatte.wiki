- A test case illustrating the feature of portals

```
{
"code": "cst a = Player()\ncst b = Player()\nfunc turnBack(p: Player) {\n p.turnLeft()\n p.turnLeft()\n}\nfunc turnRight(p: Player) {\n turnBack(p)\n p.turnLeft()\n}\nfor _ in 1 ... 5 {\n a.moveForward()\n if a.isOnClosedSwitch {\n a.toggleSwitch()\n }\n}\nturnBack(a)\na.moveForward()\na.turnLeft()\na.moveForward()\na.collectGem()\nturnRight(a)\na.moveForward()\na.turnLeft()\na.moveForward()\na.collectGem()\nturnBack(a)\nfor _ in 1 ... 2 {\n a.moveForward()\n}\na.turnLeft()\na.moveForward()\na.toggleSwitch()\na.moveForward()\na.turnLeft()\nfor _ in 1 ... 2 {\n a.moveForward()\n}\na.collectGem()\nturnBack(a)\na.moveForward()\na.turnLeft()\na.moveForward()\na.collectGem()\n\nfor _ in 1 ... 5 {\n b.moveForward()\n if b.isOnGem {\n b.collectGem()\n }\n}\n\nfunc process() {\n b.turnLeft()\n b.moveForward()\n b.collectGem()\n turnBack(b)\n b.moveForward()\n b.turnLeft()\n}\n\nb.moveForward()\nprocess()\nb.moveForward()\nb.moveForward()\nprocess()\nb.moveForward()\nb.moveForward()\nb.toggleSwitch()\n",
"type": "mountainous",
"players": [{
"id": 1, "x": 0, "y": 0, "dir": "DOWN", "role": "PLAYER", "stamina": 500
 }, {
"id": 2, "x": 9, "y": 0, "dir": "DOWN", "role": "PLAYER", "stamina": 500
 }],
"portals": [{
"coo": { "x": 0, "y": 5 }, "dest": { "x": 4, "y": 5 }, "isActive": true
 },{
"coo": { "x": 4, "y": 5 }, "dest": { "x": 0, "y": 5 }, "isActive": true
 },{
"coo": { "x": 9, "y": 5 }, "dest": { "x": 6, "y": 5 }, "isActive": true
 },{
"coo": { "x": 6, "y": 0 }, "dest": { "x": 9, "y": 5 }, "isActive": true
 }],
"locks": [],
"grid": [
 [ "OPEN", "MOUNTAIN", "MOUNTAIN", "OPEN", "MOUNTAIN", "BLOCKED", "OPEN", "OPEN", "BLOCKED", "OPEN"],
 [ "OPEN", "STONE", "OPEN", "OPEN", "OPEN", "BLOCKED", "OPEN", "OPEN", "BLOCKED", "OPEN"],
 [ "OPEN", "MOUNTAIN", "MOUNTAIN", "BLOCKED", "OPEN", "BLOCKED", "OPEN", "OPEN", "BLOCKED", "OPEN"],
 [ "OPEN", "STONE", "OPEN", "OPEN", "OPEN", "WATER", "OPEN", "OPEN", "BLOCKED", "OPEN"],
 [ "OPEN", "WATER", "BLOCKED", "OPEN", "OPEN", "WATER", "OPEN", "OPEN", "BLOCKED", "OPEN"],
 [ "OPEN", "WATER", "BLOCKED", "BLOCKED", "OPEN", "WATER", "OPEN", "OPEN", "BLOCKED", "OPEN"]
 ],
"layout": [
 [ "NONE", "NONE", "NONE", "GEM", "NONE", "NONE", "PORTAL", "NONE", "NONE", "NONE"],
 [ "CLOSEDSWITCH", "NONE", "GEM", "NONE", "NONE", "NONE", "CLOSEDSWITCH", "GEM", "NONE", "GEM"],
 [ "NONE", "NONE", "NONE", "NONE", "CLOSEDSWITCH", "NONE", "OPENEDSWITCH", "NONE", "NONE", "NONE"],
 [ "CLOSEDSWITCH", "NONE", "GEM", "NONE", "NONE", "NONE", "CLOSEDSWITCH", "GEM", "NONE", "GEM"],
 [ "NONE", "NONE", "NONE", "GEM", "NONE", "NONE", "OPENEDSWITCH", "NONE", "NONE", "NONE"],
 [ "PORTAL", "NONE", "NONE", "NONE", "PORTAL", "NONE", "CLOSEDSWITCH", "NONE", "NONE", "PORTAL"]
 ],
"colors": [],
"levels": []
}
```

---

- A test case illustrating the feature of lock and platforms

```
cst a = Specialist()

func turnRight(p: Specialist): Void {
  for _ in 1 ... 3 {
    p.turnLeft()
  }
}

turnRight(a)
a.turnLockUp()
a.turnLeft()
a.moveForward()
a.takeBeeper()
for _ in 1 ... 3 {
  a.moveForward()
}
a.dropBeeper()
turnRight(a)
for _ in 1 ..< 3 {
  a.turnLockDown()
}
a.turnLeft()
for _ in 1 ... 2 {
  a.moveForward()
}
a.collectGem()

```

```
{
"code": "cst a = Specialist()\n\nfunc turnRight(p: Specialist): Void {\n for _ in 1 ... 3 {\n p.turnLeft()\n }\n}\n\nturnRight(a)\na.turnLockUp()\na.turnLeft()\na.moveForward()\na.takeBeeper()\nfor _ in 1 ... 3 {\n a.moveForward()\n}\na.dropBeeper()\nturnRight(a)\nfor _ in 1 ..< 3 {\n a.turnLockDown()\n}\na.turnLeft()\nfor _ in 1 ... 2 {\n a.moveForward()\n}\na.collectGem()\n",
"type": "mountainous",
"players": [{
"id": 0, "x": 0, "y": 0, "dir": "RIGHT", "role": "SPECIALIST", "stamina": 500
 }],
"portals": [{
"coo": { "x": 3, "y": 0 }, "dest": { "x": 0, "y": 2 }, "isActive": true
 }, {
"coo": { "x": 0, "y": 2 }, "dest": { "x": 3, "y": 0 }, "isActive": true
 }],
"locks": [{
"coo": { "x": 0, "y": 1 }, "controlled": [{
"x": 2, "y": 0 }, { "x": 2, "y": 2
 }]
 }, {
"coo": { "x": 1, "y": 3 }, "controlled": [{
"x": 2, "y": 0 }, { "x": 2, "y": 2
 }]
 }],
"grid": [
 ["OPEN", "OPEN", "OPEN", "OPEN", "MOUNTAIN"],
 ["LOCK", "OPEN", "OPEN", "OPEN", "STONE"],
 ["OPEN", "OPEN", "OPEN", "OPEN", "MOUNTAIN"],
 ["OPEN", "LOCK", "OPEN", "OPEN", "STONE"]
 ],
"layout": [
 ["NONE", "BEEPER", "PLATFORM", "PORTAL", "NONE"],
 ["NONE", "NONE", "NONE", "NONE", "NONE"],
 ["PORTAL", "NONE", "PLATFORM", "GEM", "NONE"],
 ["NONE", "NONE", "NONE", "NONE", "NONE"]
 ],
"colors": [],
"levels": [
 [2,2,1,2,2],
 [2,2,2,2,2],
 [2,2,3,2,2],
 [2,2,2,2,2]
 ]
}
```

---

- A test case which implements the *right-hand algorithm* that could find an exit for a random maze

```
cst totalGem = 7
var collected = 0

func turnRight() {
    turnLeft()
    turnLeft()
    turnLeft()
}

while collected < totalGem {
    if isOnGem {
        print("Collected gem!")
        collectGem()
        collected += 1
    }
    if isOnClosedSwitch {
        print("Toggled switch!")
        toggleSwitch()
    }
    if !isBlockedRight {
        turnRight()
        moveForward()
    } else {
        if isBlocked {
            while isBlocked {
                turnLeft()
            }
        }
        moveForward()
    }
}
```

```
{
"type": "mountainous",
"code": "cst totalGem = 7\nvar collected = 0\n\nfunc turnRight() {\n turnLeft()\n turnLeft()\n turnLeft()\n}\n\nwhile collected < totalGem {\n if isOnGem {\n print(\"Collected gem!\")\n collectGem()\n collected += 1\n }\n if isOnClosedSwitch {\n print(\"Toggled switch!\")\n toggleSwitch()\n }\n if !isBlockedRight {\n turnRight()\n moveForward()\n } else {\n if isBlocked {\n while isBlocked {\n turnLeft()\n }\n }\n moveForward()\n }\n}\n\n",
"players": [{
"id": 1, "x": 0, "y": 0, "dir": "RIGHT", "role": "PLAYER", "stamina": 500
 }],
"portals": [],
"locks": [],
"grid": [
 [ "OPEN", "OPEN", "BLOCKED", "OPEN", "OPEN", "BLOCKED", "BLOCKED", "BLOCKED", "OPEN" ],
 [ "BLOCKED", "OPEN", "OPEN", "OPEN", "OPEN", "OPEN", "OPEN", "OPEN", "OPEN" ],
 [ "OPEN", "OPEN", "BLOCKED", "BLOCKED", "OPEN", "BLOCKED", "OPEN", "BLOCKED", "OPEN"],
 [ "BLOCKED", "OPEN", "OPEN", "BLOCKED", "BLOCKED", "OPEN", "OPEN", "BLOCKED", "BLOCKED"],
 [ "BLOCKED", "OPEN", "BLOCKED", "BLOCKED", "BLOCKED", "BLOCKED", "OPEN", "BLOCKED", "BLOCKED"]
 ],
"layout": [
 [ "NONE", "NONE", "NONE", "OPENEDSWITCH", "NONE", "NONE", "NONE", "NONE", "NONE" ],
 [ "NONE", "CLOSEDSWITCH", "NONE", "CLOSEDSWITCH", "NONE", "CLOSEDSWITCH", "NONE", "CLOSEDSWITCH", "NONE" ],
 [ "GEM", "NONE", "NONE", "NONE", "GEM", "NONE", "NONE", "NONE", "GEM"],
 [ "NONE", "OPENEDSWITCH", "GEM", "NONE", "NONE", "GEM", "CLOSEDSWITCH", "NONE", "NONE"],
 [ "NONE", "GEM", "NONE", "NONE", "NONE", "NONE", "GEM", "NONE", "NONE"]
 ],
"colors": [],
"levels": []
}
```