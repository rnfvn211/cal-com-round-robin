# Round Robin Scheduling Software: How the Rotation Really Splits Meetings, What Each Plan Costs, and Which Tier a Small Team Should Buy (With the Full Cal.com Plan Table)

Most teams searching for round robin scheduling software want one booking link that spreads inbound meetings across several people without double-booking anyone. On Cal.com that capability starts on the Teams plan at $12 per user per month billed yearly, or $16 month to month, so a five-person rotation costs $720 in year one on the annual plan and $960 if you pay monthly.

The keyword also pulls in a different product entirely: software for building round-robin fixtures in baseball, hockey, darts or curling leagues, with field availability, home-and-away balancing and rainout rescheduling. If you run a league, none of what follows applies to you. This article covers meeting scheduling, where the rotation decides which teammate gets the calendar invite for a sales demo, a support call, an admissions interview or an inbound lead.

> **Quick pick:** Teams of three to fifteen should start on Cal.com Teams at $12 per user per month billed yearly. It is the first tier that includes round-robin events, collective events, routing forms and branding removal. Organizations at $28 per user per month adds sub-teams, SAML SSO and SCIM, which only pays off once you have several departments or a security review to clear.
> 👉 [See what the Teams plan includes](https://refer.cal.com/frvps-hb3z)

## The full Cal.com plan lineup

Cal.com sells four tiers. The yearly toggle on the pricing page advertises a 25% saving, which is where the $12 and $28 figures come from; monthly billing is $16 and $37 respectively. Paid plans renew automatically for the same term unless you cancel before the renewal date.

| Plan | What you get | Price | Billing | Sign up |
| --- | --- | --- | --- | --- |
| Individual | Unlimited event types and calendar connections, workflows, webhooks, Stripe and PayPal payments, Calendly import. No team features, Cal.com branding stays on the booking page. | $0 | Free, no usage limits | [Start on the free plan](https://refer.cal.com/frvps-hb3z) |
| Teams | Round-robin and collective events, routing forms, team workflows, branding removal | $12/user/mo yearly, $16 monthly | Annual or monthly, 14-day trial | [Open the Teams plan](https://refer.cal.com/frvps-hb3z) |
| Organizations | Everything in Teams plus sub-teams, SAML SSO, SCIM and a company subdomain | $28/user/mo yearly, $37 monthly | Annual or monthly, 14-day trial | [Open the Organizations plan](https://refer.cal.com/frvps-hb3z) |
| Enterprise | Custom terms for larger organizations | Custom quote | Negotiated | [Ask about Enterprise](https://refer.cal.com/frvps-hb3z) |

Fees are non-refundable except where the agreement or local law says otherwise, so the 14-day trial is the window that matters. Run one real rotation through it before you commit a full year of seats.

## What a rotation actually decides, and why "fair" means five different things

Every round robin tool makes two separate decisions: which time slots the booking page shows, and which host gets the meeting once someone picks a slot. Vendors describe both under the same word, which is why comparison shopping here gets confusing fast.

There are five assignment logics in circulation.

**Strict turns.** SavvyCal's "Optimize for evenness" mode gives each booking to the next person in line and shows only that person's open times. Everyone gets the same count, and the pool of bookable slots shrinks to one person's calendar.

**Next free person in line.** SavvyCal's default mode shows every time that works for anyone, then hands the meeting to the first host in the queue who is free, with the queue resuming after whoever was booked last.

**Fewest bookings.** Caletus offers a least-booked mode. DaySchedule takes a distinctive angle on this: it counts bookings per member per day, so 10 bookings across 5 members in one day lands at two each, and a member with fewer bookings that day gets the next one. Cancelled and no-show bookings still count in DaySchedule's tally, and when the daily counts tie, the person assigned least recently gets the meeting so the rotation carries into the next day.

**Priority order.** SavvyCal lets you rank hosts 1 to 9 in availability mode. Its own documentation is blunt about what that means: "Priorities set an order, not a share. SavvyCal can't give one person a percentage of meetings." DaySchedule uses priority only to break a complete tie, such as a brand-new event. Caletus treats priority as one of five separate modes.

**Weighted share.** Caletus assigns weights so some hosts take a bigger slice, which suits ramping new hires. This is the only one of the five that actually allocates percentages.

### Where Cal.com lands

Cal.com's round robin sits on the weighted end of that list, and it exposes more of the machinery than most. Its help documentation describes three inputs: weights, priorities, and who was booked least recently. Weights are optional and off by default; turn them on and every host starts at 100%, meaning equal bookings by default. Push one rep to 200% and the system keeps feeding that rep until their total reaches twice the comparison point. The worked example in the docs: a host at 100% with 8 bookings and a host at 200% with 12 bookings means the next bookings go to the second host until they hit 16.

Two details in that documentation are worth more than the headline feature.

Only confirmed bookings count toward the running total, so a cancelled meeting does not eat someone's turn. And when you add a new host to a link with weights enabled, Cal.com adjusts the new person's target proportionally against what existing hosts have already booked, rather than starting them from zero and handing them a backlog. DaySchedule, by contrast, explicitly counts cancellations and no-shows.

The docs also state the honest caveat that applies to every availability-based rotation: distribution optimizes for filling the calendar, so a host with fewer open hours will end up with fewer bookings regardless of weight.

Two structural options go beyond simple rotation. Fixed hosts attend every meeting while a pool rotates around them, which is how you get a customer success manager on every onboarding call alongside one of four engineers. Round robin groups go further: define two or more pools, and Cal.com picks one available person from each group for every meeting, applying the rotation rules inside each pool.

If your requirement is "one rep and one solutions engineer on every demo," that is the feature to test in the trial. SavvyCal documents that it cannot do it; a link there holds a single rotation.

👉 [Compare the Teams and Organizations plans side by side](https://refer.cal.com/frvps-hb3z)

## The real cost for a five-person team

Per-user pricing is where round robin budgets quietly double. Everyone in the rotation needs a paid seat, because the tool has to read their calendar and write to it.

| Tool | Cheapest plan with round robin | 5 users, yearly | 5 users, monthly |
| --- | --- | --- | --- |
| Cal.com | Teams, $12/user/mo | $720 | $960 |
| SavvyCal | Basic, $10/user/mo | $600 | $720 |
| Caletus | Business, $12/user/mo | $720 | $960 |
| Calendly | Teams, $20/seat/mo | $1,200 | Not listed here |
| startbuddi | Growth, $79/mo flat, 5 seats included | $948 | $948 |

Annual billing on Cal.com Teams saves $240 a year against monthly at this size. SavvyCal's gap is $120; Caletus also saves $240. Those differences are small next to the spread between vendors: five seats on Calendly's Teams plan runs roughly $1,200 a year, about 67% more than Cal.com Teams for a comparable rotation. That Calendly figure comes from SavvyCal's own comparison page, which states it as of November 2026, so treat it as a third-party snapshot rather than a number Cal.com publishes.

startbuddi is the odd one out on structure. Growth is a flat $79 a month with five seats bundled, which beats per-seat pricing at exactly five people and gets expensive at ten. Its free tier includes bookings but only one live service and one booking page.

The year-two question matters more than the first invoice. All of these are subscriptions that renew at list price; Cal.com's terms commit to reasonable advance notice before any fee change, which is more than most competitors put in writing.

👉 [Start a 14-day Teams trial and price your actual seat count](https://refer.cal.com/frvps-hb3z)

## Hidden limits worth checking before you pay

**Where availability comes from.** Cal.com reads connected calendars, and calendar connections are included even on the free plan. startbuddi works differently: availability comes only from hours and blocked time set inside startbuddi, and bookings are written to Google Calendar one way. If your team lives in Outlook and expects the tool to respect existing meetings, that distinction decides the purchase.

**Priority is not a percentage.** This trips up more buyers than any other feature. On SavvyCal, priority 1 means "first dibs when free," not "60% of the meetings." On DaySchedule, priority only resolves exact ties. If you need a 50/30/20 split across three reps, weights are the feature to look for, and Cal.com and Caletus both have them.

**Rescheduling behavior.** Caletus keeps a rescheduled meeting with the original host and does not re-run the rotation, so the customer keeps the same contact and the booking counts stay accurate. DaySchedule requires a manual "Change Organizer" action. Ask about this before you buy anywhere; a rotation that reshuffles on every reschedule quietly breaks follow-up.

**Absence handling.** Caletus has no separate away setting. An admin deactivates the member, or the host blocks time in their calendar. If your team takes unplanned leave often, check how the tool behaves when someone disappears mid-week.

**The free plan does not include any of this.** Cal.com's Individual tier is genuinely usable for one person, and in a hands-on check of a free account, Teams, routing forms and insights were all paywalled with the Cal.com logo left on the booking page.

**Trial versus refund.** Cal.com runs a 14-day free trial and states that fees are non-refundable. SavvyCal has no self-serve trial at all and offers a 30-day money-back guarantee instead. Different risk shapes: Cal.com lets you test first and keeps the money, SavvyCal takes the money and gives you a month to change your mind.

## Who should not buy round robin

Two people alternating calls do not need a rotation engine. A shared link with both calendars connected covers it, and the second seat is the only added cost.

Teams that need exactly one fixed booking page for a single host should stay on a free plan and skip the upgrade entirely.

Some requirements still exceed what mainstream tools ship. SavvyCal publishes a list of five things it cannot do: routing by form answers, one person from each of two pools, rotating pairs, round robin group sessions, and percentage weighting. If your shortlist is SavvyCal, four of those five are available on Cal.com Teams (routing forms) or through weights and round robin groups. Rotating pairs, where every booking brings two hosts from the same pool, is not something to assume anywhere; verify it in a trial.

## How the main options compare

|  | Cal.com | SavvyCal | Caletus | DaySchedule | startbuddi |
| --- | --- | --- | --- | --- | --- |
| Assignment modes | Weights, priority, least recently booked, availability | Availability or evenness | Five modes including weights | Daily fewest-booked plus tie-break priority | Next available in turn |
| Percentage weighting | Yes | No | Yes | No | Not documented |
| Counting window | Confirmed bookings only | Not stated | Not stated | Resets daily, cancellations count | Not stated |
| Fixed host plus rotation | Yes | Yes | Not documented | Not documented | Not documented |
| One person from each of two pools | Yes (round robin groups) | No | Not documented | Not documented | Not documented |
| Routing forms | Yes, Teams | No | Not documented | Not documented | Not documented |
| Availability source | Connected calendars | Host schedules plus calendars | Connected calendars | Default schedule plus calendars | Internal hours only |
| Per-host meeting location | Yes | Yes | Not documented | Yes | Yes, from Starter |
| Entry price | $12/user/mo yearly | $10/user/mo yearly | $12/user/mo yearly | Premium resource, price not published | Free; $79/mo for 5 seats |

## FAQ

**Do cancelled meetings count against a host's turn?**
On Cal.com, no. Weights and totals track confirmed bookings only. DaySchedule counts cancellations and no-shows, which keeps its daily split honest but can penalize a rep whose prospect ghosts.

**Does everyone in the rotation need a paid seat?**
Yes on every per-seat tool here. A five-person rotation is five seats, which is why the annual-versus-monthly choice is worth $240 a year on Cal.com Teams. People booking with you never need an account.

**Can I give my best rep a bigger share of meetings?**
On Cal.com, enable weights and set that host above 100%. On SavvyCal you cannot; priority there sets order, not share.

**Can a manager join every call while the rest of the team rotates?**
Yes. Cal.com's fixed hosts attend every meeting while the pool rotates. SavvyCal offers the same idea through an "Exclude from round robin" setting.

**Is round robin available on the free plan?**
No. On Cal.com it is a Teams feature, and Teams is also where routing forms, collective events and branding removal begin.

## Which plan to buy

Match the tier to one question: does anyone besides the host need to see or control the rotation?

A solo operator or a two-person team gets everything needed from Cal.com Individual at $0. Unlimited event types, calendar connections, workflows and payments are all there.

A team of three or more sharing inbound meetings should take Teams at $12 per user per month billed yearly. That covers the rotation, weights, fixed hosts, round robin groups and routing forms in one tier, and 14 days is enough to run a real week of bookings through it.

Go to Organizations at $28 only when sub-teams, SAML SSO, SCIM or a company subdomain are on someone's checklist. The rotation itself does not improve between Teams and Organizations.

Two things to confirm at checkout: the exact seat count for year one, because every rotating host is billable from day one, and whether your finance team is comfortable with a non-refundable annual commitment backed by a trial rather than a money-back window.

👉 [Check current Cal.com pricing and start the Teams trial](https://refer.cal.com/frvps-hb3z)
