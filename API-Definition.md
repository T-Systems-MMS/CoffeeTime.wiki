# Allgemeine Festlegungen
* die API läuft unter `/api`
# Räume auflisten
* Pfad: `GET /rooms`
* Header PUSH_SUBSCRIPTION_AUTH aktiviert Property push, Standard sind Switches disabled
* Response:
  ```
  {
    "$id": "https://mms-coffeetime.herokuapp.com/rooms.schema.json",
    "$schema": "http://json-schema.org/draft-07/schema#",
    "description": "room list",
    "type": "array",
    "items": {
      "type": "object",
      "required": ["id", "name", "status", "forecast"],
      "properties": {
        "id": {
          "type": "string"
        },
        "status": {
          "enum": ["full", "semifull", "free"]
        },
        "name": {
          "type": "string"
        },
        "type": {
          "enum": ["kitchen", "area"],
        },
        "push: {
          "type": "object",
          "required": ["ifFree", "recommendations"]
          "properties: {
            "ifFree": {
              "type": "boolean"
            },
            "recommendations": {
              "type": "boolean"
            } 
          }
        },
        "forecast": {
          "type": "array",
          "items: {
            "type": "object",
            "required": ["timestamp", "occupancy"],
            "properties": {
              "timestamp": {
                "type": "integer"
              },
              "occupancy": {
                "type": "number",
                "maximum": 1.0,
                "minimum": 0.0
              }
            }
          }
        }
      }
    }
  }
# Push-Notifications setzen
* Pfad: `PUT /room/{id}/push`
* Header PUSH_SUBSCRIPTION_AUTH mit Subscription Auth required
* Payload: 
  ```
  {
    "$id": "https://mms-coffeetime.herokuapp.com/room-push.schema.json",
    "$schema": "http://json-schema.org/draft-07/schema#",
    "description": "room detail",
    "type": "object",
    "required": ["type"],
    "properties": {
      "type": {
        "enum": ["ifFree", "recommendations"]
      },
      "value": {
        "type": "boolean"
      }
    }
  }
# Detailanzeige Raum
* Pfad: `GET /room/{id}`
* Response:
  ```
  {
    "$id": "https://mms-coffeetime.herokuapp.com/room.schema.json",
    "$schema": "http://json-schema.org/draft-07/schema#",
    "description": "room detail",
    "type": "object",
    "required": ["name", "history"],
    "properties": {
      "name": {
        "type": "string"
      },
      "type": {
        "enum": ["kitchen", "area"],
      },
      "history": {
        "type": "array",
        "items: {
          "type": "object",
          "required": ["timestamp", "occupancy"]
          "properties": {
            "timestamp": {
              "type": "integer"
            },
            "occupancy": {
              "type": "number",
              "maximum": 1.0,
              "minimum": 0.0
            }
          }
        }
      },
      "averageWaitingTime": {
        "type": "integer",
        "minimum": 0
      },
      "averageOccupancy": {
        "type": "number",
        "maximum": 1.0,
        "minimum": 0.0
      }
    }
  }
# Push subscription anlegen
* Pfad: `POST /push`
* Payload:
  ```
  {
    "$id": "https://mms-coffeetime.herokuapp.com/push-subscription.schema.json",
    "$schema": "http://json-schema.org/draft-07/schema#",
    "description": "create push subscription",
    "type": "object",
    "required": ["endpoint", "auth", "p256dh"],
    "properties": {
      "endpoint": {
        "type": "string"
      },
      "auth": {
        "type": "string"
      },
      "p256dh": {
        "type": "string"
      }
    }
  }
# Push subscription löschen
* Pfad: `DELETE /push`
* Payload:
  ```
  {
    "$id": "https://mms-coffeetime.herokuapp.com/push-subscription-delete.schema.json",
    "$schema": "http://json-schema.org/draft-07/schema#",
    "description": "delete push subscription",
    "type": "object",
    "required": ["auth"],
    "properties": {
      "auth": {
        "type": "string"
      }
    }
  }