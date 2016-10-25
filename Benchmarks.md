Those benchmarks were realized with [Nucleus.Tests](../tree/master/Nucleus.Tests/Benchmarks.cs).

## First launch (DB creation)

| Time (ms) | Nucleus | RavenDB |
|:--------- | ------- | ------- |
| Initialization | < 1 | 2,566 |
| Adding 1,000 users | 10 | 614 |
| Reading 512 users | 27 | 835 |

- Nucleus' file weights **106** KBs.
- RavenDB's main file weights **1,032** KBs (its directory weights over 64 MBs).

## Second launch

| Time (ms) | Nucleus | RavenDB |
|:--------- | ------- | ------- |
| Initialization | < 1 | 2,117 |
| Adding 1,000 users | 37 | 900 |
| Reading 512 users | 86 | 464 |

- Nucleus' file weights **213** KBs.
- RavenDB's main file weights **15,352** KBs (its directory weights over 79 MBs).

## Fifth launch

| Time (ms) | Nucleus | RavenDB |
|:--------- | ------- | ------- |
| Initialization | 3 | 2,222 |
| Adding 1,000 users | 22 | 648 |
| Reading 512 users | 90 | 424 |

- Nucleus' file weights **643** KBs.
- RavenDB's main file weights **15,352** KBs (its directory weights over 79 MBs).

## Sixth launch

| Time (ms) | Nucleus | RavenDB |
|:--------- | ------- | ------- |
| Initialization | 2 | 2,212 |
| Adding 10,000 users | 347 | 11,804 |
| Reading 2,048 users | 210 | 680 |

- Nucleus' file weights **1,723** KBs.
- RavenDB's main file weights **15,352** KBs (its directory weights over 79 MBs).

## Seventh launch

| Time (ms) | Nucleus | RavenDB |
|:--------- | ------- | ------- |
| Initialization | 9 | 2,299 |
| Adding 20,000 users | 1,226 | 47,560 |
| Reading 4,096 users | 1,005 | 621 |

- Nucleus' file weights **3,891** KBs.
- RavenDB's main file weights **24,576** KBs (its directory weights over 105 MBs).

## Eighth launch

| Time (ms) | Nucleus | RavenDB |
|:--------- | ------- | ------- |
| Initialization | 18 | 2,185 |
| Adding 1,000 users | 256 | 656 |
| Reading 512 users | 77 | 854 |
| Disposing | < 1 | 46 |

- Nucleus' file weights **3,999** KBs.
- RavenDB's main file weights **24,576** KBs (its directory weights over 105 MBs).

## Ninth launch

| Time (ms) | Nucleus | RavenDB |
|:--------- | ------- | ------- |
| Initialization | 37 | 2,355 |
| Adding 1,000 users | 136 | 865 |
| Reading all users whose name starts with "0" | 39,538 | 1,830 |
| Disposing | < 1 | 425 |

- Nucleus' file weights **4,108** KBs.
- RavenDB's main file weights **32,768** KBs (its directory weights over 113 MBs).

# Remarks
- Until the eighth launch, "Reading *** users" also included disposing the store. In the eighth launch, "Disposing" has its own row.
- RavenDB is more suited for heavy operations, such as reading a large amount of users and their individual properties.
- I tried to read users whose username start with the first character of their password, but RavenDB crashes when I try to.
- I also quickly compared some features to [Akavache](https://github.com/akavache/Akavache), which is in most cases faster than Nucleus, but has fewer features and more dependencies.

# Last words
- If you're storing data for a very small server or any client, Nucleus is a good choice: lightweight, very fast on normal queries, and easy to set up. But if you plan on making thousands of complicated queries a second, it might be worth looking into "professional" stuff, such as RavenDB.