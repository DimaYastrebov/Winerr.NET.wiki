# Command-Line Usage (CLI)

The primary way to interact with **Winerr.NET** is through the `Winerr.NET.Cli` utility. It allows you to generate images using a wide range of parameters for fine-tuning.

## Main Commands

There are two main commands: `generate` for creating images and `list-styles` for getting a list of available styles.

### The `generate` Command

This command is used to generate an error window.

**Syntax:**
```bash
# For Windows
Winerr.NET.Cli.exe generate [options...]

# For Linux
./Winerr.NET.Cli generate [options...]
```

#### Options for `generate`:

*   `--style`, `-s` (Required)
    The ID of the style you want to use. For example, `"Win7_Aero"` or `"Win7_Basic"`.
    > For a complete list of available styles, see the **[Available Styles](https://github.com/DimaYastrebov/Winerr.NET/wiki/Available-Styles)** page.

*   `--title`, `-t` (Optional)
    The text for the window's title bar.

*   `--content`, `-c` (Required)
    The main text (content) of the error window.
    > **Important:** To create a line break, use `\n`. If you need to display the literal characters `\n` in your text, escape it by writing `\\n`.

*   `--icon`, `-i` (Required)
    The numeric ID of the icon to display.

*   `--output`, `-o` (Optional)
    The file path to save the resulting `.png` file. If this option is not specified, the raw image data will be written directly to standard output (stdout), which is useful for scripting.

*   `--width`, `-w` (Optional)
    The maximum width of the content area in pixels. The window will not exceed this width.

*   `--buttons` (Optional)
    A JSON string describing the buttons. Defaults to `[]` (no buttons).
    **JSON Structure:**
    This is an array of objects, where each object represents one button and can contain the following fields:
    *   `Text` (string): The text on the button.
    *   `Type` (string): The type of the button. Possible values: `"Default"`, `"Recommended"`, `"Disabled"`.
    *   `Mnemonic` (boolean): `true` or `false`. If `true`, the first letter of the text will be underlined (if the style supports it).

    **Example:**
    ```json
    --buttons "[{\"Text\":\"OK\",\"Type\":\"Recommended\"}, {\"Text\":\"Cancel\",\"Type\":\"Default\",\"Mnemonic\":true}]"
    ```

*   `--align` (Optional)
    The alignment of the buttons. Defaults to `Right`.
    Possible values: `Left`, `Center`, `Right`.

*   `--cross` (Optional)
    Controls the state of the cross button in the title bar. Defaults to `true` (active cross).
    Possible values: `true`, `false` (inactive cross).

---

### The `list-styles` Command

This command prints a list of all available style IDs to the console, which can be used with the `--style` option.

**Syntax:**
```bash
# For Windows
Winerr.NET.Cli.exe list-styles

# For Linux
./Winerr.NET.Cli list-styles
```

---

## Examples

**A simple example (Windows 7 Aero):**
```bash
Winerr.NET.Cli.exe generate --style "Win7_Aero" --title "Explorer" --content "This item could not be found." --icon 48 --output "error1.png"
```

**A complex example with buttons and a line break (Windows 7 Basic):**
```bash
Winerr.NET.Cli.exe generate --style "Win7_Basic" --title "Confirmation" --content "Are you sure you want to continue?\nThis action cannot be undone." --icon 32 --align "Center" --cross false --buttons "[{\"Text\":\"Yes\",\"Type\":\"Recommended\"},{\"Text\":\"No\",\"Type\":\"Default\"},{\"Text\":\"Help\",\"Type\":\"Disabled\"}]" --output "error2.png"
```