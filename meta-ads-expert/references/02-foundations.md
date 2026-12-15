# Module 2: Foundations

Source: Ben Heath Meta Ads Academy, Module 2 lesson guides. Cite lessons by number (e.g. "Lesson 2.1").

## Lesson 2.1 — Set Up Your Meta Ad Account

Before you start
- Be logged into Facebook or Instagram in the browser you're using.

### Step 1 — Check if you already have an Ad Account

1. Go to business.facebook.com.
2. If you land in Meta Business Suite → you already have an ad account. Skip to Step 3 to check your setup.
3. If you see a login/setup screen instead → you don't have one yet. Continue to Step 2.

### Step 2 — Create your ad account

1. Click "Create an account."
2. Answer the setup questions about your business.
3. Agree to the terms and create the account.

### Step 3 — Set up your Business Portfolio

1. From Meta Business Suite, go to Settings and complete verification if prompted.
2. This opens your Business Portfolio — the central store for all your Meta assets.

### Step 4 — Add your assets

1. Pages: click Add > Add an existing page, request access or create a new page.
2. Instagram: click Add > log in and connect your account (Note: must be a Professional account — personal accounts convert automatically).
3. Ad accounts: click Add accounts > create new, add an existing one via its Ad Account ID, or request access to a client's account. (Note: if creating a new account, ad account currency and time zone cannot be changed once set).
4. Note: moving an existing asset in requires approval from its current admin.

### Step 5 — Add your team

