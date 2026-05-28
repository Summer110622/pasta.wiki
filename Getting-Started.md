# 🚀 Getting Started

## 📥 Prerequisites

- **Java 17+** (runtime & patched plugins)
- **Maven 3.8+** (optional, for building from source)

## ⚙️ Installation

Download from [Releases](https://github.com/MARVserver/pasta/releases):

| Artifact | Description |
|----------|-------------|
| `Folia-Phantom-CLI-2.0.0.jar` | Command-line tool |
| `folia-phantom-gui-2.0.0.jar` | JavaFX desktop GUI |
| `folia-phantom-plugin-2.0.0.jar` | Server-side plugin |

## 💻 CLI Usage

```bash
# Patch a single JAR
java -jar Folia-Phantom-CLI-2.0.0.jar path/to/plugin.jar

# Patch all JARs in a directory
java -jar Folia-Phantom-CLI-2.0.0.jar path/to/jars/

# Interactive mode (no arguments)
java -jar Folia-Phantom-CLI-2.0.0.jar
```

Output: `./patched-plugins/patched-<filename>.jar`

## 🖥️ GUI Usage

1. `java -jar folia-phantom-gui-2.0.0.jar`
2. **Drag & drop** JARs into the sidebar
3. Configure output directory (optional)
4. Click **EXECUTE PATCH**
5. Click **Open Results** to access patched plugins

## 🔌 Plugin Usage

1. Place `folia-phantom-plugin-2.0.0.jar` in Folia's `plugins/` folder
2. Create a queue folder: `plugins/folia-patch-queue/`
3. Drop JARs into the queue folder — auto-patch happens every 5 seconds
4. Commands:
   - `/foliapatch <plugin>` — patch a specific plugin
   - `/foliapatch list` — list patchable plugins
   - `/foliapatch status` — show statistics
   - `/foliapatch reload` — reload config

## 🔨 Build from Source

```bash
git clone https://github.com/MARVserver/pasta.git
cd pasta/folia-phantom
mvn clean package
```

---

[🏠 Home](Home)
