---
title: "Responding to NemesIIS: Blocking an ASP.NET RCE With IIS Request Filtering, Then Patching a Mixed Windows Fleet"
description: "How a .NET Framework remote code execution bug (CVE-2026-142748) was exploited within a day of the patch, how a nine-line IIS request filtering rule closed the hole on every web server in about an hour, and how the December updates were then rolled out with AWS Systems Manager across a dozen accounts and Windows Server 2008 R2 to 2025"
date: 2026-12-10
draft: false
category: "Security"
icon: "shield-exclamation"
difficulty: "Advanced"
toc: true
tags:
  - "Incident Response"
  - "IIS"
  - "ASP.NET"
  - "Windows Server"
  - "Patch Management"
  - "AWS Systems Manager"
  - "PowerShell"
  - "AWS"
---

## Overview

On Patch Tuesday, Microsoft shipped the December updates for .NET Framework, including a fix for a critical remote code execution bug in ASP.NET that researchers had named **NemesIIS** (CVE-2026-142748). By the next morning it was being exploited against internet-facing IIS servers, including several in an AWS estate I help run.

This article walks through that response in the order it happened:

1. **How the attacks were spotted**, and what the exploit actually does once it lands.
2. **The first fix: IIS request filtering**, applied to every Windows web server in about an hour, without restarts and without waiting for patches.
3. **The second fix: the real patch**, rolled out with AWS Systems Manager across a dozen accounts, seven regions and every Windows Server release from 2008 R2 to 2025.
4. **What we learned**, including the servers that could not be patched at all.

The ordering is the point. Patching a Windows fleet takes hours or days: snapshots, maintenance windows, reboots, servers that fail to come back cleanly. A configuration change that blocks the exploit takes minutes. Doing the fast thing first meant every web server was protected while the slow thing ran in the background.

<div class="info-box">
<div class="info-box-title">The Environment</div>
<p>About 120 Windows instances on EC2 across 12 AWS accounts and 7 regions. Roughly 40 run IIS with public-facing sites behind load balancers; the rest are application, database and file servers. Operating systems range from Windows Server 2008 R2 to Windows Server 2025, with .NET Framework versions from 4.6.2 to 4.8.1. No domain-wide patching tool covered all of it; AWS Systems Manager (SSM) was the one thing installed nearly everywhere.</p>
</div>

## Part 1: The Exploit

### What NemesIIS Is

NemesIIS is a path traversal in how ASP.NET on .NET Framework resolves certain request paths. A crafted URL reaches an old administration page that ships inside the Windows component store (`WinSxS\...\aspnet_webadmin\...\default.aspx`) instead of the site's own content. That page should never be reachable from a web site. Once it is, the attacker can feed it input that ASP.NET compiles and runs, using conditional compilation directives (`#If`, `#Const`) and dynamically created controls to smuggle code past the page's normal handling.

The result is arbitrary code execution as the IIS application pool identity. That is not administrator, but it is enough to read the site's configuration, its environment, and anything the app pool account can reach.

Every supported .NET Framework release was affected. Microsoft's fix replaces `System.Web.dll`, so the test for "is this server fixed" is simply the file version:

| .NET Framework line | Fixed `System.Web.dll` build |
|---|---|
| 4.8.1 | 4.8.9366.0 or later |
| 4.8 | 4.8.4813.0 or later |
| 4.6.2 to 4.7.2 | 4.7.4152.0 or later |

Windows Server 2012 R2 and older received no fix.

### What the Attacks Looked Like

The attack traffic followed a clear pattern across every server that was hit:

1. **Probing.** Requests for the traversal path with harmless payloads, checking for the tell-tale response that showed the page was reachable.
2. **Proof of execution.** `whoami`, `hostname`, `ipconfig`, `tasklist`. On some servers the output was written to small files named `o_<random>.txt` in `C:\Windows\Temp` and fetched back with a second request.
3. **Reconnaissance.** On one server, about a dozen commands in two minutes: `whoami /all`, environment variables, the ASP.NET machine key registry entries, `appcmd` output for machine keys and application pools, `cmdkey /list` for saved credential names, directory listings of the web root and user profiles, and scheduled tasks.
4. **Reaching for the cloud.** One attempt to request an instance credential token from the EC2 metadata service, which the endpoint protection agent blocked.

