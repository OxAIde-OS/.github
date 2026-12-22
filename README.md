# .github
OxAIde-OS is AI assisted port and enhancement of Redox OS

# OxAIde-OS

Public home for our forks and add-on projects around [Redox OS](https://www.redox-os.org/), a Unix-like microkernel operating system written in Rust.

We are an independent project. We are **not** the Redox OS project and are not endorsed by it. Redox OS and its trademarks belong to their owners. Everything here builds on their work.

## What we do

We bring Redox up on hardware and workloads that the mainline project does not yet cover well. Our first target is the Microsoft Surface Pro 3 (x86_64, Haswell), with an ARM port alongside it. The work so far includes:

- device drivers (GPU, USB storage, Wi-Fi, Bluetooth, audio, input);
- scheduler, IPC and memory-management fixes found by stress-testing on real hardware;
- a desktop stack on top of it: COSMIC, Orbital, Mesa;
- test and debugging tooling: lock-up detector, build IDs, stress tests, reproduction setups.

Much of the code here is written with AI assistance (Claude/Antigravity), reviewed and tested by a human on real hardware. Commits that were co-written say so in a `Co-Authored-By` trailer. AI-assisted does not mean untested: nothing reaches an integration branch without a hardware run.

## Repositories

Each Redox component we touch is a fork of the upstream repository under the same name: `redox`, `kernel`, `base`, `relibc`, `bootloader`, `redoxfs`, `orbital` and others. New projects that have no upstream live next to them. Every repository's README says what it is, which upstream it tracks, and which branch holds our work.

## Relationship with Redox OS

The Redox OS project does not accept AI-generated contributions, and we respect that. So:

- We do not open merge requests or submit patches to Redox OS, and we do not post our code in their channels.
- **Do not report problems with these forks to the Redox OS issue tracker or chat.** A bug you hit here may be ours. Report it here. If you can reproduce it on an unmodified Redox OS build, it is fair to report it upstream yourself, without our patches.
- Our changes remain public under their original licenses. Anyone may study them, and the Redox OS developers are of course free to use any of it under those licenses, but we do not ask them to.

## Staying in sync with Redox mainline

We want our forks to stay close to upstream. We would rather adopt upstream designs than maintain a separate operating system.

1. **Track upstream.** Every fork keeps an `upstream` remote and merges mainline regularly. When upstream fixes a bug we had also fixed, we switch to their fix and drop ours.
2. **Small patches.** Prefer the minimal change that solves the problem. Avoid reformatting, renaming or restructuring code we do not need to touch, so merges from upstream stay easy.
3. **Prefer upstream's design.** When mainline has solved something (or is moving toward a solution), use theirs and drop our workaround. If we need something they do not have, build it in the style of the surrounding code and keep it self-contained.
4. **Keep patches separable.** One branch per issue, named `i<N>-<slug>`, with the issue number in the commit message. The integration branch (`surface-pro3`) contains only changes that have been verified on the hardware. It is updated with merge commits and never force-pushed.
5. **Release compatibility.** We follow Redox mainline and its tagged releases and merge each new release into our branches. A change that cannot survive that is either reworked or kept clearly marked as experimental.
6. **Architecture-independent fixes are shared.** A fix that is not specific to one CPU architecture goes to every port we maintain, not only the one where it was found.

## Code reuse and licensing

Redox is MIT-licensed, and this org keeps to that spirit.

- **Our code** is released under the same license as the project it modifies (MIT for most of Redox) unless a repository says otherwise. Existing license files and copyright notices are kept.
- **Permissive code** (MIT, BSD, Apache-2.0) can be reused with the license text and attribution kept. Say where it came from in the commit and in the file header.
- **GPL and other copyleft code is not copied or rewritten into Redox code.** That includes porting it line by line, which makes a derived work. The sanctioned uses are:
  - a **separate program** that Redox runs (it keeps its own license and its source stays available);
  - a **dynamically linked library**.

  It is never statically linked into Redox code.
- **Firmware and binary blobs** are only included when their license allows redistribution. Otherwise we document how to obtain them.
- **Clean-room rule for drivers.** Prefer vendor documentation and permissively licensed reference implementations. If a driver's only available reference is GPL, write from the hardware specification instead, or use the reference as a separate program.
- **Record sources.** Each driver or port notes which references and licenses it draws on.

## Supported hardware

| Target | Status |
|---|---|
| Microsoft Surface Pro 3 (x86_64) | Main target. Boots from USB or SD card; desktop, storage, networking, Bluetooth and audio work, with known open issues. |
| ARM boards (Raspberry Pi 4 and others) | Ported alongside; see the ARM repositories for the current list. |
| QEMU / KVM | Used for development and stress tests. |

Anything not listed is untested. Open issues for each target are tracked in the issue tracker.

## Before you try it

- **Back up first.** Installing or booting these builds can overwrite partitions, boot entries or firmware settings. Keep a recovery medium for your existing operating system.
- **Prefer removable media.** Boot from a USB stick or SD card instead of installing over an internal disk.
- **Expect data loss.** File systems, storage drivers and the kernel are under active development. Do not keep the only copy of anything on a disk these builds can write to.
- **Watchdogs and resets.** Some builds enable a hardware watchdog that resets the machine when the system stops responding.

## Security

These builds are research systems. They have not had a security review and should not be relied on to protect data or to face an untrusted network.

To report a security problem, open a **confidential** issue (or contact the maintainers privately) instead of a public one, and give us reasonable time to respond before you disclose it.

## Contributing

- Open an issue first for anything bigger than a small fix, so we can say whether it belongs here.
- Keep one change per branch and per merge request, and reference the issue in commit messages.
- Say what hardware or VM a change was tested on. For kernel, scheduler, memory and driver changes, a stress test or long soak is expected, not just a boot.
- Do not include secrets, personal data, credentials, keys or private hostnames in code, logs or issues.
- If AI tools helped write a change, say so in the commit trailer.
- By contributing, you agree that your contribution is licensed under the license of the repository you contribute to, and that you have the right to license it that way.

## Status

Experimental. These forks are for research, bring-up and testing. Expect rough edges, and do not use them where data loss or downtime would matter.

## Disclaimer of warranty and limitation of liability

THE SOFTWARE, FIRMWARE, BUILDS, DOCUMENTATION AND OTHER MATERIALS IN THIS ORGANIZATION ARE PROVIDED "AS IS" AND "AS AVAILABLE", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, TITLE AND NON-INFRINGEMENT. THE ENTIRE RISK AS TO THE QUALITY, PERFORMANCE AND RESULTS OF USING THEM IS WITH YOU.

IN NO EVENT SHALL THE AUTHORS, CONTRIBUTORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THESE MATERIALS OR THEIR USE. This includes, without limitation, direct, indirect, incidental, special, exemplary or consequential damages; loss of data, profits, revenue or business; damage to or failure of hardware, storage media or firmware; devices that no longer boot; and voided manufacturer warranties. This applies even if they have been advised of the possibility of such damages.

Some jurisdictions do not allow the exclusion of certain warranties or the limitation of liability for certain damages. In those jurisdictions, the exclusions and limitations above apply to the greatest extent permitted by law.

AI-assisted code may contain errors that neither its authors nor its reviewers noticed. Review and test it before you rely on it.

Each repository's own license governs the use of that repository. Where this README and a repository's license differ, the license prevails. Nothing here grants rights beyond those licenses.

## Trademarks

Redox OS is a trademark of its respective owners. Microsoft, Surface and Windows are trademarks of the Microsoft group of companies. Claude is a trademark of Anthropic. Antigravity is trademark of Google LLC. Other names may be trademarks of their respective owners. They are used here only to identify hardware, software and projects. Their use does not imply affiliation with, or endorsement by, any of these owners. This project is not affiliated with Microsoft, Anthropic, Google or the Redox OS project.
