## Endpoints

|Method|URL|Purpose|Details|
|-|-|-|-|
| POST | `/builder/api/v0.1/build/coiled-coil` | Submits a build job for a single coiled coil. | [Link](#builderapiv01buildcoiled-coil-endpoint)|
| POST | `/builder/api/v0.1/build/collagen` | Submits a build job for a single collagen triple helix. | [Link](#builderapiv01buildcollagen-endpoint)|

---

## `/builder/api/v0.1/build/coiled-coil` Endpoint

### Body

The body of the request should be JSON and expects a single field, `Parameters`, that which contains a list of objects containing the parameters for **each helix**. Therefore if you have 3 `Parameter` objects, that equates to a 3-helix coiled coil, 4 would be 4 helix _etc_.

```json
{
  "Parameters": [
    {
      "Radius": 6.3,
      "Pitch": 194,
      "Interface Angle": 20,
      "Sequence": "EIAAIKQEIAAIKKEIAAIKWEIAAIKQ",
      "Register": "g",
      "Super-Helical Rotation": 0,
      "Orientation": false,
      "Z-Shift": 0,
      "Linked SHR": true
    },
    {
      "Radius": 6.3,
      "Pitch": 194,
      "Interface Angle": 20,
      "Sequence": "EIAAIKQEIAAIKKEIAAIKWEIAAIKQ",
      "Register": "g",
      "Super-Helical Rotation": 0,
      "Orientation": false,
      "Z-Shift": 0,
      "Linked SHR": true
    },
    {
      "Radius": 6.3,
      "Pitch": 194,
      "Interface Angle": 20,
      "Sequence": "EIAAIKQEIAAIKKEIAAIKWEIAAIKQ",
      "Register": "g",
      "Super-Helical Rotation": 0,
      "Orientation": false,
      "Z-Shift": 0,
      "Linked SHR": true
    }
  ]
}
```

### `curl` Examples

A trimeric coiled coil.

```bash
curl --location --request POST "http://coiledcoils.chm.bris.ac.uk/ccbuilder2/builder/api/v0.1/build/coiled-coil" \
         --header "Content-Type: application/json" \
         --data '{
         "Parameters": [
           {
             "Radius": 6.3,
             "Pitch": 194,
             "Interface Angle": 20,
             "Sequence": "EIAAIKQEIAAIKKEIAAIKWEIAAIKQ",
             "Register": "g",
             "Super-Helical Rotation": 0,
             "Orientation": false,
             "Z-Shift": 0,
             "Linked SHR": true
           },
           {
             "Radius": 6.3,
             "Pitch": 194,
             "Interface Angle": 20,
             "Sequence": "EIAAIKQEIAAIKKEIAAIKWEIAAIKQ",
             "Register": "g",
             "Super-Helical Rotation": 0,
             "Orientation": false,
             "Z-Shift": 0,
             "Linked SHR": true
           },
           {
             "Radius": 6.3,
             "Pitch": 194,
             "Interface Angle": 20,
             "Sequence": "EIAAIKQEIAAIKKEIAAIKWEIAAIKQ",
             "Register": "g",
             "Super-Helical Rotation": 0,
             "Orientation": false,
             "Z-Shift": 0,
             "Linked SHR": true
           }
         ]
       }'

```

A dimeric coiled coil.
```
curl --location --request POST "http://coiledcoils.chm.bris.ac.uk/ccbuilder2/builder/api/v0.1/build/coiled-coil" \
         --header "Content-Type: application/json" \
         --data '{
         "Parameters": [
           {
             "Radius": 5.1,
             "Pitch": 226,
             "Interface Angle": 24,
             "Sequence": "EIAALKQEIAALKKENAALKWEIAALKQ",
             "Register": "g",
             "Super-Helical Rotation": 0,
             "Orientation": false,
             "Z-Shift": 0,
             "Linked SHR": true
           },
           {
             "Radius": 5.1,
             "Pitch": 226,
             "Interface Angle": 24,
             "Sequence": "EIAALKQEIAALKKENAALKWEIAALKQ",
             "Register": "g",
             "Super-Helical Rotation": 0,
             "Orientation": false,
             "Z-Shift": 0,
             "Linked SHR": true
           }
         ]
       }'

```
## `/builder/api/v0.1/build/collagen` Endpoint

### Body

The body of the request should be JSON and expects a single field, `Parameters`, that which should contain a list of 3 `Parameter` objects containing the parameters for **each helix**. Unlike the web app, the API is not restricted to building models with more or less than 3 helices, but this will create non-sense models! The character "O" can be used in the sequence of collagen models, and represents hydroxyproline.

```json
{
  "Parameters": [
    {
      "Radius": 3.34,
      "Pitch": 59.4,
      "Interface Angle": 20.2,
      "Sequence": "GPPGPPGPPGPPGPPGPPGPPGPPGPP",
      "Register": "a",
      "Super-Helical Rotation": 0,
      "Orientation": false,
      "Z-Shift": 0,
      "Linked SHR": true
    },
    {
      "Radius": 3.34,
      "Pitch": 59.4,
      "Interface Angle": 20.2,
      "Sequence": "GPPGPPGPPGPPGPPGPPGPPGPPGPP",
      "Register": "a",
      "Super-Helical Rotation": 0,
      "Orientation": false,
      "Z-Shift": 0,
      "Linked SHR": true
    },
    {
      "Radius": 3.34,
      "Pitch": 59.4,
      "Interface Angle": 20.2,
      "Sequence": "GPPGPPGPPGPPGPPGPPGPPGPPGPP",
      "Register": "a",
      "Super-Helical Rotation": 0,
      "Orientation": false,
      "Z-Shift": 0,
      "Linked SHR": true
    }
  ]
}
```