Two details matter for anyone checking their own logs:

- **The command is not always in the URL.** Some payloads arrived in a POST body, and one in a custom request header (`X-Cmd`). IIS logs neither. A log line showing a `200` on the traversal path tells you code ran; it does not tell you what.
- **The response sizes tell you a lot.** Every successful request returned a few kilobytes at most. That is consistent with command output, not with a database dump, and it is one of the main pieces of evidence for scoping what could have been taken.

### How It Was Discovered

The first signal did not come from us. Our managed detection and response (MDR) provider flagged exploitation activity on one web server, where commands were being run by `w3wp.exe` (the IIS worker process), and contained the host by isolating it from the network. Within a few hours there were alerts on more servers, from different source addresses, in different accounts and regions.

That pattern, the same exploit against unrelated servers in different regions, is what told us this was not a targeted attack on one application. It was opportunistic scanning of the whole internet for IIS, and every one of our public IIS servers was a candidate.

<div class="info-box warning">
<div class="info-box-title">Containment Has a Cost</div>
<p>MDR isolation works by cutting the host off from everything except the MDR service. That includes AWS Systems Manager. A contained server cannot be patched or inspected remotely until it is released, and releasing it puts it back on the internet unpatched. Part 4 covers how we handled that.</p>
</div>

## Part 2: The First Fix, IIS Request Filtering

### Why Filter First

At that point we knew three things: the fix existed, attacks were already landing, and we had around 40 IIS servers across 12 accounts. Patching all of them safely meant EBS snapshots, large update downloads, reboots of production web servers, and checking every one afterwards. Realistically, that was a long night at best.

The exploit, however, has a very recognizable shape. Every request has to contain the traversal path, and every payload uses a small set of strings. IIS has a built-in feature for exactly this: **request filtering**, which rejects any request whose URL or query string contains a configured sequence. It runs before ASP.NET sees the request, it needs no restart, and it applies to every site on the server when set at the server level.

### The Rule

The filter adds nine sequences to both the URL and the query-string deny lists at the `applicationHost.config` level:

| Sequence | Why |
|---|---|
| `WinSxS` | The traversal target folder. No legitimate site URL contains it. |
| `aspnet_webadmin` | The vulnerable page's folder. |
| `__ctrl` | The control name pattern used by the payloads. |
| `#If`, `#Const` | Conditional compilation directives used to inject code. |
| `WScript.Shell`, `CreateObject` | Running commands from the injected code. |
| `ReadAllText`, `GetTempPath` | Reading the `o_*.txt` output files back. |

Blocked requests get a `404.5` (URL sequence denied) or `404.18` (query string sequence denied). To the attacker it looks like the page is not there.

The script is short and idempotent. It backs up `applicationHost.config`, adds only what is missing, and prints the final lists so the output doubles as evidence:

