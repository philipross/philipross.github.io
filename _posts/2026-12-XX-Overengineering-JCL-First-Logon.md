---
title: "How Hard Can It Be? Navigating the minefield between MDM-enabled users and Jamf Connect Login"
date: 2026-12-XX 09:00:00 +0000
description: "Spoiler: it’s not straightforward. Explore an overengineered setup showing what’s possible between MDM-enabled users and Jamf Connect Login using agents and daemons."
categories: [Mac Management, Device Onboarding]
tags: [Jamf, Jamf Setup Manager, macOS, Setup Assistant, LaunchAgents, LaunchDaemons, Self Service+, Jamf Setup Checklist]
---

I previously wrote a post on how to [retroactively activate the User channel](https://philipross.github.io/posts/Retroactively-activating-user-channel/){:target="_blank"} on macOS devices which touched on existing devices. In that post, I mentioned the:
>Firstly, we need to make sure that any new enrolments are MDM-Enabled.

That wasn't the purpose of that post, but it sent me firmly and deeply down the rabbit hole, and I wanted to write about what I'd learned and discovered.

Fair warning: this is an *incredibly* overengineered approach to this problem. Like a lot of things with Mac management, there's a number of ways you could approach a problem like this, and there are other, likely simpler ways this could be achieved.<br>
But I had fun learning more about LaunchAgents and LaunchDaemons exploring this problem, and if the only thing that's come out of it is a learning opportunity then - in my opinion - it's not entirely wasted effort.

