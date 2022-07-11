## Clock

You can choose between 24h or 12h format and choose if you want to display seconds like so :  
```json
{
  ...
  "settings": {
    "clock": {
      "is24h": true, // Or false for 12h format 
      "showSeconds": true
    }
  }
  ...
}
```

## Healthchecks.io
```json
{
  ...
  "modules": {
    "healthCheck": [ # Array or a single string
      "https://healthchecks.io/badge/1.svg",
      "https://healthchecks.io/badge/2.svg",
      "https://healthchecks.io/badge/3.json"
   ]
  },
  ...
}
```
You can either use : 
- SVG badge -> will render the whole badge as an img
- JSON api url -> will render an indicator with number of errors if any, else nothing.