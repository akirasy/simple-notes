---
title  : appimage
layout : default
parent : Linux Packages
---

# {{ page.title }}
{: .no_toc }

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## AppImages

AppImages are a great way to run portable software on Linux without cluttering your system packages. However, managing them manually (setting permissions, extracting icons, and creating .desktop menu entries) can become tedious.

To keep your system organized:
* Store all your `.AppImage` files in a single dedicated directory (e.g. `~/Appimages/`).
* Inside this directory, create subfolders for each application to keep versioned files clean.
* Put `.desktop` file to `~/.local/share/applications/` and `icon` file to `~/.local/share/icons/`.

## Automation Script

Save the following script as `appimage-install.sh`, make it executable (`chmod +x appimage-install.sh`), and run it whenever you want to register a new AppImage. 

It automatically extracts the `.desktop` file and icon, relocates the binary into a dedicated folder, creates a clean version-agnostic symlink, and registers it with your desktop environment.

```
#!/bin/bash

# Exit immediately if a command exits with a non-zero status
set -e

# Check if an AppImage path was provided
if [ -z "$1" ]; then
    echo "Usage: $0 /path/to/app.AppImage"
    exit 1
fi

APPIMAGE_PATH=$(realpath "$1")
FILENAME=$(basename "$APPIMAGE_PATH")

# Prompt or derive a clean base name for the app (e.g., "GIMP-3.2.8-x86_64" -> "gimp")
echo -n "Enter a short, lowercase generic name for this app (e.g., gimp): "
read -r APP_NAME

if [ -z "$APP_NAME" ]; then
    echo "Error: App name cannot be empty."
    exit 1
fi

# Define directories based on your structure
BASE_APPS_DIR="$HOME/Apps"
APP_DIR="$BASE_APPS_DIR/$APP_NAME"
DESKTOP_DIR="$HOME/.local/share/applications"
ICONS_DIR="$HOME/.local/share/icons"

mkdir -p "$APP_DIR" "$DESKTOP_DIR" "$ICONS_DIR"

echo "==> Moving AppImage to $APP_DIR..."
mv "$APPIMAGE_PATH" "$APP_DIR/"
PERMANENT_PATH="$APP_DIR/$FILENAME"
chmod +x "$PERMANENT_PATH"

# Create or update the symlink (e.g., gimp.AppImage -> GIMP-3.2.8-x86_64.AppImage)
SYMLINK_PATH="$APP_DIR/$APP_NAME.AppImage"
echo "==> Updating symlink: $APP_NAME.AppImage -> $FILENAME..."
ln -sf "$PERMANENT_PATH" "$SYMLINK_PATH"

# Create a temporary directory for extraction
WORK_DIR=$(mktemp -d)
cd "$WORK_DIR"

echo "==> Extracting AppImage contents..."
"$PERMANENT_PATH" --appimage-extract > /dev/null

# Find the .desktop file and icon inside squashfs-root
DESKTOP_FILE=$(find squashfs-root -maxdepth 1 -name "*.desktop" | head -n 1)
ICON_FILE=$(find squashfs-root -maxdepth 1 \( -name "*.png" -o -name "*.svg" \) | head -n 1)

if [ -z "$DESKTOP_FILE" ]; then
    echo "Error: No .desktop file found inside the AppImage."
    rm -rf "$WORK_DIR"
    exit 1
fi

# Process Icon if it exists
ICON_SETTING="application-default-icon"
if [ -n "$ICON_FILE" ]; then
    EXT="${ICON_FILE##*.}"
    cp "$ICON_FILE" "$ICONS_DIR/$APP_NAME.$EXT"
    ICON_SETTING="$APP_NAME"
fi

# Process and fix the .desktop file to point to the SYMLINK
DEST_DESKTOP="$DESKTOP_DIR/$APP_NAME.desktop"

echo "==> Configuring and installing .desktop file..."
while IFS= read -r line; do
    if [[ "$line" =~ ^Exec= ]]; then
        # Point Exec to the symlink instead of the versioned file name
        echo "Exec=\"$SYMLINK_PATH\" %U"
    elif [[ "$line" =~ ^TryExec= ]]; then
        # Skip TryExec so it doesn't break the .desktop entry
        continue
    elif [[ "$line" =~ ^Icon= ]]; then
        echo "Icon=$ICON_SETTING"
    else
        echo "$line"
    fi
done < "$DESKTOP_FILE" > "$DEST_DESKTOP"

# Ensure the desktop file is executable
chmod +x "$DEST_DESKTOP"

# Cleanup temporary files
cd - > /dev/null
rm -rf "$WORK_DIR"

# Refresh desktop database if available
if command -v update-desktop-database &> /dev/null; then
    update-desktop-database "$DESKTOP_DIR"
fi

echo "==> Successfully installed $APP_NAME using a symlink setup!"
```

### How to Use

* Place your script somewhere accessible (e.g., ~/bin/install-appimage or your scripts folder).
* Run it against any downloaded AppImage:
    ```
    ./install-appimage.sh ~/Downloads/SomeApp-1.0.0-x86_64.AppImage
    ```
* Enter a short generic name (e.g. someapp) when prompted.
* The script automatically handles moving the file, generating the version-agnostic symlink, extracting icons to `~/.local/share/icons/`, and wiring up the application launcher in `~/.local/share/applications/`.

