# Project Brief: Sims 4 CC Manager

## 1. Project Overview

Build a lightweight, offline-first macOS desktop application called **Sims 4 CC Manager**.

The purpose of this application is to help a Sims 4 player organize, catalog, review, and track their Custom Content (CC).

The application should solve three main problems:

1. I forget which CC files I have downloaded.
2. I want to organize CC using custom tags so I can identify which Sims or styles the content belongs to.
3. When CC is broken, corrupted, duplicated, or no longer appears in the game, I want to identify it and decide what to do with it.

This is a personal utility application, not a commercial SaaS product or a complicated enterprise management system.

**Keep the application simple, lightweight, polished, and practical.**

## 2. Technology Stack

Use the following technologies:

### Desktop
- Tauri
- Rust for the necessary Tauri integration
- macOS desktop application

### Frontend
- React
- TypeScript
- Vite
- Tailwind CSS
- shadcn/ui components

### Backend
- Java 21
- Spring Boot
- Maven
- Spring Data JPA
- Hibernate

### Database
- SQLite
- Store the database locally on the Mac.
- No remote database or cloud infrastructure.

### Testing
- JUnit 5
- Mockito
- Vitest or an appropriate React testing framework
- Tauri integration testing where practical

### Other
- SHA-256 hashing for file identification and duplicate detection.
- Java NIO for filesystem operations where appropriate.
- Offline-first architecture.
- Docker may be used during development if useful, but should not be required for normal desktop application usage.

## 3. Architecture Requirements

The application should have three main parts:

1. Tauri desktop layer: Handles desktop integration and controlled access to selected local folders.
2. React frontend: Provides the user interface.
3. Spring Boot backend: Handles application logic, scanning, metadata, duplicate detection, and database operations.

The application must run entirely locally.

Bundle a compatible Java runtime with the packaged application so the user does not need to install Java separately.

Investigate a suitable way to package and launch the Spring Boot backend as a local process or sidecar through Tauri.

Do not assume that a normal browser application can freely access arbitrary local folders.

Use clear separation of responsibilities between the frontend, backend, desktop layer, and database.

## 4. Folder Configuration

The user should select two folders:

- Downloads folder: Where newly downloaded CC files are stored.
- Mods folder: The Sims 4 Mods directory.

Remember these folder locations between application sessions.

Provide a simple Settings page where the user can change either folder location.

The application should request only the filesystem permissions it needs.

## 5. File Scanning

Scanning must be manual to keep the application lightweight.

Provide two separate buttons:

### Scan Downloads
- Scan the configured Downloads folder.
- Detect new CC downloads.
- Recognize `.package` and `.ts4script` files.
- Also recognize `.zip` and `.rar` archives.
- Add newly detected downloads to the Review Queue.
- Do not automatically approve or organize files.
- If a file appears to match an existing collection item, show a duplicate warning during review.
- Still allow the item to enter the Review Queue.

### Scan Mods
- Recursively scan the configured Mods folder, including all nested subfolders.
- Recognize `.package` and `.ts4script` files.
- Calculate SHA-256 hashes for reliable file identification.
- Compare files against the application collection.
- Detect installed files even if they have been renamed or moved to another subfolder.
- Update installation status.
- Detect duplicate files based on identical file contents.
- Show the locations of all detected copies.
- Identify previously installed files that have disappeared.

Do not run continuous background scanning or filesystem monitoring.

## 6. Review Queue

Newly detected downloads must appear in a dedicated Review Queue.

Review items individually. Do not provide bulk approval or rejection.

For each item, display:
- Filename
- File type
- Available preview images, if any
- Creator name
- Original download URL
- Tags
- Duplicate warning, if applicable

Creator name and download URL must be optional.

The user should be able to:

1. Review the item.
2. Set a custom display name.
3. Add existing tags or create new ones.
4. Enter creator and original download URL if known.
5. Approve the item into the main collection.
6. Reject the item.

Rejected items should be moved into the Files to Delete section.

Do not physically delete rejected files.

## 7. Custom Tagging System

Use a simple, flat tagging system.

There should be no predefined tag categories or complicated tag hierarchies.

Examples:
- Elena
- Raven
- Victor
- Cottagecore
- Goth
- Vampirecore
- Everyday
- Long Hair
- Blonde

Requirements:
- Users can create their own tags.
- Multiple tags can be assigned to one CC item.
- Users can remove tags.
- When typing, recommend matching existing tags using autocomplete.
- If no existing tag matches, allow creation of a new tag.
- Allow filtering the collection by tags.

Do not introduce complex tag management features.

## 8. Main Collection

The main collection should use a list view, not a mandatory image grid.

Not every CC file has a preview image.

Each list entry should show useful information such as:
- Display name
- Original filename
- Tags
- Installation status

