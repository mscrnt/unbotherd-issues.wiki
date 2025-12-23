# How App Locking Works

unbotherd helps you stay focused by preventing access to distracting apps when you need to concentrate.

## What are groups?

A group is a collection of apps that you want to control together. For example:

- A "Social" group might contain Instagram, TikTok, and Twitter
- A "Gaming" group might contain your favorite mobile games
- A "Work" group might contain Slack and email apps you want to silence after hours

Groups let you manage multiple apps with a single action instead of dealing with each app individually.

## Group states

A group can be in one of three states:

### Locked

When a group is locked:

- Apps in that group cannot be opened
- If you try to open a locked app, you will be redirected away from it
- Notifications from those apps are intercepted and held for later
- The group remains locked until you unlock it or a schedule unlocks it

### Temporarily unlocked

A temporary unlock gives you brief access to a locked group:

- Apps in the group can be opened for a limited time
- After the time expires, the group returns to the locked state
- Notifications continue to be held during a temporary unlock
- This is useful when you need quick access without fully unlocking

### Fully unlocked

When a group is fully unlocked:

- Apps in the group can be opened freely
- All held notifications are released to your notification tray
- The group stays unlocked until you lock it again or a schedule locks it

## How blocking works

When you try to open a locked app, unbotherd detects this and redirects you away from the app. This happens quickly and automatically.

The app uses Android's Accessibility Service to detect when a locked app is being opened. This is the only way for an app to provide this functionality on Android.

## Things to know

### Some apps cannot be blocked

Certain system apps and critical functions cannot be blocked. This is by design to ensure your phone remains usable.

### Blocking happens at launch

unbotherd blocks apps when you try to open them. If an app is already open when you lock a group, you may need to leave that app for the block to take effect.

### Widgets and notifications

Locking a group does not hide widgets or remove apps from your home screen. The apps are simply inaccessible when you try to open them.

---

[Back to Home](Home) | [Next: Notification Handling](Notification-Handling)