```powershell
$ErrorActionPreference = 'Stop'
Import-Module WebAdministration

$seq = 'WinSxS','aspnet_webadmin','WScript.Shell','CreateObject',
       'ReadAllText','GetTempPath','__ctrl','#If','#Const'
$f   = 'system.webServer/security/requestFiltering'
$cfg = "$env:windir\System32\inetsrv\config\applicationHost.config"

Copy-Item $cfg "$cfg.pre-nemesiis.bak" -Force

foreach ($c in 'denyUrlSequences','denyQueryStringSequences') {
  $have = (Get-WebConfigurationProperty -PSPath 'MACHINE/WEBROOT/APPHOST' `
             -Filter "$f/$c" -Name Collection).sequence
  foreach ($s in $seq) {
    if ($have -contains $s) { "present $c $s"; continue }
    Add-WebConfigurationProperty -PSPath 'MACHINE/WEBROOT/APPHOST' `
      -Filter "$f/$c" -Name . -Value @{ sequence = $s }
    "ADDED   $c $s"
  }
}

foreach ($c in 'denyUrlSequences','denyQueryStringSequences') {
  "$c = " + ((Get-WebConfigurationProperty -PSPath 'MACHINE/WEBROOT/APPHOST' `
               -Filter "$f/$c" -Name Collection).sequence -join ', ')
}
```

<div class="info-box">
<div class="info-box-title">Why the Server Level</div>
<p>Setting the rule per site would have meant knowing every site on every server, and a site added next month would be unprotected. At <code>MACHINE/WEBROOT/APPHOST</code> it covers every site, including ones nobody remembered existed.</p>
</div>

### Testing Every Server

A config change applied blind to 40 web servers, most of them in production, is its own kind of incident. Every server was tested immediately after the change, from the server itself, against each of its own started sites:

```powershell
function Get-Code($url, $hostHeader) {
  try {
    (Invoke-WebRequest $url -Headers @{ Host = $hostHeader } -UseBasicParsing `
       -TimeoutSec 8 -MaximumRedirection 0 -ErrorAction Stop).StatusCode
  } catch {
    if ($_.Exception.Response) { [int]$_.Exception.Response.StatusCode } else { 'ERR' }
  }
}

Import-Module WebAdministration
foreach ($site in Get-Website | Where-Object state -eq 'Started') {
  $b = $site.bindings.Collection | Where-Object protocol -eq 'http' | Select-Object -First 1
  if (-not $b) { continue }
  $ip, $port, $hostName = $b.bindingInformation.Split(':')
  if (-not $hostName) { $hostName = 'localhost' }
  $base = "http://127.0.0.1:$port"
  "{0} [{1}] root={2} query={3} path={4}" -f $site.name, $hostName,
    (Get-Code "$base/" $hostName),
    (Get-Code "$base/?q=aspnet_webadmin" $hostName),
    (Get-Code "$base/x/WinSxS/" $hostName)
}
```

A healthy result is the site's normal root response (usually `200` or a `302` to a login page) next to two `404`s:

```text
Default Web Site [localhost] root=200 query=404 path=404
app.example.com [app.example.com] root=302 query=404 path=404
```

Two lessons from running this at scale:

- **Always set timeouts.** The first version had none. One server with a site bound to a hostname that resolved nowhere hung the SSM command until it timed out, minutes later. Eight seconds per request is plenty for a loopback call.
- **Test the root too.** The point is not only that the exploit is blocked, but that the site still works. A filter that returned `404` for everything would have "passed" a test that only checked the exploit path.

### Rolling It Out With SSM

The script went out with the stock `AWS-RunPowerShellScript` document, one account and region at a time, in priority order: production web servers that had already been attacked first, then other production web servers, then non-production, then everything else with IIS installed.

```bash
aws ssm send-command \
  --profile "$ACCOUNT" --region "$REGION" \
  --document-name AWS-RunPowerShellScript \
  --instance-ids "${IDS[@]}" \
  --parameters "commands=[$(jq -Rs . < apply-request-filtering.ps1)]" \
  --comment "NemesIIS request filtering" \
  --query 'Command.CommandId' --output text
```

Before applying anything, a read-only check ran across every Windows instance to answer three questions: is IIS installed, what sites and bindings does it have, and are there any `o_*.txt` files in the temp folders. That last check turned out to be one of the most useful indicators of a successful compromise, and it gave us the list of servers whose logs needed a closer look.

The first servers were done by hand in the early afternoon. Under the emergency change, the rest of the fleet followed in a little under an hour. From that point, every reachable IIS server rejected the exploit, whether or not it had been patched.

## Part 3: The Second Fix, Patching

### A Single SSM Document for Scan, Install and Verify

Request filtering blocks the known shape of the attack. It does not fix the bug, and the next variant may not use the same strings. Patching was still required, and it needed to be:

- **Repeatable** across Windows Server 2016, 2019, 2022 and 2025.
- **Independent of WSUS.** Some servers pointed at internal update servers, and we did not want the fix to depend on approvals there.
- **Honest about the result.** "The installer finished" and "the server is fixed" are different statements, especially when a reboot is still pending.

The answer was a custom SSM Command document wrapping a PowerShell script, with three parameters:

| Parameter | Values | Purpose |
|---|---|---|
| `Action` | `Scan`, `Install` | Report only, or install every missing update |
| `AllowReboot` | `true`, `false` | Whether the document may restart the server |
| `MaxReboots` | `0`-`9` | Upper bound on restarts in one run |

The script uses the Windows Update Agent COM API directly, pointed at Microsoft's Windows Update service rather than WSUS:

```powershell
$session  = New-Object -ComObject Microsoft.Update.Session
$searcher = $session.CreateUpdateSearcher()
$searcher.ServerSelection = 2   # 2 = Windows Update (not WSUS)
$found = $searcher.Search("IsInstalled=0 and IsHidden=0 and Type='Software'").Updates
```

It installs everything missing (not only the .NET update, since the cumulative update was also due), then handles reboots the SSM way: when a restart is needed and allowed, it exits with code `3010`. SSM restarts the instance and runs the same step again afterwards, and a counter in `C:\ProgramData` stops it from looping forever.

```powershell
if ($Action -eq 'Install' -and (Test-PendingReboot)) {
  $n = if (Test-Path $counter) { [int](Get-Content $counter) } else { 0 }
  if ($AllowReboot -eq 'true' -and $n -lt $MaxReboots) {
    Set-Content -Path $counter -Value ($n + 1)
    Log "REBOOT $($n + 1)/$MaxReboots; SSM re-runs this step after restart."
    exit 3010
  }
  Log "REBOOT PENDING. Fix is not active until restart."
}
```

### Verify the File, Not the Installer

The final step of every run checks `System.Web.dll` itself against the fixed build for its .NET line, and checks for a pending reboot. Only if both pass does it print `RESULT=PATCHED`:

```powershell
$dll = "$env:windir\Microsoft.NET\Framework64\v4.0.30319\System.Web.dll"
$fv  = [version](Get-Item $dll).VersionInfo.FileVersion.Split(' ')[0]
$min = if ($fv.Minor -ge 8 -and $fv.Build -ge 9000) { [version]'4.8.9366.0' }  # 4.8.1
       elseif ($fv.Minor -ge 8)                       { [version]'4.8.4813.0' }  # 4.8
       else                                           { [version]'4.7.4152.0' }  # 4.6.2-4.7.2
$ok = $fv -ge $min
```

That single line of output made tracking 120 servers manageable. Every run, whether a scan, an install or a post-reboot check, ends in either `RESULT=PATCHED` or `RESULT=NOT_PATCHED` with a reason, and the version number that proves it.

### The Workflow for Each Server

Each server went through the same steps, driven by a small wrapper script so nothing was typed by hand:

1. **Snapshot.** An EBS snapshot of every attached volume, taken before anything is installed.
2. **Install, no reboot.** `Action=Install`, `AllowReboot=false`. Downloads and stages everything during business hours with no impact.
3. **Reboot, when agreed.** `Action=Install`, `AllowReboot=true`, `MaxReboots=3`. A short notice went to the incident chat room before each restart.
4. **Verify.** `Action=Scan`. Confirms the file version and that nothing is still pending.

Because the web servers were already protected by the filter, step 3 could follow each application's normal maintenance expectations instead of "right now, whatever breaks".

### A Fleet That Spans Seventeen Years of Windows

The operating system mix shaped almost every decision:

| Windows Server | Share of the fleet | Notes |
|---|---|---|
| 2022 | about 43% | The bulk of the web tier |
| 2019 | about 14% | |
| 2016 | about 12% | Oldest release with a fix |
| 2025 | about 8% | .NET 4.8.1 only |
| 2008 R2 / 2012 / 2012 R2 | about 4% | No fix published. Filtered, isolated or scheduled for rebuild |
| Unknown at the start | the rest | Stopped instances or SSM not reporting |

The script refuses to run on anything older than Windows Server 2016 and says why, rather than reporting a failure that looks like a patching problem:

```powershell
if ([Environment]::OSVersion.Version.Build -lt 14393) {
  Log 'UNSUPPORTED: Windows Server older than 2016; no fix is published.'
  exit 1
}
```

## Part 4: The Hard Cases

### Contained Hosts

The servers the attackers had already reached were the ones that most needed fixing, and they were the ones we could not reach. MDR containment blocks SSM.

The approach that worked was a **quarantine security group**:

1. Create a security group that allows only outbound HTTPS (for SSM, Windows Update and the MDR agent), and no inbound traffic at all.
2. Swap it onto the instance in place of its normal groups, recording the originals.
3. Ask the MDR provider to lift containment. The host is now reachable by SSM, but not by the internet.
4. Apply the filter, test it, run the patching workflow, reboot, and verify.
5. Collect evidence (the `o_*.txt` files, IIS logs) while the host is still isolated.
6. Restore the original security groups and remove the quarantine group.

Within minutes of one server going back online, the scanners found it again. Its logs show the same exploit requests arriving and being rejected.

### SSM Agent Problems

A handful of servers had SSM agents several years out of date. On those, long-running commands sometimes reported a worker timeout after the reboot even though the update had installed correctly. The separate verify scan is what caught that: the install step looked failed, but the scan showed `RESULT=PATCHED`. Without a verify step that only looks at the end state, those servers would have been patched twice or written off as failed.

A few others could not run SSM commands at all. Those went on a separate list for manual work, with the filter in place where IIS was reachable another way.

### Stopped Instances

A stopped instance cannot be patched and is not exposed while it is stopped. The risk is the day someone starts it. Those instances were tagged and listed so they get patched before going back into service, rather than being forgotten until next month.

## Part 5: Scoping the Damage

Containing and fixing the hole is only half of incident response. The other half is answering "what did they get?". The evidence came from three places:

- **IIS logs**, searched on every attacked server for the traversal path, the `__ctrl` and `#If` patterns, and any `200` response to them. These give the timeline and the response sizes, but not POST bodies or custom headers.
- **The `o_*.txt` files.** When the attacker wrote command output to disk, the file is still there. Their contents are the most direct evidence of what was seen.
- **EDR process data** from the MDR provider, which shows the actual command lines `w3wp.exe` spawned, including the ones hidden in request bodies.

Everything was collected per account, region and instance, with the exact SSM command IDs, into a single evidence archive with a checksum, plus an index of which servers were attacked and what was found.

The conclusion for this incident: commands ran as the application pool identity, the attackers collected system information and, on one server, configuration that can contain secrets (machine keys, app pool settings, environment variables). There was no sign of bulk data access. The practical follow-up is to treat every secret on the affected servers as exposed and rotate it.

## Lessons Learned

### Mitigate First, Then Patch

The single most valuable decision was not waiting for the patch rollout. IIS request filtering, URL rewrite rules or a WAF rule can all buy time when an exploit has a recognizable shape. They are not a fix, but they turn "every hour we are exposed" into "we can patch carefully".

### One Agent Everywhere Beats the Perfect Tool Somewhere

SSM was not the best patching tool available. It was the one tool installed on nearly every Windows server in every account, already permitted by the network, with an audit trail of every command and its output. In an emergency, coverage matters more than features. The servers that caused the most trouble were the ones with old or broken SSM agents.

### Write the Check So It Proves the Fix

Every script printed a line that could be pasted into a change ticket as evidence: the filter lists after the change, the three status codes from the test, `RESULT=PATCHED` with the `System.Web.dll` version. Afterwards, nobody had to ask "are you sure it's done?".

### Old Windows Is a Standing Risk

The servers with no available fix are now the most exposed systems in the estate, and they will stay that way. If you still run Windows Server 2012 R2 or older on the internet, plan the rebuild now. The next exploit will not wait for the migration project.

### Know Your Logs' Blind Spots

IIS logs do not record request bodies or most headers. For this exploit, that meant some commands are only visible in endpoint data. If your only evidence source is web logs, assume you are seeing part of the picture.

## Key Takeaways

- NemesIIS (CVE-2026-142748) gives code execution through an ASP.NET path traversal to a page inside `WinSxS`. The fix is a new `System.Web.dll`, so verify the file version.
- Nine IIS request filtering sequences at the server level block the exploit with no restart and no effect on normal traffic.
- Apply the filter first, test every site, then patch at a sustainable pace.
- One SSM document with `Scan` and `Install` actions, exit code `3010` for reboots, and a file-version check at the end gave a consistent, auditable result across Windows Server 2016 to 2025.
- Contained hosts can be fixed safely by swapping in a quarantine security group before releasing them.
- Rotate secrets on any server where commands ran, and get endpoint data for anything web logs cannot show.

If you are dealing with this on your own fleet, or want to talk through incident response and patching at scale on AWS, my contact details are below.
