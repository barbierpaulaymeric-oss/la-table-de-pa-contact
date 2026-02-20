# La Table de Pa - Contact

## Setup

### API Key Configuration

This project uses the Anthropic API. To configure your API key:

1. Copy the example environment file:
   ```bash
   cp .env.example .env
   ```

2. Edit `.env` and set your Anthropic API key:
   ```
   ANTHROPIC_API_KEY=your-actual-key-here
   ```

3. Get your API key from: https://console.anthropic.com/settings/keys

**Important:** Never commit your `.env` file. It is listed in `.gitignore` to prevent accidental exposure.

### Environment Variable

You can also set the key directly in your shell session:

```bash
export ANTHROPIC_API_KEY="your-key-here"
```
