# Lowe & Co Realty connector

Lowe & Co Realty is a real estate office in Wellington, New Zealand. This connector (an MCP server) lets an AI assistant answer questions from the office's own published information.

The connector runs at the address below. This repository holds this page only; the code is not published here.

```
https://www.loweandco.nz/mcp
```

It uses Streamable HTTP and needs no sign-in or key.

## What it does

- **Homes for sale:** search by suburb, bedrooms, price and sale method, with full details, open homes and closing dates.
- **Suburb reports:** each month's findings for Wellington suburbs, with their period and source.
- **Homes listed across Wellington City** over the last 12 months.
- **Agents:** the office's agents, by suburb or by name.
- **The office:** its address, phone and licence.

It can also pass on three requests. Each one is made only after the person has said yes to being contacted and has given their own details:

- a viewing of a home
- an appraisal of their own home
- joining Lowe Key, the office's free members' list (confirmed by a code texted to the person's mobile)

## Add it

**VS Code (GitHub Copilot):** add this to `.vscode/mcp.json`, or use **MCP: Add Server** and choose HTTP.

```json
{
  "servers": {
    "loweandco": {
      "type": "http",
      "url": "https://www.loweandco.nz/mcp"
    }
  }
}
```

**Claude:** add "Lowe & Co Realty" from the connectors directory: https://claude.ai/directory/connectors/loweandco

**Any other MCP client:** add a remote server with the address above.

## Try asking

- "What 3-bedroom homes are for sale in Khandallah?"
- "What's in the latest suburb report for Island Bay?"
- "Who is Lowe & Co's agent for Ngaio?"

## Limits

- Wellington only.
- Homes offered privately before going on the market are shown in outline only.
- No figures are given for individual homes beyond what the office publishes.

## More

- Guide: https://www.loweandco.nz/ai
- Website: https://www.loweandco.nz
- Privacy: https://www.loweandco.nz/privacy
- Terms: https://www.loweandco.nz/terms
