# Available Styles

Here is a complete list of style IDs you can use with the `--style` parameter. Each style defines the appearance of the error window, including frames, buttons, fonts, and their metrics.

| Style ID          | Display Name              | Inherits From |
| :---------------- | :------------------------ | :------------ |
| `Win7_Aero`       | Windows 7 (Aero)          | —             |
| `Win7_Architecture`| Windows 7 (Architecture)  | `Win7_Aero`   |
| `Win7_Landscapes` | Windows 7 (Landscapes)    | `Win7_Aero`   |
| `Win7_Nature`     | Windows 7 (Nature)        | `Win7_Aero`   |
| `Win7_Scenes`     | Windows 7 (Scenes)        | `Win7_Aero`   |
| `Win7_Ruby`       | Windows 7 (Ruby)          | `Win7_Aero`   |
| `Win7_Gold`       | Windows 7 (Gold)          | `Win7_Aero`   |
| `Win7_Onyx`       | Windows 7 (Onyx)          | `Win7_Aero`   |
| `Win7_Emerald`    | Windows 7 (Emerald)       | `Win7_Aero`   |
| `Win7_Sea`        | Windows 7 (Sea)           | `Win7_Aero`   |
| `Win7_Basic`      | Windows 7 (Basic)         | `Win7_Aero`   |

## About Inheritance

All themed styles (like `Win7_Architecture`, `Win7_Landscapes`, etc.), as well as `Win7_Basic`, use `Win7_Aero` as their base. This means that if a specific resource (like an icon or a button sprite) is not found in one of these styles, the application will automatically fall back to using the resource from the `Win7_Aero` style.

This approach allows for the creation of many variations by changing only a few elements (like the window frame), while all other resources remain shared.