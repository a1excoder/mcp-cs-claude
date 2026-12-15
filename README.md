# mcp-cs-claude
claude mcp for cybersec

- MCPs
    - AbuseIPDB
    - VirusTotal
    - Cloudflare
    - CrowdStrike Falcon


#### MacOS
```bash
# Claude Desktop

# /Users/alex/Library/Application Support/Claude
cd ~"/Library/Application Support/Claude/"

# open file
micro claude_desktop_config.json
```

#### add to file mcpServers

```
"mcpServers": {
    "abuseipdb": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "--env-file",
        "/Users/alex/work/abuseipdb_mcp/.env",
        "node:22-alpine",
        "npx",
        "-y",
        "mcp-remote",
        "https://mcp.abuseipdb.com/",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ]
    },
    "virustotal": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "--env-file",
        "/Users/alex/work/vt_mcp/.env",
        "node:22-alpine",
        "npx",
        "-y",
        "mcp-remote",
        "https://ai.virustotal.com/mcp",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ]
    },
    "falcon-mcp-docker": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "--env-file",
        "/Users/alex/work/falcon_mcp/.env",
        "quay.io/crowdstrike/falcon-mcp:latest"
      ]
    },
    "cloudflare-api": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "--env-file",
        "/Users/alex/work/cf_mcp/.env",
        "node:22-alpine",
        "npx",
        "-y",
        "mcp-remote",
        "https://mcp.cloudflare.com/mcp",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ]
    }
  },

```