Clicking an item should open a detail view.

The detail view should display:
- Available preview images, if supported.
- Display name.
- Original filename.
- Creator.
- Original download URL.
- Download date.
- Tags.
- File location.
- Installation status.
- Duplicate warnings, if applicable.

If preview images are unavailable, show the item's information without requiring an image.

Do not assume every `.package` file contains an easily accessible preview image. Investigate feasible preview support without making this a complicated dependency.

### Display name and filename

Keep these separate:

- Original filename: Preserve the original filename as downloaded.
- Display name: Allow the user to edit this independently.

Changing the display name must never rename the actual file on disk.

## 9. Installation Tracking

Installation tracking should be automatic through manual Mods folder scans.

Use SHA-256 hashes instead of filenames or paths to identify files.

Possible statuses:

- Installed: Matching file exists somewhere inside the Mods folder.
- Not Installed: The item has never been detected as installed.
- Missing: The item was previously detected as installed but can no longer be found in the Mods folder.

Moving or renaming an installed file must not cause it to become Not Installed or Missing.

If a previously installed file disappears, move its collection entry into a separate Missing Files section.

Preserve its metadata, tags, and history.

Do not treat a missing collection record as an existing physical duplicate.

## 10. Duplicate Detection

Detect duplicates by comparing SHA-256 hashes.

If identical files exist in different locations:

- Show a duplicate warning.
- Display all detected file locations.
- Make the warning visible on the relevant item.
- Let the user decide whether to keep or manually delete a copy.

Do not automatically delete, move, merge, or modify duplicate files.

If a newly downloaded file matches something already in the collection, show the warning in its Review Queue entry, but still allow individual review.

## 11. Files to Delete

Create a dedicated Files to Delete section.

Items should enter this section when:

- The user rejects an item from the Review Queue.
- The user manually marks a collection item as broken or not working.

The app should preserve the item's metadata and basic history.

The app must never physically delete the files.

The user will manually locate and delete these files from their Mac.

Store enough information to identify the original file and its location.

## 12. Basic Download History

Store the following information for each collection item:

- Original filename
- Creator name, if provided
- Original download URL, if provided
- Download date

This is basic historical information only.

Do not build a complicated activity log or audit system.

Allow users to edit creator information and download URLs after approving an item.

Preserve the original filename and download history.

## 13. Dashboard

Create a simple dashboard as the home screen.

Display:

- Total CC items
- Review Queue count
- Files to Delete count
- Missing Files count

Dashboard cards should navigate to their respective sections when clicked.

Keep the dashboard clean.

Do not add complicated analytics, charts, or unnecessary statistics.

Duplicate warnings can appear on relevant items and in the appropriate section rather than requiring a separate notification system.

## 14. Navigation

Use a simple sidebar containing:

- Dashboard
- Collection
- Review Queue
- Missing Files
- Files to Delete
- Settings

Keep navigation consistent and easy to understand.

## 15. Search and Filtering

Keep discovery simple.

The main filtering feature should be filtering by tags.

Do not introduce a large advanced-filter panel or complicated query builder.

## 16. Theme and Visual Design

Support both:
- Light mode
- Dark mode

Remember the selected theme between sessions.

### Design inspiration

Use an Attio-inspired visual direction.

The interface should feel:
- Minimal
- Modern
- Clean
- Polished
- Lightweight
- Spacious
- Easy to navigate

Use:
- Clear typography
- Subtle borders
- Restrained colors
- Rounded components
- Clean tables and lists
- A simple sidebar
- Thoughtful spacing
- Subtle hover states

Do not copy Attio's branding, logos, or proprietary assets.

### Free UI template

Use a free, open-source React dashboard starter or shadcn/ui dashboard template as the starting point.

Prefer a React + Vite + TypeScript template that is compatible with Tauri.

Do not build every UI component from scratch if a suitable reusable component already exists.

Check the template's license before using it.

Remove unnecessary dashboard components and adapt the template to this application's actual requirements.

Avoid excessive animations, heavy graphics, and unnecessary dependencies.

## 17. Settings

Keep Settings simple.

Include:
- Downloads folder selection
- Mods folder selection
- Theme preference
- Manual backup
- Restore backup

Remember folder paths between sessions.

## 18. Backup and Restore

Support both manual and automatic local backups.

### Manual backup
Provide an Export Backup option.

### Automatic backup
Create periodic local backups of the SQLite database.

The backup should preserve:
- Collection items
- Tags
- Creator information
- Download URLs
- Download history
- File locations and hashes
- Installation statuses
- Review Queue
- Missing Files
- Files to Delete

### Restore
- Let the user select a backup.
- Ask for confirmation before restoring.
- Clearly warn that restoring replaces current application data.
- Restore the selected backup.
- Do not merge backup records with current records.

