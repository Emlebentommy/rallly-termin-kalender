<div align="center">

<img src="apps/web/public/images/logo-mark.png" width="88" alt="Termine logo">

# Termine

**Find a date together, with a look at your own calendar.**

</div>

Termine (German for "dates" or "appointments") is a fork of [Rallly](https://github.com/lukevella/rallly), the open-source scheduling tool by Luke Vella. You suggest a few dates, share a link, and everyone votes. This fork connects the poll to your personal calendar and lets you change the whole design. The ready-made image is based on Rallly 4.16.1.

![A poll in which the answers were filled in from the participant's calendar](assets/images/fork/poll-with-calendar.webp)

## What does this fork add?

| | Rallly | This fork |
|---|---|---|
| **Calendars** | Google only, switched off by default | Google and any CalDAV calendar |
| **Your calendar in the poll** | – | Shows for each date whether you are free or busy |
| **Filling in answers** | By hand | Suggested from your calendar; you can change every answer |
| **Dates you said yes to** | – | Held as tentative entries in your calendar |
| **After a date is picked** | Invitation by e-mail | Also keeps one confirmed calendar entry and removes the others |
| **Design settings** | Branding needs a license key | Colours, fonts, logos, corners and CSS, no license key needed |
| **Default look** | Rallly purple | Green theme with the PT Sans font |

Everything else works as in Rallly: polls for dates or times, voting without an account, comments, notifications and many languages.

## Calendar connection

Connect a calendar under **Settings → Calendars**:

- **CalDAV:** Nextcloud, iCloud, mailbox.org, Posteo, Fastmail, GMX, WEB.DE and other CalDAV servers
- **Google Calendar**, if the server has Google credentials

![Calendar settings with tentative entries and pre-filled answers](assets/images/fork/calendar-settings.webp)

How it works in a poll:

1. You open the poll while logged in. Each date shows whether you are free.
2. Your answers are filled in as a suggestion. Check them and save.
3. Every date you accepted appears in your calendar as tentative.
4. When the organizer picks a date, that entry becomes confirmed and the others disappear. Later changes and cancellations are carried over too.

**What is stored?** Your events are read when you open a poll and are not saved. The server keeps only references to the entries it created, and your calendar password in encrypted form. Use an app password if your provider offers one.

## Design settings

Admins find them under **Control Panel → Design**, with a live preview for light and dark mode. Start from a template (three green ones and the classic Rallly look) and adjust it.

![Design settings with live preview and templates](assets/images/fork/design-settings.webp)

## Install

You need Docker and an SMTP mail server, because login codes are sent by e-mail. Save this as `docker-compose.yml`:

```yaml
services:
  db:
    image: postgres:18-alpine
    restart: always
    environment:
      POSTGRES_PASSWORD: change-me
      POSTGRES_DB: rallly
    volumes:
      - db-data:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

  app:
    image: ghcr.io/emlebentommy/rallly-termin-kalender:4.16.1-1
    restart: always
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgres://postgres:change-me@db:5432/rallly
      SECRET_PASSWORD: replace-with-a-random-string-of-32-characters
      NEXT_PUBLIC_BASE_URL: http://localhost:3000
      INITIAL_ADMIN_EMAIL: you@example.org
      SUPPORT_EMAIL: you@example.org
      SMTP_HOST: smtp.example.org
      SMTP_PORT: "587"
      SMTP_USER: you@example.org
      SMTP_PWD: your-mail-password
      CALENDARS_ENABLED: "true"

volumes:
  db-data:
```

Replace the placeholders, run `docker compose up -d` and open <http://localhost:3000>. `openssl rand -hex 32` creates a suitable secret. Keep it: without it, stored calendar passwords can no longer be read.

### Settings added by this fork

| Variable | Purpose |
|---|---|
| `CALENDARS_ENABLED=true` | Turns the calendar features on |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google login and Google Calendar (optional) |
| `CALDAV_ALLOW_PRIVATE_URLS=true` | Allows CalDAV servers in a private network. Leave it off unless you need it. |

For Google, enable the Google Calendar API, create an OAuth client for a web application and add these redirect addresses:

- `https://<your-domain>/api/auth/callback/google`
- `https://<your-domain>/api/integrations/callback/google-calendar`

All other settings are described in the [Rallly documentation](https://support.rallly.co/self-hosting/configuration-options).

## Develop

Development works as in Rallly, see [CONTRIBUTING.md](CONTRIBUTING.md). [TERMINE.md](TERMINE.md) (in German) covers local calendar tests, building the image and taking over new Rallly versions.

## License

[GNU Affero General Public License v3.0](LICENSE), like Rallly. If you run a modified version as a service, you must offer its source code to its users.

The PT Sans font is included under the [SIL Open Font License](apps/web/src/fonts/pt-sans/OFL.txt).

## Credits

- **Original project:** [Rallly](https://github.com/lukevella/rallly) by [Luke Vella](https://github.com/lukevella) and its contributors. If you like it, you can [support the project](https://github.com/sponsors/lukevella).
- **This fork:** [Emlebentommy](https://github.com/Emlebentommy), developed with Claude
- **Built with:** [Next.js](https://nextjs.org), [Prisma](https://www.prisma.io), [tRPC](https://trpc.io) and [Tailwind CSS](https://tailwindcss.com)

This fork is independent and not supported by the Rallly team. Please don't report its problems there.
