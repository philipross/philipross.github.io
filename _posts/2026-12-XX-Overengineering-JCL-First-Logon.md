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

### A bit of background

Before I dive in, I want to set the scene in terms of my requirements.<br>
At the time of testing, we use Jamf Connect Login to create user accounts, but to also grant users perpetual admin rights based on directory group membership.

Other methods of doing privilege elevation are available, such as the temporary admin elevation contained within Self Service+ Account Management, which we may move to in the future, but for now we need this functionality to be maintained.

I also use [Jamf Setup Manager](https://github.com/jamf/Setup-Manager){:target="_blank"} to handle the configuring of my devices with standard applications, and I'm in the final throes of transitioning to [Jamf Setup Checklist](https://github.com/Jamf-Concepts/setup-checklist){:target="_blank"} for the user session customisation.

### So what am I trying to achieve?

At a high level, I wanted to update my working onboarding flow to introduce user account creation *during* Setup Assistant to ensure the user that's created is MDM-Enabled.

Currently that user is created by Jamf Connect Login, outside of Setup Assistant, so the user lacks MDM capability.

### I don't believe you, it surely can't be *that* hard!

Trust me, young Padawan, this was my thinking!<br>
At first I thought I could take my current enrolment flow, enable the user account creation during Setup Assistant, and abracadabra, alakazam, MDM-Enabled users would be the result of my enrolment configration.

Well, if Sam Raimi's Spider-Man had been written in 2026, what happened when I did that would have been the inspiration for this scene:
![J. Jonah Jameson laughing at Peter Parker](/assets/img/postImages/2026-12-XX/01-laughing.gif)

For the avoiance of doubt, the Mac/Apple/Jamf Connect is J. Jonah Jameson, and I'm Peter Parker in this scenario.

When I did this, Setup Manager progressed as I expected:
![Setup Manager Completed showing Jamf Connect Login as final action item](/assets/img/postImages/2026-12-XX/02-JSM-Completion.png)

Then I created the local account *within* Setup Assistant, as I'd hoped:
![Setup Assistant account creation pane, with details filled and creation in progress](/assets/img/postImages/2026-12-XX/03-SA-Account-Creation.png)

***BUT***.

Then I was prompted to log in *again*, which I *didn't* expect:
![Dialog over the Account Creation pane, asking me to log in again](/assets/img/postImages/2026-12-XX/04-SA-Log-in-again-prompt.png)

Selecting "Log In" took me to the Jamf Connect Login screen, and after successful log in there, I confirmed that the User Channel had not established as I was expecting.
![macOS Terminal showing there's no Managed User](/assets/img/postImages/2026-12-XX/05-No-Managed-User.png)

No screenshots of it, but I did then remove Jamf Connect Login from this flow and test again, and this "Log in again" prompt *did not* appear, and the user was created as MDM-Enabled.

<br>
Damn.

<br>
*But* on the bright side we have the smoking gun.<br>
I had genuinely thought that this would work, but it must be how the Jamf Connect Login authorization plug-in works that creates this situation.

##### So, what can I do about it?

This is where out possible paths start to diverge as there's many ways you could go here.
1. Since the user account is created during Setup Assistant, do away with Jamf Connect Login entirely
    - As I touched on earlier, that currently isn't workable to for me, but it may be in the future.
2. Install Jamf Connect Login later on, after the user has hit the desktop
    - Good option - I wanted everything to be installed on the device by the time the user hit the desktop, and unless using a `login` trigger, could require another rich UI to install Jamf Connect Login and inform the user of what's happening.
3. Install Jamf Connect Login as currently done so, but push the supporting configuration profiles later on
    - The MDM Channel for installing configration profiles is *much* faster than the binary channel for installing applications and packages, so I tested this. Unfortuantely, Jamf Connect Login still forced the user to log in again, just via *local login* and not via the IdP (because no configuration was present to point to the IdP).
4. *The `authchanger` binary*
    - This was the route I decided to pursue.


If you're reading this, I'm assuming you're already familiar with Jamf Connect Login, and the `authchanger` binary that's included in the installer pkg.<br>
If you're not, you can read more [here](https://learn.jamf.com/r/en-US/jamf-connect-documentation-current/authchanger){:target="_blank"}.

To leverage the binary's capability of turning the Jamf Connect login screen *off*, I used the *Files and Processes* payload to run the command after the Jamf Connect Login package had installed.

![Jamf Connect Login policy showing the 'run unix command' with the authchanger command to disable Jamf Connect Login](/assets/img/postImages/2026-12-XX/06-JCL-Policy.png)

Now, when Setup Manager completes, and Setup Assistant finishes, the user is taken directly to the desktop and the User channel is created successfully!

![macOS Terminal showing there is now a Managed User](/assets/img/postImages/2026-12-XX/07-Managed-User-Successful.png)


##### Okay, but what about admin rights?

Very astute of you.<br>
I mentioned earlier that the point of me using Jamf Connect Login is to make use of the OIDC User Role Settings to make some users an admin, based on directory group membership.

If I simply disable the Jamf Connect Login window, I haven't met that requirement, so we're not done yet...

Now we need to force the user to sign out, so they can sign back in again.<br>
After a bit of research, I found that you can achieve this with a `launchctl` command: `launchctl bootout gui/$(id -u <username>)`

To make it a bit more informative to the user, I put this in a Jamf Pro script wrapped in a simple [swiftDialog](https://swiftdialog.app/){:target="_blank"} window, to inform the user they were about to get logged out.

![swiftDialog pop-up that warns the user they'll be logged out](/assets/img/postImages/2026-12-XX/08-Log-out-dialog.png)

When the timer lapses, or the user clicks "OK", the `launchctl` command runs, and the user is taken back to the login screen.

***BUT***.

If we simply force the user to sign out and back in again, Jamf Connect Login is still disabled, so the IdP window won't display.<br>
So, before we initiate this command, we need to re-enable the Jamf Connect Login window via the `authchanger` binary.

So now my script becomes this:

```shell
#!/bin/zsh

## Paths
authchangerPath="/usr/local/bin/authchanger"
dialogPath="/usr/local/bin/dialog"

## Functions
 is_valid_path(){
  if [[ -z "$1" ]]; then
    echo "Usage: is_valid_path <path>" >&2
    return 2
  fi
  if [[ -e "$1" ]]; then
    echo "Path: ${1} is present"
    return 0
  else
    echo "Path: ${1} is missing"
    return 1
    fi
}

## User check
# get the currently logged in user
currentUser=$( echo "show State:/Users/ConsoleUser" | scutil | awk '/Name :/ { print $3 }' )

# global check if there is a user logged in
if [ -z "$currentUser" -o "$currentUser" = "loginwindow" ]; then
  echo "no user logged in, cannot proceed"
  exit 1
fi
# now we know a user is logged in

# get the current user's UID
uid=$(id -u "$currentUser")

## Dialog setup
dialogOptions=(
    --title none
    --message "You must log in again to complete device set up. You will be logged out when the timer ends, or when you click 'OK' "
	--icon SF=arrow.counterclockwise.square
    --button1text OK
    --messagealignment left
    --messageposition centre
    --quitkey E
    --timer 20
    --ontop
    --moveable
    --mini
)

if ! is_valid_path $authchangerPath; then
  Echo "authchanger is missing. Not proceeding to force log out. Exiting failure"
  exit 1
else
  Echo "Authchanger found. Proceeding to log user out"
  "$dialogPath" ${dialogOptions[@]}
  Echo "User is: ${currentUser}"
  launchctl bootout gui/$uid
  exit 0
fi
```
Now when the user is logged out, they're met with the Jamf Connect Login screen, instead of the native macOS Logon screen.

Success.png!


#### Doesn't sound too tricky, what's all the fuss about?

But wait...there's more!

Because the user isn't signin in through Jamf Connect Login, I then found that the macOS Account Management through Self Service+, formerly called Jamf Connect, was prompting the user to log in when they hit the desktop.

Once they were logged out and had signed back in through the Jamf Connect Login IdP, this prompt went away.

So to smooth the process even more, I set about trying to suppress that for the user, given it would ultimately go away once the full sign in had been completed.

This prompt is driven by the `com.jamf.connect` LaunchAgent which is configured with `KeepAlive` as `True`, so simply quitting the Self Service+ Application would bring the prompt back when it relaunches.<br>
I do want this relaunch behaviour once the set up is complete, so I can't just bin off the LaunchAgent entirely.

The only way to temporarily prevent it from relaunching is to unload the LaunchAgent, and then quit the application.<br>
The LaunchAgent is also configured with `RunAtLoad` being `True`, so it will reload itself when the user signs in again through Jamf Connect Login.


##### The context challenge

Because it's a Launch*Agent*, it runs in context of the logged in user.<br>
This means we will have to wait for the LaunchAgent to...well...*launch* before we can unload it from the users' session, and suppress the prompts.

Helpfully, Jamf Pro has a `login` policy trigger which we can use to run a script


# Capture a recording of the login with the delay between the login script booting out the launchagent and killing Jamf Connect.
Then transition into discussing Launchd workarounds.

# Prevent JSC Launching
# Prevent JC log in showing
# Re-trigger JSC at the appropriate time

