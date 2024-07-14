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

## Build project

```
$ sika build
```

`sika build` build project into `site`(can be varied by project setting in `sika.json`) folder.