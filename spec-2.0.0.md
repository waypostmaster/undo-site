# UNDO 2.0.0: Product Specification and Engineering Roadmap

## 1. Document control

| Field | Entry |
|---|---|
| Document | Specification and engineering roadmap for UNDO 2.0.0 |
| Status | Draft for client review |
| Baseline | UNDO 1.0.0 engineering deliverable |
| Supersedes | 1.0.0 section 7, "Version 2 roadmap" |
| Continues | Limitation IDs L-01 to L-14, requirement IDs FR-01 to FR-08, decision records ADR-001 to ADR-008 |
| Evidence status | Design document. Numeric figures are acceptance targets unless a sentence says otherwise. No 2.0.0 component has been built or measured. |

"Must" marks a requirement that is tested. "Direct launch" means that a shell, scheduler or other parent starts the command on an ordinary host. "Qualified launch" means that the command is started inside the environment specified in section 7.3.

## 2. Summary of change from 1.0.0

Version 2.0.0 reduces what the command introduces, supplies the environment and lifecycle components that 1.0.0 left to the operator, and measures the result from outside the command.

| Area | 1.0.0 | 2.0.0 |
|---|---|---|
| Implementation | One Python file | One static native executable per platform, with no interpreter and no shared libraries |
| System calls made by the command | Interpreter start-up, import, optional output, exit | One: process exit |
| Output | Quiet by default, reports on request | None in any mode; reports move to a companion |
| Result of a normal run | Always `3` | `3` on direct launch; `0` on qualified launch when an independent observer finds the run within budget |
| Launch environment | Recommended in text | Supplied, versioned and checked before each run |
| Installation | Outside scope | Recorded in an installer-owned receipt and reversible for local artifacts |
| Documentation | FAQ entries 1 to 16 | Entry 16 withdrawn and its number retired |
| Register | 14 entries, 0 closed | 19 entries: 4 closed, 5 moved to a named component, 4 reduced, 2 carried forward, 4 introduced by 2.0.0 |

The full acceptance condition is unchanged and remains unmet. Section 4 states what remains, entry by entry.

## 3. Product requirement and acceptance condition

### 3.1 The requirement

The product requirement is carried over without alteration:

> After termination, the system must be indistinguishable from the counterfactual system in which the invocation did not occur, including records and observations of the invocation.

### 3.2 The tightened condition

Version 1.0.0 was accepted against its own list of cleanup actions. Version 2.0.0 is accepted against measured difference. A release conforms when all four statements hold:

1. Every difference between an invocation and its matched control falls within the net effect budget in section 3.4.
2. Every observed difference maps to an entry in the limitation register. The permitted number of unmapped differences is zero.
3. Every surface that was not measured is listed as unknown. An unknown surface is never counted as equal.
4. The finding is made by a component that the command does not contain, launch or control.

### 3.3 Terms

| Term | Definition |
|---|---|
| Treatment arm | A prepared environment in which the command is launched once. |
| Control arm | An identically prepared environment, held for the same interval, in which the command is not launched. |
| Difference | A manifest field whose content differs between the arms and does not vary between two control arms. |
| Noise field | A manifest field that varies between two control arms. It is reported as unresolved, not as equal. |
| Protected difference | A record belonging to an audit or security authority. It must be present wherever such recording is configured. Its absence is a failure. |
| T1 | The moment at which the parent has collected the command's exit status. |
| T2 | The later of 60 seconds after T1 and complete release of the qualified environment. Acceptance is decided at T2. |

### 3.4 Net effect budget

| ID | Measure | Direct launch | Qualified launch |
|---|---|---:|---:|
| B-01 | System calls made by the command after its image is loaded | 1 | 1 |
| B-02 | User-mode instructions on the longest path, by disassembly | ≤ 16 | ≤ 16 |
| B-03 | Files loaded to start the command | 1 | 1 |
| B-04 | Size of the executable image on disk | ≤ 4,096 bytes | ≤ 4,096 bytes |
| B-05 | Bytes written by the command to any descriptor | 0 | 0 |
| B-06 | Descriptors opened or duplicated by the command | 0 | 0 |
| B-07 | Processes created by the command | 0 | 0 |
| B-08 | Files created, removed, renamed or changed in content at T2 | 0 | 0 |
| B-09 | File timestamps changed at T2 | ≤ 1 (executable access time) | 0 |
| B-10 | Process-table entries remaining after the parent collects the status | 0 | 0 |
| B-11 | Differences that map to no register entry | 0 | 0 |
| B-12 | Reduction in median CPU time per launch, relative to 1.0.0 on the same host | ≥ 90% | Reported |
| B-13 | Protected differences missing where recording is configured | 0 | 0 |

B-08 and B-09 exclude protected records and the parent's own files, such as a scheduler journal, which belong to L-04 and L-06. B-12 is provisional until milestone M0 measures the 1.0.0 baseline.

### 3.5 Residual class count

| Configuration | Original classes L-01 to L-14 still showing a difference |
|---|---:|
| 1.0.0, any launch | 14 |
| 2.0.0, direct launch | 11 |
| 2.0.0, qualified launch, measured against the control arm at T2 | 8 |

The direct figure removes L-07, L-10 and L-12. The qualified figure also removes L-01, L-04 and L-05. L-15 concerns documentation rather than invocation and is not counted here. Effects introduced by the new components, L-16 to L-19, are also excluded and are listed in section 4.4.

## 4. Disposition of the limitation register

### 4.1 Categories

- **CLOSED:** the mechanism or item that produced the effect is absent from 2.0.0 in every supported form.
- **REDUCED:** the effect remains, is smaller, and has a stated measurement.
- **MOVED:** the effect is handled by a named component other than the command. What remains without that component is stated.
- **CARRIED FORWARD:** the effect remains, and the grounds are stated.

