# JavaScript Examples

This document provides JavaScript examples for interacting with the CurrentTimeUTC MCP Server using the `fetch` API.

## Browser Environment

These examples work in modern browsers that support the Fetch API and async/await.

## Basic Setup

```javascript
// Base URL for the MCP server
const BASE_URL = "https://a.currenttimeutc.com/mcp";

// Helper function to make GET requests to the MCP server
async function makeGetRequest(endpoint, params = {}) {
  const url = new URL(`${BASE_URL}${endpoint}`);

  // Add query parameters
  Object.keys(params).forEach((key) => {
    if (params[key] !== null && params[key] !== undefined) {
      url.searchParams.append(key, params[key]);
    }
  });

  const options = {
    method: "GET",
    headers: {
      "Content-Type": "application/json",
    },
  };

  try {
    const response = await fetch(url.toString(), options);
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    return await response.json();
  } catch (error) {
    console.error("Request failed:", error);
    throw error;
  }
}
```

## Get Current UTC Time

```javascript
async function getCurrentUtcTime() {
  try {
    const result = await makeGetRequest("/time/utc");
    console.log(`Current UTC time: ${result.utc_time}`);
    console.log(`Unix timestamp: ${result.timestamp}`);
    console.log(`Provider: ${result.provider}`);
    return result;
  } catch (error) {
    console.error("Error getting current time:", error);
    return null;
  }
}

// Example usage
getCurrentUtcTime().then((result) => {
  if (result) {
    console.log("Success:", result);
  }
});
```

## Convert Time to Timezone

```javascript
async function convertToTimezone(fromTimezone, toTimezone, time) {
  try {
    const params = {
      from_tz: fromTimezone,
      to_tz: toTimezone,
      time: time,
    };
    const result = await makeGetRequest("/time/convert", params);
    console.log(`Original time: ${result.original_time}`);
    console.log(`Converted time: ${result.converted_time}`);
    console.log(`From ${result.from_timezone} to ${result.to_timezone}`);
    console.log(
      `UTC offsets: ${result.utc_offset_from} → ${result.utc_offset_to}`
    );
    return result;
  } catch (error) {
    console.error("Error converting timezone:", error);
    return null;
  }
}

// Example usage
convertToTimezone("America/New_York", "Europe/London", "2024-01-15:14:30:00");
```

## List Available Timezones

```javascript
async function getAvailableTimezones() {
  try {
    const result = await makeGetRequest("/time/zones");
    console.log(`Total timezones: ${result.count}`);
    console.log(`Provider: ${result.provider}`);
    console.log(`Description: ${result.description}`);
    console.log("Sample timezones:", result.timezones.slice(0, 10));
    return result;
  } catch (error) {
    console.error("Error getting timezones:", error);
    return null;
  }
}

// Example usage
getAvailableTimezones();
```

## Complete Example Script

```javascript
// Complete example script for CurrentTimeUTC MCP Server
class CurrentTimeUTCClient {
  constructor(baseUrl = "https://a.currenttimeutc.com/mcp") {
    this.baseUrl = baseUrl;
  }

  async makeGetRequest(endpoint, params = {}) {
    const url = new URL(`${this.baseUrl}${endpoint}`);

    // Add query parameters
    Object.keys(params).forEach((key) => {
      if (params[key] !== null && params[key] !== undefined) {
        url.searchParams.append(key, params[key]);
      }
    });

    const options = {
      method: "GET",
      headers: {
        "Content-Type": "application/json",
      },
    };

    const response = await fetch(url.toString(), options);
    if (!response.ok) {
      const errorData = await response.json().catch(() => ({}));
      throw new Error(
        `HTTP ${response.status}: ${errorData.error || response.statusText}`
      );
    }
    return await response.json();
  }

  async getCurrentUtcTime() {
    return await this.makeGetRequest("/time/utc");
  }

  async convertToTimezone(fromTimezone, toTimezone, time) {
    return await this.makeGetRequest("/time/convert", {
      from_tz: fromTimezone,
      to_tz: toTimezone,
      time: time,
    });
  }

  async getAvailableTimezones() {
    return await this.makeGetRequest("/time/zones");
  }
}

// Example usage
async function main() {
  console.log("CurrentTimeUTC MCP Server - JavaScript Examples");
  console.log("=".repeat(50));

  const client = new CurrentTimeUTCClient();

  try {
    // 1. Get current UTC time
    console.log("\n1. Getting current UTC time...");
    const currentTime = await client.getCurrentUtcTime();
    console.log(`   Current UTC: ${currentTime.utc_time}`);
    console.log(`   Unix timestamp: ${currentTime.timestamp}`);
    console.log(`   Provider: ${currentTime.provider}`);

    // 2. Convert between timezones
    console.log("\n2. Converting between timezones...");
    const testTime = "2024-01-15:14:30:00";
    const conversions = [
      { from: "America/New_York", to: "Europe/London" },
      { from: "Europe/London", to: "Asia/Tokyo" },
      { from: "Asia/Tokyo", to: "America/Los_Angeles" },
    ];

    for (const conversion of conversions) {
      try {
        const result = await client.convertToTimezone(
          conversion.from,
          conversion.to,
          testTime
        );
        console.log(
          `   ${conversion.from} → ${conversion.to}: ${result.converted_time}`
        );
        console.log(
          `   UTC offsets: ${result.utc_offset_from} → ${result.utc_offset_to}`
        );
      } catch (error) {
        console.log(
          `   ${conversion.from} → ${conversion.to}: Error - ${error.message}`
        );
      }
    }

    // 3. Get available timezones
    console.log("\n3. Getting available timezones...");
    const timezones = await client.getAvailableTimezones();
    console.log(`   Total timezones: ${timezones.count}`);
    console.log(
      `   Sample timezones: ${timezones.timezones.slice(0, 5).join(", ")}...`
    );
  } catch (error) {
    console.error("Error in main:", error);
  }
}

// Run the example
main();
```

