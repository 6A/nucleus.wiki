Those benchmarks were done long ago using [Nucleus.Tests](../tree/master/Nucleus.Tests), but here we are:

| Time (ms) | Nucleus | RavenDB |
|:--------- | ------- | ------- |
| Initialization | 3 | 2,125 |
| Adding 1,000 users | 36 | 736 |
| Reading 512 users | 41 | 323 |

- Nucleus' file weights **452** KBs.
- RavenDB's file weights **15,352** KBs (its directory weights over 82 MBs).