### 4.2 Register

| ID | Effect | Disposition | Mechanism or component | What remains |
|---|---|---|---|---|
| L-01 | Effects before application entry | MOVED | Qualified launch environment; interpreter start-up is removed outright | On direct launch: parsing by the parent, process creation, loading of one image |
| L-02 | CPU, scheduling, cache, energy and heat | REDUCED | One system call, at most 16 instructions, one image | A smaller, nonzero quantity of each |
| L-03 | PID allocation, accounting, counters, wait result | MOVED | Qualified launch environment, whose kernel is discarded | Host CPU accounting for the environment; on direct launch, one PID and one accounting entry |
| L-04 | Shell history, `$?`, notifications, integrations | MOVED | Shell integration `undo-shell`; no shell takes part in the guest launch | Echo of the typed line, `$_`, pipeline-status arrays, short-lived recall in some shells |
| L-05 | File access times and metadata | MOVED | Read-only image in the qualified launch environment | On direct launch, at most one access time |
| L-06 | Audit records, telemetry, remote collectors | CARRIED FORWARD | None, on principle | Every such record, intact |
| L-07 | Requested output and its consumers | CLOSED | The command contains no output operation | None from the command |
| L-08 | A person's memory | CARRIED FORWARD | No technical inverse exists | The memory, including readers' recollection of the item in L-15 |
| L-09 | Released memory, swap, dumps, residue | REDUCED | No program data; locked guest memory; zero-on-free host requirement | Physical remanence and processor caches |
| L-10 | Interrupted cleanup | CLOSED | The command acquires nothing that requires cleanup | None from the command; environment release is L-16 |
| L-11 | Concurrent activity and attribution | REDUCED | Matched control arms, single-processor guest, repeated trials | Host-level concurrency, stated as a detection bound |
| L-12 | Interpreter hooks and start-up writes | CLOSED | No interpreter, no dynamic loader, no configuration file | None |
| L-13 | Installation and download records | MOVED | Installer `undo-install` and its receipt | Server logs, transfer records, backups, package-manager logs, directory timestamps, distributed copies of 1.0.0 documentation |
| L-14 | Effects outside the inventory | REDUCED | Versioned manifest, unknown-surface list, seeded-fault campaign | Surfaces that nobody has listed |
| L-15 | 1.0.0 FAQ entry 16 | CLOSED | Withdrawal: entry removed, number retired, no successor issued | None in the 2.0.0 documentation set; distributed copies are carried under L-13 and recollection under L-08 |

### 4.3 Entries that need further statement

**L-01, effects before application entry.** The command cannot observe the state that preceded it, so 2.0.0 no longer assigns this task to the command. In a qualified launch, process creation and image loading take place under a guest kernel whose overlay and memory are discarded. The control arm passes through the same preparation and disposal, so the comparison isolates the invocation. On direct launch the entry remains open, reduced from an interpreter, its start-up modules and a script to one image.

**L-02, physical activity.** Heat released to a room is not recovered, and no reversal is specified. The position is a smaller quantity, honestly measured. CPU time is measured on every certified platform. Energy is measured only where the processor exposes a counter, and is reported as "below resolution" when the difference is smaller than the variation between control arms. That phrase describes the instrument and must not be reworded as zero.

**L-03, kernel accounting.** Setting a PID counter backwards on a shared host could affect concurrent processes, so it is prohibited. Within the guest, the counter, accounting entry and wait result cease to exist on release. The host still accounts for the guest as a whole. Any additional host CPU time in the treatment arm is reported here and under L-02.

**L-04, shell state.** A child process cannot repair its parent, but a function running inside the parent can avoid causing part of the difference. The integration supplies one function:

```sh
undo() {
    set -- "$?" "$@"
    [ "$#" -eq 1 ] || return 2
    /opt/undo/bin/undo || [ "$?" -eq 3 ] || return 1
    return "$1"
}
```

The function holds the previous exit status in its positional parameters, creates no variable, and returns that status to the caller. The absolute path avoids a new entry in the shell's table of command locations.

History is a matter of prior configuration. Common shells can be set to omit a line that begins with a space. The integration documents the setting for each supported shell, and never edits a history file. Some shells keep the omitted line available for recall until the next command is entered. The line typed at a terminal also remains in the scrollback, because the terminal echoed it before the command existed. Where an organisation designates shell history as an audit source, L-06 governs and the omission setting must not be used.

**L-05, access times.** Loading an image can update its access time before its first instruction executes. Writing the earlier time back would alter the change time, so ADR-004 is retained. Prevention is the only method used: the guest image is mounted read-only. On direct launch, the installer creates no symbolic link, so only the executable's own access time is exposed. It is unaffected if the operator has mounted the filesystem with access-time updates disabled.

**L-06, audit and security records.** These records belong to the authorities that collect them, and their integrity is a condition of any credible acceptance test. Version 2.0.0 carries this entry forward on principle and will not schedule its closure. Section 9 gives the consequences.

**L-08, human memory.** No mechanism is offered, and none is under investigation. Unattended launch reduces the number of people who observe a run. It does not affect those who configured the schedule or later read its records. The second observer's attestation remains the only accepted evidence.

**L-09, memory residue.** The command stores no data of its own, but the operating system places its argument list and environment in memory, and these may include sensitive caller data. The qualified environment supplies an empty environment list, disables crash dumps, locks guest memory against host swap, and requires a host kernel that clears freed pages. Remanence in memory modules and content in processor caches remain, unmeasured.

