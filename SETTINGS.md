# SETTINGS Action
The SETTINGS action contains the following information:
- The type of action (SETTINGS)
- The settings json

### Optional keys
- platformer (bool)
- startMode (int)
- startSpeed (int)
- font (int)
- ground (int)
- background (int)
- middleground (int)
- song (json)
  - custom (bool)
  - songID (int)
- options (json)
  - miniMode (bool)
  - twoPlayer (bool)
  - flipGravity (bool)
  - reverseGameplay (bool)
  - dualMode (bool)
  - mirrorMode (bool)
  - rotateGameplay (bool)
  - noTimePenalty (bool)
  - spawnGroup (int)
- legacy (json)
  - allowMultiRotation (bool)
  - allowStaticRotate (bool)
  - fixGravityBug (bool)
  - fixRobotJump (bool)
  - sortGroups (bool)
  - enable22Changes (bool)
  - enablePlayerSqueeze (bool)
  - fixNegativeScale (bool)
  - dynamicLevelHeight (bool)
  - fixRadiusCollision (bool)
  - reverseSync(bool)


#### Example
```json
{
  "action": "SETTINGS",
  "settings": {
    "platformer": false,
    "startMode": 2,
    "startSpeed": 0,
    "song": {
      "custom": true,
      "songID": 1,
    },
    "options": {
      "miniMode": true,
      "dualMode": true,
      "spawnGroup": 1
    }
  }
}
```