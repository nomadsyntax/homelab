# Homelab

My homelab runs like a small production environment: two Proxmox servers, about 40 containers and virtual machines,
monitoring, backups and written runbooks. This is a write-up, not a code dump. Addresses, names and security details are
left out on purpose.

I build much of it with AI coding agents. I set the goals, approve the changes and answer for the result.

## How it fits together

```mermaid
flowchart LR
    subgraph main[Main server]
        P[Six protected services]
        O[About 30 other containers and VMs]
    end
    subgraph second[Second server]
        C[Standby copies]
    end
    P -- "copied every 5 minutes" --> C
    V[Third machine: tie-breaking vote] -.- main
    V -.- second
    main --> M[Prometheus, Grafana, Loki]
    main --> B[Backups]
    B --> R[Weekly restore test]
```

The third vote matters. With only two servers, neither can tell whether the other one died or the cable between them did.

## Incident: November 28, 2026

| Time (EST) | What happened |
| --- | --- |
| 6:51 a.m. | The boot drive stalls. Monitoring shows it getting busier while its writes fall. |
| 6:53 a.m. | The main server goes dark. |
| 6:55 a.m. | The second server declares it dead and restarts six services from their latest copies. |
| 1:41 p.m. | I restart the main server. Five services move back by themselves. |
| 6:05 p.m. | It dies again, the same way. |
| 8:07 p.m. | The move to a different boot drive starts, with the system running. It finishes at 9:14 p.m. |

**Cause.** The second failure was caught in a monitoring sample: the boot drive was 98% busy and had completed no writes,
while another drive in the same machine was working normally. Power, heat and memory were ruled out with the same data.

**What failover did not cover.**

- Sixteen scheduled jobs failed during the two outages. They ran on a protected service but reached into the dead server
  to do their work.
- Home automation kept running on the second server, but its radio was plugged into the first. Some devices were offline
  for six days, until I moved the service back.

**What changed.**

- The system no longer boots from the drive that stalled.
- Kernel messages are now sent to the second server as they happen, so the next crash leaves evidence.
- Those jobs fall back to the second server when the first does not answer. Parts of this have been tested by hand. It
  has not yet been through another real outage.

**Lesson.** Moving a service is not enough. Everything it depends on has to move too, including what is plugged into the
machine.

## Testing backups

Every Wednesday a script restores one container from its latest backup, with its network removed, and checks it: the
operating system is there, the name matches and the size is right. For the most important ones it also checks the
databases. Then it deletes the copy. By the end of 2026, 17 different containers had been restored this way.

The first run found a bug in the test itself: the copy inherited delete protection from the original and could not be
cleaned up.

## Active Directory security lab

An isolated network with a Windows Server 2022 domain controller, a Windows 11 workstation, a Kali attack machine and
Security Onion. A firewall blocks it from the home network. I confirmed that by sending traffic from the lab and watching
the firewall drop it.

The domain is misconfigured on purpose: weak service account passwords, excessive rights, passwords left in Group Policy.
Ten challenges lead from a first login to Domain Admin. The point is to see both sides. Kerberoasting a weak service
account, for example, appears in Security Onion as event 4769 with RC4 encryption (type 0x17).

## Alert auto-fix

| Alert | What happens |
| --- | --- |
| Low disk space | Old logs and caches are cleared, then free space is checked again. At most twice a day per container. |
| A known cause, such as a heavy backup slowing everything | One line explaining it. No action. |
| Anything else | A read-only AI investigation, then a proposed fix sent to my phone. I reply "fix" to run it. |

Changes to storage and the cluster are never run this way. There are two off switches.

**What the first three months showed.** It cleared low disk space three times: two full fixes and one partial. Most of its
work was sorting alerts, not fixing them. I had also built automatic restarts, but the alert history showed a restart was
never the right fix, so they are turned off.