**L-10, interrupted cleanup.** In 1.0.0, a signal could arrive between acquiring and releasing a descriptor. In 2.0.0 no resource is acquired after loading, so that interval does not exist. Forced termination and normal exit differ only in the status reported to the parent. Interruption of the qualified launcher is registered under L-16.

**L-11, attribution.** Zero differences in a finite campaign do not establish that differences cannot occur. With 1,000 independent matched pairs and no difference observed, the approximate 95% upper bound on the rate of occurrence is 0.3%. The verdict must quote the number of pairs and this bound.

**L-14, incomplete inventory.** Seeded faults show that the observer detects the kinds of difference it was built to detect. They do not prove that the inventory is complete. Certification therefore applies only to the named manifest version, which is published with its list of unknown surfaces.

**L-15, 1.0.0 FAQ entry 16.** This entry is a residual effect of the 1.0.0 release rather than of an invocation. It is closed by withdrawal, in four parts:

1. The entry is removed from the 2.0.0 documentation set.
2. The number 16 is retired and is not reassigned. If the sequence is extended beyond 15, the next number is 17.
3. No successor entry is issued.
4. The 2.0.0 documentation contains no FAQ entry whose form is a bare interrogative. Every FAQ entry must name the component, behaviour or status to which it refers.

Withdrawal does not reach copies of the 1.0.0 documentation already distributed, which are carried under L-13, or readers' recollection of the entry, which is carried under L-08.

### 4.4 Entries introduced by 2.0.0

| ID | New effect | Severity | Treatment |
|---|---|---|---|
| L-16 | Creating, running and releasing the qualified environment: host processes, memory, storage reads, CPU time, and the launcher's own shell or scheduler record | High | Present in both arms, disclosed in the verdict and measured separately against an idle host. Interrupted release is detected and completed at the next launcher start. |
| L-17 | Observer manifests, verdicts and companion reports | Medium | Held in memory and discarded by default. Written only to a destination the operator names. |
| L-18 | The installer receipt, installed files, and changed parent-directory timestamps | Medium | Receipt removed last during reversal. Directory timestamps are not rewritten. |
| L-19 | The line in a shell start-up file that loads the integration | Medium | Added by the operator, not by the installer. The installer prints the exact line for addition and removal. |

A qualified launch has a larger total footprint on the host than a direct launch, because of L-16. It yields a smaller attributable difference and a verifiable result.

## 5. Disposition of the 1.0.0 roadmap items

| Item | Disposition | Position |
|---|---|---|
| Undo the download of the program | IN SCOPE for local artifacts | `undo-install` records and reverses what it created. |
| Undo the decision to write the program | WITHDRAWN | No before-state, ownership or acceptance criterion can be established. |
| Enterprise SSO | DEFERRED to 2.1.0 | Limited to distribution administration. Excluded from invocation. |

**Download.** The installer records each file it creates, including any archive it fetched itself, together with its digest, mode and owner, and whether the path existed beforehand. Reversal removes a file only when the current digest matches the receipt. It removes a directory only when the installer created it and it is empty. A file that does not match is left in place and reported to the operator. Files fetched by a browser or another tool are not in the receipt and are not touched. Server logs, network accounting, backups and cached copies held elsewhere remain.

**Decision.** Version 1.0.0 listed this item as research only and asked whether a bounded acceptance criterion could be found. Applying the eligibility tests of the undo model answers the question. The prior state of the people concerned was not recorded, that state does not belong to an invocation, and altering project records to imply a different history would destroy evidence held by others. The item fails all three tests. It is withdrawn, and no successor is planned.

**SSO.** Authenticating each invocation would create an identity-provider record for every run, add network activity to a command that has none, and enlarge L-06. That form is excluded permanently. Authentication of the people who publish releases and administer an internal distribution channel does not touch the invocation path and is planned for 2.1.0.

## 6. Requirements

### 6.1 Requirements carried from 1.0.0

| ID | 2.0.0 position |
|---|---|
| FR-01 | Retained. Unmet for the full condition; measured against the budget. |
| FR-02, FR-03 | Retired. The command acquires no descriptor and has no interpreter policy to restore. |
| FR-04 | Retained. |
| FR-05 | Replaced by FR-12 and FR-13. |
| FR-06 | Retained, and extended to the whole process lifetime by FR-10. |
| FR-07, FR-08 | Retained. FR-08 is made specific by FR-14 and FR-15. |

### 6.2 New functional requirements

| ID | Requirement | Test |
|---|---|---|
| FR-09 | The command must be a static executable that names no program interpreter and no shared library. | V-01 |
| FR-10 | The command must make exactly one system call after loading: process exit. | V-02 |
| FR-11 | The command must not read its environment, standard input or any file. | V-01, V-02 |
| FR-12 | The command must accept no arguments. Any argument produces status `2` with no output. | V-03 |
| FR-13 | Version, help, scope and planning information must be supplied by `undo-report`, which must not launch the command. | V-04 |
| FR-14 | The command must return `3` on every argument-free run, in every environment. | V-03 |
| FR-15 | Only `undo-env` may return `0` for an execution, and only on a conforming verdict from the observer. | V-07, V-08 |
| FR-16 | `undo-env` must check every item of the qualification profile before launch and return `5`, without launching the command, if any item fails. | V-06 |
| FR-17 | `undo-env` must obtain acknowledgement that configured guest audit records have reached the host collector before it releases the guest. | V-09 |
| FR-18 | If that acknowledgement is not received, `undo-env` must retain the guest and return `6`. | V-09 |
| FR-19 | The verdict must list measured, noise and unknown surfaces, protected differences, manifest version and trial count. | V-08 |
| FR-20 | `undo-install` must write its receipt before the first installed file, and update it after each file. | V-10 |
| FR-21 | Reversal must remove only artifacts whose path and digest match the receipt, and must report each artifact left in place. | V-10 |
| FR-22 | The shell integration must return the exit status that preceded the call when the command completes with `3`. | V-05 |
| FR-23 | No component may edit shell history, file timestamps, audit records or security telemetry. | V-02, V-09, source review |
| FR-24 | No component may run on a schedule or remain resident unless the operator arranges it. | V-11 |
| FR-25 | The released documentation must contain no entry numbered 16 in the FAQ sequence, and every FAQ entry must name a component, behaviour or status. | V-12 |

