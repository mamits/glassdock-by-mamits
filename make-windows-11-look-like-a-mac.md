# How to make Windows 11 look like a Mac (2026)

A practical guide in four parts. Part 1 uses Windows settings and installs nothing. Part 2 covers open source and single-purpose tools. Part 3 explains theme patchers and skin packs, and why we keep them off a main PC. Part 4 uses GlassDock by MaMITs.

Who is writing: we're MaMITs, and GlassDock by MaMITs is our app. Read Part 4 with that in mind and test the other parts on your own machine. This repository contains help pages and no source code.

A note on names. People search for our app as "Glass Dock" too, in two words. GlassDock by MaMITs is not connected with Glass Dock by Nixouuu, a separate app by another developer: https://github.com/Nixouuu

Facts last checked on 23 December 2026.

## Which route should you take?

Take Part 1 if you want a calm desktop and no new software, and add Part 4 if you also want a Dock, a top menu bar and glass panels. Parts 2 and 3 suit people who enjoy assembling and maintaining a setup.

| Route | What you get | Touches system files? | After a Windows update | Undo |
|---|---|---|---|---|
| Windows settings | Clean desktop, no Dock, no menu bar | No | Keeps working | Change the settings back |
| Single-purpose tools | One part each, combined by you | Varies, check each tool | Each tool updates separately | Uninstall each one |
| Skin packs that swap icon files | Close in screenshots | Yes | Not guaranteed | The pack's uninstaller or a restore point |
| Theme patcher plus unsigned style | Window frames and buttons change too | The patcher we read says no, but the style signature check is removed | Plan to patch again after feature updates | Remove the patch or use a restore point |
| One Store app (ours) | Dock, menu bar, search, glass. Other apps' insides stay Windows | No | The Store updates it | Quit or uninstall |

## Part 1: What can Windows 11 do with nothing installed?

Five settings give you a quiet, centred desktop in about five minutes. You won't have a Dock or a top menu bar at the end of it.

1. **Check the taskbar is centred.** That's the Windows 11 default. If it was moved, go to Settings, Personalisation, Taskbar, Taskbar behaviours.
2. **Hide the taskbar until needed.** Same page, tick "Automatically hide the taskbar".
3. **Set the mode and accent.** Settings, Personalisation, Colours. Choose light or dark, then an accent colour. Soft blue or graphite sits closest to the look you're after.
4. **Set one wallpaper.** Settings, Personalisation, Background. Use your own photo or one you have the right to use.
5. **Hide desktop icons.** Right-click the desktop, View, untick "Show desktop icons". The files stay where they are.

To undo, reverse each setting. Nothing needs uninstalling.

## Part 2: Which open source and single-purpose tools are worth a look?

Several are, and each covers one piece. You pick the pieces, install them separately and keep them updated separately.

Descriptions below come from each tool's own page, as we read them on 23 December 2026.

1. **TranslucentTB.** Makes the Windows taskbar see-through and does nothing else. It's on the Microsoft Store. If a glassy taskbar is all you're after, stop here.
2. **Seelen UI.** An open source desktop environment with a dock, a launcher, tiling windows and flyouts. Distributed through its own site and GitHub. A good fit if you like tiling.
3. **Rainmeter.** Widgets and skins you assemble by hand, from rainmeter.net. It rewards patience.
4. **Winstep Nexus.** A dock, and a dock alone, with a long history. From winstep.net.
5. **MyDockFinder.** A dock and a top bar, available on Steam. Take care with the download address: according to windowstan.com, a site with a similar address is not the vendor's.
6. **Windhawk mods.** Many guides point to Windhawk and its community-written mods. We haven't tested them, so we won't describe what individual mods change. Read each mod's page and run the checklist further down before you enable one.

GitHub is not the risk here. Plenty of projects hosted on it are careful and well kept. The risk is the route a file takes to reach you, which Part 3 and the checklist deal with.

To undo, uninstall each tool the way it was installed.

## Part 3: Why do full Mac themes need a patcher?

Windows accepts themes that Microsoft has signed, and no others. A deeper Mac theme is an unsigned visual style, so a patcher has to stop Windows checking that signature before the style will load.

