# Welcome to the Winerr.NET Wiki!

Here you will find all the necessary information to work with **Winerr.NET** — a powerful and accurate system dialog window generator built from scratch with .NET.

This tool allows you to recreate dialog windows from various operating systems with pixel-perfect accuracy, providing flexible customization options through a command-line interface, a REST API, and a convenient WebUI.

## Try It Online!

The easiest way to get started is to use the official WebUI, hosted at:

**[https://winerr-net.yastre.top](https://winerr-net.yastre.top)**

It provides a user-friendly interface to access all generation features without needing to install anything.

## Key Features

*   **Multiple Interfaces:** Use the tool via the online **WebUI**, a local **WebServer** with a REST API, or a powerful **CLI**.
*   **Cross-Platform:** The backend runs on Windows and Linux.
*   **High Accuracy:** Windows are generated to be as close to the originals as possible, using the same fonts and metrics.
*   **Flexible Configuration:** Full control over the title, text, icon, buttons, and their behavior.
*   **Two Build Types for CLI/Server:**
    *   **`Plus` (recommended):** Fully self-contained builds. They include the .NET Runtime and are ready to run "out of the box".
    *   **Standard:** Lightweight builds that require the [.NET 8.0 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) to be installed.

## Quick Start (Command-Line)

For automation and scripting, the CLI is the perfect tool.

1.  **Download the archive**
    Go to the [Releases page](https://github.com/DimaYastrebov/Winerr.NET/releases) and download the archive for your OS (e.g., `Winerr.NET.Windows.x64.Plus.7z`).

2.  **Extract it**
    Extract the downloaded archive to any folder.

3.  **Open your terminal**
    Navigate to the folder where you extracted the files.

4.  **Run the command**
    Generate your first error window:

    ```bash
    # For Windows
    Winerr.NET.Cli.exe generate --style "Win7_Aero" --title "Test Window" --content "This is the first error generated with Winerr.NET!" --icon 16 --output "my_first_error.png"

    # For Linux
    ./Winerr.NET.Cli generate --style "Win7_Aero" --title "Test Window" --content "This is the first error generated with Winerr.NET!" --icon 16 --output "my_first_error.png"
    ```
    A file named `my_first_error.png` will appear in the folder.

## What's Next?

*   **[API Reference](https://github.com/DimaYastrebov/Winerr.NET/wiki/API-Reference)**: Explore the WebServer's REST API endpoints.
*   **[Command-Line Usage](https://github.com/DimaYastrebov/Winerr.NET/wiki/Command-Line-Usage)**: Learn about all the CLI options.
*   **[List of Available Styles](https://github.com/DimaYastrebov/Winerr.NET/wiki/Available-Styles)**: See all the window styles you can generate.
*   **[Advanced Examples](https://github.com/DimaYastrebov/Winerr.NET/wiki/Advanced-Examples)**: See how to create complex windows with custom buttons.