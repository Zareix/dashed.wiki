# Introduction
Services are small indicators displayed in dashboard app card.

# Available services

Keep in mind that api endpoint are automatically extract from the "url" property. To set a specific one you can add the following line :
```json
   "endpoint": "https://portainer.example.com",
```

## Portainer

```json
{
   "name": "Portainer",
   "url": "https://portainer.example.com",
   "type": "portainer",
   "apiKey": "---", # Your Portainer api key 
   "endpoints": [
      "raspberrypi"
   ]
}
```
To generate an API key check Portainer doc [here](https://docs.portainer.io/v/ce-2.11/api/access).

## Servarr : Radarr, Sonarr & Prowlarr
```json
{
   "name": "Radarr",
   "url": "https://radarr.example.com",
   "type": "radarr", # Or "sonarr" / "prowlarr"
   "apiKey": "---"
}
```
To generate an API key go to : Settings > General > Security.

## Pi-Hole
```json
{
   "name": "PiHole",
   "url": "https://pihole.example.com/admin",
   "type": "pi-hole", # Or "pihole"
   "apiKey": "---"
}
```
To generate an API Key go to : Settings > API / Web interface > Show API token.

## Healthchecks.io
```json
{
   "name": "My App",
   "url": "https://myapp.example.com",
   "type": "healthcheck",
   "healthCheck": [ # Array or a single string
      "https://healthchecks.io/badge/1.svg",
      "https://healthchecks.io/badge/2.svg",
      "https://healthchecks.io/badge/3.json"
   ]
}
```
You can either use : 
- SVG badge -> will render the whole badge as an img
- JSON api url -> will render an indicator with number of errors if any, else nothing.

## Ping
Ping the app and check if status code is valid.
```json
{
  "name": "My App",
  "url": "https://myapp.example.com",
  "type": "ping",
  "allowedStatusCode": [200, 204], // Optional, defaults to [200]
  "headers": { // Optional headers for the request
    "X-Api-Key": "secret"
  }
}
```