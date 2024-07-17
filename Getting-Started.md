## Installation

```
$ dotnet tool install -g sika
```

## Create project

```
$ mkdir <project-name>
$ cd <project-name>
$ sika new
```

`sika new` makes `sika.json` and directories in current directory.

`sika.json` contains json data such as:

```json
﻿{
    "Info": {
        "RootUri": "https://blog.sharp0802.com/",
        "PostDirectory": "post",
        "LayoutDirectory": "layout",
        "SiteDirectory": "site"
    },
    "Profile": {
        "UserName": "Sharp0802",
        "ProfileImage": "https://github.com/Sharp0802.png",
        "Bio": "Game · System developer / C · C++ · C# / LLVM · OpenGL / A high-school student 🇰🇷"
    },
    "Contacts": {
        "GitHub": "https://github.com/Sharp0802",
        "Email": "syw0802@proton.me",
        "Misc": [
            {
                "HRef": "https://www.linkedin.com/in/%EC%98%81%EC%9B%90-%EC%84%9C-aa289627a/",
                "Name": "in/\uC601\uC6D0-\uC11C-aa289627a"
            }
        ]
    }
}
```

- `Info`
  - `RootUri` : Root URI of your site (must be ended with `\`)
  - `PostDirectory` : A directory that contains your documents
  - `LayoutDirectory` : A directory that contains razor template
  - `SiteDirectory` : A result directory
- `Profile`
  - `UserName` : Your user name
  - `ProfileImage` : URL of your profile image
  - `Bio` : Your simple bio
- `Contacts`
  - `Github` : Your GitHub profile link (`https://github.com/{your-user-name}`)
  - `Email` : Your E-Mail
  - `Misc` : Extra contacts in format `{ "HRef": "", "Name": "" }`

## Build project

```
$ sika build
```

`sika build` build project into `site`(can be varied by project setting in `sika.json`) folder.

