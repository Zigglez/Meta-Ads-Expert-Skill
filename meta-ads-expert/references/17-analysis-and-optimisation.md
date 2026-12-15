# Module 17: Analysis and Optimisation

Source: Ben Heath Meta Ads Academy, Module 17 lesson guides. Cite lessons by number (e.g. "Lesson 17.1").

## Lesson 17.1 — Time Required

### Step 1 — Why "how many days" is the wrong question

1. Analysis and optimisation is a genuinely high-leverage, ongoing process — it can turn a poorly performing campaign into a strong one over time.
2. The most common question is how long to wait before assessing a new ad's performance, but the answer isn't a fixed number of days.
3. It depends on your conversion volume: high-volume businesses can get meaningful answers in hours, while lowvolume businesses may need months.

### Step 2 — How to know when you have enough data

1. Even within conversion volume, there's no fixed number of conversions you need — it depends on how different the results being compared actually are.
2. A big performance gap (e.g. $45 vs. $125 cost per lead) needs very little data to draw a confident conclusion.
3. A small performance gap (e.g. $45 vs. $48 cost per lead) needs a much larger sample size before you can be confident one is genuinely better.
4. Use a statistical significance calculator, inputting the number of conversions and cost per conversion for each ad — aim for 90%+ confidence before drawing conclusions.
5. Judging performance on a tiny sample (e.g. 2 conversions after a few days) doesn't give you enough information to draw any real conclusion.

### Step 3 — How to get answers faster, if you need to

1. The first option is simply to wait longer — this is usually the preferred approach.
2. The second option is to spend more, which generates conversions faster and lets you reach statistical significance sooner — one of the genuine advantages of a larger budget.
3. Don't spend beyond what you can comfortably afford just to get faster answers — refer back to the budgets guidance covered earlier in this course.
4. Over time, you can often work out roughly how long your own account typically needs to reach a reliable conclusion, based on your spend and cost per conversion.

### Quick check before moving on

- [ ] I know my typical conversion volume, and roughly how long that means I need to wait for reliable results
- [ ] I'm comparing ads using a statistical significance calculator, not just eyeballing early numbers
- [ ] I'm not drawing conclusions from a very small number of conversions

## Lesson 17.2 — The Learning Phase

### Step 1 — What the learning phase is

1. The learning phase is a period, typically 24–48 hours, after launching a new ad or making a major edit to a campaign or ad set.
2. During this time, Meta is in hyper-experimentation mode — testing who to show your ad to, which placements work best, and factors like time of day and frequency.
3. Making big changes to a campaign or ad set can reset the learning phase.
4. Results during the learning phase are likely to be volatile, since Meta is still actively testing rather than delivering based on what it's already learned.

### Step 2 — Why the learning phase duration isn't fixed either

1. Just like the overall time needed for analysis (covered in the previous lesson), the learning phase's length depends on your conversion volume, not a fixed number of hours.
2. It might last just a few hours for high-volume businesses, or persist much longer for lower-volume ones.
3. Some businesses with very low conversion volume may never fully exit the learning phase, since the system never gets enough data.

### Step 3 — How to analyse performance around it

1. Once you're out of the learning phase (commonly around 48 hours), discount that early period from your performance analysis, since it's unreliable.
2. Comparing a new ad still in its learning phase against an established one can make the new ad look like it's underperforming, when it may just still be in its volatile early window.
3. Example: return on ad spend might look like 2.5 across the whole period, but if you exclude the first couple of days and look at the following week alone, it could actually be closer to 3.5 — a very different picture.
4. Avoid constantly refreshing and analysing results in real time — give new ads and changes more time, and discount that early volatile window before drawing conclusions.

### Quick check before moving on

- [ ] I know roughly how long my account's learning phase tends to last, based on my conversion volume
- [ ] I'm discounting the early volatile window when comparing a new ad against an established one
- [ ] I'm not making decisions based on real-time, constantly refreshed results

## Lesson 17.3 — North Star

### Step 1 — Why you need one North Star metric

1. Meta provides a huge number of metrics and data points, and it's easy to get lost trying to work out what actually matters.
2. The solution is to pick one North Star metric that you optimise almost everything around, using every other metric only to diagnose problems or opportunities, not to make the core decision.

### Step 2 — Which metric to use

