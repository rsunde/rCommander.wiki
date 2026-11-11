> **Under the hood** · one computer, then many. Three pictures, no buzzwords.

## One computer

**The agent** is a small headless service, one per computer, on Windows and Linux. It does all the work: browses,
indexes, searches, copies, runs the jobs and keeps the undo history. It also serves the web UI. Until you turn on
LAN mode it listens only on the computer itself.

**The web UI** is what you see: a browser app the agent serves at `http://localhost:8223`. Close the tab and the
work carries on in the agent.

**The tray** (Windows) is the icon by the clock. It starts and watches the agent, shows its status and jobs that need
you, and opens the UI. Tray plus the agent it looks after: we call that pair the *traygent*. Nobody stopped us.

![One computer: the browser and the tray talk to the agent on localhost, the agent reads and writes the disks](https://raw.githubusercontent.com/rsunde/rCommander/main/docs/images/how-one-machine.svg)

## A fleet

**A fleet** is simply more computers, each with its own agent. Turn on LAN mode and give every computer the same
shared key. The agents find each other with a small beacon on the home network, or you type their addresses. Your
browser still talks only to its own agent, which passes requests on to the others, so any pane can show any computer.
There is no central server and no cloud: switch one computer off and the rest carry on. A guest signs in with the guest
password and sees only the folders you share, read-only.

![Several computers: the browser talks to the desktop's agent, which relays to the laptop and the home server with the shared key; the agents find each other by a beacon on the home network; a guest reaches shared folders read-only](https://raw.githubusercontent.com/rsunde/rCommander/main/docs/images/how-fleet.svg)

**The flagship** is optional. Mark one machine as the flagship (**Help > About > Machines**, or **Settings > Machine**)
and the others follow its lead where machines have to agree, for example who re-picks a colour when two clash. Switch
it off and they carry on without it; hand the flag to another machine or clear it whenever you like. It is a tie-breaker,
not a server. Machine colours work the same way: the agents pass the small list around with the shared key, on your
home network only.

**Honest status.** A machine is *online* only while it answers. One that announces itself but does not answer is
*unreachable* and says why; one not heard from is *offline* with when it was last seen; if the agent on this computer
stops answering, a banner says so and the others show as *unknown* until it is back. A folder says *live* only while
changes really arrive, otherwise *read hh:mm* and why it is not watched.

**Settings ▸ Connections** checks all of it for you (LAN mode, the key, the firewall, whether the other machines can
actually reach this one) and fixes what it can with a button.

## A copy between computers

**A copy between computers** runs on the receiving agent. It asks the sending agent which files there are, then pulls
them straight from it: the data never passes through your browser. Every file is checked on both ends, gets its real
name only when complete, and a copy cut off by the network or a restart picks up where it stopped.

![A copy: the receiving agent asks the sending agent for the file list, then pulls the data agent to agent](https://raw.githubusercontent.com/rsunde/rCommander/main/docs/images/how-copy.svg)

Two things follow from "the receiver pulls":

- A copy **from** a machine that is rebooting waits and carries on when it is back. A copy **to** a machine that is
  off has nobody to run it, so your own tray agent holds the request (renames and deletes too), shows it as waiting in
  the task panel, checks the files when that machine is back and then sends it, in the order you asked. Cancel it
  while it waits if you change your mind. Not yet tried with two real machines.
- The speed is set by the slowest of: the sender's disk, the network, the receiver's disk. Wi-Fi uploads are often a
  lot slower than downloads, and a nearly full SSD can stall writes. rCommander shows the rate second by second in the
  task panel, so you can see which one it is.

Related: [Glossary](Glossary) · [Five minutes with rCommander](Five-minutes-with-rCommander)
