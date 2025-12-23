Unbotherd requires two special permissions to work. This page explains what each permission does, why it is needed, and what it does not do.

## Accessibility Service

### What it does

The Accessibility Service allows Unbotherd to detect when you open an app. When you try to open an app that belongs to a locked group, unbotherd uses this permission to redirect you away from that app.

### Why it is required

Android does not provide any other way for an app to detect which app is currently being opened. The Accessibility Service is the only method available for this functionality.

### What it does NOT do

unbotherd's Accessibility Service:

- Does NOT read what you type
- Does NOT capture passwords or sensitive input
- Does NOT record your screen
- Does NOT access the content of other apps
- Does NOT collect or transmit any data

The service only checks the name of the app being opened and compares it to your locked groups. No other information is accessed.

### How to enable

1. Open your device Settings
2. Go to Accessibility
3. Find unbotherd in the list
4. Enable the service

### How to disable

Follow the same steps above and turn off the service. Note that app blocking will not work while the service is disabled.

---

## Notification Listener

### What it does

The Notification Listener allows unbotherd to intercept notifications from apps in locked groups. These notifications are held locally and released when you unlock the group.

### Why it is required

To hold notifications until you are ready to see them, unbotherd needs permission to access incoming notifications. Without this permission, notifications would appear immediately regardless of your group settings.

### What it does NOT do

unbotherd's Notification Listener:

- Does NOT read notification content for any purpose other than holding it
- Does NOT send notifications anywhere
- Does NOT store notifications permanently
- Does NOT access notifications from apps outside your groups

Notifications are stored temporarily on your device and released or deleted when appropriate.

### How to enable

1. Open your device Settings
2. Go to Apps and notifications (or similar)
3. Find Special app access or Notification access
4. Find unbotherd and enable it

### How to disable

Follow the same steps above and turn off notification access. Notifications will no longer be held while this permission is disabled.

---

## Your privacy

Both permissions are used solely to provide the app's core functionality. unbotherd:

- Operates entirely on your device
- Does not have a server or cloud component
- Does not collect analytics or usage data
- Does not share any information with third parties

When you uninstall unbotherd, all local data is removed.

---

[Back to Home](Home) | [Previous: Scheduling](Scheduling) | [Next: Free vs Pro](Free-vs-Pro)
