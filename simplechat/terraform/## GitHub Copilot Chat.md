## GitHub Copilot Chat

- Extension: 0.77.0 (prod)
- VS Code: 1.149.0 (fd90a6deb021003d28f232fd2199a70348aa3d28)
- OS: linux 6.8.0-1070-azure x64
- Remote Name: codespaces
- Extension Kind: Workspace
- GitHub Account: yonetaro

## Network

User Settings:
```json
  "http.systemCertificatesNode": true,
  "telemetry.telemetryLevel": "all",
  "github.copilot.advanced.debug.useElectronFetcher": true,
  "github.copilot.advanced.debug.useNodeFetcher": false,
  "github.copilot.advanced.debug.useNodeFetchFetcher": true
```

Connecting to https://api.github.com:
- DNS ipv4 Lookup: 20.205.243.168 (2 ms)
- DNS ipv6 Lookup: Error (11 ms): getaddrinfo ENOTFOUND api.github.com
- Proxy URL: None (78 ms)
- Electron fetch: Unavailable
- Node.js https: HTTP 200 (146 ms)
- Node.js fetch (configured): HTTP 200 (89 ms)

Connecting to https://api.individual.githubcopilot.com/_ping:
- DNS ipv4 Lookup: 140.82.114.21 (3 ms)
- DNS ipv6 Lookup: Error (3 ms): getaddrinfo ENOTFOUND api.individual.githubcopilot.com
- Proxy URL: None (85 ms)
- Electron fetch: Unavailable
- Node.js https: HTTP 200 (915 ms)
- Node.js fetch (configured): HTTP 200 (877 ms)

Connecting to https://proxy.individual.githubcopilot.com/_ping:
- DNS ipv4 Lookup: 52.175.140.176 (5 ms)
- DNS ipv6 Lookup: Error (5 ms): getaddrinfo ENOTFOUND proxy.individual.githubcopilot.com
- Proxy URL: None (80 ms)
- Electron fetch: Unavailable
- Node.js https: HTTP 200 (350 ms)
- Node.js fetch (configured): HTTP 200 (335 ms)

Connecting to https://mobile.events.data.microsoft.com/OneCollector/1.0?cors=true&content-type=application/x-json-stream (Node.js fetch): HTTP 200 (349 ms)
Connecting to https://telemetry.individual.githubcopilot.com/telemetry (Node.js https): HTTP 200 (903 ms)
Connecting to https://default.exp-tas.com/vscode/ab (Node.js fetch): HTTP 200 (198 ms)

Number of system certificates: 438

## Notes

- Active fetcher: Node.js fetch.
- For corporate networks also see: [Troubleshooting firewall settings for GitHub Copilot](https://docs.github.com/en/copilot/troubleshooting-github-copilot/troubleshooting-firewall-settings-for-github-copilot).