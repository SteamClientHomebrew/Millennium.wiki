## Prerequisites

An understanding and copy of this [template repository](https://github.com/SteamClientHomebrew/Themes)

## Introduction

The `skin.json` file in the root directory of your theme tells Millennium what it should do with your patches.

This file is required Millennium and your theme will not work without one.  

## Getting Started

Here's an example theme path: `%SteamPath%/steamui/skins/skinName/skin.json`

in this case we use "skinName" as an example skin name (this is not the actual name end-users see in Millennium, simply a pseudo name for your theme). keep in mind the folder name of your skin MUST be URL-encoded and CANNOT contain any invalid characters. The accepted range is [0-9, A-Z, a-z] any other characters are deemed illegal and your skin may not function as it should.

Here's an example `skin.json` and we will dive into the specific's shortly

## Index of property nodes
- `Steam-WebKit` (**Optional**): relative path to CSS file, styles Steam store, community, etc.
- `UseDefaultPatches` (**Optional**): tells Millennium to use a predefined schema of `Patches` for less clutter in your json. see more [here](/#default-patches)
- `author` (**Optional**): shows end-users who made the theme. Can be multiple words/developers/keywords.
- `description` (**Optional**): a description for your theme. 
- `name` (**Required**): a plain text name for your theme
<br>

- **Deployment property nodes**
  - If you plan on distributing your theme on the community website, you need the following & and a GitHub repository
  - `github` (**Required**)
    - `owner` (**Required**): the owner of the github repository
    - `repo_name` (**Required**): the name of the repository under the owners account
  - `discord_support` (**Optional**)
    - `inviteCodeExcludingLink` (**Optional**): invite token of your discord server. example: https://discord.com/invite/NcNMP6r2Cw -> NcNMP6r2Cw
  - `tags` (**Optional**): an array of n length of tags for your theme, best to keep < 5
  - `header_image` (**Required**): the thumbnail of your theme when viewing from [here](https://millennium.web.app/themes)
  - `splash_image` (**Required**): the background splash image when viewing from [here](https://millennium.web.app/theme?id=F8h9ZhwOdoNygNcAfjIZ)

<br>

## Boilerplate 

```json
{
    "Steam-WebKit": "path/to/webkit.css",
    "Patches": [
        { 
            "MatchRegexString": ".*http.*steam.*",
            "TargetJs": "path/to/webkit.js"
        },
        {
            "MatchRegexString": "^Steam$",
            "TargetCss": "steam.css",
            "TargetJs": "steam.js"
        }
    ],
    "UseDefaultPatches": true,
    "author": "xxx",
    "description": "xxx",
    "name": "length <= 10",
    "version": "1.0.0", 
    "github": {
        "owner": "xxx",
        "repo_name": "xxx"
    },
    "discord_support": {
        "inviteCodeExcludingLink": "xxx"
    },
    "tags": [
        "a",
        "b"
    ],
    "header_image": "http://site.com/path/to/thumbnail.png",
    "splash_image": "http://site.com/path/to/thumbnail.png"
}
```


## Default Patches
 
This is only specified when `UseDefaultPatches` is set to true, otherwise these are ignored.

```json
{
  "Patches": [
    {
      "MatchRegexString": "https://.*.steampowered.com",
      "TargetCss": "webkit.css",
      "TargetJs": "webkit.js"
    },
    {
      "MatchRegexString": "https://steamcommunity.com",
      "TargetCss": "webkit.css",
      "TargetJs": "webkit.js"
    },
    {
      "MatchRegexString": "^Steam$",
      "TargetCss": "libraryroot.custom.css",
      "TargetJs": "libraryroot.custom.js"
    },
    {
      "MatchRegexString": "^OverlayBrowser_Browser$",
      "TargetCss": "libraryroot.custom.css",
      "TargetJs": "libraryroot.custom.js"
    },
    {
      "MatchRegexString": "^SP Overlay:",
      "TargetCss": "libraryroot.custom.css",
      "TargetJs": "libraryroot.custom.js"
    },
    {
      "MatchRegexString": "Supernav$",
      "TargetCss": "libraryroot.custom.css",
      "TargetJs": "libraryroot.custom.js"
    },
    {
      "MatchRegexString": "^notificationtoasts_",
      "TargetCss": "notifications.custom.css",
      "TargetJs": "notifications.custom.js"
    },
    {
      "MatchRegexString": "^SteamBrowser_Find$",
      "TargetCss": "libraryroot.custom.css",
      "TargetJs": "libraryroot.custom.js"
    },
    {
      "MatchRegexString": "^OverlayTab\\d+_Find$",
      "TargetCss": "libraryroot.custom.css",
      "TargetJs": "libraryroot.custom.js"
    },
    {
      "MatchRegexString": "^Steam Big Picture Mode$",
      "TargetCss": "bigpicture.custom.css",
      "TargetJs": "bigpicture.custom.js"
    },
    {
      "MatchRegexString": "^QuickAccess_",
      "TargetCss": "bigpicture.custom.css",
      "TargetJs": "bigpicture.custom.js"
    },
    {
      "MatchRegexString": "^MainMenu_",
      "TargetCss": "bigpicture.custom.css",
      "TargetJs": "bigpicture.custom.js"
    },
    {
      "MatchRegexString": ".friendsui-container",
      "TargetCss": "friends.custom.css",
      "TargetJs": "friends.custom.js"
    },
    {
      "MatchRegexString": "Menu$",
      "TargetCss": "libraryroot.custom.css",
      "TargetJs": "libraryroot.custom.js"
    },
    {
      "MatchRegexString": ".ModalDialogPopup",
      "TargetCss": "libraryroot.custom.css",
      "TargetJs": "libraryroot.custom.js"
    },
    {
      "MatchRegexString": ".FullModalOverlay",
      "TargetCss": "libraryroot.custom.css",
      "TargetJs": "libraryroot.custom.js"
    }
  ]
}
```