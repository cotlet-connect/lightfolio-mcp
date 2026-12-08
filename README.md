# Lightfolio API integration and MCP server: connect Lightfolio to ChatGPT, Claude and any AI agent

**Lightfolio API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Lightfolio account.** Lightfolio has no official MCP server and no ChatGPT or Claude app, and we found no public API (checked 28 Nov 2026). Cotlet.dev connects your own signed-in Lightfolio account to any AI agent, so you ask in plain words and the AI helps you warn clients before galleries expire, resend unsigned contracts, chase late invoices, review mini-session slots and list print orders to fulfil.

## What you can ask

> Studio Manager > More > Email Templates (https://help.lightfolio.com/en/articles/11188254)

> Gallery Settings > Expiration Date (https://help.lightfolio.com/en/articles/10344298)

> Gallery > Downloads > Activity (https://help.lightfolio.com/en/articles/11174237)

> Studio Manager > Invoices (https://help.lightfolio.com/en/articles/10761771)

> Studio Manager > Documents (https://help.lightfolio.com/en/articles/10752205)

## What photographers who deliver galleries and run their studio in Lightfolio ask their AI to do in Lightfolio

From photographers who deliver galleries and run their studio in Lightfolio' posts on Reddit, forums, review sites and the Lightfolio help center (checked 28 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Gallery expiry reminders to clients | "Studio Manager > More > Email Templates (https://help.lightfolio.com/en/articles/11188254)" | Weekly |
| Extend expired galleries | "Gallery Settings > Expiration Date (https://help.lightfolio.com/en/articles/10344298)" | When you ask |
| Who downloaded their photos | "Gallery > Downloads > Activity (https://help.lightfolio.com/en/articles/11174237)" | Weekly |
| Chase unpaid invoices and payment plans | "Studio Manager > Invoices (https://help.lightfolio.com/en/articles/10761771)" | Daily |
| Contracts waiting for signature | "Studio Manager > Documents (https://help.lightfolio.com/en/articles/10752205)" | Daily |
| New leads and form answers into a sheet | "Forms and Projects (https://help.lightfolio.com/en/articles/11101592)" | Your own endpoint, called from a sheet or n8n |
| Mini-session slots and pending bookings | "Studio Manager > Sessions (https://help.lightfolio.com/en/articles/11083838)" | Weekly |
| Print orders and lab fulfillment check | "Store > Orders (https://help.lightfolio.com/en/articles/11483079)" | Daily |
| Client favorites to Lightroom filenames | "Gallery > Favorites (https://help.lightfolio.com/en/articles/10343979)" | When you ask |
| Contacts export and cleanup | "Studio Manager > Contacts (https://help.lightfolio.com/en/articles/11187786)" | Your own endpoint, called from a sheet or n8n |
| Tasks and follow-ups for each project | "Studio Manager > Tasks (https://help.lightfolio.com/en/articles/11345352)" | Weekly |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Lightfolio API

Lightfolio has no public API we could find; its features page does not mention an API, Zapier or webhooks (checked 28 Nov 2026). With Cotlet.dev you build your own Lightfolio API: show your AI agent a job once in your signed-in Lightfolio account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/lightfolio

Endpoints you can build in a few minutes (none of them exists until you build it):

- `undownloaded-galleries`: Galleries with no download and their expiry date
- `unpaid-invoices`: Invoices unpaid or past due with the payment plan step
- `leads-export`: New leads with questionnaire answers, package and status, ready for a sheet
- `contracts-check`: Contracts sent but not signed, with the date sent
- `client-nudges`: Send a message to a client who has not downloaded after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/undownloaded-galleries`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Lightfolio tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"lightfolio":{"command":"uvx","args":["lightfolio-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t lightfolio-mcp .
docker run -i --rm -e COTLET_API_KEY lightfolio-mcp
```

Tools: `lightfolio_guide`, `lightfolio_status`, `lightfolio_open`, `lightfolio_read`, `lightfolio_click`, `lightfolio_type`, `lightfolio_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install lightfolio-mcp        # or run it once: uvx lightfolio-mcp connect
lightfolio-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 lightfolio_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 lightfolio_agent.py status    # is Lightfolio ready in your Cotlet.dev account
python3 lightfolio_agent.py guide     # Lightfolio screens and sign-in link
python3 lightfolio_agent.py read      # open Lightfolio, read the page, close the browser
python3 lightfolio_agent.py tools     # list Cotlet.dev tools
python3 lightfolio_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Lightfolio

These are real jobs Lightfolio users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Lightfolio account.

### Galleries and downloads

#### Can ChatGPT or Claude list the Lightfolio galleries that expire in 14 days with no download yet and set the reminder?

Yes. Lightfolio can send gallery expiration reminder emails on its own from the Email Templates in the Studio Manager. With Cotlet, an automation checks every morning in the cloud for galleries expiring in 14 days with no download and sends the reminder. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List my Lightfolio galleries that expire within 14 days with no download yet, and show me the reminder email each client would get."

As an API endpoint: Yes. Do the check once with your agent in Cotlet and save it as an endpoint, then call it every Monday from n8n, Make or Zapier to get the list by email.

#### Can ChatGPT or Claude find the expired Lightfolio galleries a client asked about and extend them by 30 days?

Yes. With Cotlet, your agent opens each gallery in your signed-in Lightfolio account, goes to the gallery settings and moves the expiration date by 30 days for the ones you name. Nothing changes until you say yes to the list.

Ask your agent: "List my expired Lightfolio galleries, then extend the ones for the Reyes and Walsh families by 30 days. Show me the list first."

#### Can AI tell me which Lightfolio clients have not downloaded their gallery yet and draft a nudge for each?

Yes. With Cotlet, your agent reads the download activity of each gallery in your Lightfolio account, lists the clients with no download and drafts a short nudge for each in your wording. Nothing is sent until you say yes.

Ask your agent: "Check the download activity of my Lightfolio galleries from the last 60 days and draft a short nudge for each client who has not downloaded."

As an API endpoint: Yes. Save the undownloaded list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to post it to Slack or your inbox.

#### Can ChatGPT or Claude get the filenames of the favorites each Lightfolio client picked, ready for Lightroom?

Yes. With Cotlet, your agent opens the Favorites of each gallery in your signed-in Lightfolio account and gives you the filenames per client as plain text, ready to paste into a Lightroom search. Nothing changes in Lightfolio.

Ask your agent: "Open the Favorites of my Lightfolio gallery for the Okafor wedding and give me the filenames the client picked as a comma separated list."

As an API endpoint: Yes. Save the favorites read as an endpoint in Cotlet that returns filenames per gallery, and call it from n8n, Make or a script after a client finishes picking.

### Invoices and contracts

#### Can ChatGPT or Claude list my unpaid and past due Lightfolio invoices with the payment plan step and draft reminders?

Yes. With Cotlet, your agent reads the Invoices page in your Lightfolio Studio Manager, lists the unpaid and past due ones with the payment plan step each client is on, and drafts a reminder for each. Nothing is sent until you say yes.

Ask your agent: "List my Lightfolio invoices that are unpaid or past due with the payment plan step, and draft a short reminder for each client. Send nothing yet."

As an API endpoint: Yes. Save the unpaid invoice list as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get it in your inbox.

#### Can ChatGPT or Claude find the Lightfolio contracts that were sent but not signed and resend them?

Yes. Lightfolio lets you resend a contract from the Documents page. With Cotlet, your agent lists the contracts that are sent and not signed, with the client and the date sent, and resends each one you approve. Nothing is sent until you say yes.

Ask your agent: "List my Lightfolio contracts that were sent but not signed, with client and date sent. Show me the list before you resend anything."

As an API endpoint: Yes. Save the unsigned contract list as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier.

### Leads, contacts and tasks

#### Can ChatGPT or Claude put my new Lightfolio leads and their questionnaire answers into a sheet?

Yes. With Cotlet, your agent reads the new leads and the answers to their forms or questionnaires in your signed-in Lightfolio account and fills a Google Sheet with the date, package and status. It is a copy you keep, so nothing changes in Lightfolio.

Ask your agent: "Read the new Lightfolio leads from the last 7 days with their questionnaire answers and add one row each to my Google Sheet with date, package and status."

As an API endpoint: Yes. Save the lead read as an endpoint in Cotlet and call it every week from n8n, Make or Zapier to add the new rows to Google Sheets.

#### Can ChatGPT or Claude export my Lightfolio contacts to a sheet and find duplicates or contacts with no email?

Yes. Lightfolio exports contacts as a CSV from the Contacts page. With Cotlet, your agent reads the contacts, puts them in a sheet and lists the duplicates and the contacts with no email. It only reads, so nothing changes in Lightfolio.

Ask your agent: "Read all my Lightfolio contacts into a sheet and list duplicates by name or email and every contact with no email address."

As an API endpoint: Yes. Save the contact check as an endpoint in Cotlet that returns the duplicates and missing emails as JSON, and call it monthly from n8n, Make or a script.

#### Can ChatGPT or Claude create a follow-up task in Lightfolio for every booked project that has no gallery yet?

Yes. Lightfolio has a Tasks page in the Studio Manager. With Cotlet, your agent finds the booked projects with no gallery and adds one follow-up task to each. Nothing is created until you say yes.

Ask your agent: "Find my booked Lightfolio projects with no gallery yet and create a task to follow up on each. Show me the list first."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to see which projects still need a gallery.

### Sessions and store

#### Can ChatGPT or Claude show which Lightfolio mini session slots are still open or pending next month?

Yes. With Cotlet, your agent reads the Sessions page in your Lightfolio account, lists next month's slots that are open or pending, and suggests what to do with the empty ones, such as a note to past clients. It only reads, so nothing changes in Lightfolio.

Ask your agent: "List my Lightfolio mini session slots for next month that are open or still pending and suggest what to do with the empty ones."

As an API endpoint: Yes. Save the slot check as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get the open slots by email.

#### Can ChatGPT or Claude show this week's Lightfolio store orders and which ones still need manual fulfillment?

Partly. Lightfolio can send print orders to a lab automatically. With Cotlet, your agent reads the Orders page in your Lightfolio store, lists this week's orders and flags the ones still waiting for you to fulfill. It only reads, so nothing changes in Lightfolio.

Ask your agent: "List my Lightfolio store orders from this week with client, items and status, and flag the ones that still need manual fulfillment."

As an API endpoint: Yes. Save the order check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get the orders to fulfill.

### Admin and tidiness

#### Can AI keep my Lightfolio account tidy so I spend less time on admin?

Yes. Lightfolio sends some emails on its own, such as gallery expiration reminders. With Cotlet, an automation runs a weekly check in the cloud, sends reminders for expiring galleries, unpaid invoices and unsigned contracts, and lists open slots. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Check my Lightfolio account and list galleries about to expire, unpaid invoices, unsigned contracts and open mini session slots in one short summary."

As an API endpoint: Yes. Save the weekly check as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get one summary in your inbox.

## Questions from Lightfolio users

**Does Lightfolio have an API?**

Lightfolio has no public API we could find; its features page does not mention an API, Zapier or webhooks (checked 28 Nov 2026). With Cotlet.dev you build your own Lightfolio API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/lightfolio

**How do I connect Lightfolio to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Lightfolio once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Lightfolio API key.

**Is there a way to use Claude with Lightfolio?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Lightfolio account.

**Is there a Lightfolio MCP server?**

Lightfolio has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Lightfolio account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Lightfolio have an API or MCP server I can use for my business?**

Lightfolio has no official MCP server and we found no public API (checked 28 Nov 2026). Cotlet.dev works in your Lightfolio account in a browser, with no key.

**Can ChatGPT or Claude resend my unsigned Lightfolio contracts?**

Yes, after you confirm. The agent lists contracts sent but not signed and resends only the ones you approve.

## Find it on

- [Lightfolio on Cotlet.dev](https://cotlet.dev/integrations/mcp/lightfolio?utm_source=github&utm_medium=readme&utm_campaign=lightfolio&utm_content=find)
- [PyPI package lightfolio-mcp](https://pypi.org/project/lightfolio-mcp/)
- [Odel](https://odel.app/modules/cotlet/lightfolio)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/lightfolio/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [Taplink MCP](https://github.com/cotlet-connect/taplink-mcp)
- [Ko-fi MCP](https://github.com/cotlet-connect/kofi-mcp)
- [Paperbell MCP](https://github.com/cotlet-connect/paperbell-mcp)
- [CoachAccountable MCP](https://github.com/cotlet-connect/coachaccountable-mcp)
- [Kartra MCP](https://github.com/cotlet-connect/kartra-mcp)
- [WebinarJam MCP](https://github.com/cotlet-connect/webinarjam-mcp)
- [Crowdcast MCP](https://github.com/cotlet-connect/crowdcast-mcp)
- [Maven MCP](https://github.com/cotlet-connect/maven-mcp)
- [Heartbeat MCP](https://github.com/cotlet-connect/heartbeat-mcp)
- [Demio MCP](https://github.com/cotlet-connect/demio-mcp)
- [Zenfolio MCP](https://github.com/cotlet-connect/zenfolio-mcp)
- [GotPhoto MCP](https://github.com/cotlet-connect/gotphoto-mcp)
- [Client Diary MCP](https://github.com/cotlet-connect/clientdiary-mcp)
- [ShootQ MCP](https://github.com/cotlet-connect/shootq-mcp)
- [Session MCP](https://github.com/cotlet-connect/usesession-mcp)
- [Yocale MCP](https://github.com/cotlet-connect/yocale-mcp)
- [Simple Booth MCP](https://github.com/cotlet-connect/simplebooth-mcp)
- [Aisle Planner MCP](https://github.com/cotlet-connect/aisleplanner-mcp)
- [Floranext MCP](https://github.com/cotlet-connect/floranext-mcp)
- [DJ Intelligence MCP](https://github.com/cotlet-connect/djintelligence-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/lightfolio?utm_source=github&utm_medium=readme&utm_campaign=lightfolio

Start free: https://cotlet.dev/signup?app=lightfolio&utm_source=github&utm_medium=readme&utm_campaign=lightfolio