## Node.js Environment

For Node.js environments, you'll need to install a fetch polyfill or use a library like `node-fetch`:

```bash
npm install node-fetch
```

```javascript
// For Node.js with node-fetch
const fetch = require("node-fetch");

// Then use the same code as above
```

## Error Handling

```javascript
async function safeConvertTimezone(fromTimezone, toTimezone, time) {
  try {
    const result = await makeGetRequest("/time/convert", {
      from_tz: fromTimezone,
      to_tz: toTimezone,
      time: time,
    });
    return result;
  } catch (error) {
    if (error.message.includes("HTTP 400")) {
      console.error("Bad Request: Invalid timezone or time format");
    } else if (error.message.includes("HTTP 500")) {
      console.error("Server Error: Internal server error");
    } else {
      console.error("Request Error:", error.message);
    }
    return null;
  }
}

// Example with error handling
safeConvertTimezone(
  "America/New_York",
  "Invalid/Timezone",
  "2024-01-15:14:30:00"
).then((result) => {
  if (result) {
    console.log(`Conversion successful: ${result.converted_time}`);
  }
});
```

## HTML Example

Here's a complete HTML page that demonstrates the MCP server:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>CurrentTimeUTC MCP Server Demo</title>
    <style>
      body {
        font-family: Arial, sans-serif;
        margin: 20px;
      }
      .container {
        max-width: 800px;
        margin: 0 auto;
      }
      button {
        padding: 10px 20px;
        margin: 5px;
        background: #007bff;
        color: white;
        border: none;
        border-radius: 4px;
        cursor: pointer;
      }
      button:hover {
        background: #0056b3;
      }
      .result {
        background: #f8f9fa;
        padding: 10px;
        margin: 10px 0;
        border-radius: 4px;
      }
      pre {
        background: #e9ecef;
        padding: 10px;
        border-radius: 4px;
        overflow-x: auto;
      }
    </style>
  </head>
  <body>
    <div class="container">
      <h1>CurrentTimeUTC MCP Server Demo</h1>

      <div>
        <button onclick="getCurrentTime()">Get Current UTC Time</button>
        <button onclick="convertTimezone()">Convert Timezone</button>
        <button onclick="getTimezones()">List Timezones</button>
      </div>

      <div id="result" class="result" style="display: none;">
        <h3>Result:</h3>
        <pre id="resultContent"></pre>
      </div>
    </div>

    <script>
      const BASE_URL = "https://a.currenttimeutc.com/mcp";

      async function makeGetRequest(endpoint, params = {}) {
        const url = new URL(`${BASE_URL}${endpoint}`);

        // Add query parameters
        Object.keys(params).forEach((key) => {
          if (params[key] !== null && params[key] !== undefined) {
            url.searchParams.append(key, params[key]);
          }
        });

        const response = await fetch(url.toString(), {
          method: "GET",
          headers: { "Content-Type": "application/json" },
        });

        if (!response.ok) {
          throw new Error(`HTTP ${response.status}: ${response.statusText}`);
        }

        return await response.json();
      }

      function displayResult(data) {
        document.getElementById("result").style.display = "block";
        document.getElementById("resultContent").textContent = JSON.stringify(
          data,
          null,
          2
        );
      }

      async function getCurrentTime() {
        try {
          const result = await makeGetRequest("/time/utc");
          displayResult(result);
        } catch (error) {
          displayResult({ error: error.message });
        }
      }

      async function convertTimezone() {
        try {
          const result = await makeGetRequest("/time/convert", {
            from_tz: "America/New_York",
            to_tz: "Europe/London",
            time: "2024-01-15:14:30:00",
          });
          displayResult(result);
        } catch (error) {
          displayResult({ error: error.message });
        }
      }

      async function getTimezones() {
        try {
          const result = await makeGetRequest("/time/zones");
          displayResult(result);
        } catch (error) {
          displayResult({ error: error.message });
        }
      }
    </script>
  </body>
</html>
```

## Running the Examples

1. **Browser**: Save the HTML example to a file and open it in a web browser
2. **Node.js**: Save the JavaScript code to a `.js` file and run with `node filename.js`
3. **Browser Console**: Copy and paste the JavaScript code into your browser's developer console
