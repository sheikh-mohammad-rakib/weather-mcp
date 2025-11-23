# Copilot Instructions for weather

## Project Overview
This is a Python-based weather information service using the FastMCP agent framework. It exposes tools for weather alerts and forecasts via the National Weather Service (NWS) API.

## Key Files & Structure
- `weather.py`: Main agent logic. Defines tools for alerts and forecasts, handles API requests, and formats responses.
- `main.py`: Simple entry point for local testing (prints a message).
- `pyproject.toml`: Project metadata and dependencies (`httpx`, `mcp[cli]`).
- `README.md`: Currently empty.

## Major Components & Data Flow
- **Agent Server**: Initialized via `FastMCP('weather')` in `weather.py`. The agent exposes tools using the `@mcp.tool()` decorator.
- **Tools**:
  - `get_alerts(state: str)`: Returns formatted weather alerts for a US state (2-letter code).
  - `get_forecast(latitude: float, longitude: float)`: Returns a formatted forecast for a location (next 5 periods).
- **API Integration**: All weather data is fetched from the NWS API (`https://api.weather.gov`). Requests use `httpx.AsyncClient` with custom headers.
- **Error Handling**: API failures return user-friendly error messages ("Unable to fetch..." or "No active alerts...").

## Developer Workflows
- **Run Agent**: The agent server is started via `mcp.run(transport='stdio')` in `weather.py` (not `main.py`).
- **Dependencies**: Install with `pip install -e .` (editable mode recommended for local dev).
- **Python Version**: Requires Python 3.12+.
- **Testing**: No explicit test files or framework detected. Add tests in new files if needed.

## Project-Specific Patterns
- All agent tools use async functions and return formatted strings for easy consumption.
- API endpoints and headers are constants at the top of `weather.py`.
- Only the next 5 forecast periods are shown for brevity.
- All external requests are wrapped in error handling; failures return `None` and user-facing error messages.

## Integration Points
- **External**: National Weather Service API (NWS)
- **Internal**: FastMCP agent framework (`mcp.server.fastmcp`)

## Example Usage
```python
# Get alerts for California
await get_alerts("CA")

# Get forecast for New York City
await get_forecast(40.7128, -74.0060)
```

## Conventions
- Use async/await for all network operations.
- Format user-facing output with clear section headers and separators (`---`).
- Add new tools using the `@mcp.tool()` decorator in `weather.py`.

## References
- See `weather.py` for all agent logic and patterns.
- See `pyproject.toml` for dependencies and Python version.