### 6.3 Non-functional requirements

| ID | Requirement | Test |
|---|---|---|
| NFR-01 | The budget in section 3.4 must hold on every certified platform. | V-01 to V-08 |
| NFR-02 | Two builds from the same source and toolchain must be byte-identical. | Independent rebuild |
| NFR-03 | Every release artifact must have a detached signature and a published digest. | Release check |
| NFR-04 | The command must run without elevated privilege. `undo-env` may require access to the host virtualisation device and permission to lock guest memory. `undo-install` requires write access to its destination. | V-03, V-06, V-10 |
| NFR-05 | No component except `undo-install fetch` may use the network. | Trace of each component |
| NFR-06 | The command must complete 10,000 consecutive direct launches, each returning `3`, with no unreaped process and no file created. | V-03 |
| NFR-07 | The observer must detect 100% of seeded faults, with zero conforming verdicts issued for a faulty variant. | V-07 |
| NFR-08 | The command's complete source must fit in one review: no more than 100 lines per architecture, including comments. | Source review |

## 7. Architecture

### 7.1 Components

| Component | Function |
|---|---|
| `undo` | The command. Checks the argument count and exits. |
| `undo-env` | Checks, creates, runs and releases the qualified launch environment. |
| `undo-observe` | Compares arms and issues a verdict. |
| `undo-install` | Fetches, installs, verifies and reverses, using a receipt. |
| `undo-shell` | A shell function sourced by the operator. |
| `undo-report` | Prints version, help, scope and plan. |

A direct installation requires only `undo` and `undo-install`. The command starts none of the others.

### 7.2 The command

At entry the operating system has placed the argument count on the stack. The command reads that count, selects status `2` or `3`, and requests process exit. It has no writable data segment, heap or signal handler. It does not detect whether it is in a qualified environment, since doing so would require further operations and would make its behaviour depend on the measurement.

The first certified platforms are Linux on x86-64 and AArch64, where the system-call interface is a stable contract and a static executable without a runtime library is supported. Other operating systems require a system library or loader at process start. They need separate budgets and are scheduled for 2.1.0.

### 7.3 The qualified launch environment

The environment is a disposable virtual machine with one virtual processor, defined by a versioned profile:

| Property | Requirement | Entry addressed |
|---|---|---|
| Kernel and root image | Fixed digest, mounted read-only | L-01, L-05 |
| Writable storage | Memory-backed overlay, discarded on release | L-01, L-03 |
| Network | No device present | L-14 |
| Guest memory | Locked on the host; host clears pages when freed | L-09 |
| Crash dumps and swap | Disabled in the guest | L-09 |
| Launch method | Guest agent starts the command directly, with no shell and an empty environment list | L-04, L-09 |
| Audit | Follows host policy; records exported through a one-way channel before release | L-06 |
| Concurrent guest tasks | Fixed list, identical in both arms | L-11 |

The run sequence is:

1. `undo-env` checks the profile and starts the guest.
2. The guest agent sends a state listing to `undo-observe`.
3. The guest agent launches the command and collects status `3`. This is T1.
4. The guest agent sends a second state listing.
5. The guest exports its audit records, and the host collector acknowledges them.
6. `undo-env` stops the guest. `undo-observe` inspects the overlay, and the guest is then released.
7. `undo-observe` compares host surfaces at T2 and issues the verdict.
8. `undo-env` returns the corresponding status.

In the control arm, step 3 is replaced by a wait of the same length.

### 7.4 The independent observer

`undo-observe` runs on the host and has read-only access to the stopped guest's overlay. It is built from a separate source tree, maintained by a different role from the command, and shares no code with it.

By default, a run is compared with a reference control manifest supplied with the environment image. With `--paired`, a fresh control arm is executed for the comparison. Certification accepts paired evidence only.

### 7.5 Decision records

ADR-002, ADR-003, ADR-004 and ADR-006 are retained. ADR-001 is retained and refined by ADR-010. ADR-005 is superseded by ADR-009. ADR-007 is superseded by ADR-011. ADR-008 is retained for the command and supplemented by ADR-013.

**ADR-009: Use a static native executable.**
*Decision:* Implement the command per architecture, without an interpreter or runtime library.
*Consequences:* L-12 closes, and L-01, L-02 and L-05 shrink. Single-source portability is given up; each platform requires its own build, review and certification.

**ADR-010: Separate execution from certification.**
*Decision:* A program cannot observe its own aftermath. The command returns `3` on every argument-free run. Status `0` for an execution is issued only by the launcher, on the observer's verdict.
*Consequences:* A direct run still reports incomplete restoration, which is accurate. A conforming result requires the qualified environment.

**ADR-011: Remove every flag from the command.**
*Decision:* Move all reporting to `undo-report`.
*Consequences:* L-07 closes for the command. Callers that pass flags must change. An invalid call is reported by status alone.

**ADR-012: Use a disposable virtual machine for qualification.**
*Decision:* Use a guest with its own kernel, because a container shares the host kernel's accounting and page cache.
*Consequences:* More state is contained and discarded. Host resource use is greater than for a container and is registered as L-16.

