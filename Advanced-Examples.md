# Advanced Examples

This page collects examples that demonstrate the more complex capabilities of **Winerr.NET**, such as adding buttons, controlling their alignment, and handling text formatting.

## 1. Creating a Window with Buttons

The `--buttons` parameter allows you to add up to three buttons by providing a JSON string for their configuration.

**Key JSON fields for each button:**
*   `Text`: The text displayed on the button.
*   `Type`: The button type (`Default`, `Recommended`, `Disabled`).
*   `Mnemonic`: `true` or `false`. If `true`, the first letter of the text will be underlined.

**Example:**
This command will create a window with three buttons: "Yes" (recommended), "No" (default), and "Help" (a disabled button with a mnemonic).

```bash
# For Windows
Winerr.NET.Cli.exe generate --style "Win7_Aero" --title "Confirm File Delete" --content "Are you sure you want to permanently delete this file?" --icon 32 --buttons "[{\"Text\":\"Yes\",\"Type\":\"Recommended\"},{\"Text\":\"No\",\"Type\":\"Default\"},{\"Text\":\"Help\",\"Type\":\"Disabled\",\"Mnemonic\":true}]" --output "confirm_delete.png"

# For Linux
./Winerr.NET.Cli generate --style "Win7_Aero" --title "Confirm File Delete" --content "Are you sure you want to permanently delete this file?" --icon 32 --buttons "[{\"Text\":\"Yes\",\"Type\":\"Recommended\"},{\"Text\":\"No\",\"Type\":\"Default\"},{\"Text\":\"Help\",\"Type\":\"Disabled\",\"Mnemonic\":true}]" --output "confirm_delete.png"
```

## 2. Controlling Button Alignment

By default, buttons are aligned to the right. You can change this behavior using the `--align` parameter.

**Example (Center Alignment):**
```bash
# For Windows
Winerr.NET.Cli.exe generate --style "Win7_Basic" --title "Operation Complete" --content "The files were copied successfully." --icon 64 --align "Center" --buttons "[{\"Text\":\"OK\",\"Type\":\"Recommended\"}]" --output "op_complete_center.png"

# For Linux
./Winerr.NET.Cli generate --style "Win7_Basic" --title "Operation Complete" --content "The files were copied successfully." --icon 64 --align "Center" --buttons "[{\"Text\":\"OK\",\"Type\":\"Recommended\"}]" --output "op_complete_center.png"
```

## 3. Handling Line Breaks and Special Characters

To create a line break within the `--content` parameter, use `\n`. If you need to display the literal characters `\n` as text, escape the backslash: `\\n`.

**Example:**
```bash
# For Windows
Winerr.NET.Cli.exe generate --style "Win7_Aero" --title "Information" --content "This is the first line.\nThis is the second line after a break.\nThis line shows \\n as text." --icon 64 --output "line_breaks_example.png"

# For Linux
./Winerr.NET.Cli generate --style "Win7_Aero" --title "Information" --content "This is the first line.\nThis is the second line after a break.\nThis line shows \\n as text." --icon 64 --output "line_breaks_example.png"
```

## 4. Piping Image Data to Other Tools

If you omit the `--output` parameter, `Winerr.NET.Cli` will write the raw PNG image data to the standard output stream (stdout). This allows you to pipe the image directly to other programs without saving it to a file.

**Example (Linux/macOS only):**
This command will generate an image and immediately open it using the standard ImageMagick image viewer.

```bash
./Winerr.NET.Cli generate --style "Win7_Aero" --content "Hello!" --icon 16 | display
```
This capability is especially useful for scripting and automation.