1. People > Invite people and enter their Facebook or Instagram email address.
2. Choose temporary or ongoing access.
3. Choose partial access or full control (partial recommended, unless they're a co-owner).
4. Select exactly which assets and permissions they need (Page, Instagram, Ad account).
5. Make sure you've also given yourself access to any assets you've moved in.

### Quick check before moving on

- [ ] I have a Meta Ad Account set up
- [ ] I have added my Facebook Page, Instagram account, and Ad account to my Business Portfolio
- [ ] I and any team members have the right access

## Lesson 2.2 — Meta Ads 101

### Step 1 — Where to build your campaigns

1. Use Ads Manager, not Meta Business Suite, to create, manage, and optimise your campaigns — it has the best functionality and is where future lessons will show ads being built.

### Step 2 — The 3 levels of a Meta ad campaign

1. Campaign — where we choose the campaign objective (e.g. Sales or Leads). This determines how Meta optimises your campaign.
2. Ad set — where we choose the targeting (the audience you serve ads to) and placements (where your ads appear).
3. Ad — the actual creative people see (the imagery, video, ad copy).

### Step 3 — How they fit together

1. A campaign can contain multiple ad sets.
2. An ad set can contain multiple ads.
3. The best structure for you depends on your strategy — covered in a later lesson.

### Quick check before moving on

- [ ] I know to build campaigns in Ads Manager
- [ ] I am familiar with the 3 levels: Campaign > Ad set > Ad

## Lesson 2.3 — How to Install the Meta Pixel

### Step 1 — Why the Pixel matters

1. It tracks what people do on your website after clicking your ads (e.g. purchases, leads).
2. It feeds that data back to Meta so it can optimise who sees your ads.
3. It lets you compare ad performance and shift budget toward what's working.

### Step 2 — Create your Pixel

1. In Ads Manager, click All Tools > Events Manager.
2. Click Connect Data > Web > Next.
3. Name your Pixel (e.g. your business name) and select any applicable categories (optional — helps with privacy compliance).
4. Click Create
5. Select the correct ad account if you have more than one.

### Step 3 — Install the base Pixel code

1. If you're on Shopify, use the recommended Shopify setup — it handles the Pixel and Conversions API automatically.
2. If not, choose "Set up Meta Pixel" and select your website's partner integration (e.g. WordPress) rather than installing code manually.
3. Follow the partner's steps (e.g. WordPress: install the "Facebook for WordPress" plugin, connect, and set up events).
4. If you're not confident doing this yourself, hire an affordable freelancer on Fiverr or Upwork — safer than a manual install going wrong.

### Step 4 — Confirm your Pixel is working

1. Install the Meta Pixel Helper extension in Chrome.
2. Visit your website and check the extension shows your Pixel firing with the correct ID.
3. Check for and investigate any warnings shown (e.g. duplicate events) — don't ignore them.

### Step 5 — Set up Conversion Events

1. In Events Manager, go to Data Sets > your Pixel > Add Events > Use existing integration > Meta Pixel.
2. Enter your website URL and click Add Events to use the Meta Event Setup tool.
3. Set up events based on button clicks or a URL load (recommended) — e.g. register a Lead or Purchase event for a thank-you/confirmation page load.
4. Add a value to the event (optional), and click Confirm.
5. Repeat for each conversion event that matters to your business.

### Quick check before moving on

- [ ] My Pixel is created and connected to the right ad account
- [ ] The base Pixel code is installed and confirmed with Meta Pixel Helper
- [ ] My key Conversion Events (e.g. leads, purchases) are set up

## Lesson 2.4 — How to Install the Conversions API

### Step 1 — Why you need the Conversions API

1. The Pixel tracks actions through the browser; the Conversions API tracks them server-side.
2. Privacy rules and browser restrictions increasingly limit browser-based tracking on its own.
3. Running both together gives Meta the most accurate data, so make sure both are set up.

### Step 2 — Set up the Conversions API

1. In Events Manager, open your Pixel and find the "Optimise your ad performance" prompt.
2. Click Get Started.
3. If you're not on Shopify, select "Set up with Meta" — a free, one-click setup.
4. Click Connect Now.
5. Confirm the Conversions API now shows as active.

### Quick check before moving on

- [ ] I understand the need for both the Conversions API and the Pixel to feed data into my ad account
- [ ] The Conversions API is connected and shows as active

## Lesson 2.5 — Create Your First Meta Ad Campaign

### Step 1 — Set up your campaign

1. In Ads Manager, go to Campaigns and click the green Create button.
2. Buying type: leave as Auction.
3. Campaign objective: choose Sales (if people check out online) or Leads (if not). Avoid Traffic, Awareness, or Engagement for your first campaign.
4. Give your campaign a clear name, aim to use a naming convention you can stick to as you create more.
5. Budget: choose Campaign Budget (fine if you're running one ad set) and set a Daily Budget you're comfortable with.
6. Special ad categories: declare if you're advertising financial products, employment, housing, or social issues — skipping this when it applies risks your ad account being disabled.

### Step 2 — Set up your ad set

1. Conversion location: choose Website (recommended for sales, and usually for higher-quality leads too) rather than Instant Forms.
2. Performance goal: choose Maximize Number of Leads/Sales, or Maximize Value of Conversions if your customer value varies a lot.
3. Data set: confirm the correct Pixel is selected and the correct conversion event is chosen, matching what you set up during Pixel setup.
4. Location: target where you can actually serve customers — start narrow (e.g. one country) rather than global to start.
5. Age and languages: leave as default unless you have a specific reason to restrict them.
6. Suggested audience: add light direction e.g. a few relevant interests — this is a suggestion for Meta, not a hard limit.
7. Placements: leave as Advantage+ (all placements) for Sales/Leads campaigns — Meta will find where it converts best.

### Step 3 — Build your ad

1. Name your ad, and confirm the correct Page/Identity is selected.
2. Ad setup: choose Create Ad > Manual Upload > Single Image — the simplest format for your first campaign.
3. Destination: enter the URL you want people sent to after clicking.
4. Ad Creative: Upload your image. Choose the Original crop option for placements to avoid cutting off key content.
5. Write your primary text, headline, and description — keep it simple and clear for your first ad.
6. Choose a call to action that matches the action you want people to take (e.g. See More, Learn More).
7. Turn off creative enhancements for your first ad, and review any AI-generated variations before using them.

### Step 4 — Publish and review

1. Check how your ad looks across placements and devices in the preview panel.
2. Click Publish.
3. Let the campaign run for a few days before reviewing performance.

### Quick check before moving on

- [ ] My campaign objective matches how I actually convert customers (Sales or Leads)
- [ ] My ad set has the right Pixel, conversion event, and audience settings
- [ ] My ad creative, copy, and destination link are all correct
- [ ] My first campaign is published and running
