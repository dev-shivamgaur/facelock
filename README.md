# FaceLock - Private Typing

**Privacy Policy**

Effective date: 26 November 2026  
Extension version: 1.0.1

This policy explains what FaceLock - Private Typing does with your information. It is written for the Microsoft Edge Add-ons listing and for anyone who installs the extension.

## What this extension does

FaceLock covers the web page you are viewing when you look away, leave the camera, or when another person keeps looking toward the screen. The page itself stays open. Only a cover is shown until your enrolled face is seen again.

Face checks run on your device. The extension does not create an account and does not ask for your name, email, or phone number.

## Information the extension uses

### Camera

When you enroll your face or turn protection on, the extension asks Edge for camera access. The camera is used only to see whether a face is present, whether it matches the face you enrolled, and whether someone else appears to be looking at the screen.

Live frames are processed in memory. Photos and video are not saved. The preview you see while enrolling is temporary and is cleared when enrollment finishes.

### Face data stored on this device

After you tap **Enroll My Face**, the extension saves a numeric face description (an embedding) and a small profile in Edge’s local extension storage (`chrome.storage.local`). That profile can include pose samples, quality scores, and calibration values used to match your face later.

This data stays in the browser profile where you installed the extension. It is not uploaded to the developer, to Microsoft, or to any other server.

Also stored locally:

- whether protection is on or off
- the time you enrolled
- a match setting used to compare faces
- the current lock reason and whether the camera is active
- optional on-device diagnostics if you turn them on in the popup

Session data used only while Edge is open (such as the last time your face was visible) is kept in temporary session storage and is dropped when the browser session ends.

### Pages you visit

The extension runs on the sites you open so it can show or hide the privacy cover. It does not read your passwords, form text, messages, or page contents, and it does not send browsing history anywhere.

## What is not collected

- No account, name, email, or phone number
- No saved photos or video
- No keystrokes, passwords, or clipboard contents
- No sale of data and no advertising profile
- No remote server that receives your face data or browsing activity

Face models used by the extension are included in the extension package and run locally.

## Permissions

| Permission | Why it is used |
| --- | --- |
| Camera (asked when you enroll or enable protection) | See your face on this device so the page can lock and unlock |
| Storage | Keep your enrolled face description and settings on this device |
| Tabs | Tell the open tab to show or hide the privacy cover |
| Alarms | Keep face checks running while protection is on |
| Offscreen | Process the camera away from the web page |
| Access to sites you visit | Place the privacy cover on the page you are viewing |

## How long data is kept

Face data stays until you delete it or remove the extension.

- **Reset Face** in the FaceLock popup deletes the enrolled face from this browser and turns protection off.
- Uninstalling the extension removes the extension’s local storage from that browser profile.

## Children

This extension is not directed at children under 13, and it is not meant to be used to identify other people.

## Changes

If this policy changes, the updated text will be published with the extension or at the privacy policy link shown on the Edge Add-ons listing. The effective date at the top will be updated.

## Contact

Questions about this extension or this privacy policy:

dev.shivamgaur@gmail.com
