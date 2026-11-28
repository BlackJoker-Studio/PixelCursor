# PixelCursor Roadmap

> Major Feature Update — v0.2.0 | Last updated: 28 November 2026

PixelCursor is a proprietary, cross-platform creative application for designing, animating, managing and sharing custom cursors. This roadmap describes development targets, not guaranteed release dates.

## Current development status

- **v0.1:** Internal Windows prototype demonstrated; public release and full platform testing are not confirmed.
- **v0.2:** In development. The redesigned dashboard, project browser, library, settings and marketplace information page have been shown in an internal preview.
- **Current visible milestone:** Phase 1 — architecture and redesigned interface.
- Accounts, cloud synchronization and the connected marketplace are not yet available in the shown build.

Screenshots establish visible progress, not successful functional or security testing.

## v0.2.0 — Major Feature Update

| Phase | Milestone | Status |
| --- | --- | --- |
| 0 | Existing code audit, migration and requirements | Verification pending |
| 1 | Architecture, design system and desktop UI | In development |
| 2 | Professional pixel editor | Planned |
| 3 | Animation engine, PXC format and local version history | Planned |
| 4 | Self-hosted backend, accounts and cloud synchronization | Planned |
| 5 | Security Center and Control Center | Planned |
| 6 | Marketplace, Creator Center and Web Portal | Planned |
| 7 | Asset Studio, Extension Center, SDK and Language Center | Planned |
| 8 | Platform Center, installers and update system | Planned |
| 9 | Production testing and release candidate | Planned |

### Phase 1 — Architecture and design

- [ ] Complete technical refactoring without losing existing functionality.
- [ ] Dashboard, dynamic top navigation and browser-style project tabs.
- [ ] Project gallery, list view, folders, search, sorting and templates.
- [ ] Modular editor workspace, configurable themes, theme import/export and reduced-motion settings.
- [ ] Validate the redesigned interface and project workflows.

### Phase 2 — Professional editor

- [ ] Pixel-accurate drawing tools, shapes, gradients, selections and transformations.
- [ ] Advanced color controls, palettes, eyedropper and undo/redo history.
- [ ] Multi-resolution projects and per-resolution hotspots.
- [ ] Layers, groups, masks, blend modes and non-destructive effects.

### Phase 3 — Animation and project format

- [ ] Timeline, frames, keyframes, tweening, curves and reusable animation effects.
- [ ] Versioned .pxc project format preserving editable project data.
- [ ] Autosave, local backups, version history, recovery points and crash recovery.
- [ ] Safe migration of existing projects.

### Phase 4 — Infrastructure and cloud

- [ ] Self-hosted modular backend, versioned API, database and file storage.
- [ ] Discord, Google, GitHub and Apple account integration.
- [ ] Device synchronization, offline editing, conflict resolution and cloud backups.
- [ ] Monitoring, logging, secure deployment and restore procedures.

### Phase 5 — Administration and security

- [ ] Separate PixelCursor Control Center for users, roles, moderation, releases, support and infrastructure.
- [ ] Security Center with account security, devices, sessions and security notifications.
- [ ] Server-side authorization, secure uploads, rate limits, audit logs and data protection.
- [ ] User data export and account deletion workflows.

### Phase 6 — Marketplace and Web Portal

- [ ] Searchable marketplace with previews, free downloads, favorites, reviews and reporting.
- [ ] Creator Center for publishing, package versions, moderation and download statistics.
- [ ] Public product website, downloads, documentation and account portal.
- [ ] Prepare premium entitlements and payment architecture; keep actual payments, subscriptions and payouts disabled.

### Phase 7 — Assets, extensions and languages

- [ ] Asset Studio for templates, palettes, brushes, shapes, textures, effects and themes.
- [ ] Official resource packages and personal asset management.
- [ ] Extension Center with reviewed packages, permission enforcement and isolated execution.
- [ ] Public developer SDK, API documentation and examples without exposing proprietary core source.
- [ ] Language Center with versioned language packs, fallback handling and centralized translation management.

### Phase 8 — Platforms and updates

- [ ] Platform Center with compatibility checks, supported cursor formats and safe system previews.
- [ ] Windows CUR/ANI and Linux Xcursor/theme integration where supported.
- [ ] macOS editor, preview and compatible export; no unsupported system-wide customization promises.
- [ ] Safe cursor backup, restoration and platform-specific installers.
- [ ] Signed updates, Stable/Beta/Alpha/Canary channels, staged rollout and compatible rollback.
- [ ] Release management through the Control Center.

### Phase 9 — Production quality

- [ ] Unit, integration, end-to-end and regression tests.
- [ ] Actual runtime testing on Windows, Linux and macOS.
- [ ] Performance, accessibility, security, cloud load and recovery tests.
- [ ] Installation, update and rollback verification.
- [ ] User documentation, developer documentation and known limitations.
- [ ] No unresolved critical defects or security vulnerabilities.
- [ ] Manual release approval by the project owner.

Unchecked items are outstanding acceptance targets; they do not necessarily mean that no implementation work has begun.

## Platform targets

| Platform | Planned distribution | Integration target |
| --- | --- | --- |
| Windows | .exe installer | CUR/ANI, supported system cursor installation and restoration |
| Linux | AppImage / DEB where appropriate | Xcursor and supported desktop environments |
| macOS | .app / .dmg | Native application, previews and compatible exports |

Distribution formats and OS capabilities remain subject to technical validation.

## Beyond v0.2

The earlier v0.3 and v0.4 milestones are superseded by the expanded v0.2 scope. Future version numbers and features will be decided after v0.2 testing.

- **Post-v0.2:** Evaluate user feedback, fix defects and improve reliability.
- **Premium activation:** Separate future decision, subject to security, legal and payment readiness.
- **v1.0:** First stable release target following production validation and project-owner approval.

No public release date is promised.

## Development and release principles

- Offline-first editing; transparent unavailable states instead of simulated functionality.
- Test advertised features and target platforms before release.
- Publish approved binaries and public documentation only; proprietary source remains private.
- Keep actual payments disabled until separately authorized.
- Document blockers, test limitations and supported formats.

**Studios:** BlackJoker Studio — application and backend development; 16th Studio — design and resources; GhostdropX Network — platform engineering. Final release decisions belong to the project owner.

See [Releases](https://github.com/BlackJoker-Studio/PixelCursor/releases), [Changelog](CHANGELOG.md) and [Security](SECURITY.md).
