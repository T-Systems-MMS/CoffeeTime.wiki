# Allgemeine Festlegungen
* die API läuft unter `/api`
# Räume auflisten
* Pfad: `GET /rooms`
* Payload:
  ```
  {
    "$id": "https://mms-coffeetime.herokuapp.com/rooms.schema.json",
    "$schema": "http://json-schema.org/draft-07/schema#",
    "description": "room list",
    "type": "array",
    "items": {
      "type": "object",
      "required": ["id", "name", "status", "push", "forecast"],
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
        "icon": {
          "type": "string"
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
        "favorite": {
          "type": "boolean"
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
* Payload: 
  ```
  {
    "$id": "https://mms-coffeetime.herokuapp.com/room.schema.json",
    "$schema": "http://json-schema.org/draft-07/schema#",
    "description": "room detail",
    "type": "object",
    "required": [""],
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
* Payload:
  ```
  {
    "$id": "https://mms-coffeetime.herokuapp.com/room.schema.json",
    "$schema": "http://json-schema.org/draft-07/schema#",
    "description": "room detail",
    "type": "object",
    "required": [""],
    "properties": {
      "name": {
        "type": "string"
      },
      "icon": {
        "type": "string"
      },
      "history": {
        "type": "array",
        "items: {
          "type": "object",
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