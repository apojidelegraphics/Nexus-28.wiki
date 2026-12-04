# Troubleshooting

## Nexus can't see my screen (Mac)

After an update, macOS can stop trusting Nexus for Screen Recording even though the switch still looks on.

1. When Nexus says it can't see your screen, click **Fix it**. (Or run `tccutil reset ScreenCapture com.apojidelegraphics.nexus` in Terminal.)
2. In the window that opens (**System Settings → Privacy & Security → Screen & System Audio Recording**), turn **Nexus '28** back on.
3. Quit and reopen Nexus.

If it still doesn't work, remove Nexus '28 from that list with **−**, add it back with **+**, and reopen Nexus.

## A blue icon with a number appeared in my menu bar (macOS 27.3)

That's macOS's **App Control** indicator: it shows when an app controls another app (Nexus does when it looks at your screen, uses App actions or Watch & guide me). It's harmless. To hide just the icon on macOS 27.3 beta 3 and later, run these in Terminal, then log out and back in:

```
defaults write com.apple.liveactivitiesd AppAuthorizationRecords -dict-add com.apple.accessibility.AXVisualSupportAgent -int 0
defaults -currentHost write com.apple.accessibility.AXVisualSupportAgent "NSStatusItem VisibleCC Item-0" -bool false
```

To bring it back, run the same commands with `1` and `true`. Hiding it changes no permissions.

## N28C says my computer is offline

- Make sure Nexus is open on your computer and you're signed in to the same account on both.
- Your computer checks in every 2 minutes (every 15 seconds while N28C's Command Center is open), and right after it wakes up or gets back online. N28C waits 5 minutes before calling it offline.
- With more than one computer, tap the computer name at the top of N28C and pick **Auto** or the one that's on.

## "Hey Nexus" doesn't hear me

- **Settings → Voice**: make sure Hey Nexus is on. The panel shows what it last heard and how sure it was.
- **Mac**: allow Microphone and Speech Recognition for Nexus '28 in **System Settings → Privacy & Security**.
- **Windows**: it listens with Nexus speech (sign in, or add a Groq or OpenAI key). **Copy diagnostics** helps when you report it.
- Lyte and Solis are often heard as "light" and "solace": say **"Hey Lyte"**, not just "Lyte".

## The Morning Brief is missing parts

The brief notes what it couldn't include at the bottom. Common fixes:
- **Weather**: set your city in **Settings → Personal**.
- **Calendar / reminders**: turn on Apple Calendar and Reminders in **Settings → Connectors**.
- **Headlines**: pick topics in **Settings → Routines → Morning Brief**.

## Nexus says I'm out of free chats

The free Nexus key has a daily allowance per agent. Flash is unlimited on Standard and Plus plans, and Pro and Max make everything unlimited. Or add your own key in **Settings → Models & keys**.

## An update didn't install

Nexus checks for updates on start and every few hours. **Settings → General → Updates → Check now**, or download the newest version from the [releases page](https://github.com/apojidelegraphics/Nexus-28/releases/latest) and install it over the old one. Your chats and settings stay.

## Something crashed

With **Crash reports** on (**Settings → General**), the Apoji Team already got the error (never your chats, keys or files). To tell us more, use **Settings → General → Feedback** or [open an issue](https://github.com/apojidelegraphics/Nexus-28/issues).

## Still stuck?

Ask any agent: "how do I …?" questions are answered from Nexus's own guide. Or read the [illustrated user guide](https://apojidelegraphics.github.io/Nexus-28/guide/).

---
<sub>Nexus '28 4.8.4 · Apoji Delegraphics · This page is made from the app itself and updated with every release.</sub>
