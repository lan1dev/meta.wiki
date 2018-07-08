Preperations before start.

# Guides and documentations

## Are you new to Frontend?

[CodeCademy - Introduction to JavaScript](https://www.codecademy.com/learn/introduction-to-javascript)

[CodeCademy - Learn ReactJS Part 1](https://www.codecademy.com/learn/react-101)

[CodeCademy - Learn ReactJS Part 2](https://www.codecademy.com/learn/react-102)

[Styled Components Dokumentation](https://www.styled-components.com/docs/basics)

[Redux Naming Convention](https://decembersoft.com/posts/a-simple-naming-convention-for-action-creators-in-redux-js/)

[Redux Container Pattern](http://www.thegreatcodeadventure.com/the-react-plus-redux-container-pattern/)

[Redux Re-Ducks](https://github.com/alexnm/re-ducks)

[Redux Re-Ducks examples](https://github.com/jthegedus/re-ducks-examples)

[Learn Redux by Wes Bos](https://learnredux.com/)

[Learn Redux by Dan Abramov (Creator of Redux)](https://egghead.io/courses/getting-started-with-redux)

[Redux Selectors](https://hackernoon.com/selectors-in-redux-are-a-must-d6b0637c79b7)

[Playground for React + CSS](https://github.com/lan1dev/Playground-React-CSS)

[Playground for React + Styled Components](https://github.com/lan1dev/Playground-React-Styled-Components)

[Playground for React + Redux](https://github.com/lan1dev/Playground-React-Redux)

## Are you new to Backend?

[Snabbstart RESTful API design with NodeJS](https://hackernoon.com/restful-api-design-with-node-js-26ccf66eab09)

[RESTful API with NodeJS in 10 minutes](https://www.codementor.io/olatundegaruba/nodejs-restful-apis-in-10-minutes-q0sgsfhbd)

## Are you new to Testning?

[The Right Way to Test React Components](https://medium.freecodecamp.org/the-right-way-to-test-react-components-548a4736ab22)

[Snapshot Testing](https://semaphoreci.com/community/tutorials/snapshot-testing-react-components-with-jest)

[Redux Testing](https://redux.js.org/recipes/writing-tests)

[API Testing](http://www.albertgao.xyz/2017/05/24/how-to-test-expressjs-with-jest-and-supertest/)

## General

[Writing good commit messages](https://github.com/erlang/otp/wiki/writing-good-commit-messages)

# Installation

## Editor

You are free to use any editor of your choice. We do however recommend that you either use [Atom](https://atom.io/) or [Visual Studio Code](https://code.visualstudio.com/) because these are the editors that most of us has experience with, which makes it easier for us to help you with installation and setup of various extensions.

## Git

Make sure that you can work with git from your computer. Either by bash on Linux/MacOS or by PowerShell, [Git Bash](https://gitforwindows.org/) or [Ubuntu Bash on Windows](https://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/) on Windows.

## GitHub

We use [GitHub](https://github.com/) as remote repository host. You should therefore create a GitHub account if you don't already have one.

## Prettier

We use Prettier for automatic code formatting. Pre-commit hooks prevents any code that doesn't follow Prettier formatting rules from being committed to the codebase.

Install Prettier for your editor. It is also recommended to enable the feature which automatically formats the code when the file is saved.

[Prettier for Atom](https://github.com/prettier/prettier-atom)

[Prettier for Visual Studio Code](https://github.com/madskristensen/JavaScriptPrettier)

## ESLint

The styleguide we use is AirBnB in ESLint for [JavaScript](https://github.com/airbnb/javascript) and [React](https://github.com/airbnb/javascript/tree/master/react). Pre-commit hooks prevents any code that doesn't follow the AirBnB styleguide from being committed to the codebase. You should therefore install ESLint for your editor, that way you will get error messages immediately if the code doesn't match the styleguide. It is also recommended to enable the feature for ESLint which automatically attempts to correct errors when the file is saved.

[ESLint for Atom](https://atom.io/packages/linter-eslint)

[ESLint for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)

## VS Code Fix on save

On the right side, add these settings.

`File -> Preferences -> Settings`

```
"editor.formatOnSave": false,
 // Enable per-language
"[javascript]": {
  "editor.formatOnSave": true
},
"files.autoSave": "afterDelay"
"eslint.autoFixOnSave": true,
```

## Stylelint

For styles i.e Styled Components in our case. We use Stylelint. Pre-commit hooks prevents any code that doesn't follow the our stylelint config from being committed to the codebase. You should therefore install Stylelint for your editor, that way you will get error messages immediately if the code doesn't match the styleguide. It is also recommended to enable the feature for Stylelint which automatically attempts to correct errors when the file is saved.

[Stylelint for Atom](https://atom.io/packages/linter-stylelint)

[Stylelint for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=shinnn.stylelint)

## Docker

We use docker for our local development environment as well as production and staging environment. You need docker installed on your computer if you are going to do backend work. If you work with frontend then you don't need to have it installed, but it can be a good idea to have it if you want to work with backend locally. However, it doesn't matter that much if you have trouble getting it to work, instead you can work work with staging instead. So don't spend too much time on it.

[Docker for Mac](https://docs.docker.com/docker-for-mac/)

[Docker for Ubuntu](https://www.docker.com/docker-ubuntu)

[Docker for Windows 10](https://docs.docker.com/docker-for-windows/install/)

[Docker for Windows 7](https://docs.docker.com/toolbox/toolbox_install_windows/)

## NodeJS

NodeJS(NPM is used for the whole project. Therefore, you should get [NodeJS](https://nodejs.org/en/download/) it if you don't already have it installed.

## DevTools

React & Redux DevTools are two extensions for Chrome which can be very useful when debugging components and state.

[React DevTools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)

[Redux DevTools](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd)