Ensure database consistency and safe backup handling.

## 19. Archive Handling

Recognize `.zip` and `.rar` files during Downloads scanning.

Add them to the Review Queue.

Do not automatically:
- Extract archives.
- Move archives.
- Delete archives.
- Modify archive contents.

The user will manually extract archives when necessary.

Do not claim that an archive itself is installed in the Mods folder.

## 20. Strict File Safety Requirements

This is extremely important.

The application is a small personal manager. It must not interfere with the user's actual Sims 4 files.

The application must never automatically:

- Delete files.
- Rename files.
- Move files.
- Extract archives.
- Modify file contents.
- Reorganize folders.
- Clean up the Mods folder.
- Remove duplicate files.

The application should read and scan files and maintain its own metadata separately.

Store only metadata and application records in SQLite.

Do not copy all CC files into the application directory.

The user's actual CC files must remain in their original locations.

The application must be informational and non-destructive.

## 21. Offline-First Requirements

The core application must work without internet access.

The following should work offline:

- Dashboard
- Collection
- Review Queue
- Custom tags
- Scanning
- Installation tracking
- Duplicate detection
- Missing Files
- Files to Delete
- Backups and restoration
- Settings

Internet is only needed for opening external creator/download links.

Do not integrate paid APIs, AI services, cloud databases, or cloud storage.

## 22. Scope Restrictions

Do not add features that were not requested.

Specifically, do not introduce:
- AI recommendations.
- Automatic broken CC detection.
- Cloud synchronization.
- Multiple user accounts.
- Social features.
- Automatic file cleanup.
- Automatic extraction.
- Complex analytics.
- Complicated activity history.
- Continuous background scanning.
- An unnecessarily large settings system.

Keep the project focused.

## 23. Engineering Expectations

This is also a learning project intended to demonstrate Java and Spring Boot backend engineering.

Do not make the backend a thin layer with all business logic placed in the frontend.

Use appropriate:
- Controllers
- Services
- Repositories
- Entities
- DTOs
- Validation
- Exception handling
- Database relationships
- Unit tests
- Integration tests

Keep the architecture understandable rather than overengineering it.

Use clear naming conventions and maintainable code.

Handle filesystem errors gracefully, including:
- Missing folders
- Permission errors
- Files disappearing during a scan
- Duplicate files
- Files changing during hashing
- Database failures
- Interrupted scans

Scanning should be efficient and should not unnecessarily recalculate hashes for unchanged files. Investigate safe caching based on file metadata, while ensuring that stale hashes cannot produce incorrect results.

Provide useful progress feedback for longer scans without running a continuous background service.

## 24. Implementation Process

Work in well-defined phases.

### Phase 1: Architecture and planning
- Explain the overall architecture.
- Define how Tauri, React, Spring Boot, and SQLite communicate.
- Explain how the Spring Boot backend will be packaged and launched.
- Define the database schema and entity relationships.
- Define the folder-scanning workflow.
- Identify technical risks and dependencies.
- Explain how the application will access selected folders safely.

### Phase 2: Project foundation
- Set up the repository structure.
- Set up the Tauri desktop application.
- Set up React, TypeScript, Vite, and the chosen UI template.
- Set up the Spring Boot backend.
- Configure SQLite.
- Establish frontend/backend communication.

### Phase 3: Core functionality
Implement the dashboard, settings, collection, tags, Review Queue, file scanning, installation tracking, duplicate detection, Missing Files, and Files to Delete.

### Phase 4: Data safety and reliability
Implement backups, restoration, error handling, and tests.

### Phase 5: Desktop packaging
Bundle the Java runtime and backend appropriately.
Package the application for macOS.
Verify that it can run without requiring a separately installed Java runtime.

### Phase 6: Polish
Test the full application workflow.
Improve UI consistency, responsiveness, performance, and usability.

## 25. Instructions to Claude

I want you to understand the entire product before implementing it.

Do not simplify or silently remove any of the requirements above.

Do not invent additional features.

Do not assume that a browser can directly access my Mac filesystem.

Do not make any changes to my actual Sims 4 files.

If a requirement has a technical limitation, explain it and propose the simplest safe solution rather than silently changing the behavior.

Do not ask me questions that have already been answered in this brief.

If an important technical decision is genuinely unresolved, explain the options and recommend one.

Start by presenting:
1. Your understanding of the product.
2. The proposed architecture.
3. The repository/project structure.
4. The database schema.
5. The end-to-end workflows.
6. Technical challenges and how you will solve them.
7. A phased implementation plan.

Explain the reasoning in beginner-friendly language because I want to understand the architecture and learn Spring Boot while building this.

Keep the application lightweight and avoid unnecessary complexity.

Do not start by dumping a massive amount of code. First establish the architecture and implementation plan, then build the application in manageable, working phases.
