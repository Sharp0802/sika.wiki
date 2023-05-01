# Getting Started

## Installation

### Linux

`blogman` provides auto installing script for **linux**.
Thus, if you use linux, you can install `blogman` with below commands:

```shell
git clone https://Sharp0802/blogman
cd blogman-master/src
sudo ./install.sh
```

And, you can uninstall `blogman` with below commands:

```shell
git clone https://Sharp0802/blogman
cd blogman-master/src
sudo ./uninstall.sh
```

### Windows

Download and decompress `publish-win-x64.tar.gz` or `publish-win-x86.tar.gz` from latest GitHub release.
Then, you can use `blogman` binary.

### Mac OS

Currently, `blogman` doesn't support Mac OS at all.
Thus, if you use `blogman` for Mac OS, you need to clone this repository and build yourself.

## Create project

```shell
blogman init --name <your-blog-name>
```

Then, `<your-blog-name>.blog.json` file would be created.
And, you can edit properties in `<your-blog-name>.blog.json`.

## Add post

```shell
blogman new --project <your-blog-name>.blog.json --name <post-name>
```

Then, `post/<post-name>.md` file would be created.
And, you can edit properties in `post/<post-name>.md`.

## Build site

```shell
blogman build --project <your-blog-name>.blog.json
```

Then, `site` folder would be created.
To host site, you can host `site` folder.