**ADR-013: Give lifecycle reversal to the installer.**
*Decision:* A separate installer owns the receipt and performs reversal only on an explicit operator request.
*Consequences:* Local installation becomes reversible. The receipt is an additional artifact, L-18.

**ADR-014: Preserve the caller's exit status in the integration.**
*Decision:* `$?` cannot carry both the previous status and the command's result. The interactive function returns the previous status. Callers that need the result use the absolute path.
*Consequences:* One difference in L-04 is removed. Scripts that branch on `3` must not call the function.

## 8. Interface

### 8.1 Commands

```text
/opt/undo/bin/undo
undo-env check | run [--paired] [--report PATH]
undo-observe compare CONTROL TREATMENT
undo-install fetch | apply | verify | reverse
undo-report version | help | scope | plan
```

`/opt/undo/bin/undo` is the default installed path and is used throughout this document. The integration makes `undo` available as a function name.

### 8.2 Exit statuses

| Status | `undo` | `undo-env run` |
|---:|---|---|
| `0` | Never returned | Execution completed; the observer found it within budget for the named profile and manifest |
| `1` | Never returned | Operational error |
| `2` | One or more arguments supplied | Unsupported or conflicting arguments |
| `3` | Execution completed; residual effects not assessed and assumed to remain | Never returned |
| `4` | Never returned | Execution completed; at least one difference exceeded the budget |
| `5` | Never returned | Host or profile did not qualify; the command was not launched |
| `6` | Never returned | Indeterminate: incomplete measurement or unacknowledged audit export |

Status `0` is limited to the named profile and manifest. It does not certify the full requirement, and the verdict must say so. The other companions return `0` on success, `1` on error and `2` on incorrect usage. Their `0` makes no restoration claim. The target for certified platforms is status `0` on 100% of qualified runs in the release campaign.

### 8.3 Breaking changes

| ID | Change | Action for callers |
|---|---|---|
| BC-01 | The file is a native executable, not Python source. | Remove `python3 -I -S -B` from the launch line. |
| BC-02 | `--help`, `--version`, `--dry-run` and `--verbose` are removed. | Use `undo-report help`, `version`, `plan` and `scope`. |
| BC-03 | An invalid call prints no message. | Inspect the status. |
| BC-04 | Status `0` is no longer returned by the command. | Do not use the command for version checks. |
| BC-05 | Status `1` is no longer returned by the command. | Treat a launch failure as a condition reported by the parent. |
| BC-06 | Keyboard interruption is no longer handled and converted to `130`. | Expect termination by signal. Many shells still display `130`. |
| BC-07 | `undo-report plan` returns `0`; `--dry-run` returned `3`. | Update any check on the preview. |
| BC-08 | Python functions are no longer available for import. | Remove test imports. |
| BC-09 | Supported platforms are Linux on x86-64 and AArch64. | Remain on 1.0.0 elsewhere until 2.1.0. |
| BC-10 | FAQ number 16 is retired. | Remove references and links to it. |

## 9. Security and privacy

**Audit and security records.** No component may delete, alter, delay, filter or suppress an audit record, security event or monitoring observation. This is a permanent exclusion, not a limitation awaiting a mechanism. For L-06 it has three consequences:

1. The full acceptance condition cannot be met on a system that records process execution. This outcome is accepted.
2. A record that should exist and does not is a failed test under B-13, not an improved result.
3. Discarding a guest must not discard its audit trail. Export precedes release, and a failed export prevents it.

**Misuse.** The qualified environment runs only the command identified by digest in its profile. The shell integration changes no history setting.

**Supply chain.** The command is small enough for complete review at the instruction level. Reproducible builds let a third party confirm that the published file corresponds to the reviewed source. A compromised kernel, virtual-machine monitor or observer defeats the verdict, and all three are named in the trusted computing base.

**Privacy.** Reports exclude user names, host names, environment contents and command history. The receipt contains installation paths, which can include a user name on a per-user installation. It is therefore readable only by its owner.

## 10. Verification

### 10.1 Test register

| ID | Test | Expected result |
|---|---|---|
| V-01 | Inspect headers, segments, size and disassembly of the release file. | No interpreter entry, dynamic section or writable data segment; B-02 and B-04 met |
| V-02 | Trace a launch from image loading to termination. | Exactly one system call by the command: process exit |
| V-03 | Launch with zero arguments, one argument, 100 arguments, and an argument containing control characters. Run the reliability campaign. | `3`, then `2` for each remaining case; no output |
| V-04 | Run every `undo-report` mode under a process trace. | The command is not launched |
| V-05 | Set prior statuses 0, 1 and 42 in each supported shell, call the function, and compare shell state. | Prior status returned; differences limited to those listed under L-04 |
| V-06 | Break each profile property in turn. | `5`; no launch of the command |
| V-07 | Substitute each seeded-fault variant for the command, using a test-only profile. | `4`; the correct field identified |
| V-08 | Run the paired acceptance campaign. | `0` on every treatment; B-01 to B-11 and B-13 met |
| V-09 | Enable guest auditing, then repeat with the collector blocked. | Record present on the host; then `6`, with the guest retained |
| V-10 | Install, reverse, and compare. Repeat with one modified file and with an interruption after each file. | Matching artifacts removed; modified file retained and reported; interrupted installation reversible |
| V-11 | Inspect processes, timers and services after each component exits. | No component remains |
| V-12 | In the release gate, parse the FAQ sequence in every released document. Repeat with a test document containing an entry numbered 16. | Released set: no entry 16, and each entry tagged with a component, behaviour or status. Test document: rejected |

System-call tracing alters the execution it measures. V-02 is therefore run separately from V-08, and no traced run counts toward the campaign.

### 10.2 Acceptance campaign

The campaign is repeated on each certified platform:

