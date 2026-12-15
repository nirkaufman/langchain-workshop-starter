# Feature flags 101: ship code without shipping features

*Published on the Brightlane blog, January 2026.*

Deploying and releasing used to be the same thing. You merged, you deployed, and every user got the
change at once. Feature flags separate the two: the code goes to production switched off, and you
decide later who sees it.

## The mechanism
A flag is a runtime check around new behaviour. The check asks Relay whether this user, team or
region should see the feature. Changing the answer does not need a deploy.

## Why teams adopt them
Smaller blast radius: roll out to 1% first and watch your dashboards. A kill switch when something
goes wrong. And trunk-based development without long-lived branches.

## The cost
Every flag is a branch in your code. Flags that stay forever become debt, so give each flag an owner
and an expiry date.

## Try it
Create your first flag in five minutes: relay.brightlane.dev/start
