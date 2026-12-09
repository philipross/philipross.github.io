---
title: "How Hard Can It Be? Navigating the minefield between MDM-Enabled users and Jamf Connect Login"
date: 2026-12-09 08:00:00 +0000
description: "Spoiler: it’s not straightforward. Explore an overengineered setup showing what’s possible between MDM-Enabled users and Jamf Connect Login using agents and daemons."
categories: [Mac Management, Device Onboarding]
tags: [Jamf, Jamf Setup Manager, macOS, Setup Assistant, LaunchAgents, LaunchDaemons, Self Service+, Jamf Setup Checklist]
---

I previously wrote a post on how to [retroactively activate the User channel](https://philipross.github.io/posts/Retroactively-activating-user-channel/){:target="_blank"} on macOS devices which touched on existing devices. In that post, I mentioned:
>Firstly, we need to make sure that any new enrolments are MDM-Enabled.

That wasn't the purpose of that post, but it sent me firmly and deeply down the rabbit hole, and I wanted to write about what I'd learned and discovered.

Fair warning: this is an *incredibly* overengineered approach to this problem. Like a lot of things with Mac management, there's a number of ways you could approach a problem like this, and there are likely simpler ways this could be achieved.<br>
But I had fun learning more about LaunchAgents and LaunchDaemons exploring this problem, and if the only thing that's come out of it is a learning opportunity then - in my opinion - it's not entirely wasted effort.

### A bit of background

Before I dive in, I want to set the scene in terms of my requirements.<br>
At the time of testing, I use Jamf Connect Login to create user accounts, but to also grant users perpetual admin rights based on directory group membership.

Other methods of doing privilege elevation are available, such as the temporary admin elevation contained within Self Service+ Account Management, which I may move to in the future, but for now I need this functionality to be maintained.

I also use [Jamf Setup Manager](https://github.com/jamf/Setup-Manager){:target="_blank"} to handle the configuring of my devices with standard applications, and I'm in the final throes of transitioning to [Jamf Setup Checklist](https://github.com/Jamf-Concepts/setup-checklist){:target="_blank"} for the user session customisation.

### So what am I trying to achieve?

At a high level, I wanted to update my working onboarding flow to introduce user account creation *during* Setup Assistant to ensure the user that's created is MDM-Enabled.

Currently that user is created by Jamf Connect Login, outside of Setup Assistant, so the user lacks MDM capability.

### I don't believe you, it surely can't be *that* hard!

Trust me, young Padawan, this was my thinking!<br>
At first I thought I could take my current enrolment flow, enable the user account creation during Setup Assistant, and abracadabra, alakazam, MDM-Enabled users would be the result of my enrolment configuration.

Well, if Sam Raimi's Spider-Man had been written in 2026, what happened when I did that would have been the inspiration for this scene:<br>
![J. Jonah Jameson laughing at Peter Parker](/assets/img/postImages/2026-12-09/01-laughing.gif)

For the avoidance of doubt, the Mac/Apple/Jamf Connect is J. Jonah Jameson, and I'm Peter Parker in this scenario.

When I did this, Setup Manager progressed as I expected:
![Setup Manager Completed showing Jamf Connect Login as final action item](/assets/img/postImages/2026-12-09/02-JSM-Completion.png)

Then I created the local account *within* Setup Assistant, as I'd hoped:
![Setup Assistant account creation pane, with details filled and creation in progress](/assets/img/postImages/2026-12-09/03-SA-Account-Creation.png)

***BUT***.

Then I was prompted to log in *again*, which I *didn't* expect:
![Dialog over the Account Creation pane, asking me to log in again](/assets/img/postImages/2026-12-09/04-SA-Log-in-again-prompt.png)

Selecting "Log In" took me to the Jamf Connect Login screen, and after successful log in there, I confirmed that the User Channel had not established as I was expecting.
![macOS Terminal showing there's no Managed User](/assets/img/postImages/2026-12-09/05-No-Managed-User.png)

No screenshots of it, but I did then remove Jamf Connect Login from this flow and test again, and this "Log in again" prompt *did not* appear, and the user was created as MDM-Enabled.

<br>
Damn.

<br>
*But* on the bright side I have the smoking gun.<br>
I had genuinely thought that this would work, though I’m treating the extra prompt as observed behaviour here rather than digging into the authorisation plug-in internals.

##### So, what can I do about it?

This is where our possible paths start to diverge as there are many ways you could go here.
1. Since the user account is created during Setup Assistant, do away with Jamf Connect Login entirely
    - As I touched on earlier, that currently isn't workable for me, but it may be in the future.
2. Install Jamf Connect Login later on, after the user has hit the desktop
    - Good option - I wanted everything to be installed on the device by the time the user hit the desktop, and unless using a `login` trigger, could require another rich UI to install Jamf Connect Login and inform the user of what's happening.
3. Install Jamf Connect Login as currently done, but push the supporting configuration profiles later on
    - The MDM Channel for installing configuration profiles is *much* faster than the binary channel for installing applications and packages, so I tested this. Unfortunately, Jamf Connect Login still forced the user to log in again, just via *local login* and not via the IdP (because no configuration was present to point to the IdP).
4. *The `authchanger` binary*
    - This was the route I decided to pursue.


If you're reading this, I'm assuming you're already familiar with Jamf Connect Login, and the `authchanger` binary that's included in the installer pkg.<br>
If you're not, you can read more [here](https://learn.jamf.com/r/en-US/jamf-connect-documentation-current/authchanger){:target="_blank"}.

To leverage the binary's capability of turning the Jamf Connect login screen *off*, I used the *Files and Processes* payload to run the command after the Jamf Connect Login package had installed.

![Jamf Connect Login policy showing the 'run unix command' with the authchanger command to disable Jamf Connect Login](/assets/img/postImages/2026-12-09/06-JCL-Policy.png)

Now, when Setup Manager completes, and Setup Assistant finishes, the user is taken directly to the desktop and the User channel is created successfully!

![macOS Terminal showing there is now a Managed User](/assets/img/postImages/2026-12-09/07-Managed-User-Successful.png)


##### Okay, but what about admin rights?

Very astute of you.<br>
I mentioned earlier that the point of me using Jamf Connect Login is to make use of the OIDC User Role Settings to make some users an admin, based on directory group membership.

If I simply disable the Jamf Connect Login window, I haven't met that requirement, so I'm not done yet...

Now I need to force the user to sign out, so they can sign back in again.<br>
After a bit of research, I found that you can achieve this with a `launchctl` command:<br>
`launchctl bootout gui/$(id -u <username>)`

To make it a bit more informative to the user, I put this in a Jamf Pro script wrapped in a simple [swiftDialog](https://swiftdialog.app/){:target="_blank"} window, to inform the user they were about to get logged out.<br>
To avoid a potentially lengthy delay for this script to trigger on the next Jamf Pro check-in event, I configured this policy to run on the `Login` trigger.

![swiftDialog pop-up that warns the user they'll be logged out](/assets/img/postImages/2026-12-09/08-Log-out-dialog.png)

When the timer lapses, or the user clicks "OK", the `launchctl` command runs, and the user is taken back to the login screen.

***BUT***.

If I simply force the user to sign out and back in again, Jamf Connect Login is still disabled, so the IdP window won't display.<br>
So, before I initiate this command, I need to re-enable the Jamf Connect Login window via the `authchanger` binary.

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

Because the user isn't signing in through Jamf Connect Login, I then found that the macOS Account Management through Self Service+, formerly called Jamf Connect, was prompting the user to log in when they hit the desktop.

Once they were logged out and had signed back in through the Jamf Connect Login IdP, this prompt went away.

So to smooth the process even more, I set about trying to suppress that for the user, given it would ultimately go away once the full sign in had been completed.

This prompt is driven by the `com.jamf.connect` LaunchAgent which is configured with `KeepAlive` as `True`, so simply quitting the Self Service+ Application would bring the prompt back when it relaunches.<br>
I do want this relaunch behaviour once the set up is complete, so I can't just bin off the LaunchAgent entirely.

The only way to temporarily prevent it from relaunching is to unload the LaunchAgent, and then quit the application.<br>
The LaunchAgent is also configured with `RunAtLoad` being `True`, so it will reload itself when the user signs in again through Jamf Connect Login.


##### The context challenge

Because it's a Launch*Agent*, it runs in context of the logged in user.<br>
This means I will have to wait for the LaunchAgent to...well...*launch* before I can unload it from the users' session, and suppress the prompts.

Given I'm already using the script above with the `Login` trigger, I can add in some extra lines to unload the LaunchAgent, and quit the app to take the prompt away.

I added the following lines into my script above (even though account management lives in Self Service+, the underlying process inside `/Applications/Self Service+.app/Contents/MacOS/` is still named `Jamf Connect`):

```shell
...
# get the current user's UID
uid=$(id -u "$currentUser")

# bootout JC LaunchAgent
launchctl bootout gui/$uid /Library/LaunchAgents/com.jamf.connect.plist 
killall "Jamf Connect"

## Dialog setup
...
```

Success.png?

Well, not quite.

This does work, but, because the Login prompt is driven by a LaunchAgent, there's a delay between that application being launched, and the script from Jamf Pro to suppress it being executing on the login trigger, so the UX ends like this:

{%
  include embed/video.html
  src='/assets/img/postImages/2026-12-09/09-Script-closing-Jamf-Connect.mp4'
  types='mov'
  title='User experience when script triggered on Login trigger'
  autoplay=true
  loop=true
  muted=true
%}

Oh boy is that pretty rubbish!


#### So what are we going to do about it?

Given the login prompt is launched by a LaunchAgent, I wondered if I could trigger a script via a custom LaunchAgent, which would execute the actions on the device instead of the script being delivered from Jamf Pro each time, which might speed up the time it takes to execute and in turn improve the UX.

I'd never written my own LaunchAgent or LaunchDaemon before, so this was pretty daunting.<br>
I did have some fabulous help from:
* [Simon Andersen](https://github.com/macsimom){:target="_blank"}
* William Smith, aka [talkingmoose](https://github.com/talkingmoose){:target="_blank"}
* [Armin Briegel](https://github.com/scriptingosx){:target="_blank"}

Gentlemen, your help here is very much appreciated!

<br>

In its simplest form, a LaunchAgent is used by `launchd` to automatically run a background task - which in this case is a script - in the context of the *logged in user*.

I already have much of the script content, because I've delivered this already -  successfully -  via Jamf Pro, and now I want to move it to be run *on device* triggered by `launchd`.

Because I only want this to run on the first time the user ever logs into the device, I also want to try and make it self-destructive, as much as possible, which I'll touch on shortly.

I pulled together this plist to configure the LaunchAgent to call the script:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">

<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.org.first-logon</string>
    <key>AbandonProcessGroup</key>
    <true/>
    <key>ProgramArguments</key>
    <array>
        <string>/Library/Application Support/Org/ORG-first-logon.sh</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
</dict>
</plist>
```
{: file='com.org.first-logon'}

I then also cleaned up the script to look like this:

```shell
#!/bin/zsh

export PATH=/usr/bin:/bin:/usr/sbin:/sbin

# User info

CURRENT_USER=$( echo "show State:/Users/ConsoleUser" | scutil | awk '/Name :/ { print $3 }' )
CURRENT_UID=$(id -u $CURRENT_USER)
HOME_DIR=$(/usr/libexec/PlistBuddy -c "print :dsAttrTypeStandard\:NFSHomeDirectory:0" /dev/stdin <<< $(dscl -plist . read /Users/$CURRENT_USER NFSHomeDirectory))

# Filepaths

FLAG_FILE_DIRECTORY="$HOME_DIR/Library/Application Support/FirstLogon/" # folders end with '/'
FLAG_FILE_NAME=".ORGFirstLogonDone" # file names have no '/'
FLAG_FILE="$FLAG_FILE_DIRECTORY/$FLAG_FILE_NAME"
# multiple slashes in a file path don't hurt. add them for clarity and safety
JC_PLIST_PATH="/Library/LaunchAgents/com.jamf.connect.plist"
ORG_PLIST_PATH="/Library/LaunchAgents/com.org.first-logon.plist"
ORG_PLIST_LABEL=$(/usr/libexec/PlistBuddy -c "print 'Label'" $ORG_PLIST_PATH)


# Check for flag file. If found, gracefully exit and do not complete.

if [[ -e $FLAG_FILE ]];then
  echo "Flag file found at $FLAG_FILE. Exiting"
  exit 0
fi

# Execute command to unload Jamf Connect LaunchAgent

if ! launchctl bootout gui/$CURRENT_UID $JC_PLIST_PATH; then
		echo "error unloading $JC_PLIST_PATH"
		exit 2
fi

launchctl disable gui/$CURRENT_UID/$ORG_PLIST_LABEL

# Create flag file to show execution complete
mkdir $FLAG_FILE_DIRECTORY
touch $FLAG_FILE

# --------------
# Unload this LaunchAgent

if ! launchctl bootout gui/$CURRENT_UID $ORG_PLIST_PATH; then
		echo "error unloading $ORG_PLIST_PATH"
		exit 3 # use different exit codes for different failure states, so you can tell them apart
fi

# Exit immediately so the background process can clean up without being blocked
exit 0
```
{: file='first-logon-agent.sh'}

I wrapped this into a pkg, and configured it to install through Setup Manager after Jamf Connect Login.<br>
Because it's a Launch*Agent* and is installed before there's an active user session, there is no requirement to bootstrap the LaunchAgent at the time of install, it will get automatically picked up by the login process along with all other LaunchAgents.

So, does that work?

{%
  include embed/video.html
  src='/assets/img/postImages/2026-12-09/10-launch-agent-suppressing-dialog.mp4'
  types='mov'
  title='User experience when script triggered by LaunchAgent'
  autoplay=true
  loop=true
  muted=true
%}

Success.png confirmed!


##### Self Destruction

I mentioned I want this to be self destructive.
Not only because I only want this to run once, on the first login of the assigned user, but because without it the user would get a notification for the `Login Item` that the LaunchAgent adds, and if this process wasn't stupidly convoluted enough, I didn't want to go about adding a Managed Login Item for this!

Because it's a Launch*Agent*, it's running with the logged in user permissions.<br>
Because I only want *some* of my users to be Admins, the ADE configuration is creating users as Standard Users, and then Jamf Connect Login is elevating to admin where permitted.

So, this means that when this LaunchAgent runs, no users will have Admin permissions, and so won't be able to remove the plist from the `/Library/LaunchAgents/` directory due to insufficient rights.

To handle that, there's two avenues.
1. Drop a flag file at some point in the process that can be picked up by a Jamf Extension Attribute, and run the clean up with a Jamf Policy, which will run with root permissions.
2. Transition this process to a Launch*Daemon*, which will run as root, and therefore have permission to remove the necessary files.

For option 1, I did add the flag file creation into the script already, dropping a file at `~/Library/Application Support/FirstLogon/.ORGFirstLogonDone`, which can then be picked up by the Extension Attribute, and targeted with a separate clean-up policy.<br>
This works, but it doesn't alleviate the issue of the Login Items notification, because it will rely on an inventory update to populate the Extension Attribute value, and then a subsequent check-in to execute the clean-up policy.

<br>
So that brings us to a LaunchDaemon.

The LaunchDaemon is broadly the same as the LaunchAgent, with some minor tweaks to the script, and installer pkg.

Firstly, as LaunchDaemons automatically load at system boot, I need to bootstrap the LaunchDaemon in the pkg postinstall script because there's no reboot action due to take place between this installing, and my need for it to trigger.<br>
I did that with this:

```shell
#!/bin/sh

launchctl bootstrap system /Library/LaunchDaemons/com.org.first-logon.daemon.plist
```
{: file='postinstall'}

As a result of this the LaunchDaemon will start to execute the script immediately, so I need to also consider delaying execution of the important parts until the right moment - aka, when the Self Service+ process is running.<br>

Initially I tried to use `launchctl list | grep com.jamf.connect`, because when I'm in my user session, this returns when the Self Service+ Menu Bar icon is active.

But this didn't work.

I'd forgotten that LaunchDaemons are running with `root`, and when switching to the root user in terminal, the same command returns the Jamf Connect Launch*Daemons* which would mean my script would continue prematurely.

![macOS Terminal showing the launchctl command output when running as the user, and then the same output when running as root](/assets/img/postImages/2026-12-09/11-launchctl-command-as-user-and-root.png)

Instead, I'll watch for the presence of the "Jamf Connect" process using `pgrep`

```shell
#!/bin/zsh

export PATH=/usr/bin:/bin:/usr/sbin:/sbin

# Filepaths
JC_PLIST_PATH="/Library/LaunchAgents/com.jamf.connect.plist"
ORG_DAEMON_PATH="/Library/LaunchDaemons/com.org.first-logon.daemon.plist"
ORG_DAEMON_LABEL=$(/usr/libexec/PlistBuddy -c "print 'Label'" $ORG_DAEMON_PATH)
SCRIPT_PATH="$(/usr/libexec/PlistBuddy -c "print ':ProgramArguments:0'" $ORG_DAEMON_PATH)"

# Wait for Jamf Connect process to launch
JAMFCONNECTPROCESS="Jamf Connect"

while ! pgrep $JAMFCONNECTPROCESS
do
    echo "Jamf Connect process not running yet. Waiting..."
    sleep 1
done

# User info
CURRENT_USER=$( echo "show State:/Users/ConsoleUser" | scutil | awk '/Name :/ { print $3 }' )
CURRENT_UID=$(id -u $CURRENT_USER)
HOME_DIR=$(/usr/libexec/PlistBuddy -c "print :dsAttrTypeStandard\:NFSHomeDirectory:0" /dev/stdin <<< $(dscl -plist . read /Users/$CURRENT_USER NFSHomeDirectory))

# Execute command to unload Jamf Connect LaunchAgent
if ! launchctl bootout gui/$CURRENT_UID $JC_PLIST_PATH; then
	echo "error unloading $JC_PLIST_PATH"
	exit 2
fi

# --------------
# Unload this LaunchDaemon

rm -f $ORG_DAEMON_PATH
rm -f $SCRIPT_PATH
echo "Goodbye, cruel world..."
launchctl bootout system/$ORG_DAEMON_LABEL
```
{: file='first-logon-daemon.sh'}

Fundamentally, this does the same thing, but the script deletes its own plist, it removes the script file, and also unloads the LaunchDaemon with `launchctl bootout`.<br>

This ensures there's nothing from this process left on the client that could re-trigger, nor could it be manipulated for nefarious purposes.

#### Jamf Setup Checklist

At the top of this post I mentioned that Jamf Setup Checklist is also a requirement I wanted to use, and so far the discussion and screenshots/recordings don't show it in use. This is deliberate for the purposes of this post, and reintroducing it adds additional, albeit similar challenges.

Jamf Setup Checklist *also* triggers with a LaunchAgent, but I'm dealing with this is slightly different to how I dealt with the Self Service+ sign-in prompt as it works slightly differently.<br>
When the LaunchAgent launches the Welcome.app, the application checks for the presence of a `true` value for the `completed` key, in the preference domain of the Welcome.app - `com.jamf.setup.welcome`

If it's `true`, the app doesn't launch. That gives me an easy way to hold Setup Checklist back before the first login and let it run after the user logs back in via Jamf Connect Login.

I've also taken the opportunity to do some tidying up, removing the `authchanger` command from the Jamf Connect Login policy, and adding it to the policy that's installing my custom LaunchDaemon pkg.

This policy now:
1. Installs the First Logon LaunchDaemon
2. Disables the Jamf Connect Login screen to prevent it breaking the MDM status of the user at Setup Assistant
3. Writes the required key that prevents Jamf Setup Checklist from launching on the first logon.

![Jamf Pro policy showing the LaunchDaemon installer package, then the unix commands to disable Jamf Connect Login, and to prevent Setup Checklist launching](/assets/img/postImages/2026-12-09/12-Final-Actions-policy.png)


#### Neat, but...Jamf Setup Checklist *never* launches..

Ah yes, much like the re-enablement of the Jamf Connect Login window, we do need to 'undo' the work we did to prevent it launching initially, to allow it to launch after the user has been logged out, and logged back in through Jamf Connect Login.

Bear with me, we're almost there!

Because the key has been written in the `/Library/Preferences/` directory, it's going to need Admin permissions to modify, or delete it.

Handily, I'm already running a policy on login that re-enables Jamf Connect Login, so I can modify the script that calls to also re-enable Jamf Setup Checklist.

I modified the script again adding the below:

```shell
...
killall "Jamf Connect"

runAsUser() {  
  if [ "$currentUser" != "loginwindow" ]; then
    launchctl asuser "$uid" sudo -u "$currentUser" "$@"
  else
    echo "no user logged in"
    # uncomment the exit command
    # to make the function exit with an error when no user is logged in
    # exit 1
  fi
}

# Mark JSC as incomplete, prompting launch.
/usr/bin/defaults delete /Library/Preferences/com.jamf.setup.welcome.plist
runAsUser /usr/bin/defaults write com.jamf.setup.welcome completed -bool NO

## Dialog setup
...
```

## There we have it!

Success.png.final.v7.use-this.png!

So now I have a process that does the following:
1. Creates the user during Setup Assistant, making them MDM-Enabled
2. Installs all of my base applications through Jamf Setup Manager, including Jamf Connect Login
3. Disables the Jamf Connect Login screen to preserve MDM capability of the user
4. Suppresses the Self Service+ login prompts on initial login
5. Also suppresses the initial launch of Jamf Setup Checklist
6. Re-enables the Jamf Connect Login screen
7. Re-enables Jamf Setup Checklist so it can launch on the next login
8. Forcefully logs the user out, so they can sign in through IdP
9. Jamf Connect Login handles the admin role provisioning

And after all that, the user can complete their onboarding experience in Jamf Setup Checklist after the Hokey Cokey of their device setup.


## Am I going to use this?

Not.<br>
A.<br>
Chance.<br>

I'm 100% serious.<br>
After all this work, I decided that this is just not sustainable long term, and even though it's as good a user experience as it could be (in my opinion) it's still pretty poor.

If I were going to use it, I'd want to refine the order of operations. Combining on-device scripts triggered by a LaunchDaemon with separate scripts on a Jamf Pro `Login` trigger means we're flirting dangerously close to race-condition territory. Since this isn't actually going to be used, there's little extra to gain by polishing it further.

I did reach out to a couple of people at Jamf to see if there was anything I'd missed, and thankfully they didn't find anything else.

The only option that I'm left with now is to consider migrating to Platform Single Sign-On, which I'm currently exploring.<br>
It's not possible today, but hopefully one day *soon*™️!

<br>

#### So, was this a massive waste of time?

I don't think so, not wholly anyway.<br>
I'm a kinesthetic learner, and this has afforded me the opportunity to learn much more about LaunchAgents, LaunchDaemons, and flexed the logical thinking and development muscles in my brain a little bit.

I enjoyed the process, and as a bonus it's put some arrows in my quiver of knowledge.


<br>
If you made it this far, thanks for bearing with me!<br>
If you found a different solution to this pain point, I'd love to hear about it, so shoot me a DM on the [Mac Admins](https://www.macadmins.org/){:target="_blank"} Slack!

