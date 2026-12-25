<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cinders-rs/.github/main/assets/cinders-logo-dark.svg">
    <img alt="cinders" src="https://raw.githubusercontent.com/cinders-rs/.github/main/assets/cinders-logo-light.svg" width="384">
  </picture>
</p>

<p align="center"><b>Locked, guarded, then gone.</b></p>

Wiping a variable is not enough: a computation leaves copies of a key on the stack, in registers, and where the kernel moved it
from. We write Rust code that cleans up after the computation, and tools that check that it did.

| Project | What it does |
|---|---|
| [**cinders**](https://github.com/cinders-rs/cinders) | Runs code that handles secrets on a locked stack, and wipes the stack, registers and crash handlers after it. Linux and Android |
| [**residue**](https://github.com/cinders-rs/cinders/tree/main/residue) | Searches all of an Android emulator, memory, swap, logs and files, for the secrets a program had |

Young, and not independently reviewed yet. Each README says what its code cannot do.

**Found a leak?** Please [report it privately](https://github.com/cinders-rs/cinders/security/advisories/new).
