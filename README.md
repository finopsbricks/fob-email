# fob-email

Read, search, download, file and send email over IMAP and SMTP: a CLI for people and AI agents,
and a Node client library that runs the same code. Works with Gmail, Google Workspace, Yahoo,
iCloud, Fastmail and other IMAP servers that accept an app password. Outlook.com and Microsoft
365 are not supported: they require OAuth sign-in.

Beta. Not affiliated with or endorsed by Google, Yahoo, Apple, Fastmail or Microsoft.

## Install

```bash
npm install -g @finopsbricks/fob-email
fob-email getting-started
```

Requires Node.js 22.13 or later. Connect a mailbox with your provider's IMAP host and an app
password:

```bash
read -rs IMAP_PASS        # paste the app password; keeps it out of your shell history
fob-email config accounts add personal \
  --imap-host imap.gmail.com --imap-user you@gmail.com \
  --imap-pass "$IMAP_PASS" --smtp-host smtp.gmail.com
unset IMAP_PASS
```

Hosts and app-password steps for each provider: [Providers](https://finopsbricks.com/docs/email/providers).

## Example

```bash
fob-email emails search --from billing@vendor.example --since 2026-09-01
fob-email emails download 1423 -o ./invoices
fob-email emails move 1423 --to Invoices/2026
```

From Node:

```js
import { fobEmail } from '@finopsbricks/fob-email';

const mbox = fobEmail('personal'); // an account name, or { imap: {…}, smtp: {…} }
const { data } = await mbox.emails.list({ unseenOnly: true, limit: 20 });
await mbox.close();
```

## Docs

- Guides, beta limits and every command: [finopsbricks.com/docs/email](https://finopsbricks.com/docs/email).
  Every option: `fob-email <resource> <action> --help`. For AI agents:
  [llms.txt](https://finopsbricks.com/llms.txt).
- The client library: [Use the library](https://finopsbricks.com/docs/email/integration/library).
- Credentials and configuration: [Connect a mailbox](https://finopsbricks.com/docs/email/connect).
- Problems: [Troubleshooting](https://finopsbricks.com/docs/email/troubleshooting), or
  [open an issue](https://github.com/finopsbricks/fob-email/issues).
- Develop: [CONTRIBUTING.md](https://github.com/finopsbricks/fob-email/blob/main/CONTRIBUTING.md).
  Changes: [CHANGELOG.md](https://github.com/finopsbricks/fob-email/blob/main/CHANGELOG.md).

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
