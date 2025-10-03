# A Simple MCP Weather Server written in Python

<!-- mcp-name: io.github.Phionx/weather-mcp -->

An MCP server that provides weather data from the National Weather Service API, including forecasts and alerts for US locations.

## Features

- Get weather alerts for US states
- Get detailed weather forecasts for any US location
- Uses the free National Weather Service API (no API key required)

## Installation

```bash
pip install weather
```

## Usage

This server provides two tools:

### get_alerts(state: str)
Get weather alerts for a US state using a two-letter state code (e.g., "CA", "NY").

### get_forecast(latitude: float, longitude: float)
Get weather forecast for a specific location using latitude and longitude coordinates.

## See the [Quickstart](https://modelcontextprotocol.io/quickstart) tutorial for more information.