1. Use return on ad spend (ROAS) as your North Star if you can track it — it captures both how many conversions you're generating and the actual value of those conversions.
2. If you can't reliably track the value or revenue coming back into your ad account, use cost per conversion instead.
3. Whichever one you use, that's the metric that decides what's working and what isn't — a better click-through rate, a lower CPM, or any other secondary metric shouldn't override it.

### Step 3 — How to use secondary metrics properly

1. Use your North Star metric to make the core calls — e.g. turning off ads with a significantly worse return on ad spend or cost per conversion than your other ads.
2. Use secondary metrics afterwards to diagnose why an ad performed well or badly, not to decide whether it performed well or badly in the first place.
3. Once you understand why a strong ad performed well, you can look to replicate that element in future ads and improve performance across the board.

### Quick check before moving on

- [ ] I've decided on one North Star metric (ROAS or cost per conversion) for my account
- [ ] I'm making decisions about what to turn off or scale based on that metric, not secondary ones
- [ ] I'm using secondary metrics only to diagnose why an ad performed the way it did

## Lesson 17.4 — Hook Rate

### Step 1 — What hook rate is, and why it matters

1. Hook rate measures how well your video ad's opening hook — the first roughly 3 seconds — performs, by showing what percentage of people who saw the ad make it past that point.
2. This is a diagnostic metric: it helps explain why an ad performed particularly well or particularly poorly, not a metric to make decisions on directly.
3. It pairs especially well with creative testing where you create one core ad with several different hooks, letting you see which specific hooks perform best.

### Step 2 — How to set up the hook rate metric

1. Go to Columns > Customize Columns, then click Custom to create a new custom metric.
2. Select "3-second video plays", divide it by "Impressions", and wrap that calculation in brackets.
3. Multiply the result by 100 to turn it into a percentage, and name the metric "Hook Rate".
4. Click Create Metric, then add it to your columns — dragging it next to your Results column makes it easy to compare directly.

### Step 3 — How to read hook rate against your North Star metric

1. Always read hook rate alongside your North Star metric (cost per purchase or return on ad spend) — not in isolation.
2. A high hook rate combined with a strong (below-average) cost per purchase suggests the hook itself is a genuine strength worth repeating in future ads.
3. A low hook rate combined with a strong cost per purchase suggests the hook is weak, but the rest of the ad is compelling — worth testing that same body with a stronger hook.
4. A reasonable hook rate combined with a poor cost per purchase suggests the hook is doing its job, but the rest of the ad likely needs work.
5. Hook rate and performance won't always correlate directly — that's exactly what makes comparing the two useful for diagnosis.

### Quick check before moving on

- [ ] I've set up the hook rate custom metric in my ad account
- [ ] I'm reading hook rate alongside my North Star metric, not on its own
- [ ] I've identified at least one ad where hook rate suggests a specific fix (stronger hook, or stronger body)

## Lesson 17.5 — CTR

### Step 1 — Why you must use Link CTR, not CTR (all)

1. Ads Manager shows two different CTR metrics: "CTR (all)" and "Link CTR" — they're very different and easy to confuse.
2. "CTR (all)" counts any click on the ad — clicking to read more text, watching more of a video, commenting, sharing — not just clicks that take someone to your landing page or destination.
3. This inflates video ads especially, since clicking to watch counts as a click — the gap between "CTR (all)" and Link CTR is much larger for video ads than image ads.
4. Always use Link CTR, which measures people actually clicking through to your landing page or destination.

### Step 2 — What good CTR looks like, and why it's still secondary

1. As a general benchmark, a Link CTR above 1% is decent, and above 2% is really good.
2. CTR is still a secondary metric — always assess it against your North Star metric (ROAS or cost per conversion), not on its own.
3. A campaign can have a relatively low CTR and still be highly profitable, especially where customer lifetime value is strong — a lower CTR doesn't automatically mean a bad ad.

### Step 3 — How to diagnose problems using CTR alongside other metrics

1. High CTR combined with a poor ROAS or cost per conversion suggests the ad is good at grabbing attention and clicks, but there's a mismatch between what the ad promises and what the landing page delivers — worth reviewing that congruity.
2. A strong hook rate combined with a low CTR (on video ads) suggests the call to action isn't clear or compelling enough — the opening is working, but the ask at the end needs to be stronger.
3. A low hook rate combined with a high CTR suggests the opposite: the ad isn't grabbing attention early, but it's convincing to the people who do watch — worth improving the hook while keeping the rest of the ad.
4. Even when an ad already has a strong ROAS or cost per conversion, a weak secondary metric like CTR can point to an opportunity to push performance even further.

