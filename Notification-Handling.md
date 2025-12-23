# Notification Handling

unbotherd can hold notifications from locked apps so you are not interrupted. When you unlock the group, all held notifications are delivered at once.

## What are held notifications?

When a group is locked, notifications from apps in that group are intercepted before they reach your notification tray. These notifications are stored locally on your device until the group is unlocked.

Think of it like a mailbox that collects your mail while you are away. When you return, you get everything at once.

## When are notifications intercepted?

Notifications are held when all of the following are true:

- The app belongs to a group
- That group is currently locked
- The Notification Listener permission is enabled

If any of these conditions is not met, notifications will appear normally.

## When are notifications released?

Held notifications are released when a group is **fully unlocked**. This can happen in two ways:

### Manual unlock

When you manually unlock a group, all held notifications for that group are immediately released to your notification tray.

### Schedule unlock

When a schedule unlocks a group, held notifications are released at that time. For example, if your "Social" group is scheduled to unlock at 6 PM, any notifications that arrived during the day will appear at 6 PM.

## Temporary unlocks and notifications

During a temporary unlock, notifications continue to be held. This is intentional — a temporary unlock is meant to give you quick access to an app without being flooded by notifications.

To receive held notifications, you need to fully unlock the group.

## What happens to held notifications?

Held notifications are:

- Stored locally on your device only
- Never sent anywhere
- Released when the group is unlocked
- Deleted after they are released or when the app is uninstalled

## Things to know

### Notification timing

When held notifications are released, they appear with their original timestamps. Your phone may group them or display them differently than if they had arrived individually.

### Some notifications may not appear

A small number of notifications cannot be held due to how they are delivered by Android. Critical system notifications and some real-time notifications may still come through.

### Notification sounds

Held notifications are silent when released. You will see them in your notification tray, but they will not make sounds or vibrate.

---

[Back to Home](Home) | [Previous: How App Locking Works](How-App-Locking-Works) | [Next: Scheduling](Scheduling)