1. **Calibrate.** Run 200 control-to-control pairs. Fields that vary are listed as noise. A field named in the budget may not be placed on this list; if it varies, the environment is corrected and calibration restarts.
2. **Challenge.** Run 12 seeded-fault variants, 100 times each. The variants include a file created, a file altered, an access time changed, one byte of output, a child process, a leftover process, a changed file mode, and an audit record withheld by the test harness. All 1,200 runs must be rejected.
3. **Compare.** Run 1,000 treatment-to-control pairs in randomised order. The observer receives arms labelled A and B, without being told which is the treatment.
4. **Decide.** Record every difference at T2, map each to the register, and evaluate the budget.
5. **Repeat independently.** A person outside the development team repeats steps 1 to 4 from the published artifacts, using 100 pairs in step 3.

Step 2 precedes step 3 because a finding of no difference is acceptable only from an observer already shown to report one.

### 10.3 Second-observer attestation

The 1.0.0 second-observer test is retained. An auditor watches one direct launch through an independent monitoring channel and then confirms in writing whether the record remains and whether they recall the event. The expected answer to both questions is yes. The attestation is filed as evidence for L-06 and L-08. A release may not describe either entry as closed.

## 11. Applications

The five applications below rely only on properties specified in this document: a known digest, one process, no output, a fixed status, and a bounded, published list of effects.

### 11.1 Confirming that process-start telemetry is recorded

**Setting:** Corporate. **User:** A security operations engineer responsible for audit or endpoint coverage.

**Procedure:** On a Linux host with an existing audit rule for program execution, run the command once and query for it:

```sh
/opt/undo/bin/undo
ausearch -x /opt/undo/bin/undo --start recent
```

Then locate the same event in the central collector by host, time and file digest, and record the delay between the two. Repeat after each sensor upgrade or policy change.

**Grounds:** The expected result is known in advance: one program execution, with a published digest and exit status `3`. The command opens no connection and creates no file, so the test adds no unrelated events to investigate. A missing central event with a present local event places the fault between the two.

**Limit:** The test covers the process-start path on one host at one time. It does not show that the sensor would detect hostile behaviour or record file and network activity.

### 11.2 Checking a clean-workspace gate in continuous integration

**Setting:** Corporate. **User:** A build engineer who maintains a gate that rejects jobs that modify the source tree.

**Procedure:** Exercise the gate in both directions, with the reports stored outside the tree:

```sh
export GIT_OPTIONAL_LOCKS=0
reports=$(mktemp -d)
state() { git status --porcelain --untracked-files=all --ignored; }

state > "$reports/before"
rc=0; /opt/undo/bin/undo || rc=$?
test "$rc" -eq 3 || exit 1
state > "$reports/after"
cmp "$reports/before" "$reports/after" || exit 1      # must match

touch gate-probe.tmp
state > "$reports/changed"
rm gate-probe.tmp
if cmp -s "$reports/before" "$reports/changed"; then exit 1; fi   # must differ
```

**Grounds:** A gate can fail in two ways: by accepting a changed tree or by rejecting an unchanged one. The command supplies the unchanged case with a real process launch, and the probe file supplies the changed case. If the first comparison fails, the difference came from the runner, a concurrent job or the gate itself.

**Limit:** The comparison covers what the version-control tool reports. It does not cover repository internals, caches or files outside the tree.

### 11.3 Teaching the traces left by a single process

**Setting:** Educational. **User:** An instructor and students in an operating-systems, digital-forensics or incident-response course.

**Procedure:** Give each group two copies of one virtual-machine snapshot. The group runs the command in one copy and leaves the other as the control. Students first predict every trace, then search for evidence in access times, process accounting, shell history, the audit log and the system journal. A separate run shows the complete system-call sequence:

```sh
strace /opt/undo/bin/undo
```

Students compare their findings with register entries L-01 to L-14 and classify each as found, not found or not measurable with the tools supplied.

**Grounds:** The process makes one system call and has complete, reviewable source, so any other trace must originate with the shell, kernel, loader or monitoring tools. This gives students a bounded search with a published reference for assessment, and it introduces the control sample as part of the method.

**Limit:** The exercise covers execution traces only. Persistence, network activity and deliberate concealment need other specimens. The students' tools leave traces that must be accounted for separately.

### 11.4 Rehearsing scheduled-job deployment and rollback

**Setting:** Corporate. **User:** A systems administrator introducing a scheduler, a change procedure or an on-call runbook.

**Procedure:** Deploy the command as a systemd service with a timer:

```ini
# undo-rehearsal.service
[Service]
Type=oneshot
ExecStart=/opt/undo/bin/undo
SuccessExitStatus=3

# undo-rehearsal.timer
[Timer]
OnCalendar=*:0/15

[Install]
WantedBy=timers.target
```

Enable the timer. Confirm two runs in the journal. Remove `SuccessExitStatus=3`, reload the manager, and confirm that the failure alert reaches the on-call contact. Restore the setting, then disable the timer, remove both files, reload the manager, and verify that no unit remains.

**Grounds:** Scheduling, permissions, logging, alerting, approval and rollback are all exercised with real units. The job itself changes no application data, so a mistake in the rehearsal requires no data recovery. The fixed nonzero status provides a repeatable alert test.

**Limit:** The rehearsal does not test compensation for a job that writes data, holds locks, runs for a long time or depends on other services.

### 11.5 Checking personal shell history settings

**Setting:** Personal. **User:** A person who wants to confirm what their shell records before typing a command that contains private information.

**Procedure:** In Bash, with `HISTCONTROL=ignorespace` set in the start-up file, open a new terminal. Enter the command twice, the second time with one leading space:

