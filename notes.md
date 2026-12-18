# Who is responsible for what, plus the rest of the terms

## The shared responsibility split

| Layer | IaaS | PaaS | SaaS |
| --- | --- | --- | --- |
| Datacentre, network, physical hosts | provider | provider | provider |
| Hypervisor | provider | provider | provider |
| Guest OS and its patches | customer | provider | provider |
| Runtime and middleware | customer | provider | provider |
| Application code | customer | customer | provider |
| Data, accounts, access | customer | customer | customer |

The line moves to the right as you go from IaaS to SaaS. The last row never moves. The customer owns the data and the identities in every model, which is the row exam questions keep testing.

Quick version: IaaS is the most control and the most work, PaaS is the middle, SaaS is the least work and the least control.

## Deployment models

- Public: shared provider infrastructure, anyone can sign up, multi-tenant.
- Private: one organisation, either on their own hardware or hosted for them.
- Hybrid: some workloads in each, with the two joined together.
- Community: shared by organisations with something in common, such as the same regulator or the same industry.

## Containers against VMs

| | VM | Container |
| --- | --- | --- |
| What it virtualises | the hardware, each with its own OS | the OS, sharing the host kernel |
| Isolation | stronger, separate kernel | weaker, one shared kernel |
| Start time | minutes | seconds |
| Size | gigabytes | megabytes |
| Main risks | VM escape, sprawl | a bad base image, a kernel bug that crosses containers, secrets baked into the image |

## Terms worth knowing

- VM sprawl: machines nobody tracks, so they never get patched and never get removed.
- CASB (cloud access security broker): a checkpoint between users and cloud apps, for visibility and policy.
- Infrastructure as code: the environment described in files. Good, because it can be reviewed and repeated. Bad, because a mistake repeats at the same scale.
- API keys and tokens are the cloud's passwords. They belong in a secrets manager, not in a script.
- Microsegmentation: security groups and policy inside the cloud network, which is how you get segmentation without owning a switch.

## Exam points I keep missing

- The customer always owns the data, in every model.
- SaaS means the provider patches the app, not that you stop managing who has access to it.
- A public bucket is a configuration failure, not a network one.
- Containers share the kernel, so a kernel bug is not contained by the container.
