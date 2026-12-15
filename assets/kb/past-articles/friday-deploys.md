# Yes, you can deploy on a Friday (if you can undo it in 200 ms)

*Published on the Brightlane blog, June 2026.*

"Never deploy on a Friday" is advice about rollback speed, not about the calendar. If undoing a change
takes an hour and three people, Friday is a bad day. If it takes one click, Friday is just a day.

## What makes a deploy safe
Three things: the change is behind a flag, the rollout is progressive, and someone owns the kill
switch. With all three, a bad release reaches a few users for a few minutes.

## What we learned from 1,800 teams
The teams with the fewest incidents are not the ones that deploy least. They deploy most, in
the smallest steps, and they practise rolling back.

## The honest trade-off
Progressive delivery adds process. For a two-person side project it may be overkill. For anything
with paying customers, it is cheaper than the incident.

## Try it
Set up your first kill switch: relay.brightlane.dev/start
