# Subh Stories Client Manager (Flutter Desktop)

🎬 **Professional offline desktop application for managing video editing clients and projects**

Built with Flutter for Windows/Mac/Linux with beautiful beige luxury UI theme.

## ✨ Features

- ✅ **Client Management**: Add, edit, delete clients (name, email, phone, address)
- ✅ **Project Management**: Create and track projects with status tracking
- ✅ **Project Status**: Pending, In Progress, Completed, On Hold
- ✅ **Offline-First**: All data stored locally using Hive database
- ✅ **Beautiful UI**: Premium beige (#f5f5dc) luxury theme
- ✅ **Desktop Native**: Runs as standalone .exe file

## 📋 Prerequisites

- Flutter SDK (>= 3.0.0)
- VS Code with Flutter extension
- Git

## 🚀 Quick Start

### 1. Clone Repository

```bash
git clone https://github.com/Subhrodeepdatta/subh-stories-client-manager-flutter.git
cd subh-stories-client-manager-flutter
```

### 2. Install Flutter (if not installed)

Download from: https://docs.flutter.dev/get-started/install/windows

### 3. Create Project Files

Since this is a new repo, you need to create the `lib/` folder structure:

```bash
mkdir lib
cd lib
mkdir models screens providers utils
```

### 4. Install Dependencies

```bash
flutter pub get
```

### 5. Run the App

```bash
flutter run -d windows
```

## 📁 Complete File Structure

You need to create these files in your project:

```
subh-stories-client-manager-flutter/
├── lib/
│   ├── main.dart
│   ├── models/
│   │   ├── client.dart
│   │   └── project.dart
│   ├── providers/
│   │   └── app_state.dart
│   ├── screens/
│   │   ├── home_screen.dart
│   │   ├── clients_screen.dart
│   │   └── projects_screen.dart
│   └── utils/
│       └── theme.dart
├── pubspec.yaml  ✅ (Already created)
└── README.md     ✅ (You're reading it)
```

## 📝 FILE CONTENTS - Copy these into VS Code

Create each file below in VS Code:

---

### **lib/main.dart**

See full code in: [GITHUB_ISSUE_OR_WIKI_LINK]

### **lib/models/client.dart**

See full code in: [GITHUB_ISSUE_OR_WIKI_LINK]

### **lib/models/project.dart**

See full code in: [GITHUB_ISSUE_OR_WIKI_LINK]

---

## 🎨 Theme Colors

- **Primary Beige**: `#f5f5dc`
- **Brown Accent**: `#8B7355`
- **Dark Brown**: `#6B5644`
- **Gold Accent**: `#D4AF37`

## 💾 Data Storage

All data stored locally in:
- **Windows**: `C:\Users\[YourName]\AppData\Roaming\subh_stories_client_manager\`
- **Mac**: `~/Library/Application Support/subh_stories_client_manager/`
- **Linux**: `~/.local/share/subh_stories_client_manager/`

## 🔧 Build for Production

```bash
flutter build windows
```

Executable will be in: `build\windows\runner\Release\`

## 📱 Future Enhancements

- [ ] Android/iOS versions
- [ ] Cloud backup (Firebase)
- [ ] Invoice generation
- [ ] Add Subh Stories logo

## 👨‍💻 Developer

**Subh Stories** - Video Editing & Post-Production  
Built for managing client projects efficiently.

---

## ⚡ COMPLETE CODE FILES

I'll add all the complete Dart code files to GitHub wiki or create separate files. For now, **see the next commit** where I'll add all lib/ files.

## 🆘 Need Help?

If you encounter any errors:

1. Make sure Flutter is installed: `flutter doctor`
2. Make sure all dependencies installed: `flutter pub get` 
3. Clean and rebuild: `flutter clean && flutter pub get`
4. Check Flutter version: `flutter --version` (should be >= 3.0.0)

---

**Status**: ✅ pubspec.yaml created | ⏳ lib/ files coming next