```sh
/opt/undo/bin/undo
 /opt/undo/bin/undo
history | tail -n 5
```

One new entry for the command should appear. Two entries mean that the setting is not in effect, perhaps because a later line in a start-up file replaced it. Close the terminal, open another, and inspect the saved history in the same way.

**Grounds:** The check examines the actual combination of shell, start-up files and extensions on that person's machine. The command name is easy to recognise in the list, and both runs have the same known outcome, so the number of entries is the only variable of interest.

**Limit:** The result applies to that shell and account. It does not cover terminal scrollback, session recording, system auditing or history synchronisation tools. Secrets should still be entered through a method designed for them.

## 12. Engineering roadmap

### 12.1 Sequence

Sizes are relative: S is contained within one component; M spans one component and its tests; L spans several components; XL requires new infrastructure and repeated qualification. They are not delivery dates.

| Milestone | Release | Size | Depends on |
|---|---|---:|---|
| M0 Baseline | None | M | 1.0.0 |
| M1 Command | 2.0.0-alpha.1 | M | M0 |
| M2 Observer | 2.0.0-alpha.2 | L | M0 |
| M3 Qualified environment | 2.0.0-beta.1 | XL | M1, M2 |
| M4 Lifecycle, shell and documentation | 2.0.0-beta.2 | L | M1 |
| M5 Qualification | 2.0.0-rc.1 | L | M3, M4 |
| M6 General availability | 2.0.0 | S | M5 |
| M7 Platform extension | 2.1.0 | XL | M6 |

M1 and M2 may proceed in parallel and must be staffed by different people. M4 may proceed alongside M3.

### 12.2 M0: Baseline

The 1.0.0 test plan was supplied without execution results. M0 supplies them, so that later reductions are measured against evidence.

| Work package | Entries | Size | Owner |
|---|---|---:|---|
| WP-0.1 Execute the 1.0.0 unit and integration tests | All | S | Quality lead |
| WP-0.2 Record system calls, files loaded, CPU time and timestamps for 1.0.0 | L-01, L-02, L-05, L-12 | M | Measurement engineer |
| WP-0.3 Draft manifest version 1 | L-14 | S | Measurement engineer |

- **Entry:** 1.0.0 source identified by digest; one reference host available for each architecture.
- **Exit:** every 1.0.0 test has a recorded result; baseline medians vary by no more than 10% across three repeated sessions; B-12 is confirmed or revised in writing.
- **Principal risk:** baseline noise conceals later reductions. Response: fix host configuration and report medians with ranges.

### 12.3 M1: Command

| Work package | Entries | Size | Owner |
|---|---|---:|---|
| WP-1.1 Implement the command for x86-64 and AArch64 | L-01, L-02, L-05 reduced; L-07, L-10, L-12 closed | S | Core engineer |
| WP-1.2 Reproducible build and detached signing | Supports NFR-02, NFR-03 | M | Release engineer |
| WP-1.3 Instruction-level review | Supports NFR-08 | S | Security reviewer |

- **Entry:** M0 exit met; ADR-009 to ADR-011 approved.
- **Exit:** V-01, V-02 and V-03 pass on both architectures; two independent builds match; B-12 met.
- **Principal risk:** a toolchain adds segments or metadata that exceed the budget. Response: pin the toolchain and check the file layout on every build.

### 12.4 M2: Observer

| Work package | Entries | Size | Owner |
|---|---|---:|---|
| WP-2.1 State collection and comparison | L-11, L-14 reduced | L | Measurement engineer |
| WP-2.2 Seeded-fault variants | L-14 reduced | M | Quality lead |
| WP-2.3 Verdict format, with memory-only default | L-17 contained | S | Measurement engineer |

- **Entry:** manifest version 1 approved; observer staffing confirmed as separate from the core engineer.
- **Exit:** all 12 variants detected in 100 runs each on a test guest; 200 control pairs produce no variation in a budgeted field; the comparison identifies unmeasured fields as unknown.
- **Principal risk:** the observer omits a surface and reports agreement. Response: publish the unknown list and obtain an external review of the manifest.

### 12.5 M3: Qualified environment

| Work package | Entries | Size | Owner |
|---|---|---:|---|
| WP-3.1 Guest image, read-only root and memory overlay | L-01, L-03, L-05 moved | L | Platform engineer |
| WP-3.2 Profile checks and refusal behaviour | L-09, L-11 reduced | M | Platform engineer |
| WP-3.3 Audit export with acknowledgement | L-06 preserved | M | Security engineer |
| WP-3.4 Release after interruption | L-16 contained | M | Platform engineer |

- **Entry:** M1 and M2 exits met; ADR-012 approved.
- **Exit:** V-06, V-07 and V-09 pass; 100 paired runs return `0`; after forced termination of the launcher at each of its stages, the next start releases every abandoned guest whose audit export is complete and reports any that it retains.
- **Principal risk:** variation introduced by the environment exceeds the difference under study. Response: fix the task list, use one virtual processor and increase calibration trials.

### 12.6 M4: Lifecycle, shell and documentation

| Work package | Entries | Size | Owner |
|---|---|---:|---|
| WP-4.1 Installer, receipt and reversal | L-13 moved; L-18 contained | L | Release engineer |
| WP-4.2 Shell integration for Bash, Zsh and one POSIX `sh` | L-04 moved; L-19 contained | M | Shell engineer |
| WP-4.3 `undo-report` | L-07 supported; L-17 contained | S | Core engineer |
| WP-4.4 Migration guide and register text | All | S | Documentation |
| WP-4.5 Withdraw 1.0.0 FAQ entry 16, retire the number, and add V-12 to the release gate | L-15 closed | S | Documentation |

