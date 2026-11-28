# FolderColor — Complete User Guide

> **Give your Windows folders their own visual identity.**
>
> FolderColor is a Windows utility that lets you customize the appearance of folder icons directly from File Explorer.

**Project:** [Foldify on GitHub](https://github.com/pacomebufquin-coder/Foldify)  
**Developer:** FLYFLEX  
**Last documentation revision:** November 28, 2026  
**Announced target system:** Windows 11, 64-bit

This page explains FolderColor from the end user's perspective. It does not document the source code or describe the application's internal architecture.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [What is FolderColor for?](#2-what-is-foldercolor-for)
3. [Features](#3-features)
4. [System requirements and compatibility](#4-system-requirements-and-compatibility)
5. [Downloading FolderColor](#5-downloading-foldercolor)
6. [Installing FolderColor](#6-installing-foldercolor)
7. [Getting to know the interface](#7-getting-to-know-the-interface)
8. [Customizing a folder](#8-customizing-a-folder)
9. [Choosing an exact color with HEX](#9-choosing-an-exact-color-with-hex)
10. [Adjusting color with HSB controls](#10-adjusting-color-with-hsb-controls)
11. [Changing an existing customization](#11-changing-an-existing-customization)
12. [Resetting a folder](#12-resetting-a-folder)
13. [Understanding how icons appear in File Explorer](#13-understanding-how-icons-appear-in-file-explorer)
14. [Tips for better organization](#14-tips-for-better-organization)
15. [Uninstalling FolderColor](#15-uninstalling-foldercolor)
16. [Privacy and security](#16-privacy-and-security)
17. [Troubleshooting](#17-troubleshooting)
18. [Frequently asked questions](#18-frequently-asked-questions)
19. [Reporting an issue or suggesting an improvement](#19-reporting-an-issue-or-suggesting-an-improvement)
20. [License and terms of use](#20-license-and-terms-of-use)
21. [Glossary](#21-glossary)
22. [Useful links](#22-useful-links)

---

## 1. Introduction

FolderColor is a customization application for Windows users who want to organize their folders visually. Instead of keeping the standard yellow Windows appearance, users can choose distinctive colors to recognize folders more easily.

The application integrates with File Explorer. You can start customizing a folder from its context menu without having to navigate through several Windows settings windows.

FolderColor aims to preserve the familiar shape of a Windows folder while changing its visual appearance. Its purpose is to make folders easier to identify and organize without changing the documents they contain.

### Application preview

![FolderColor main interface](https://raw.githubusercontent.com/pacomebufquin-coder/Foldify/images/image_2026-11-28_011433991.png)

---

## 2. What is FolderColor for?

FolderColor is mainly designed to help you:

- visually distinguish similar or numerous folders;
- create a color-coding system for organizing documents;
- highlight important or frequently used folders;
- customize folder appearance directly from File Explorer;
- choose a preset color or define your own shade.

For example, you could use one color for active projects, another for archives, and a third for personal documents. You are free to choose your own color system: FolderColor does not impose a particular organizational method.

### What FolderColor does not do

FolderColor is designed to customize **folders**. It is not a general-purpose replacement for the icons of every type of Windows file.

Visual customization is not intended to move, rename, modify, or delete the files stored inside a folder. FolderColor is also not a backup or document-management system.

---

## 3. Features

### File Explorer integration

FolderColor adds a context-menu entry named **Choose Icon**. It lets you open the customization tool from the selected folder.

On Windows 11, this entry may appear directly in the context menu or under **Show more options**, depending on the Windows version and File Explorer configuration.

### Preset colors

A selection of quick colors lets you choose an appearance without entering a value manually. This is the easiest way to apply a color quickly.

### Custom HEX colors

FolderColor lets you enter a color in HEX format to select a precise shade. This is useful when you want to reproduce a particular color or create a consistent palette.

### Hue, saturation, and brightness controls

Color controls let you fine-tune your selection:

- **Hue:** determines the color family;
- **Saturation:** adjusts the intensity of the color;
- **Brightness:** adjusts how light or dark the color appears.

### Live preview

The preview lets you see the selected result before applying the customization. It helps you compare colors and make adjustments without applying every test color to the folder.

### Multiple icon sizes

Icon resources are prepared for common File Explorer sizes, from small icons to very large icons (16 to 256 pixels). The exact result still depends on the view mode selected in Windows.

### Persistent customization

Customization is designed to remain applied after closing File Explorer or restarting Windows. However, the displayed appearance may depend on the Windows icon cache and display settings.

---

## 4. System requirements and compatibility

The currently announced target for FolderColor is:

| Item | Information |
|---|---|
| Target operating system | Windows 11 |
| Architecture | 64-bit (x64) |
| Environment | Windows File Explorer |
| Installation | Supports MSIX application deployment |
| Permissions | Administrator approval is required for the installer's certificate-trust step |
| Internet connection | Required to download the installer; not required for basic local use after installation |

**Windows 10:** compatibility is not confirmed in the project's current documentation. ARM devices and operating systems other than Windows are not announced as supported platforms.

Results may vary depending on the Windows version, File Explorer settings, view mode, and icon cache.

---

## 5. Downloading FolderColor

Download FolderColor only from the project's official repository:

- [Foldify GitHub repository](https://github.com/pacomebufquin-coder/Foldify)
- [Releases page](https://github.com/pacomebufquin-coder/Foldify/releases)

When an installable version is available, use the complete installer provided in the **Releases** section. Avoid copies from third-party websites or unverified links.

Before running the installer, make sure the file comes from the official repository and that the files bundled with the installer have not been mixed with files from another version.

---

## 6. Installing FolderColor

The standard installation is performed using the Windows installer provided by the project.

### Installation steps

1. Download the installer from the official Releases page.
2. Open the installer file.
3. Windows may display a User Account Control (UAC) prompt. Administrator approval is required for the certificate-trust step.
4. Read the license agreement displayed by the installer.
5. Accept the agreement only if you agree to its terms.
6. The installer displays a confirmation about the FolderColor certificate. Read this message carefully before continuing.
7. Approve certificate installation only if you downloaded the installer from the official source and trust that source.
8. Let the installation finish, then open File Explorer.
9. Right-click a folder and look for the **Choose Icon** entry.

### Why does the installer request administrator approval?

The MSIX package used by the current version is signed with a self-signed certificate. To allow Windows to recognize this package, the installer requests that the FolderColor certificate be added to the computer's trusted certificate store.

This operation affects the computer's trust store and may therefore affect certificate trust for users of that machine. Administrator privileges are required.

### Certificate warning

Do not approve a certificate from an unknown or unofficial copy of FolderColor. A self-signed certificate is not the same as a commercial code-signing certificate that is broadly recognized by Windows.

Windows SmartScreen and MSIX certificate trust are two separate mechanisms. Installing the package certificate does not guarantee that all Windows reputation warnings will disappear.

---

## 7. Getting to know the interface

FolderColor's interface is designed to let you adjust colors in a compact customization window.

Depending on the installed version, the main visible elements may include:

- **Preview:** shows the selected appearance;
- **Presets:** shortcuts to ready-to-use colors;
- **HEX field:** lets you enter a color value;
- **Hue:** changes the color family;
- **Saturation:** adjusts color intensity;
- **Brightness:** adjusts how light or dark the color appears;
- **Apply action:** applies the selection to the folder;
- **Reset action, if available:** restores the folder's standard appearance.

Labels, layout, and some visual details may change between versions. The screenshots below show examples of the interface and customization experience.

### Example: interface and color selection

![FolderColor interface](https://raw.githubusercontent.com/pacomebufquin-coder/Foldify/images/image_2026-11-28_011433991.png)

### Example: customized folder

![Example of a customized folder](https://raw.githubusercontent.com/pacomebufquin-coder/Foldify/images/image_2026-11-28_011538438.png)

### Example: color selection

![Color palette and selection](https://raw.githubusercontent.com/pacomebufquin-coder/Foldify/images/image_2026-11-28_011754599.png)

---

## 8. Customizing a folder

Follow these steps to apply a color.

1. Open File Explorer.
2. Browse to the location of the folder you want to customize.
3. Right-click the folder itself, not a file inside it.
4. Select **Choose Icon** from the FolderColor context-menu entry.
5. If the entry is not visible in the first menu, check **Show more options**.
6. In the FolderColor window, choose a preset or define a custom color.
7. Check the result in the preview.
8. Use the apply action provided by your installed version.
9. Return to File Explorer and check the folder's appearance.

Customization applies to the selected folder. It should not be understood as an action that modifies the folder's contents.

### Tips

- Start with a preset to explore the available look.
- Use the preview before applying a color.
- Choose sufficiently different colors if you use FolderColor to organize several categories.
- Check the result in the File Explorer view mode you normally use (small icons, large icons, and so on).

---

## 9. Choosing an exact color with HEX

The HEX format describes a color using six hexadecimal characters, usually written as `#RRGGBB`.

- `RR` represents the red component;
- `GG` represents the green component;
- `BB` represents the blue component.

Examples of common values:

| Example color | HEX value |
|---|---|
| Red | `#FF0000` |
| Green | `#00FF00` |
| Blue | `#0000FF` |
| White | `#FFFFFF` |
| Black | `#000000` |
| Orange | `#FFA500` |
| Purple | `#8000FF` |
| Turquoise | `#40E0D0` |

To use a HEX value:

1. Click the HEX field.
2. Enter the desired value.
3. Keep the six characters corresponding to `RRGGBB`; the `#` symbol may be used depending on the format accepted by the field.
4. Check the color in the preview.
5. Adjust it if necessary using the hue, saturation, and brightness controls.
6. Apply the customization.

If the value is rejected, make sure it contains six valid hexadecimal characters (0–9 and A–F), with or without the optional `#` symbol.

---

## 10. Adjusting color with HSB controls

HSB controls let you fine-tune a color without having to know its HEX code.

### Hue

Hue represents the color family: red, orange, yellow, green, blue, purple, and so on. Moving this control changes the selected color family.

### Saturation

Saturation controls the intensity of the color. Higher saturation generally produces a more vivid color. Lower saturation creates a softer, grayer, or more neutral appearance.

### Brightness

Brightness controls how light or dark the color appears. A higher value produces a lighter color; a lower value produces a darker color.

### Recommended approach

For a balanced result, choose the hue first, then adjust saturation, and finally brightness. Use the preview to judge the result rather than relying on a universal value: appearance may vary depending on the Windows theme and view mode.

---

## 11. Changing an existing customization

To change the appearance of a folder that has already been customized:

1. Return to File Explorer.
2. Right-click the same folder.
3. Open **Choose Icon**.
4. Choose a new color or enter a different HEX value.
5. Check the preview and apply the new selection.

A reset beforehand should not be necessary in a version that supports directly changing an existing customization.

If the folder still shows its previous appearance:

- refresh the File Explorer window by pressing `F5`;
- open another location, then return to the folder;
- make sure the new selection was actually applied;
- see the [Troubleshooting](#17-troubleshooting) section if the issue persists.

If an older version does not let you replace the appearance directly, temporarily use the reset option before applying the new color, if that action is available. Report the issue and include the version you are using.

---

## 12. Resetting a folder

Resetting removes the FolderColor customization and returns the folder to its standard Windows appearance.

When the reset action is available in the interface:

1. Open **Choose Icon** for the relevant folder.
2. Select the reset action provided.
3. Confirm if a confirmation prompt appears.
4. Return to File Explorer and check that the standard appearance has been restored.

Resetting affects the folder's appearance. It should not delete the documents, pictures, or subfolders inside it.

**Tip:** If you plan to uninstall FolderColor, reset any folders whose standard appearance you want to restore first. This avoids depending on customization resources that may no longer be available after uninstallation.

---

## 13. Understanding how icons appear in File Explorer

### Appearance varies by view mode

Windows does not display folders in exactly the same way in every view mode. An icon shown in Small icons view may look different from one shown in Extra large icons view. Zoom level, Windows theme, and File Explorer version can also affect the result.

### Icon cache

Windows stores cached information so that icons can be displayed more quickly. After a change, File Explorer may temporarily continue to show the previous appearance.

If this happens, try the following in order:

1. Press `F5` in the File Explorer window.
2. Open another folder, then return to the previous location.
3. Close and reopen the File Explorer window.
4. If necessary, restart Windows Explorer from Task Manager.

Restarting Explorer or signing out of Windows should only be necessary as a last resort. Avoid manually deleting Windows system files or caches to force a refresh.

### Appearance after moving a folder

A customization may depend on resources stored in the Windows profile and on the computer where it was applied. If you move a folder to another computer, another Windows account, or an external drive, its customized icon may not be preserved correctly.

For a reliable result on another computer, install FolderColor on that computer and apply the customization again.

---

## 14. Tips for better organization

FolderColor can be used as a personal visual labeling system. Here are a few ideas:

| Example category | Suggested color |
|---|---|
| Active projects | Blue |
| Completed work | Green |
| To review or process | Orange |
| Archives | Gray or purple |
| Important documents | Red |
| Creative work and media | Pink or turquoise |

These associations are only suggestions. The most important thing is to use a consistent system so that you can recognize categories quickly.

Avoid using too many colors that look similar. A short, consistent palette is usually easier to remember.

---

## 15. Uninstalling FolderColor

You can uninstall FolderColor from Windows Settings:

1. Open **Settings**.
2. Go to **Apps**, then **Installed apps**.
3. Find FolderColor.
4. Open its menu and select **Uninstall**.
5. Follow the instructions shown by Windows.

Before uninstalling, reset any folders whose standard appearance you want to restore.

### About the certificate

The installer may have added the FolderColor certificate to the computer's trusted certificate store. This is separate from installing the application. Therefore, uninstalling the package does not necessarily remove that certificate trust entry.

Do not change Windows certificate stores unless you understand exactly what the certificate is used for. If you are unsure, ask the computer administrator to review it.

---

## 16. Privacy and security

### Local use

A cloud account is not required for FolderColor's basic local operation. Once the installer has been downloaded and the application installed, normal customization takes place on the computer.

This documentation does not claim to certify that every version is free of telemetry, diagnostics, or all network communication. Exact data-handling practices should be checked against the documentation for the version being used.

### Self-signed certificate

The MSIX package uses a self-signed certificate. The installer asks Windows to trust it so that the package can be deployed. This step should be taken seriously because it changes the computer's certificate trust store.

Only approve the certificate if:

- you obtained the installer from the official repository;
- the file was not provided by an unknown source;
- you understand why administrator approval is requested.

### Windows warnings

A SmartScreen warning may appear for a new installer or one with a low download count. This does not automatically mean the file is malicious, but it is not proof of safety either. Always verify the file's origin, and do not ignore a warning unless you have established that the download is official.

### Protecting personal information

Before publishing a screenshot, installation log, or bug report, hide usernames, personal paths, private file names, and any other information that is not needed for diagnosis.

---

## 17. Troubleshooting

### The "Choose Icon" entry does not appear

1. Make sure FolderColor is installed for the Windows account currently in use.
2. Right-click a folder, not a file.
3. On Windows 11, check **Show more options**.
4. Restart Windows Explorer from Task Manager.
5. If the entry is still missing, sign out of Windows and sign in again.
6. If the problem continues, report it on GitHub and include your Windows version and FolderColor version.

### Certificate installation fails

Check the following:

- The installer came from the official repository.
- Administrator approval was granted when requested.
- The certificate provided matches the MSIX package from the same version.
- Package files from different versions have not been mixed together.

Do not download a certificate separately from an unofficial source or trust a certificate whose origin has not been verified.

### MSIX installation fails with `0x80073CFB`

This error may occur when a development deployment using the same package identity is already present on the computer.

- Check **Settings → Apps → Installed apps** to see whether a FolderColor installation already exists.
- If the computer has been used for development or testing, remove the old deployment using the official method that was used to install it.
- Then run the official installer again.

Do not manually delete files from the `WindowsApps` folder or modify the Registry to work around this error.

### The folder keeps its previous color

1. Make sure you applied the new selection in FolderColor.
2. Press `F5` in File Explorer.
3. Open another location and return to the folder.
4. Close and reopen File Explorer if necessary.
5. If the color still does not change, try again with a test folder and report the issue.

### The icon does not appear after customization

- Check that the operation completed without an error message.
- Refresh the File Explorer window.
- Make sure FolderColor is installed for the Windows account using File Explorer.
- If the issue occurs on only one computer, mention this in your bug report: Windows permissions and configuration can vary between devices.

### The color looks different from the preview

The view mode, icon size, Windows theme, and cache may affect how the result looks. Try different icon sizes in File Explorer and check that the HEX value or HSB settings are the ones you intended.

### Where can I find the installation log?

The installation log is normally written to:

`C:\Users\Public\Documents\FolderColor-Setup.log`

If MSIX installation fails, Windows may also provide an activity ID. This ID can help retrieve deployment details.

Before attaching the log to a public report, remove personal information or paths that are not useful for diagnosis.

---

## 18. Frequently asked questions

### Does FolderColor modify the files inside a folder?

No. The customization feature changes the folder's appearance. It is not intended to move, rename, or delete the folder's contents.

### Can I customize an individual file?

FolderColor is designed for folders, not for changing the icons of regular files.

### Can I choose a custom color?

Yes. You can use presets, enter a HEX value, and fine-tune the result with the hue, saturation, and brightness controls.

### Do I have to reset a folder before changing its color?

In a version that supports direct editing, no: open **Choose Icon** again, select the new color, and apply it. If an older version does not update the appearance, see the Troubleshooting section and include the version you are using in your report.

### Will the customization remain after a restart?

That is the intended behavior. If the icon does not update immediately, File Explorer's cache may need to be refreshed.

### Does FolderColor work without an Internet connection?

An Internet connection is required to download the installer. Basic local customization does not require an Internet connection after installation.

### Why does Windows request administrator privileges?

The installer needs to trust the package's self-signed certificate in the computer's certificate store. This operation requires administrator approval.

### Does trusting the certificate remove SmartScreen warnings?

No. Package certificate trust and SmartScreen reputation are separate mechanisms.

### Is Windows 10 supported?

The project's current documentation lists Windows 11 64-bit as the target environment. Windows 10 compatibility has not been confirmed.

### Can I move a customized folder to another PC?

You can move the folder itself, but its customized appearance is not guaranteed to be preserved. The customization may depend on resources stored locally on the original computer. If necessary, apply the color again with FolderColor on the new computer.

### Should I reset my folders before uninstalling the application?

Yes. This is recommended for any folders whose standard Windows appearance you want to restore.

---

## 19. Reporting an issue or suggesting an improvement

User feedback helps identify problems and prioritize improvements.

Before creating a report:

1. Check the [existing issues](https://github.com/pacomebufquin-coder/Foldify/issues).
2. If the problem has not already been reported, open a new issue.
3. Use a clear title and describe the steps needed to reproduce the problem.
4. Include your Windows version, PC architecture, and FolderColor version.
5. Explain the expected result and what actually happened.
6. Add a screenshot if it helps explain the problem.
7. If installation fails, attach only the relevant part of the log after removing personal information.

### Useful information to include

- Windows version and edition;
- FolderColor version;
- installation method used;
- steps taken before the error;
- exact error message;
- whether the issue affects one folder or every folder tested;
- whether the issue appears after restarting Windows.

**Never publish** a password, private key, private certificate file, recovery code, or an unredacted log containing personal information.

[Open GitHub Issues](https://github.com/pacomebufquin-coder/Foldify/issues)

---

## 20. License and terms of use

FolderColor is distributed under an **End User License Agreement (EULA)**. The fact that the repository is hosted on GitHub does not mean that the software is distributed under an open-source license.

The current license grants limited permission to install and use the software, including for personal or professional purposes, subject to its terms. It also sets specific conditions for sharing an unmodified copy of the installer.

Unless expressly permitted by applicable law, the license notably restricts distributing modified versions, creating derivative versions for distribution, reverse engineering, and using the FolderColor name or identity to imply an unauthorized affiliation.

Read the full document before installing or redistributing the software: [FolderColor-License.txt](https://github.com/pacomebufquin-coder/Foldify/blob/main/FolderColor-License.txt).

This section is an informational summary and does not replace the license text.

---

## 21. Glossary

| Term | Definition |
|---|---|
| **File Explorer** | The Windows application used to browse folders and files. |
| **Context menu** | A menu that appears after right-clicking an item. |
| **Icon** | An image Windows uses to represent a folder or file. |
| **HEX** | A text format used to represent a color, for example `#3B82F6`. |
| **Hue** | The color family, such as red, green, or blue. |
| **Saturation** | The intensity or vividness of a color. |
| **Brightness** | How light or dark a color appears. |
| **Icon cache** | Temporary data Windows uses to display icons more quickly. |
| **MSIX** | A Windows application package format used to distribute and install applications. |
| **Self-signed certificate** | A certificate signed by its own issuer rather than by a publicly trusted certificate authority. |
| **SmartScreen** | A Windows security feature that evaluates the reputation of files and downloads. |

---

## 22. Useful links

- [Official Foldify repository](https://github.com/pacomebufquin-coder/Foldify)
- [Downloads and releases](https://github.com/pacomebufquin-coder/Foldify/releases)
- [Report a bug](https://github.com/pacomebufquin-coder/Foldify/issues)
- [FolderColor license agreement](https://github.com/pacomebufquin-coder/Foldify/blob/main/FolderColor-License.txt)

---

**FolderColor — Make your folders unmistakably yours.**  
User documentation maintained with the Foldify project. Menus, screenshots, available features, and installation instructions may change between releases. If something differs, the interface and release notes for the installed version take precedence.
