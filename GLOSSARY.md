# Linux Reinstallation Automation

A shared vocabulary for planning, backing up, reinstalling, and restoring a Linux workstation without treating installed software as portable data.

## Language

### Workflows and plans

**Workflow**:
A high-level outcome such as setting up a machine or migrating data to a fresh installation. A **Workflow** is composed of ordered **Stages** and is described by a **Plan**.
_Avoid_: script, job, command

**Plan**:
An auditable declaration of the **Workflow**, selected **Profiles**, **Stages**, discovery decisions, and required manual work for one machine transition.
_Avoid_: script, configuration file, recipe

**Stage**:
A coherent phase of a **Workflow**, such as planning, backup, setup, or restore, made of ordered **Operations**.
_Avoid_: step, task, command

**Operation**:
One independently checkable action performed by a **Module** within a **Stage**.
_Avoid_: script, command, job

**Profile**:
A reusable declaration of a desired environment, such as a distribution, desktop, or development role. A **Plan** may compose multiple **Profiles**.
_Avoid_: preset, flavor, target

**Private Override**:
Machine- or owner-specific values layered over a **Plan** or **Profile**, including paths, device identity, and **Secret References**. It is not part of public repository content.
_Avoid_: secrets file, local config

**Manual Task**:
A required human action attached to a **Stage** or a specific restore item. A **Workflow** cannot consider that item complete until the task is acknowledged.
_Avoid_: note, warning, checklist item

### Discovery and decisions

**Discovery**:
A read-only inventory that proposes candidate applications, repositories, data locations, and unknown items for operator review.
_Avoid_: scan, detection, backup selection

**Planning Review**:
The operator-owned classification of every **Discovery** item into an intentional action or exclusion before backup approval.
_Avoid_: interactive questionnaire, wizard output

**Application Candidate**:
An installed application found during **Discovery** that awaits classification for reinstall on the target system.
_Avoid_: detected package, package list item

**Repository Candidate**:
A discovered Git repository that awaits classification as a **Backed-up Repository** or a **Skipped Repository**.
_Avoid_: Git project, detected repo

**Data Candidate**:
A discovered file, directory, or data group that awaits classification for backup or explicit exclusion.
_Avoid_: scan result, backup path

**Classification**:
The reviewed disposition of a **Discovery** item, such as reinstall, fully back up, skip, discard, or investigate.
_Avoid_: label, tag, state

### Applications and configuration

**Application Intent**:
The logical requirement that an application must be available after restore, independent of package format, version, or transitive dependencies.
_Avoid_: package, installed application, app bundle

**Application Mapping**:
A reviewed rule that resolves an **Application Intent** to an installation method and configuration policy for a compatible **Profile**.
_Avoid_: package entry, installer script

**Installation Method**:
The approved source and mechanism used to satisfy an **Application Intent**, ordered by provider method, isolated package, then distribution repository.
_Avoid_: package format, distribution method

**Application Configuration**:
The human-authored or application-managed settings deliberately associated with an **Application Intent** and eligible for restoration. It excludes binaries, caches, authentication state, and resolved dependencies unless explicitly selected.
_Avoid_: application data, app state, dotfiles

**Portable Dotfile**:
Human-authored user configuration owned by the repository and safe to apply across supported environments. Secrets, caches, and machine-generated state are not **Portable Dotfiles**.
_Avoid_: hidden file, home-directory backup

### Data protection and restoration

**Personal Data**:
User-owned documents, media, work, recovery material, and other files whose value cannot be reconstructed from installed applications.
_Avoid_: home directory, user state

**Backed-up Repository**:
A **Repository Candidate** selected for complete filesystem backup, including Git metadata, working tree, ignored files, stashes, and uncommitted work.
_Avoid_: mirrored repo, archived repo

**Skipped Repository**:
A **Repository Candidate** not copied into the backup because an operator deliberately deems another source sufficient. Its location and clone metadata remain available as restore guidance.
_Avoid_: ignored repo, disposable repo

**Backup Candidate**:
The exact proposed set of **Personal Data**, configuration, and **Backed-up Repositories**, together with exclusions and metadata, before approval and snapshot creation.
_Avoid_: dry-run backup, backup preview

**Backup Snapshot**:
An encrypted, integrity-checked Restic snapshot representing one approved **Backup Candidate**.
_Avoid_: backup, snapshot, archive

**Restore Preview**:
A read-only evaluation of a **Backup Snapshot** against a target environment, including conflicts, compatibility decisions, ignored items, and required **Manual Tasks**.
_Avoid_: dry restore, restore simulation

**Conflict**:
A destination path whose existing state differs from the selected restore input or would be overwritten by restoration.
_Avoid_: collision, mismatch, duplicate

**Quarantine**:
A timestamped local copy of destination content replaced during an approved restore, retained so the pre-restore state can be recovered.
_Avoid_: backup, rollback, overwrite directory

**Limine Checkpoint**:
An optional boot-level system rollback point supplied by a compatible Limine setup. It is not a **Backup Snapshot** and is not part of the portable safety guarantee.
_Avoid_: snapshot, data backup

**Safe-to-Reinstall Certificate**:
The explicit approval state reached only after review is complete, application intents resolve or have accepted manual tasks, the **Backup Snapshot** is verified, and the **Restore Preview** matches the approved candidate.
_Avoid_: backup complete, ready marker

### Engine boundaries

**Module**:
A cohesive capability that declares and implements its own planning, preflight, preview, apply, and verification behavior.
_Avoid_: plugin, script, adapter

**Distro Adapter**:
A **Profile**-specific implementation that translates portable intents into one distribution's package, service, and system operations.
_Avoid_: platform layer, installer

**Secret Reference**:
A non-secret identifier in a **Plan** that resolves to protected runtime data through an external provider.
_Avoid_: token placeholder, credential, environment variable

**Migration**:
A **Workflow** that inventories and backs up a current system, supports fresh installation, and restores selected applications, configuration, and data onto a target **Profile**.
_Avoid_: backup, reinstall, distro switch