- **Entry:** command path and status contract frozen after M1.
- **Exit:** V-04, V-05, V-10, V-11 and V-12 pass; reversal after interruption at every file boundary leaves no matching artifact; a reader outside the team completes section 13 without assistance.
- **Principal risk:** reversal removes a file the operator has changed or replaced. Response: match on both path and digest, and retain any file that does not match.

### 12.7 M5: Qualification

| Work package | Entries | Size | Owner |
|---|---|---:|---|
| WP-5.1 Full acceptance campaign on both platforms | L-01 to L-05, L-09 to L-11, L-14 | L | Quality lead |
| WP-5.2 Independent repetition and second-observer attestation | L-06, L-08 | M | External assessor |
| WP-5.3 Security review of launcher, installer and export | L-06, L-13, L-16 | M | Security reviewer |
| WP-5.4 Walkthrough of the five applications | None | S | Documentation |

- **Entry:** M3 and M4 exits met; interface frozen; no open defect that affects a budget measure.
- **Exit:** section 10.2 completed on both platforms; no unmapped difference; attestation filed; every procedure in section 11 executed as printed.
- **Principal risk:** a late difference requires a manifest change. Response: any change to the command, profile or manifest restarts the campaign for the affected platform.

### 12.8 M6: General availability

| Work package | Entries | Size | Owner |
|---|---|---:|---|
| WP-6.1 Publish artifacts, digests, signatures, manifest, results, final register and breaking-changes list | All | S | Release engineer |

- **Entry:** M5 exit met; client decision recorded on every question in section 14 except Q-07.
- **Exit:** a clean host installs, verifies, runs and reverses using only published artifacts; published digests match the qualified files; V-12 passes on the published documentation; the register states 4 closed, 5 moved, 4 reduced, 2 carried forward and 4 introduced.
- **Principal risk:** the published file differs from the qualified file. Response: promote the qualified artifact without rebuilding it.

### 12.9 M7: Release 2.1.0

| Work package | Entries | Size | Owner |
|---|---|---:|---|
| WP-7.1 Feasibility and platform-specific budgets for macOS and Windows | L-01, L-05, L-14 | L | Platform engineer |
| WP-7.2 Native command and scheduler guidance for each approved platform | L-01, L-04 | L | Core engineer |
| WP-7.3 SSO for distribution administration | L-13 | L | Security engineer |
| WP-7.4 Extended manifest for energy and storage-device counters | L-02, L-14 | M | Measurement engineer |

- **Entry:** 2.0.0 published; platform priority confirmed by the client.
- **Exit:** each new platform passes section 10.2 against its own published budget; a trace of the command shows no identity-provider contact during invocation.
- **Principal risk:** mandatory loaders and operating-system execution caches prevent a new platform from meeting the Linux budget. Response: publish a separate budget, or do not certify the platform.

## 13. Migration from 1.0.0

### 13.1 What scheduled jobs will encounter

| Existing configuration | Result if only the file is replaced | Change |
|---|---|---|
| `python3 -I -S -B ./undo` | The Python interpreter rejects the native file and reports an error, normally with status `1`. | Launch the file directly. |
| Direct launch, no flags, `3` accepted | Continues to work. | Confirm the path. |
| Any flag, including `--version` as a health check | Status `2`, no output. | Remove the flag; use `undo-report`. |
| Automatic retry on any nonzero status | Repeated launches, as with 1.0.0. | Accept `3` as completed and disable retry. |

### 13.2 Procedure

1. List every scheduler entry, script and unit that starts 1.0.0, and suspend them.
2. Run `undo-install fetch`, verify the signature, and run `undo-install apply`. Do not install over the 1.0.0 file.
3. Run `undo-install verify`. Run `/opt/undo/bin/undo` and confirm status `3`.
4. Change each launch line to `/opt/undo/bin/undo`, without an interpreter or flags. Keep `3` as the accepted status.
5. Prefer a scheduler that starts a program directly. A classic cron entry starts a shell first, and the shell adds its own process effects.
6. Resume one entry, confirm one completed run in the scheduler's records, then resume the others.
7. Remove the 1.0.0 file manually after confirming its digest. Version 1.0.0 produced no receipt, so the installer will not remove it.
8. Replace any local copy of the 1.0.0 documentation with the 2.0.0 set.

To return to 1.0.0, suspend the entries, restore the former launch lines, and run `undo-install reverse`. Keep the 1.0.0 file until this option is no longer required.

Jobs that need a conforming verdict must call `undo-env run`, accept only `0`, and send every other status to an operator. They must not retry `6` automatically, because a retained guest may hold audit records awaiting export.

## 14. Open questions for the client

| ID | Question | Recommended position | Needed |
|---|---|---|---|
| Q-01 | Will contractual acceptance be decided against the net effect budget, with the full condition reported separately? | Yes. The budget can be tested; the full condition remains open under L-06 and L-08. | Before M1 |
| Q-02 | Is status `0` acceptable for a conforming qualified run, given that it is limited to a named profile and manifest? | Yes, with the limit printed in every verdict. | Before M3 |
| Q-03 | Should the shell function return the previous status or the command's own status by default? | The previous status, as in ADR-014. | Before M4 |
| Q-04 | Which party will appoint and instruct the external assessor? | The client, to preserve independence. | Before M5 |
| Q-05 | How long should campaign manifests and verdicts be retained? | For the supported life of the release they certify. | Before M6 |
| Q-06 | How long should 1.0.0 receive security corrections on platforms that 2.0.0 does not support? | Until 2.1.0 is available or the platform is declined. | Before M6 |
| Q-07 | Which platform should be assessed first for 2.1.0? | The one with the largest number of scheduled 1.0.0 installations. | Before M7 |
