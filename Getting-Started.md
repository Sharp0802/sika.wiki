# Getting Started

## Create project

```shell
sika init --name <your-blog-name>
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
sika build --project <your-blog-name>.blog.json
```

Then, `site` folder would be created.
To host site, you can host `site` folder.