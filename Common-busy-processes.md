The processes that most often show up at the top of Nikomi's list, what they are, and whether to do
anything about them. Most of them settle down on their own.

## Before you end anything

- **Look at the description and "started by".** Nikomi shows the services inside a `svchost.exe` and
  the chain of processes that started each one, which usually tells you who is really behind the load.
- **Try a lower priority first.** Right-click > **Set priority** > Below normal or Low keeps a busy
  process from getting in your way without stopping it.
- **Put expected load on the never-flag list.** A compiler or a game that is meant to run hot can be
  added with right-click > **Never flag ... as runaway**.
- **Some processes can't be ended, and that's fine.** Nikomi always skips processes Windows marks as
  critical, and system or elevated processes need administrator rights to end.

## Windows itself

### System and Memory Compression
The Windows kernel and its drivers. A long stretch of high load in System usually points to a driver:
storage, network, or a device that keeps raising interrupts. Memory Compression is busy when RAM is
short and Windows is compressing memory instead of writing it to disk. Neither can be ended. For
System, updating drivers is the usual fix; for Memory Compression, closing programs.

### dwm.exe (Desktop Window Manager)
Draws every window on screen. It gets busy with several monitors, high refresh rates, or a program that
redraws all the time. Ending it makes the screen flash while Windows restarts it, so it doesn't help.

### explorer.exe
The taskbar, Start menu and File Explorer. It gets busy while making thumbnails of a large folder, or
because of a shell extension another program installed. Ending it removes the taskbar until it is
started again.

### csrss.exe, wininit.exe, smss.exe, services.exe, lsass.exe
Core parts of Windows. Windows marks them as critical, and Nikomi never ends them.

### RuntimeBroker.exe
Checks permissions for Store apps. Its load follows whichever app it serves.

### audiodg.exe (Windows Audio Device Graph Isolation)
Processes the sound. High load usually comes from audio effects or a sound driver; turning off audio
enhancements in Sound settings often helps.

## Security

### MsMpEng.exe (Antimalware Service Executable)
Microsoft Defender. It scans files as they are opened and written, and runs scheduled scans and scans
after its definitions are updated. It is very busy while you unzip, install or build anything with many
files. It is protected: no one can end it, not even an administrator. If a folder you trust (a build
output folder, for example) keeps it busy, you can exclude that folder in Windows Security, but every
exclusion is a folder Defender no longer checks.

## Updates and indexing

### TiWorker.exe (Windows Modules Installer Worker) and TrustedInstaller.exe
Install Windows updates and clean up old ones. They can stay busy for a long time after an update, or
the first time a new PC starts. Leave them alone: ending them can leave an update half installed.

### MoUsoCoreWorker.exe
The Update Orchestrator, which checks for and prepares updates. Busy for a while, then quiet.

### SearchIndexer.exe, SearchProtocolHost.exe, SearchFilterHost.exe
Windows Search reading new and changed files so it can find them. Busy after many files have changed.
To keep it out of a folder, remove the folder in Indexing Options.

### CompatTelRunner.exe (Microsoft Compatibility Telemetry)
A scheduled task that checks installed programs and sends compatibility data to Microsoft. Harmless to
end, but it comes back the next time the task runs.

## svchost.exe

One `svchost.exe` holds one or more Windows services, and Nikomi lists them in the description. Ending
an svchost stops every service in it, so set a lower priority instead if one is in the way. Services
that are often busy:

| Service | What it does |
| --- | --- |
| `wuauserv` | Windows Update: looks for and downloads updates |
| `DoSvc` | Delivery Optimization: downloads updates, and may share them with other PCs |
| `BITS` | Background downloads for Windows Update and other programs |
| `SysMain` | Preloads programs you use often into memory |
| `DiagTrack` | Collects diagnostic data and sends it to Microsoft |
| `Winmgmt` | WMI, see below |

### WmiPrvSE.exe (WMI Provider Host)
Answers programs that ask Windows about the system through WMI. When it is busy, another program is
asking a lot, but WMI doesn't record who; the parent chain only shows Windows itself. Monitoring tools,
some antivirus programs and hardware utilities are the usual cause.

## Programs that use other processes

### msedgewebview2.exe (Microsoft Edge WebView2)
A browser engine inside other apps: Teams, Outlook, Widgets and many more. The process doesn't tell you
which app it belongs to, but its "started by" chain in Nikomi does. The By name view adds up all of
them.

### Browsers (`chrome.exe`, `msedge.exe`, `firefox.exe`)
One process per tab, extension and helper. The By name view adds them up into one line; the browser's
own task manager (Shift+Esc in Chrome and Edge) shows which tab is busy.

### OneDrive.exe
Busy while it syncs many files, or after it is started for the first time.

## Developer tools

### MSBuild.exe, VBCSCompiler.exe, dotnet.exe, node.exe, java.exe
Compilers, build servers and language servers. Some stay alive after a build has finished so the next
one starts faster, which is why they often appear as orphans (their parent has exited). A build that
keeps one hot for longer than the runaway time is a good candidate for the never-flag list.
