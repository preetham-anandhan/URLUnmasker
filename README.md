# URLUnmasker

A domain profiling backend API and Discord bot built with Node.js, Express, and `discord.js`. Given a domain name, the API resolves its IP address via DNS and aggregates WHOIS, IP geolocation/ISP, and Wikidata entity information in parallel.

## Features

- **Express REST API (`server.js`):** Exposes `GET /api/domain/:domain` to look up a domain's IP address (`dns.promises.lookup`) and run parallel enrichment calls to:
  - WhoisXML API (`services/whoisService.js`) for owner/registrant and registrar details
  - IPinfo (`services/ipService.js`) for country, city, ISP, and organization details
  - Wikidata SPARQL (`services/wikidataService.js`) for matching organization/entity records (`wdt:P856`)
- **Discord Bot (`bot.js`):** Listens for messages starting with `!domain <domain>` (`GatewayIntentBits.Guilds`, `GuildMessages`, `MessageContent`) and replies with domain, IP, owner, registrar, location (`city, country`), and ISP.

Note: `bot.js` currently queries the deployed endpoint `https://urlunmasker.onrender.com/api/domain/<domain>`. Update that URL in `bot.js` if you want the bot to call a locally running `server.js` instance.

## Tech Stack

- **Runtime:** Node.js (CommonJS)
- **Backend:** Express 5 (`^5.2.1`), `cors`, `axios`, `dotenv`
- **Discord Integration:** `discord.js` (`^14.26.3`)
- **Deployment Config:** `railway.json` (Nixpacks builder, `node bot.js`)

## Project Structure

```text
URLUnmasker/
├── .gitignore
├── README.md
├── bot.js                        # Discord bot (!domain <domain>)
├── package-lock.json
├── package.json
├── railway.json                  # Railway deployment configuration
├── server.js                     # Express API entry point
├── controllers/
│   └── domainController.js       # Orchestrates DNS + WHOIS/IP/Wikidata lookups
├── routes/
│   └── domainRoutes.js           # Mounts GET /:domain under /api/domain
├── services/
│   ├── ipService.js              # IPinfo lookup
│   ├── whoisService.js           # WhoisXML API lookup
│   └── wikidataService.js        # Wikidata SPARQL lookup
└── utils/
    └── dnsResolver.js            # dns.promises.lookup wrapper
```

## API Endpoint

### `GET /api/domain/:domain`

Example response:

```json
{
  "domain": "example.com",
  "ip": "93.184.216.34",
  "owner": "N/A",
  "registrar": "RESERVED-Internet Assigned Numbers Authority",
  "country": "US",
  "city": "Norwell",
  "isp": "Edgecast Inc.",
  "organization": "Example"
}
```

Returns `400 { "error": "Invalid domain" }` if DNS resolution fails.

## Discord Bot Usage

Send a message in a channel where the bot has read/send permissions and the **Message Content Intent** is enabled:

```text
!domain example.com
```

## Environment Variables

Create a `.env` file in the project root:

| Variable | Used By | Description |
|---|---|---|
| `PORT` | `server.js` | Port for the Express API server |
| `DISCORD_TOKEN` | `bot.js` | Discord bot token |
| `IP_API_KEY` | `services/ipService.js` | IPinfo API token |
| `WHOIS_API_KEY` | `services/whoisService.js` | WhoisXML API key |

## Setup and Run

### 1. Install Dependencies

```bash
npm install
```

### 2. Run the Express API Server

```bash
npm start
```

### 3. Run the Discord Bot

```bash
npm run bot
```