1. **Read what the patcher says about itself.** [SecureUxTheme](https://github.com/namazso/SecureUxTheme) states that it "removes signature verification of styles in Windows" and also "No system file modifications". Its FAQ includes an entry for PCs that are "login looping". The project is open about what it does, which we respect.
2. **Know what skin packs do.** A pack that replaces icon files changes Windows system files. Those are the files updates and repair tools care about.
3. **Make a restore point first.** [GeekBlog's walkthrough](https://geekblog.net/how-to-guides/windows-11-look-like-macos/) of this route labels it advanced, tells you to create a restore point, and warns that feature updates mean patching again.
4. **Use a spare PC.** That's our own advice. We wouldn't run this on the laptop we do banking on.

To undo, remove the patch or return to the restore point.

## Part 4: How do you get the Mac look with GlassDock by MaMITs?

Install it from the Microsoft Store, answer the setup questions, then configure the Dock, the glass and a few keys. Plan for ten minutes.

![The glass Dock of GlassDock by MaMITs on a Windows 11 desktop](images/glassdock-by-mamits-dock-windows-11.jpg)

1. **Install.** Open the [Microsoft Store listing](https://apps.microsoft.com/detail/9N34GPHDN0ZH), confirm the publisher is MaMITs and press Install. Requires Windows 11, 64-bit.
2. **Start it from the Start menu.** The desktop is unchanged at this point.
3. **Go through first-run setup.** Each proposed change is listed separately, such as hiding the taskbar or applying a wallpaper. Accept or decline each, then press Finish.
4. **Place the Dock.** Bottom edge for the Mac arrangement. Drag in the apps you open every day.
5. **Pick the glass.** Settings offers clear glass with light bending at the edges, or frosted. Adjust the clarity slider for your wallpaper. Glass pointers are optional.
6. **Learn the keys.** Alt+Space for Quick Search. A tap on the Windows key for the App Grid. Win+Tab for the card view of all windows.
7. **Add previews.** In GlassDock Files, select a file and press Space. Photos, videos, music, PDF and text show without opening an app.
8. **Add gestures and corners if you have the hardware.** Three and four finger swipes need a precision touchpad. Hot Corners work with a mouse.
9. **Turn off what you don't use.** Each feature has a switch. Running just the Dock and menu bar is a normal setup.

To undo, quit GlassDock. The taskbar, wallpaper, light or dark mode and pointers go back to their earlier state. For full removal, uninstall it like any Store app.

![GlassDock Files, the file manager in GlassDock by MaMITs](images/glassdock-by-mamits-files.jpg)

![Trackpad gestures and Hot Corners settings in GlassDock by MaMITs](images/glassdock-by-mamits-gestures-hot-corners.jpg)

### How do Mac features map to GlassDock?

Most of the desktop-level ones have a counterpart with a different name.

| On a Mac | In GlassDock | How to open |
|---|---|---|
| Dock | Dock | Always on screen, or auto hide |
| Menu bar | Glass menu bar | Top of the main screen |
| Spotlight | Quick Search | Alt+Space |
| Launchpad | App Grid | Tap the Windows key |
| Mission Control | Card view, or All Windows | Win+Tab, or a touchpad swipe |
| Spaces | Spaces | Win+Ctrl+1 to 9 |
| Quick Look | Spacebar Preview | Space in GlassDock Files |
| Finder | GlassDock Files | The app's own file manager |
| Hot Corners | Hot Corners | Pointer into a corner |

A longer version of this part, with screenshots, is on [our site](https://glassdock.in/blog/macos-theme-for-windows-11/). What the app may access is listed on the [permissions page](https://glassdock.in/app-permissions/).

## What should you check before installing any of these?

Check the maker, the single download source, what the tool changes and how it's removed. This applies to our app as much as to the others.

1. Is there a named person or company with a website and a contact address?
2. Is there one clear download source? If several sites claim to be the home, be suspicious.
3. Does the tool's page say whether it changes system files or signature checks?
4. Is the removal procedure written down?
5. Does it ask for the microphone, the camera or administrator rights, and can you see why?
6. When was it last updated?

Stop if a page tells you to paste a command into PowerShell, or to switch off SmartScreen or Defender during install. In November 2026 a researcher reported [215 fake GitHub repositories](https://atlabyte.com/en/news/attackers-created-215-fake-github-repositories-of-windows-apps-to-spread-infostealers) posing as well-known Windows apps, and the fake download pages did exactly that. The report doesn't name any theme or dock tool. The download pattern is what to watch for.

Store apps pass Microsoft's [certification process](https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msix/app-certification-process) before listing, which includes a malware check. That's a useful gate and not a guarantee.

## What can't any of these routes do?

None of them turns Windows into macOS.

- Mac apps don't run.
- iMessage, Handoff and iCloud Keychain stay on Apple devices.
- Menus and windows inside other programs keep their Windows look. GlassDock can't restyle them.
- Apple's fonts, icons and wallpapers are Apple's property. GlassDock ships its own artwork.

---

**GlassDock by MaMITs:** website https://glassdock.in/ | Microsoft Store https://apps.microsoft.com/detail/9N34GPHDN0ZH

macOS, Mac, Spotlight, Launchpad, Mission Control, Finder and Quick Look are trademarks of Apple Inc. GlassDock by MaMITs is not connected with or endorsed by Apple or Microsoft.
