# Endpoints
* /api/FahrzeugAbfrage/Buchung/ByDriver/{ausweisnummer}
* /api/FahrzeugAbfrage/CountBetween/{location}
* /api/FahrzeugAbfrage/Overloaded
* /api/FahrzeugAbfrage/CurrentOnLocation/{location}
* /api/FahrzeugAbfrage/Driver/Incomplete

***

# OpenAPI Documentation
```
  "openapi": "3.0.1",
  "info": {
    "title": "Continental Gate Metrics API",
    "version": "v1"
  },
  "paths": {
    "/api/FahrzeugAbfrage/Buchung/ByDriver/{ausweisnummer}": {
      "get": {
        "tags": [
          "FahrzeugAbfrage"
        ],
        "summary": "Get all bookings form drivers id number",
        "parameters": [
          {
            "name": "ausweisnummer",
            "in": "path",
            "description": "id number of driver",
            "required": true,
            "schema": {
              "type": "string"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Success",
            "content": {
              "text/plain": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Buchung"
                  }
                }
              },
              "application/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Buchung"
                  }
                }
              },
              "text/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Buchung"
                  }
                }
              }
            }
          },
          "400": {
            "description": "Bad Request",
            "content": {
              "text/plain": {
                "schema": {
                  "$ref": "#/components/schemas/ProblemDetails"
                }
              },
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/ProblemDetails"
                }
              },
              "text/json": {
                "schema": {
                  "$ref": "#/components/schemas/ProblemDetails"
                }
              }
            }
          }
        }
      }
    },
    "/api/FahrzeugAbfrage/CountBetween/{location}": {
      "get": {
        "tags": [
          "FahrzeugAbfrage"
        ],
        "summary": "Get count of drivers between two timestamps",
        "parameters": [
          {
            "name": "location",
            "in": "path",
            "description": "Location",
            "required": true,
            "schema": {
              "type": "string"
            }
          },
          {
            "name": "start",
            "in": "query",
            "description": "Starttime as ISO-8601 format which is yyyy-MM-dd'T'HH:mm:ssZ or yyyy-MM-dd HH:mm:ss",
            "schema": {
              "type": "string",
              "format": "date-time"
            }
          },
          {
            "name": "end",
            "in": "query",
            "description": "Endtime as ISO-8601 format which is yyyy-MM-dd'T'HH:mm:ssZ or yyyy-MM-dd HH:mm:ss",
            "schema": {
              "type": "string",
              "format": "date-time"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Success",
            "content": {
              "text/plain": {
                "schema": {
                  "type": "integer",
                  "format": "int32"
                }
              },
              "application/json": {
                "schema": {
                  "type": "integer",
                  "format": "int32"
                }
              },
              "text/json": {
                "schema": {
                  "type": "integer",
                  "format": "int32"
                }
              }
            }
          },
          "400": {
            "description": "Bad Request",
            "content": {
              "text/plain": {
                "schema": {
                  "$ref": "#/components/schemas/ProblemDetails"
                }
              },
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/ProblemDetails"
                }
              },
              "text/json": {
                "schema": {
                  "$ref": "#/components/schemas/ProblemDetails"
                }
              }
            }
          }
        }
      }
    },
    "/api/FahrzeugAbfrage/Overloaded": {
      "get": {
        "tags": [
          "FahrzeugAbfrage"
        ],
        "summary": "Get all vehicles where overloaded.",
        "responses": {
          "200": {
            "description": "Success",
            "content": {
              "text/plain": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Fahrzeug"
                  }
                }
              },
              "application/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Fahrzeug"
                  }
                }
              },
              "text/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Fahrzeug"
                  }
                }
              }
            }
          },
          "400": {
            "description": "Bad Request",
            "content": {
              "text/plain": {
                "schema": {
                  "$ref": "#/components/schemas/ProblemDetails"
                }
              },
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/ProblemDetails"
                }
              },
              "text/json": {
                "schema": {
                  "$ref": "#/components/schemas/ProblemDetails"
                }
              }
            }
          }
        }
      }
    },
    "/api/FahrzeugAbfrage/CurrentOnLocation/{location}": {
      "get": {
        "tags": [
          "FahrzeugAbfrage"
        ],
        "summary": "Get all vehicles where current on the location.",
        "parameters": [
          {
            "name": "location",
            "in": "path",
            "description": "Location",
            "required": true,
            "schema": {
              "type": "string"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Success",
            "content": {
              "text/plain": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Fahrzeug"
                  }
                }
              },
              "application/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Fahrzeug"
                  }
                }
              },
              "text/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Fahrzeug"
                  }
                }
              }
            }
          },
          "400": {
            "description": "Bad Request",
            "content": {
              "text/plain": {
                "schema": {
                  "$ref": "#/components/schemas/ProblemDetails"
                }
              },
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/ProblemDetails"
                }
              },
              "text/json": {
                "schema": {
                  "$ref": "#/components/schemas/ProblemDetails"
                }
              }
            }
          }
        }
      }
    },
    "/api/FahrzeugAbfrage/Driver/Incomplete": {
      "get": {
        "tags": [
          "FahrzeugAbfrage"
        ],
        "summary": "Get all drivers with incompleted dataset.",
        "responses": {
          "200": {
            "description": "Success",
            "content": {
              "text/plain": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Fahrer"
                  }
                }
              },
              "application/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Fahrer"
                  }
                }
              },
              "text/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "$ref": "#/components/schemas/Fahrer"
                  }
                }
              }
            }
          },
          "400": {
            "description": "Bad Request",
            "content": {
              "text/plain": {
                "schema": {
                  "$ref": "#/components/schemas/ProblemDetails"
                }
              },
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/ProblemDetails"
                }
              },
              "text/json": {
                "schema": {
                  "$ref": "#/components/schemas/ProblemDetails"
                }
              }
            }
          }
        }
      }
    }
  },
  "components": {
    "schemas": {
      "Buchung": {
        "type": "object",
        "properties": {
          "buchungsId": {
            "type": "integer",
            "format": "int32"
          },
          "uhrzeitIn": {
            "type": "string",
            "format": "date-time"
          },
          "uhrzeitOut": {
            "type": "string",
            "format": "date-time",
            "nullable": true
          },
          "ausweisId": {
            "type": "string",
            "nullable": true
          },
          "fahrgestellnummer": {
            "type": "string",
            "nullable": true
          },
          "standort": {
            "type": "string",
            "nullable": true
          },
          "gewichtIn": {
            "type": "integer",
            "format": "int32"
          },
          "gewichtOut": {
            "type": "integer",
            "format": "int32",
            "nullable": true
          },
          "gefahrgut": {
            "type": "string",
            "nullable": true
          },
          "fahrer": {
            "$ref": "#/components/schemas/Fahrer"
          },
          "fahrzeug": {
            "$ref": "#/components/schemas/Fahrzeug"
          }
        },
        "additionalProperties": false
      },
      "Fahrer": {
        "type": "object",
        "properties": {
          "ausweisId": {
            "maxLength": 50,
            "type": "string",
            "nullable": true
          },
          "vorname": {
            "maxLength": 50,
            "type": "string",
            "nullable": true
          },
          "nachname": {
            "maxLength": 50,
            "type": "string",
            "nullable": true
          },
          "geburtsort": {
            "maxLength": 50,
            "type": "string",
            "nullable": true
          },
          "geburtstag": {
            "type": "string",
            "format": "date-time",
            "nullable": true
          },
          "anrede": {
            "maxLength": 50,
            "type": "string",
            "nullable": true
          },
          "telefon": {
            "maxLength": 50,
            "type": "string",
            "nullable": true
          },
          "firma": {
            "maxLength": 50,
            "type": "string",
            "nullable": true
          }
        },
        "additionalProperties": false
      },
      "Fahrzeug": {
        "type": "object",
        "properties": {
          "fahrgestellnummer": {
            "maxLength": 50,
            "type": "string",
            "nullable": true
          },
          "hersteller": {
            "maxLength": 50,
            "type": "string",
            "nullable": true
          },
          "kennzeichen": {
            "maxLength": 50,
            "type": "string",
            "nullable": true
          },
          "zulGesamtGewicht": {
            "type": "integer",
            "format": "int32"
          }
        },
        "additionalProperties": false
      },
      "ProblemDetails": {
        "type": "object",
        "properties": {
          "type": {
            "type": "string",
            "nullable": true
          },
          "title": {
            "type": "string",
            "nullable": true
          },
          "status": {
            "type": "integer",
            "format": "int32",
            "nullable": true
          },
          "detail": {
            "type": "string",
            "nullable": true
          },
          "instance": {
            "type": "string",
            "nullable": true
          }
        },
        "additionalProperties": { }
      }
    }
  }
}
```


***

# Examples
`
curl -X 'GET' \
  'https://localhost:7194/api/FahrzeugAbfrage/Buchung/ByDriver/ausweis' \
  -H 'accept: text/plain'
`

`
curl -X 'GET' \
  'https://localhost:7194/api/FahrzeugAbfrage/CountBetween/location?start=2023-01-01%2000%3A00%3A00&end=2023-01-10%2023%3A59%3A59' \
  -H 'accept: text/plain'
`