### Step 4 — Using CTR to spot ad problems vs. landing page problems

1. Comparing how many landing page views your ads are generating against how many of those actually convert can reveal where the real issue lies.
2. If you're driving plenty of landing page views but not enough purchases or leads, that points to a landing page problem rather than an ad problem.
3. This helps you direct your time and effort to the right place, rather than assuming underperformance is always about the ad itself.

### Quick check before moving on

- [ ] I'm reading Link CTR, not "CTR (all)", when assessing my ads
- [ ] I'm reading CTR alongside my North Star metric, not in isolation
- [ ] I've checked whether my landing page views are converting well, to rule out a landing page problem

## Lesson 17.6 — CPM

### Step 1 — What CPM tells you

1. CPM (cost per thousand impressions) is the metric to use when comparing the cost of advertising across locations, offers, campaign types, or platforms.
2. Unlike ROAS, cost per conversion, or CTR, CPM is driven far more by external factors (platform, location, audience) than by the quality of your specific ad.
3. On its own, CPM doesn't tell you much you can act on — it mostly reflects factors largely outside your control.

### Step 2 — Why chasing a lower CPM can backfire

1. Don't make manual changes to targeting or campaign setup purely to try to lower your CPM.
2. As CPM comes down, conversion rate often comes down too, since a lower CPM often means you're reaching a lower-quality, less likely-to-convert audience (e.g. Audience Network vs. Facebook or Instagram).
3. A high CPM is not a problem in itself if your overall return on ad spend or cost per conversion is still strong.

### Step 3 — What moves CPM

1. Making your ads more engaging is the one thing worth doing if your CPM is high — Meta rewards ads that get more watch time, interaction, and engagement with somewhat lower CPMs, since engaging ads keep the platform experience positive for users.
2. This effect is real but modest today — expect meaningful but not dramatic differences (e.g. around 25%) between more and less engaging ads within the same audience.
3. Location and market selection is the biggest lever affecting CPM — advertising broadly across many markets can produce dramatically lower CPMs than focusing only on premium, high-cost markets, though this may be outside your control if you specifically need to serve certain markets.
4. Ultimately, don't optimise for CPM directly — focus on your North Star metric, and treat CPM as background context rather than a target.

### Quick check before moving on

- [ ] I'm not making targeting or setup changes purely to chase a lower CPM
- [ ] I've considered whether making my ads more engaging could modestly improve my CPM
- [ ] I'm judging my campaigns by ROAS or cost per conversion, not by CPM

## Lesson 17.7 — Optimisation Schedule

### Step 1 — Why constant tinkering hurts your campaigns

1. It's tempting to check a new campaign constantly and make frequent adjustments, but every change can re-trigger the learning phase, covered earlier in this module.
2. Making changes too often prevents Meta's system, and you, from ever gathering enough clean data to draw reliable conclusions.
3. Over-optimising is one of the most common mistakes beginners make — and it's especially damaging for them, since they usually have smaller budgets and lower conversion volume, meaning they actually need more patience than more experienced advertisers, not less.

### Step 2 — How to set the right schedule for your business

1. Create a fixed optimisation schedule and commit to only making changes that often, rather than whenever you feel like checking in.
2. The right frequency depends on your conversion volume — this could be daily for high-volume businesses, or once every 7, 10, 14 days, or even monthly for lower-volume ones.
3. Put your optimisation schedule directly into your calendar as a recurring slot, to help enforce the discipline and resist the temptation to tinker in between.
4. You can adjust your schedule over time as your data or scale changes — e.g. moving to a shorter cycle once you're consistently reaching statistically significant data faster.

### Step 3 — How to make changes when your schedule comes around

1. When your scheduled optimisation day arrives, use your data (North Star metric, hook rate, CTR, and other diagnostics covered earlier in this module) to decide what to change.
2. Batch all your changes together in one go — turning off underperforming ads and launching new ones informed by what's working, all at once — rather than drip-feeding changes in over time.
3. This gives your account one clean "jolt" that re-enters the learning phase once, rather than repeatedly, giving Meta the best chance to properly optimise before your next scheduled review.

### Quick check before moving on

- [ ] I've set a specific optimisation schedule based on my conversion volume, not just "whenever I feel like it"
- [ ] I've blocked that schedule into my calendar as a recurring commitment
- [ ] When I do make changes, I make them all together rather than drip-feeding them in
