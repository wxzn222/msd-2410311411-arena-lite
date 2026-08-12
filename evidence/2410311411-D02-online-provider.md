# D02 Online Provider Verification

Student ID: 2410311411

## Provider Status

- Provider: OpenCode Go (`opencode-go`)
- Client: Hermes CLI in Ubuntu-24.04 WSL2
- Default online model: `qwen3.5-plus`
- Base URL: the OpenCode Go default endpoint shown by Hermes; no private endpoint was used.
- API Key: entered interactively by the student and not recorded in this file, Git, screenshots, or chat.

## Minimal Call

- Prompt: `只回答：MSD API OK`
- Response: `MSD API OK`
- Result: online Provider call succeeded.
- Screenshot: `evidence/screenshots/2410311411-D02-provider-connected.png`

## Security Notes

- No API Key characters, account details, balance, payment information, or private endpoint are included in the evidence.
- The earlier DeepSeek model attempt returned HTTP 403 because its latest version required explicit China-hosted opt-in; it was not used for the successful verification.
- Hermes reported an auxiliary title-generation `AssertionError`; the main model call still returned the required verification string.
