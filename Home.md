# Welcome to the Winerr.NET Wiki!

Here you will find all the necessary information to work with **Winerr.NET** — a powerful and accurate OS error window generator built from the ground up with .NET.

This tool allows you to recreate error windows from various operating systems with pixel-perfect accuracy, providing flexible customization options.

## Key Features

*   **Cross-Platform:** Works on both Windows and Linux.
*   **Two Build Types:** Choose between `Plus` builds (self-contained, includes the .NET Runtime) and regular builds (framework-dependent, require a pre-installed .NET Runtime). This lets you pick between convenience and a smaller file size.
*   **High Accuracy:** Windows are generated to be as close to the originals as possible, using the correct fonts and metrics.
*   **Flexible Configuration:** Full control over the title, text, icon, buttons, and their behavior.
*   **Convenient CLI:** Simple command-line control, ideal for automation and integration into other projects.

## Quick Start

Getting started with Winerr.NET is very simple. Here’s a step-by-step guide:

1.  **Download the archive**
    Go to the [Releases page](https://github.com/DimaYastrebov/Winerr.NET/releases) and download the archive that matches your operating system (e.g., `Winerr.NET.Windows.x64.Plus.7z` for Windows or `Winerr.NET.Linux.x64.Plus.tar` for Linux).

2.  **Unpack it**
    Extract the downloaded archive to any convenient folder.

3.  **Open your terminal**
    Launch your command-line interface (CMD, PowerShell, Bash, etc.) and navigate to the folder where you extracted the files.
    *   On Windows, an easy way to do this is by typing `cmd` into the address bar of File Explorer.

4.  **Run the command**
    Now you can generate your first error window. Try running this command:

    ```bash
    # For Windows
    Winerr.NET.Cli.exe generate --style "Win7_Aero" --title "Test Window" --content "This is the first error generated with Winerr.NET!" --icon 16 --output "my_first_error.png"

    # For Linux
    ./Winerr.NET.Cli generate --style "Win7_Aero" --title "Test Window" --content "This is the first error generated with Winerr.NET!" --icon 16 --output "my_first_error.png"
    ```
    After running the command, a file named `my_first_error.png` will appear in the folder with the generated image.

## What's Next?

*   **[Full list of commands and parameters](https://github.com/DimaYastrebov/Winerr.NET/wiki/Command-Line-Usage)**: Learn about all the CLI options.
*   **[List of available styles](https://github.com/DimaYastrebov/Winerr.NET/wiki/Available-Styles)**: See all the different window styles you can generate.
*   **[Advanced examples](https://github.com/DimaYastrebov/Winerr.NET/wiki/Advanced-Examples)**: Learn how to create complex windows with custom buttons and other features.