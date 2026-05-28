# 🖥️ Dashboard UI

Folia Phantom GUI is a modern **JavaFX** desktop application with a glassmorphism dark theme.

## 🧭 Layout

```
┌─────────────────────────────────────────────────────────────┐
│ [Folia Phantom 👻]                             [─] [✕]     │ ← Custom title bar
├────────────┬────────────────────────────────────────────────┤
│            │  Welcome to Folia Phantom                       │
│  PLUGINS   │  Professional bytecode transformer...           │
│  TO PATCH  │  ┌──────────────────────────────────────────┐   │
│            │  │ Configuration                             │   │
│ [File1.jar]│  │ [☐ Verbose logging] [Output Dir]         │   │
│ [File2.jar]│  └──────────────────────────────────────────┘   │
│            │  ┌──────────────────────────────────────────┐   │
│ [+ Add]    │  │ Process Task                             │   │
│ [Clear]    │  │ ████████████████░░░░ 75%                  │   │
│            │  │ Processing 3/4...                        │   │
│            │  └──────────────────────────────────────────┘   │
│            │  [EXECUTE PATCH] [Open Results] 3 files         │
│            │  ┌──────────────────────────────────────────┐   │
│            │  │ CONSOLE                                  │   │
│            │  │ [12:34:56] [INFO] Starting...             │   │
│            └──────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

## 🎨 Theme Colors

| Token | Color | Usage |
|-------|-------|-------|
| `#0f172a` | Slate 900 | Main background |
| `#020617` | Slate 950 | Sidebar, console |
| `#1e293b` | Slate 800 | Cards, title bar |
| `#3b82f6` | Blue 500 | Accent, primary button |
| `#10b981` | Emerald 500 | Console text, success |

## 🖱️ Usage

1. **Add JARs**: Drag & drop anywhere, or click [+ Add]
2. **Output**: Default = same folder as JAR; can be changed
3. **Verbose logging**: Check box for detailed patcher logs
4. **EXECUTE PATCH**: Processes all JARs with 4 parallel threads
5. **Open Results**: Opens output folder in file explorer

## 🪟 Console

Real-time monospace log output with timestamps:
- `[INFO]` — Blue
- `[SUCCESS]` — Green (`#10b981`)
- `[ERROR]` — Red

---

[🏠 Home](Home)
