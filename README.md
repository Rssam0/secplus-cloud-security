# Three cloud incidents and what actually went wrong

Security+ (SY0-701) notes, day 24. The topic is cloud and virtualization security. I learn better from a story than from a definition, so this is three short incidents I made up, then a line on the exam term each one is really about.

All three are invented. No real company, no real bucket.

## Incident 1: the public bucket

A small startup keeps customer invoices in object storage. Someone flips the bucket to public-read while testing a download link and forgets to change it back. Six months later a researcher emails them about the open bucket.

What went wrong: the data was protected by a setting, and nothing watched the setting. In cloud the network perimeter does not save you here, because the bucket has its own URL and never sits behind the office firewall.

Exam terms: cloud storage misconfiguration, and the shared responsibility model. The provider secures the infrastructure, the customer secures the configuration.

## Incident 2: the key in the repo

A developer commits a deploy script with an API key inside it, to a private repo. Months later the repo is made public for a demo. The key still works because nobody rotated it, and it has admin rights on the whole cloud account.

What went wrong: a long-lived secret with far too much permission, sitting in a place whose visibility changed.

Exam terms: secrets management, least privilege, key rotation. This is also the reason people scan infrastructure code and repos for secrets.

## Incident 3: the noisy neighbour

Two VMs share one hypervisor. One runs an old kernel with a bug in the hypervisor interface. An attacker gets code execution inside that VM and uses the bug to reach the host underneath.

What went wrong: the hypervisor is one layer below the VM, so everything on that host is exposed at once. Patching the host matters as much as patching the guests.

Exam terms: VM escape, hypervisor, and the shared responsibility split. The provider patches the hypervisor, the guest OS is still yours.

## What I take from the three

- In cloud the control is usually a configuration, not a firewall rule.
- A leaked secret is a permission problem as much as a secrecy problem.
- The hypervisor is the new layer to think about, the way hardware used to be.

The terms behind these, and who is responsible for what in each service model, are in notes.md.
