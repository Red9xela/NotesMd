# NotesMd

<img width="192" height="192" alt="ic_launcher_round" src="https://github.com/user-attachments/assets/829cf315-ef51-47e5-8276-4728d6f6b81b" />

NotesMd is a native Android note-taking app with full Markdown support. Built entirely in Kotlin with Clean Architecture and MVVM, it keeps business logic platform-independent. The UI uses Jetpack Compose, data is stored offline in Room with fast full-text search, and Hilt handles dependency injection.

---

## Features

| Feature | Description |
|---------|-------------|
| 🖊️ **Rich Markdown Editing** | Write notes in Markdown with live preview and syntax highlighting |
| 🔍 **Full-Text Search** | Lightning-fast search across all notes via optimized Room indexing |
| 💾 **100% Offline** | All data stored locally — no cloud, no accounts, no tracking |
| 🏷️ **Note Organization** | Categorize and manage notes with tags/folders (Coming soon)|
| 🌙 **Material You** | Clean, modern UI with dynamic theming support |
| ⚡ **Instant Sync** | Auto-save and state restoration for seamless editing |

## Screenshots

<div align="center">
  <img width="180" alt="Screenshot 1" src="https://github.com/user-attachments/assets/85ad8468-0e1e-48cd-a374-f214b9e1d475" />
  <img width="180" alt="Screenshot 2" src="https://github.com/user-attachments/assets/b172854f-1d8f-43e2-be0c-79b9792a1840" />
  <img width="180" alt="Screenshot 3" src="https://github.com/user-attachments/assets/5bc206e9-e6b8-4180-9ad6-0faf35ebff55" />
  <img width="180" alt="Screenshot 4" src="https://github.com/user-attachments/assets/50dcf269-a49d-402f-ba80-e1db8c1a4ce6" />
  <img width="180" alt="Screenshot 5" src="https://github.com/user-attachments/assets/738d9eba-50ab-4f44-a34f-774075f35146" />
  <img width="180" alt="Screenshot 6" src="https://github.com/user-attachments/assets/ccf96e82-7503-45f9-aca0-bbc6674647d2" />
  <img width="180" alt="Screenshot 7" src="https://github.com/user-attachments/assets/1eb251e9-8eae-4e5b-b4d1-9f43b92f1af4" />
  <img width="180" alt="Screenshot 8" src="https://github.com/user-attachments/assets/9312a17d-b371-4e5c-847f-667b6d9f64d7" />
  <img width="180" alt="Screenshot 9" src="https://github.com/user-attachments/assets/4f6ebb0d-1db8-4779-9593-691cb8597a74" />
</div>

---

## Architecture

**Key architectural decisions:**
- **Platform-independent business logic** — Domain layer has zero Android dependencies, making it fully testable and portable
- **Unidirectional Data Flow** — UI state is derived from ViewModels, ensuring predictable behavior
- **Repository Pattern** — Abstracted data access for easy future extensibility

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Language** | Kotlin |
| **UI Framework** | Jetpack Compose |
| **Architecture** | MVVM + Clean Architecture |
| **DI** | Hilt |
| **Database** | Room |
| **Async** | Kotlin Coroutines + Flow |
| **Markdown** | Compose Richtext |
| **Navigation** | Jetpack Navigation Compose |
| **Build** | Gradle |

---

## Roadmap

- [ ] Folders support
- [ ] Tags
- [ ] Note export to PDF / HTML
- [ ] Biometric lock for sensitive notes
- [ ] Widget for home screen
- [ ] Note backup & restore (JSON/Zip)
- [ ] Cross-device sync via optional cloud backup
