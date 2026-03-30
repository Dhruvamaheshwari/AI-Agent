<!-- @format -->

# Interactive AI Agent with Tool Calling (Gemini)

### Screenshots

![AI Agent Working](image/img4.png)
![AI Agent Chat](image/img2.png)
![AI Agent Example](image/img1.png)

This project is a command-line-based AI agent powered by the **Google Gemini SDK** (`@google/genai`). The agent leverages **function calling (tools)** to interact with predefined JavaScript functions, allowing the LLM to perform dynamic computations and fetch real-time data instead of just generating text.

## Features

- **Interactive CLI:** Chat with the agent directly from your terminal.
- **Dynamic Tool Calling:** The Gemini model automatically decides which function to use and what arguments to pass based on your natural language prompt.
- **Available Tools:**
  - **`sum`**: Adds two numbers together.
  - **`prime`**: Determines whether a given number is a prime number.
  - **`crypto`**: Fetches the real-time USD price of a specified cryptocurrency (e.g., Bitcoin, Solana, Ethereum) using the [CoinGecko API](https://www.coingecko.com/en/api).

## Prerequisites

- [Node.js](https://nodejs.org/) (Version 18 or higher recommended)
- A **Google Gemini API Key**. You can get one from Google AI Studio.

## Installation

1. **Clone or setup the repository**
   Navigate to the project folder in your terminal:

   ```bash
   cd "AI Agent"
   ```

2. **Install dependencies**
   Install the required NPM packages (Google GenAI, dotenv, readline-sync):

   ```bash
   npm install
   ```

3. **Configure Environment Variables**
   Create a `.env` file in the root directory of your project:
   ```bash
   touch .env
   ```
   Add your Gemini API key to the `.env` file:
   ```env
   GEMINI_API_KEY=your_actual_api_key_here
   ```

## Usage

Run the agent in your terminal:

```bash
node index.js
```

### Example Prompts to Try:

- _"What is the sum of 234 and 567?"_
- _"Can you tell me if 997 is a prime number?"_
- _"What is the current price of solana?"_
- _"Are 13 and 17 prime numbers? And what is their sum?"_

## Troubleshooting

### `Could not load the default credentials` or `NO_ADC_FOUND` error

If you receive an authentication or ADC (Application Default Credentials) error, make sure your `.env` file correctly defines `GEMINI_API_KEY` and that `require('dotenv').config()` is called at the top of your `index.js` file. The Gemini SDK automatically looks for the `GEMINI_API_KEY` environment variable.

## File Structure

- `index.js` - The main application logic containing the agent loop and tool definitions.
- `package.json` - Project metadata and dependencies.
- `.env` - Environment variables (not checked into source control).
