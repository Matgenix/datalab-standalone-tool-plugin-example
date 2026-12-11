# API reference

| Route | Purpose |
|---|---|
| `GET /` | Shows how to open Hello standalone from datalab. |
| `GET /healthz` | Reports that the service is running. |
| `GET /datalab-login` and `POST /datalab-login` | Serve the handoff page and submit the launch code to start browser authorization. |
| `GET /datalab-callback` and `POST /datalab-callback` | Serve the handoff page and submit the authorization code for exchange. |

The tool provider exposes
`POST /v0.1/tools/plugins/hello-standalone/exchange` in the datalab API.
The standalone service calls it with its client credentials, authorization
code, and PKCE verifier to receive a tool access token.

See the [standalone tool tutorial](https://docs.datalab-org.io/en/latest/plugin-development/standalone-tool-plugin/)
for the handoff contract.
