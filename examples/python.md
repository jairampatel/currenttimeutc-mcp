# Python Examples

This document provides Python examples for interacting with the CurrentTimeUTC MCP Server using the `requests` library.

## Installation

First, install the required dependency:

```bash
pip install requests
```

## Basic Setup

```python
import requests
import json
from datetime import datetime
from urllib.parse import urlencode

# Base URL for the MCP server
BASE_URL = "https://a.currenttimeutc.com/mcp"

def make_get_request(endpoint, params=None):
    """Helper function to make GET requests to the MCP server"""
    url = f"{BASE_URL}{endpoint}"
    headers = {"Content-Type": "application/json"}

    if params:
        # Add query parameters to URL
        query_string = urlencode(params)
        url = f"{url}?{query_string}"

    response = requests.get(url, headers=headers)
    response.raise_for_status()  # Raises an exception for bad status codes
    return response.json()
```

## Get Current UTC Time

```python
def get_current_utc_time():
    """Get the current UTC time"""
    try:
        result = make_get_request("/time/utc")
        print(f"Current UTC time: {result['utc_time']}")
        print(f"Unix timestamp: {result['timestamp']}")
        print(f"Provider: {result['provider']}")
        return result
    except requests.exceptions.RequestException as e:
        print(f"Error getting current time: {e}")
        return None

# Example usage
current_time = get_current_utc_time()
```

## Convert Time to Timezone

```python
def convert_to_timezone(from_timezone, to_timezone, time):
    """Convert time from one timezone to another"""
    try:
        params = {
            "from_tz": from_timezone,
            "to_tz": to_timezone,
            "time": time
        }
        result = make_get_request("/time/convert", params)
        print(f"Original time: {result['original_time']}")
        print(f"Converted time: {result['converted_time']}")
        print(f"From {result['from_timezone']} to {result['to_timezone']}")
        print(f"UTC offsets: {result['utc_offset_from']} → {result['utc_offset_to']}")
        return result
    except requests.exceptions.RequestException as e:
        print(f"Error converting timezone: {e}")
        return None

# Example usage
convert_to_timezone("America/New_York", "Europe/London", "2024-01-15:14:30:00")
```

## List Available Timezones

```python
def get_available_timezones():
    """Get list of available timezones"""
    try:
        result = make_get_request("/time/zones")
        print(f"Total timezones: {result['count']}")
        print(f"Provider: {result['provider']}")
        print(f"Description: {result['description']}")
        print("Sample timezones:", result['timezones'][:10])
        return result
    except requests.exceptions.RequestException as e:
        print(f"Error getting timezones: {e}")
        return None

# Example usage
timezones = get_available_timezones()
```

## Complete Example Script

```python
#!/usr/bin/env python3
"""
Complete example script for CurrentTimeUTC MCP Server
"""

import requests
import json
from datetime import datetime
from urllib.parse import urlencode

BASE_URL = "https://a.currenttimeutc.com/mcp"

def make_get_request(endpoint, params=None):
    """Helper function to make GET requests to the MCP server"""
    url = f"{BASE_URL}{endpoint}"
    headers = {"Content-Type": "application/json"}

    if params:
        # Add query parameters to URL
        query_string = urlencode(params)
        url = f"{url}?{query_string}"

    response = requests.get(url, headers=headers)
    response.raise_for_status()
    return response.json()

def main():
    print("CurrentTimeUTC MCP Server - Python Examples")
    print("=" * 50)

    # 1. Get current UTC time
    print("\n1. Getting current UTC time...")
    try:
        current_time = make_get_request("/time/utc")
        print(f"   Current UTC: {current_time['utc_time']}")
        print(f"   Unix timestamp: {current_time['timestamp']}")
        print(f"   Provider: {current_time['provider']}")
    except Exception as e:
        print(f"   Error: {e}")

    # 2. Convert between timezones
    print("\n2. Converting between timezones...")
    test_time = "2024-01-15:14:30:00"
    conversions = [
        {"from": "America/New_York", "to": "Europe/London"},
        {"from": "Europe/London", "to": "Asia/Tokyo"},
        {"from": "Asia/Tokyo", "to": "America/Los_Angeles"}
    ]

    for conversion in conversions:
        try:
            result = make_get_request("/time/convert", {
                "from_tz": conversion["from"],
                "to_tz": conversion["to"],
                "time": test_time
            })
            print(f"   {conversion['from']} → {conversion['to']}: {result['converted_time']}")
            print(f"   UTC offsets: {result['utc_offset_from']} → {result['utc_offset_to']}")
        except Exception as e:
            print(f"   {conversion['from']} → {conversion['to']}: Error - {e}")

    # 3. Get available timezones
    print("\n3. Getting available timezones...")
    try:
        timezones = make_get_request("/time/zones")
        print(f"   Total timezones: {timezones['count']}")
        print(f"   Sample timezones: {', '.join(timezones['timezones'][:5])}...")
    except Exception as e:
        print(f"   Error getting timezones: {e}")

if __name__ == "__main__":
    main()
```

## Error Handling

```python
def safe_convert_timezone(from_timezone, to_timezone, time):
    """Convert timezone with proper error handling"""
    try:
        params = {
            "from_tz": from_timezone,
            "to_tz": to_timezone,
            "time": time
        }
        result = make_get_request("/time/convert", params)
        return result
    except requests.exceptions.HTTPError as e:
        if e.response.status_code == 400:
            error_data = e.response.json()
            print(f"Bad Request: {error_data.get('error', 'Unknown error')}")
        else:
            print(f"HTTP Error: {e}")
        return None
    except requests.exceptions.RequestException as e:
        print(f"Request Error: {e}")
        return None
    except json.JSONDecodeError as e:
        print(f"JSON Decode Error: {e}")
        return None

# Example with error handling
result = safe_convert_timezone("America/New_York", "Invalid/Timezone", "2024-01-15:14:30:00")
if result:
    print(f"Conversion successful: {result['converted_time']}")
```

## Running the Examples

Save any of the above code snippets to a Python file (e.g., `timezone_example.py`) and run:

```bash
python timezone_example.py
```

Make sure you have the `requests` library installed:

```bash
pip install requests
```
