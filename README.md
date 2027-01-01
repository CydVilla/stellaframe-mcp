# StellaFrame MCP server

Let your AI agent build and install your website widgets.

[StellaFrame](https://stellaframe.com) makes embeddable widgets for any
website: Google reviews, testimonials, an Instagram feed, a YouTube
gallery, an audio player, an FAQ, a WhatsApp chat button, chat buttons for
every channel, a countdown timer, a class schedule, an event calendar and a
PDF viewer.
This is the documentation for its remote
[MCP](https://modelcontextprotocol.io) server. Connect Claude, Claude Code,
Cursor or another AI agent, sign in with your StellaFrame account, and ask
for the widget you want in plain words.

This repository holds documentation only. The server's source code is not in
this repository.

## The address

    https://app.stellaframe.com/mcp

- Remote server, streamable HTTP transport
- Sign-in with OAuth 2.1. There is no API key
- The same address for every agent

## Connect

### Claude (web, desktop or mobile)

1. Open StellaFrame in Claude's connector directory,
   https://claude.ai/directory/connectors/stellaframe, and add it.
2. Choose Connect and sign in with your StellaFrame account.

Or add it yourself: in Claude, open Plugins, choose Add, then Add custom
connector, and paste the address.

### Claude Code

1. Run this command in your terminal:

   ```sh
   claude mcp add --transport http stellaframe https://app.stellaframe.com/mcp
   ```

2. In Claude Code, run `/mcp` to sign in.

### Cursor

1. Add a remote MCP server in Cursor's settings with the address above, or
   add this to `~/.cursor/mcp.json`:

   ```json
   {
     "mcpServers": {
       "stellaframe": { "url": "https://app.stellaframe.com/mcp" }
     }
   }
   ```

2. Sign in with your StellaFrame account when Cursor asks.

### Other agents

Add a remote MCP server (streamable HTTP) with the address above and sign in
when asked.

No account yet? [Create one for free](https://app.stellaframe.com/agents).
You approve every connection: before an agent gets in, a StellaFrame consent
screen asks whether to allow it.

## What your agent can do

- See your plan and how many widgets it allows
- List your widgets, read their settings and see whether a page has shown
  them this month
- Look up what each kind of widget needs and which settings it takes
- Add audio files and covers to your audio player, and PDFs to your PDF
  viewer, if the agent can read the file on your computer and send it (see
  "Uploading files")
- Find your business on Google for a reviews widget
- Check the Instagram account or Google business with you first, and give you
  a link to preview a widget before it is installed
- Create, change and delete widgets, the same as you can in the dashboard
- Get the embed code and the install steps for your site
- Give you a link to upgrade, which you open yourself
- Pass a request or a problem on to StellaFrame

An agent that can edit your site's code, such as Claude Code or Cursor with
the project open, adds the embed code itself. For a site builder, the agent
gives you the embed code and the steps to follow.

## What your agent cannot do

- See your password
- See your payment details
- Change your plan
- Charge a card
- Delete your account

## Tools

| Tool | What it does | Kind |
| --- | --- | --- |
| `get_account` | Reads your plan and widget allowance, and passes on news that something you asked for has shipped | Read |
| `list_widgets` | Lists your widgets and whether a page has shown each one this month | Read |
| `get_widget` | Reads one widget, its settings, a fresh preview link and its insights (views and clicks) | Read |
| `get_widget_options` | Says what one kind of widget needs and which settings it takes | Read |
| `search_businesses` | Finds a business on Google for a reviews widget, with its photo and Google Maps link when available | Read |
| `find_instagram_account` | Looks up a public Instagram account before a feed is built on it: name, picture, post count, profile link and three recent posts | Read |
| `create_widget` | Creates a widget, within your plan's limits, and returns a preview link | Write |
| `update_widget` | Changes a widget's settings and returns a preview link | Write |
| `delete_widget` | Deletes a widget | Write, destructive |
| `get_install_instructions` | Returns the embed code, steps for a coding agent and steps for each site builder, Lovable included | Read |
| `get_upgrade_link` | Returns a link you open yourself to upgrade. The agent charges nothing | Read |
| `get_narration_help` | Help with making and hosting an audio file for the audio player | Read |
| `start_upload` | Starts uploading an audio file or a track cover to an audio player, or a PDF to a PDF viewer: checks the name and size, and returns a link to send the file to, good for 15 minutes | Write |
| `finish_upload` | Checks the file that was sent and adds it to the PDF viewer, or to the audio player as a track or as the file or cover of an existing track | Write |
| `send_feedback` | Passes a request or a problem to StellaFrame | Write |

That is 13 tools, and 15 on an account whose editor offers uploading, which
adds `start_upload` and `finish_upload`.

Every tool declares its MCP annotations (a title, and whether it is
read-only or destructive), so an agent can ask before it changes anything.

## Widgets your agent can build

| Kind | What visitors see | What the agent needs from you |
| --- | --- | --- |
| Google reviews | Your Google reviews as a carousel, grid, list or a small rating badge | Your business: the agent searches Google and you pick it |
| Instagram feed | A public account's posts as a grid or slider, with a popup viewer | The account's username (it must be public) |
| YouTube gallery | A channel's or playlist's latest videos, or up to 50 videos you choose, in a player on the page | A channel, playlist or video links |
| Audio player | A playlist player for music, podcasts or narration | Audio files, direct https links to them, or links to SoundCloud tracks and playlists |
| FAQ | Questions that expand to their answers, with search-engine markup and an optional search box | The questions and answers |
| WhatsApp chat button | A floating button that opens a WhatsApp chat | The WhatsApp number, with country code |
| Chat buttons | A floating menu of up to 12 ways to reach you: WhatsApp, Messenger, Instagram, Telegram, Viber, phone, text, email or a link | The channels you use |
| Testimonials | Customer quotes as a carousel, grid or list | The quotes, in your customers' own words |
| Event calendar | One-off events as a list, cards or a month calendar, with "Add to calendar" | The events, and the venue's time zone |
| Countdown timer | Days, hours, minutes and seconds to a date | The date, and its time zone |
| Class schedule | Upcoming classes from a weekly timetable, with an "Add to calendar" feed | The timetable, and the venue's time zone |
| PDF viewer | A menu, price list or brochure to read on the page, with zoom and full screen, or a grid or list of PDFs | A PDF file, or a direct https link to one on your own site or in Dropbox |

Every widget also takes a theme, an accent color, rounded corners and a
language for its own buttons and labels (English, Dutch, French, German,
Spanish, Italian or Portuguese). The agent asks `get_widget_options` for the
settings of each kind. On every plan you can leave out a single review,
Instagram post or YouTube video. Widgets load as a visitor scrolls near them,
so the page loads first; this is on by default and can be turned off per
widget.

## Example prompts

- "Add a Google reviews carousel for my bakery to the homepage."
- "Make an FAQ widget from the questions on my pricing page and install it there."
- "Put a WhatsApp chat button on every page of this site."
- "Change my Instagram feed to three columns and match the site's brand color."
- "Which of my widgets are live on a page this month?"
- "Add this recording to my audio player." (an agent that can read the file,
  such as Claude Code)
- "Put our menu PDF on the menu page."
- "Show my opening hours on the WhatsApp button." (Pro)
- "Tell StellaFrame I want a widget it does not have yet."

## Preview before you install

`create_widget`, `update_widget` and `get_widget` each return a preview link.
It opens a small page with the real widget under a line saying it is a
preview and not on your site yet. The link needs no sign-in and works for 24
hours. Ask your agent for a new one after that. Opening a preview does not
count as a widget view.

## Plans

- Connecting an agent needs no upgrade. It works on the Free plan.
- Free: 1 live widget of any type, 300 widget views a month, and a "Powered by
  StellaFrame" line under the widget. A Free widget shows up to 25 reviews,
  posts, tracks, questions, testimonials, events or classes, 9 YouTube
  videos, 3 chat channels, 1 PDF in a PDF viewer, and a schedule 14 days
  ahead. You can keep 100 MB of uploaded audio and PDFs. You can also set up a
  second widget in the dashboard and see it there before you pay; it goes on
  your website once you are on Pro.
- Pro: $5/mo for up to 3 widgets, with 100,000 views a month for each, and
  you can turn off the "Powered by" line. A Pro widget can show more than the
  Free numbers above, with class schedules up to 60 days ahead, and up to 10
  Google locations in one reviews widget, 5 Instagram accounts in one feed or
  10 PDFs in one PDF viewer.
  Pro also adds custom CSS, full insights (busiest hours, most-clicked posts
  and questions, CSV download), the countdown's per-visitor, repeating and
  pinned modes, and opening hours and page rules for the WhatsApp button and
  chat buttons. You can keep 5 GB of uploaded audio and PDFs. Each extra $5/mo
  adds 3 more widgets and another 5 GB.
- Every plan sees views by day and clicks.
- The dashboard offers a Free account Pro free for 14 days, once, when a
  widget comes close to its monthly views or uses them up, or when you want a
  second widget to go live. You start it yourself in the dashboard; the agent
  cannot start it. A card is taken at the start. After the trial it is $5 a
  month, and if you cancel on Plan & billing before the 14 days end, nothing
  is charged. `get_account` (as `proTrialAvailable`), `get_widget` and
  `get_upgrade_link` tell the agent about it only while the dashboard offers
  it to your account.
- An agent works within your plan exactly as the dashboard does. If you ask
  for more than your plan allows, the agent says so and can give you an
  upgrade link. Only you can upgrade. On Free the agent keeps the "Powered
  by" line and does not hide it.

## How views are counted

A view is counted when a visitor has actually seen the widget: enough of it on
screen for a moment, in a visible tab. A floating button counts once it has
appeared. It is once per widget per page load. Until 1 December 2026 a view
was counted whenever a page with the widget loaded, so numbers from before
that day are higher for the same traffic. Nothing got worse for your site:
the count is stricter, so your monthly allowance lasts longer. Opening a
preview link is never a view.

## Installing

`get_install_instructions` gives the embed code, which is two lines. An agent
that can edit your site's code adds them itself. For Squarespace, Wix,
WordPress, Shopify, Webflow and Lovable it gives you the steps, and says where
the platform needs a paid plan to run scripts. On Lovable, the prompt works on
Lovable's Free plan, because you paste it into Lovable's chat; editing the
code yourself needs a paid Lovable plan. Other sites, and frameworks such as
React, use the plain HTML steps. A widget added to a page after it loads, as
in a single-page app, is drawn on its own; no extra call is needed. Widgets
load lazily by default, so one far down the page records no view, and shows
as installed but not yet seen, until a visitor scrolls to it. If the text under
a widget jumps when it appears, the Embed window of your dashboard has a
"Reserve space" option that holds the room, free on every plan.

## Uploading files

An agent that can read a file on your computer and send HTTP requests, such as
Claude Code, can add audio to your audio player and PDFs to your PDF viewer
with `start_upload` and `finish_upload`. It works on every plan.

1. `start_upload` checks the file's name and size and returns an upload id, and
   a link to send the file to with the headers it needs. The link works for 15
   minutes and only for a file of that size and type. It gives no access to
   your other files.
2. The agent sends the file to that link.
3. `finish_upload` takes the upload id and the widget id, checks that the
   file's first bytes match its type, and adds it to the widget.

- Audio: MP3, M4A, AAC, WAV, FLAC, OGG or WebM, up to 100 MB a file. A track
  cover: JPEG, PNG, WebP or GIF, up to 5 MB. A PDF: up to 20 MB.
- Storage: 100 MB on Free, 5 GB per Pro pack, shared by audio, covers and PDFs.
- Anyone who can see a PDF viewer can open its PDFs, so do not add private
  documents. Only the start of a PDF is checked when it is uploaded: open the
  preview link to see that it shows.
- A PDF viewer keeps up to 10 PDFs on every plan. Free shows the first one, on
  your site and in the preview; Pro shows them all.
- An agent that cannot read your files, such as most chat apps, tells you to
  drag the file into the widget's editor instead. StellaFrame never fetches a
  file from a link you give the agent: your visitors' browsers load it from
  where it is.
- A link to a PDF on another website than the page it is shown on works only
  if that website lets others read its files. If it does not, upload the PDF.
  Links from Google Drive, OneDrive, iCloud, Canva, Issuu and Scribd do not
  work.
- An audio player can also fill itself from your podcast. You connect the
  podcast in the widget's editor; the agent cannot.
- An account can start 30 uploads and finish 120 an hour.

## Privacy and security

- **OAuth 2.1, no API key.** Your agent opens a StellaFrame sign-in page. The
  server follows the MCP authorization spec: dynamic client registration, the
  authorization code flow with PKCE (S256), and rotating refresh tokens.
- **A consent screen for every connection.** It names the app that is asking,
  and it warns you when StellaFrame does not recognize that app.
- **Tokens are hashed at rest.** A copy of the database is not a set of keys.
- **Disconnect any time.** The AI agents page in your dashboard lists every
  agent connected to your account, each with a Disconnect button.
- **Connections expire.** A connection lapses after 90 days without use. An
  account keeps at most 20 connections. Resetting your password disconnects
  all of them.
- **Rate limits.** 120 calls a minute per account, and one message per
  request.
- **No AI model on our side.** Your own agent does the thinking, on your own
  subscription to it. StellaFrame receives the requests the agent makes, not
  your conversation with it.

Full details: [privacy policy](https://stellaframe.com/privacy) and
[terms of service](https://stellaframe.com/terms).

## Limits worth knowing

- An account gets 10 Instagram lookups an hour that reach Instagram. Lookups
  of an account one of your widgets already shows are not counted.
- A preview link works for 24 hours.
- A link to send an uploaded file to works for 15 minutes.
- One upgrade link per 30 minutes. It is reused if you ask again.

## Support

Email [support@stellaframe.com](mailto:support@stellaframe.com), or ask your
agent to send feedback. It reaches the same inbox, and we can reply to you by
email.

## Links

- Site: https://stellaframe.com
- About the MCP server: https://stellaframe.com/ai-agents
- Privacy policy: https://stellaframe.com/privacy
- Terms of service: https://stellaframe.com/terms

## About this repository

This repository is documentation for the StellaFrame MCP server. The server
runs at the address above and its source code is not in this repository. To
report a problem or ask for a feature, email support@stellaframe.com.
