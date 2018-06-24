Förberedelser innan start.

# Guider och Dokumentationer

## Ny på Frontend?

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

[Playground för React + CSS](https://github.com/lan1dev/Playground-React-CSS)

[Playground för React + Styled Components](https://github.com/lan1dev/Playground-React-Styled-Components)

[Playground för React + Redux](https://github.com/lan1dev/Playground-React-Redux)

## Ny på Backend?

[Snabbstart RESTful API design med NodeJS](https://hackernoon.com/restful-api-design-with-node-js-26ccf66eab09)

[RESTful API med NodeJS på 10 minuter](https://www.codementor.io/olatundegaruba/nodejs-restful-apis-in-10-minutes-q0sgsfhbd)

## Ny på Testning?

[Testa React Komponenter På Rätt Sätt](https://medium.freecodecamp.org/the-right-way-to-test-react-components-548a4736ab22)

[Snapshot tester](https://semaphoreci.com/community/tutorials/snapshot-testing-react-components-with-jest)

[Redux Testing](https://redux.js.org/recipes/writing-tests)

## General

[Att skriva bra commit messages](https://github.com/erlang/otp/wiki/writing-good-commit-messages)

# Installation

## Editor

Man får givetvis använda precis vilken editor man vill. Men vi rekommenderar att man antingen använder [Atom](https://atom.io/) eller [Visual Studio Code](https://code.visualstudio.com/) då det är dom två editors som de flesta har erfarenhet av, så är det enklare att få hjälp med att installera diverse plugins/extensions.

## Git

Se till att ha ett sätt att arbeta med git på din dator. Antingen genom bash på Linux/Mac eller genom PowerShell, [Git Bash](https://gitforwindows.org/) eller [Ubuntu Bash on Windows](https://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/) på Windows.

## GitHub

Vi använder [GitHub](https://github.com/) som remote repository host. Har du inte redan ett GitHub konto så är det dags att skaffa ett.

## Prettier

Vi använder Prettier för automatisk kod formatering. Via pre-commit hooks förhindras all kod som inte följer prettiers formaterings regler från commitas till kodbasen.

Installera Prettier för din editor. Även rekomenderat att slå på (om inte redan på slaget) så att prettier automatiskt fixar allt varje gång filer sparas.

[Prettier för Atom](https://github.com/prettier/prettier-atom)

[Prettier för Visual Studio Code](https://github.com/madskristensen/JavaScriptPrettier)

## ESLint

Vi använder oss av AirBnB's styleguide (via ESLint) för [JavaScript](https://github.com/airbnb/javascript) och [React](https://github.com/airbnb/javascript/tree/master/react). Via pre-commit hooks förhindras all kod som inte följer AirBnB's styleguide från att commitas in i kodbasen. Installera stöd för ESLint i din editor så att du får felmeddelande direkt om något inte stämmer mot deras styleguide. Även rekomenderat att slå på (om inte redan på slaget) så att ESLint automatiskt fixar de fel den kan varje gång filer sparas.

[ESLint för Atom](https://atom.io/packages/linter-eslint)

[ESLint för Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)

## Docker

Vi använder docker för lokal utvecklingsmiljö samt produktion- och staging- miljö. Ska du jobba med backend så behöver du därför docker installerat på din dator. Ska du jobba med frontend så behöver du inte nödvändigvis ha docker installerat, men kan va bra att ha endå så att du kan jobba mot backend lokalt. Men har du problem med att få det att fungera så gör det inte så mycket och du kan jobba direkt mot staging istället. Så lägg inte för mycket tid på det.

[Docker för Mac](https://docs.docker.com/docker-for-mac/)

[Docker för Ubuntu](https://www.docker.com/docker-ubuntu)

[Docker för Windows 10](https://docs.docker.com/docker-for-windows/install/)

[Docker för Windows 7](https://docs.docker.com/toolbox/toolbox_install_windows/)

## NodeJS

NodeJS/NPM används för hela projektet. Installera [NodeJS](https://nodejs.org/en/download/) om du inte redan har det installerat.

## DevTools

React & Redux DevTools är två extensions till Chrome som kan vara väldigt användbara vid felsökning av komponenter och state.

[React DevTools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)

[Redux DevTools](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd)
