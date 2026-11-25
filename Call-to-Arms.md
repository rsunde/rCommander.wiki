> **Help wanted** · we have two computers. You have others. Let us borrow them, a little.

<!-- TODO(menu cut): the second menu cut is in progress (no command in two menus besides the core basics). Check every menu path on this page against the menus once it lands. -->

## Call to Arms

rCommander is tested on exactly two machines: one Windows 11 desktop and one Linux server. They are good machines.
They have seen things. But they are only two, and the world has a lot more computers in it than that, most of them
set up by people with opinions.

So this is a call to arms. Risk your files for science. **Not your only copy of them**, though: test on a copy, on a
spare drive, on a folder you would forgive us for. rCommander moves, renames and deletes things when you ask it to,
and "I asked it to" is the whole point of testing.

Everything you report helps, including *"I tried it and it just worked"*. That one is the rarest report of all, and
the one we can least produce ourselves.

**How to report:** open a [test report](https://github.com/rsunde/rCommander/issues/new?template=test_report.yml)
for anything you tried, worked or not. Something clearly broken can go straight in as a
[bug report](https://github.com/rsunde/rCommander/issues/new?template=bug_report.yml). The
[install and test guide](https://github.com/rsunde/rCommander/blob/main/docs/install-and-test-guide.md) has
step-by-step tests for everything; its last "New in" part covers the latest release.

**Every report is public.** Anyone can read it, so leave out anything you would not put on a noticeboard: real
names of people, private paths, addresses, keys. The problem report zip masks most of that for you, and you can read
it before you attach it.

**Credit where it is due.** When your report finds a bug, confirms something works on a setup we do not have, or
leads to a fix, you are named by your GitHub name in that release's notes and on the [Testers](#testers) list below.
Tick the box in the form to be named; without it, your report still counts, quietly. And when the bug was ours, the release notes say so.

---

## What we cannot test ourselves

Open test reports so far: [all of them](https://github.com/rsunde/rCommander/issues?q=is%3Aissue+%22%5BTest%5D%22+in%3Atitle). If someone already
tried your setup, add yours to theirs.

### More machines than two

[Report a test of this](https://github.com/rsunde/rCommander/issues/new?template=test_report.yml&title=%5BTest%5D%20More%20than%20two%20machines%3A%20)

- **Three or more machines** with rCommander on them. Colours, the flagship, machines appearing and disappearing,
  **Update all**, searching every machine at once, copying search results from several machines into one folder.
  We once *pretended* to have forty ([The Long Roll Call](The-Long-Roll-Call)). Pretending is not testing.
- **A machine that is switched off for days**, then comes back: requests held for it, its colour, its place in lists.
- **Slow or odd networks:** Wi-Fi, VPNs, two networks at once, a laptop that moves between home and elsewhere.
  How fast a big copy between two machines really is on your network: we have not measured it.

### Other systems and installs

[Report a test of this](https://github.com/rsunde/rCommander/issues/new?template=test_report.yml&title=%5BTest%5D%20System%20or%20install%3A%20)

- **The Windows setup program** (`rCommander-Setup.exe`, new): a first install, an update, a repair, an uninstall from
  Installed apps, and the Connect screen on two computers. It has been tried on one Windows 11 PC so far (dry runs and a
  real repair); Part 15 of the install and test guide lists every check.
- **Linux distributions** other than an Arch-based one, especially Debian/Ubuntu and Fedora, and the install for every
  user of the machine (`setup.sh --system`).
- **Starting at login:** the Windows logon tasks and the Linux user and system services that setup creates.
- **Windows 10**, **Windows on ARM**, **Linux on ARM** (a Raspberry Pi counts).
- **Opening files in their app on Linux** (Wayland and X11 desktops), and on Windows with the agent elevated.
- **Firefox and Safari.** Most testing happens in Chrome and Edge. Installing rCommander as an app
  (Help ▸ Install rCommander as an app…) works in Edge on Windows; Chrome, Linux and phones have not been tried.

### Disks and file systems

[Report a test of this](https://github.com/rsunde/rCommander/issues/new?template=test_report.yml&title=%5BTest%5D%20Disks%20and%20file%20systems%3A%20)

- **Many drives or mounts:** NAS servers with lots of ZFS datasets or btrfs subvolumes, Docker hosts, machines with
  dozens of disks. How the drive list, the folder tree and the index cope.
- **ReFS** volumes on Windows, **FAT/exFAT** cards and sticks, very full drives.
- **Very large indexes:** ten million files and up, on one drive or across several.
- **Network shares:** NAS boxes of every brand, Samba in a container, NFS mounts, shares with odd permissions.

### Phones, tablets and e-readers

[Report a test of this](https://github.com/rsunde/rCommander/issues/new?template=test_report.yml&title=%5BTest%5D%20Device%3A%20)

- **Any device that is not a Supernote Nomad.** Phones, tablets and e-readers of every brand: does it show up as a
  drive, and do copying both ways, new folder, rename and delete work? Test on a copy of files you can lose: there is
  no undo and no recycle bin on a device.
- **Windows.** Devices on Windows have not been tried with a real device at all.
- **Linux without KDE**, or with GNOME's own device service holding it: does rCommander name the program and offer
  Retry?

### Media and the rest

[Report a test of this](https://github.com/rsunde/rCommander/issues/new?template=test_report.yml&title=%5BTest%5D%20)

- **Video playback** through a GPU: AMD, Intel and NVIDIA encoders, older drivers, 10-bit and HDR files.
- **Music Assistant** servers and speakers other than ours.
- **Ebooks:** MOBI and AZW3 files from different sources, very large EPUBs.
- **Word, LibreOffice and RTF documents** that look wrong in the viewer: a page that is not what Word shows you.
- **Keyboard layouts** of every country, and screen readers or keyboard-only use.
- **Small screens, tablets and touch**, very large or very high-DPI screens.
- **VS Code themes** from the gallery: any theme that looks wrong after import.

---

## A good test report says

- what you tried (a step in the guide, or something from the list above),
- what you have: system, how many machines, how rCommander was installed, the drives or shares involved,
- what happened, and whether that is what you expected.

Help ▸ Report a problem… builds a zip with the details we need, with paths, machine names and addresses masked. You
can read every file in it before it goes anywhere, and nothing is sent by rCommander itself.

Thank you. You are braver than our test suite.

---

## Badges

Testing is thankless work. Not here. Badges are handed out by hand, by a person, when a release credits you, and they
are shown next to your name on the Testers list. Think you earned one? Say so in your report: *"claiming Fleet
Admiral"*. Bring evidence. Screenshots of forty machines are evidence. Stories about forty machines are stories.

**For finding things**

| Badge | For |
|---|---|
| **First Blood** | The very first test report anyone ever sends. There is only one. |
| **Bug Hunter** | A report that led to a fix. |
| **Exterminator** | Five reports that led to fixes. |
| **Ghost Buster** | Pinning down a bug that only happens sometimes, with the steps that make it happen every time. |
| **Cliffhanger** | Finding a bug that could lose or damage files, before it did. The highest honour on this page. |
| **Rubber Duck** | Proving the guide or the wiki wrong. The docs are code too. |

**For going where we cannot**

| Badge | For |
|---|---|
| **It Just Worked** | Confirming a setup we do not have, with nothing broken. Rare, valuable, and slightly suspicious. |
| **Fleet Admiral** | rCommander on 10 or more machines at once, talking to each other. |
| **Grand Admiral** | 100 or more. |
| **The Armada** | 10 000 machines. We do not know how you did it. We do not want to know what it cost. Here is your badge. |
| **Disk Hoarder** | 100 or more drives, mounts or datasets on one machine, and the drive list still makes sense to you. |
| **Ten Million** | An index of ten million files or more, searched, with how long it took. |
| **Penguin Wrangler** | A Linux distribution we have never run it on. |
| **Pi in the Sky** | Running it on a Raspberry Pi, or anything else smaller than a sandwich. |
| **Polyglot** | Testing with a keyboard layout or language we do not have. |
| **Long Walker** | A test report on three releases in a row. |

New badges get invented when someone does something nobody planned for. That is the best way to get one.

---

## Testers

The people who risked their files so yours would not have to. Named with their permission, newest first.

| Tester | Badges | First report |
|---|---|---|
| *Nobody yet* | *The first name here is yours to take, along with First Blood.* | |
