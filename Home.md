# Welcome to the Winerr.NET Wiki!

Here you will find all the necessary information to work with **Winerr.NET** — a powerful and accurate error window generator built from scratch with .NET.

This tool allows you to recreate error windows from various operating systems with pixel-perfect accuracy, providing flexible customization options.

## Key Features

*   **Cross-Platform:** Runs on Windows and Linux.
*   **High Accuracy:** Windows are generated to be as close to the originals as possible, using the same fonts and metrics.
*   **Flexible Configuration:** Full control over the title, text, icon, buttons, and their behavior via the command line.
*   **Two Build Types:**
    *   **`Plus` (recommended):** Fully self-contained builds. They include the .NET Runtime and are ready to run "out of the box" without any additional setup.
    *   **Standard:** Lightweight builds that require the [.NET 8.0 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) (or newer) to be installed beforehand.

## Quick Start

Getting started with Winerr.NET is very simple. Here's a step-by-step guide:

1.  **Download the archive**
    Go to the [Releases page](https://github.com/DimaYastrebov/Winerr.NET/releases) and download the archive corresponding to your operating system (e.g., `Winerr.NET.Windows.x64.Plus.7z` or `Winerr.NET.Linux.x64.Plus.tar`).

2.  **Extract it**
    Extract the downloaded archive to any folder you like.

3.  **Open your terminal**
    Launch your command-line interface (CMD, PowerShell, Bash, etc.) and navigate to the folder where you extracted the files.
    *   On Windows, you can do this by typing `cmd` into the address bar of File Explorer.

4.  **Run the command**
    Now you can generate your first error window. Try running this command:

    ```bash
    # For Windows
    Winerr.NET.Cli.exe generate --style "Win7_Aero" --title "Test Window" --content "This is the first error generated with Winerr.NET!" --icon 16 --output "my_first_error.png"

    # For Linux
    ./Winerr.NET.Cli generate --style "Win7_Aero" --title "Test Window" --content "This is the first error generated with Winerr.NET!" --icon 16 --output "my_first_error.png"
    ```
    After running the command, a file named `my_first_error.png` with the generated image will appear in the folder.

## What's Next?

*   **[Full Command & Parameter List](https://github.com/DimaYastrebov/Winerr.NET/wiki/Command-Line-Usage)**: Learn about all the CLI options.
*   **[List of Available Styles](https://github.com/DimaYastrebov/Winerr.NET/wiki/Available-Styles)**: See all the window styles you can generate.
*   **[Advanced Examples](https://github.com/DimaYastrebov/Winerr.NET/wiki/Advanced-Examples)**: Learn how to create complex windows with custom buttons and other features.