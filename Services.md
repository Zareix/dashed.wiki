# Introduction
Services are small indicators displayed in dashboard app card.

# Available services

## Portainer

```json
{
   "name": "Portainer",
   "url": "https://portainer.example.com/#!/1/docker/dashboard",
   "endpoint": "https://portainer.example.com", # Optional
   "type": "portainer",
   "apiKey": "---", # Your Portainer api key 
   "endpoints": [
      "raspberrypi"
   ]
}
```
To generate an API key check doc [here](https://docs.portainer.io/v/ce-2.11/api/access)

## Servarr : Radarr, Sonarr & Prowlarr
```json
{
   "name": "Radarr",
   "url": "https://radarr.example.com",
   "type": "radarr", # Or "sonarr" / "prowlarr"
   "apiKey": "---"
}
```
To get an API key go to : Settings > General > Security

## Pi-Hole
```json
{
   "name": "PiHole",
   "url": "https://pihole.example.com/admin",
   "type": "pi-hole", # Or "pihole"
   "apiKey": "---"
}
```
To get an API Key go to Settings > API / Web interface > Show API token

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

