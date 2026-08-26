# mcp-swedish-weather 🇸🇪🌤️

MCP server for Swedish weather data using the **SMHI Open Data API**.

## Tools

- **current_weather** — Current conditions for any Swedish location
- **weather_forecast** — Hourly forecast up to 72 hours ahead

## Features

- 30+ built-in Swedish cities (Stockholm, Malmö, Gothenburg, Kiruna, Åre...)
- Geocoding fallback for any Swedish location
- Coordinate input support (lat,lon)
- SMHI Wsymb2 weather symbol codes mapped to readable descriptions

## Usage

```json
{
  "mcpServers": {
    "swedish-weather": {
      "command": "node",
      "args": ["/path/to/mcp-swedish-weather/src/index.js"]
    }
  }
}
```

## Configuration

| Environment variable | Description |
| --- | --- |
| `DEFAULT_LOCATION` | Fallback location (city name or `lat,lon`) when the `location` argument is omitted. If unset and no location is given, the tools return an error. |

```json
{
  "mcpServers": {
    "swedish-weather": {
      "command": "node",
      "args": ["/path/to/mcp-swedish-weather/src/index.js"],
      "env": { "DEFAULT_LOCATION": "Stockholm" }
    }
  }
}
```

## Data Source

[SMHI Open Data](https://opendata.smhi.se/apidocs/metfcst/index.html) — free, no authentication required. Official Swedish government meteorological data.

## Part of the Nordic MCP Suite

This is one of several Nordic MCP servers. See [mcp-nordic](https://github.com/robobobby/mcp-nordic) for the unified meta-server.

## License

MIT
