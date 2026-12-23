# Bringing Secret Santa back next year

The site ran at `ss.wpbakery.com` from November 17 to December 23, 2026. The server was then deleted together with its database, so each year starts with a new server and an empty database.

These steps were written from the 2026 setup after it was taken down. They have not been run from start to finish on a new server, so check each step as you go.

This repo is public. Never commit tokens, passwords, database dumps, addresses or phone numbers.

## When to start

Start in early November. In 2026 the site went up on November 17, and the last gifts arrived in the second half of December.

## What was kept and what is gone

| Item | State after the 2026 takedown |
|------|-------------------------------|
| Code | In `main` |
| Droplet and database | Deleted, no backup |
| DNS record for `ss.wpbakery.com` | Deleted |
| Cloudflare tunnel `ss.wpbakery.com` | Kept, sends traffic to `http://localhost:5000` |
| Cloudflare Access app "Secret Santa Manager" | Kept, protects the site with a login |
| Cloudflare Access app "Secret Santa - Bypass Slack Events" | Kept, lets Slack reach `/api/slack/events` |
| Slack app | Not changed |

If someone has removed one of the kept items since then, create it again as described below.

## 1. Create the droplet

In the WPBakery DigitalOcean account, create a droplet:

- Name: `ss.wpbakery.com`, tag: `secret-santa`
- Size: 1 vCPU, 2 GB RAM (`s-1vcpu-2gb`, $12/month in 2026)
- Image: Ubuntu 24.04 LTS or newer
- Your SSH key

The app only listens on localhost and is reached through the tunnel, so no web ports need to be open.

## 2. Install the software

Run the server commands in this guide as root.

```bash
apt update && apt upgrade -y
apt install -y git postgresql
```

Install Node.js 22 from [NodeSource](https://github.com/nodesource/distributions). Some dependencies need Node 20 or newer, and the version packaged with Ubuntu 24.04 is older than that. The service file below expects Node at `/usr/bin/node`.

## 3. Create the database

Generate a password with `openssl rand -hex 24`. Hex passwords need no escaping in the database URL.

```bash
sudo -u postgres createuser --pwprompt santa
sudo -u postgres createdb --owner=santa secret_santa
```

## 4. Add the settings

Create `/etc/secret-santa.env`:

```env
DATABASE_URL=postgresql://santa:DB_PASSWORD@localhost:5432/secret_santa
SESSION_SECRET=
APP_PASSWORD=
SLACK_BOT_TOKEN=
SLACK_SIGNING_SECRET=
HOST=127.0.0.1
PORT=5000
```

- `SESSION_SECRET`: generate with `openssl rand -hex 32`
- `APP_PASSWORD`: a new password for the dashboard
- `SLACK_BOT_TOKEN`: [Slack app](https://api.slack.com/apps) > **OAuth & Permissions** > **Bot User OAuth Token**
- `SLACK_SIGNING_SECRET`: Slack app > **Basic Information** > **App Credentials**. Without it the app rejects every Slack event, so the bot never answers.

Make it readable by root only:

```bash
chmod 600 /etc/secret-santa.env
```

## 5. Install the app

```bash
adduser --disabled-password --gecos "" santa
install -d -o santa -g santa /opt/secret-santa
sudo -u santa git clone https://github.com/veidenbaums/secret-santa-manager.git /opt/secret-santa
cd /opt/secret-santa
sudo -u santa npm ci
sudo -u santa npm run build
```

Create the database tables:

```bash
set -a; . /etc/secret-santa.env; set +a
sudo --preserve-env=DATABASE_URL -u santa npm run db:push
```

## 6. Run it as a service

Create `/etc/systemd/system/secret-santa.service`:

```ini
[Unit]
Description=Secret Santa Manager
After=network.target postgresql.service
Wants=postgresql.service

[Service]
User=santa
WorkingDirectory=/opt/secret-santa
EnvironmentFile=/etc/secret-santa.env
ExecStart=/usr/bin/node dist/index.cjs
Restart=always
RestartSec=3
NoNewPrivileges=true
ProtectSystem=full
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

Start it and check that it answers:

```bash
systemctl daemon-reload
systemctl enable --now secret-santa
curl http://127.0.0.1:5000/api/health
```

If it doesn't answer, look at `journalctl -u secret-santa -n 50`.

## 7. Connect Cloudflare

Check the Access apps before adding the DNS record, so the site is never open without a login.

1. In Zero Trust, check that both Access apps from the table above still exist:
   - `ss.wpbakery.com` allows only the organizers.
   - `ss.wpbakery.com/api/slack/events` has a Bypass policy. Slack can't log in, and the app checks Slack's signature itself.
2. Open the `ss.wpbakery.com` tunnel in Zero Trust and follow its instructions to install `cloudflared` on the droplet. The tunnel should show as healthy afterwards.
3. Check that the tunnel sends `ss.wpbakery.com` to `http://localhost:5000`.
4. In the `wpbakery.com` DNS zone, add a proxied CNAME record named `ss` that points to `<tunnel ID>.cfargotunnel.com`.
5. Open `https://ss.wpbakery.com` in a private window. You should get the Cloudflare login first, then the app's own password page.

## 8. Reconnect Slack

The site has to be running before this step.

1. In the Slack app, open **Event Subscriptions**. Slack may have turned events off while the site was down, so turn them on again if needed.
2. Set the Request URL to `https://ss.wpbakery.com/api/slack/events` and wait until Slack shows it as verified.
3. Check that `message.im` is listed under bot events.
4. On the dashboard, open **Connect Slack**, check the connection and set the admin contact.

The full list of Slack permissions is in the [README](README.md#step-6-create-a-slack-bot-optional-but-recommended).

## 9. Run the gift exchange

1. Ask who wants to take part. Not everyone joins every year.
2. Use **Import from Slack** and send the invitations. The bot asks each person for their address, phone and delivery notes.
3. Check the participant list for missing people and wrong addresses.
4. Add the exclusions again under **Manage Exclusions**. Last year's were deleted.
5. Check the text under **Message Template**.
6. Click **Run Matching** once the list is final, then **Send Notifications**.
7. Reminders start 7 days after the notifications and repeat daily until the gift is marked as sent. Marking a gift as sent also tells the receiver in Slack that it's on the way.

"Sent" doesn't mean delivered. In 2026 people posted a thank-you in #random when their gift arrived, and comparing those posts with the participant list showed who was still waiting.

## 10. Take it down

1. Check that everyone has received their gift.
2. Check that any code changed on the server is in GitHub.
3. Decide whether to keep a copy of the database. It holds home addresses and phone numbers, so keep it out of this repo and delete it when you no longer need it.
4. Delete the droplet. This also deletes the database.
5. Delete the `ss` DNS record. Keep the tunnel and both Access apps for the next year.
6. Update this file with anything that was different.
