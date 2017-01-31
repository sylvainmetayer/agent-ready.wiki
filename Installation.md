
## Requirements

- Node.js >=4
- git

## Install

Clone the repository on your machine
```console
$ git clone https://github.com/sylvainmetayer/agent-ready.git && cd agent-ready
```

Install the global dependencies
```console
$ npm install --global gulp-cli
```

Install the local dependencies
```console
$ npm install
```

## Commands

Run the dev server
```console
$ gulp serve
```

Build the project
```console
$ gulp
```

Preview of the build
```console
$ gulp serve:dist
```

Publish build on github-pages. (**require a gh-pages branch**)
[How to setup gh-pages branch ?](https://github.com/yeoman/generator-webapp/blob/master/docs/recipes/gh-pages.md#3-ensure-that-your-repository-is-on-github-and-that-origin-is-set)
```console
$ gulp deploy
```
