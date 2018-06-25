# Att få hjälp?

Stöter man på mindre problem eller har frågor så bör det finnas någon på slack som kan besvara dem nästan när som helst eftersom vi är så många.

Om man däremot stöter på ett större problem som kräver felsökning, eller bara rent av vill ha hjälp av en annan utvecklare för att man känner att man inte hinner med. Gör då enligt följande:

1. Pusha upp din feature branch (ex. feature/login) `git push origin feature/login`
2. Skapa ett nytt issue där du beskriver vad du behöver hjälp med och vilken branch det gäller.
3. Sätt label "help wanted"

![helpwanted](https://raw.githubusercontent.com/wiki/lan1dev/meta/imgs/workflow/helpissue.png 'helpwanted')

# Workflow

### Kolla så du står i rätt branch

Börja med att kolla så att du står i rätt branch (develop): `git branch`

Om du inte redan står i develop flytta till den: `git checkout develop`

### Hämta evenutella förändringar

Börja med att kolla så att det inte ligger nya förändringar remote: `git pull`

### Välj ett issue

Leta reda på ett issue som du skulle vilja jobba med. Var noga med att tilldela issuet till dig själv så att inte två personer råkar påbörja samma sak.

![assignissue](https://raw.githubusercontent.com/wiki/lan1dev/meta/imgs/workflow/assignissue.png 'assignissue')

### Feture Branch

Skapa en egen feature branch för det du tänkt arbeta med t.ex. `git checkout -b feature/login`

### Implementering

Arbeta med implementeringen och lägg kontunerligt in förändringar i git.

* Visa vilka filer som förändrats: `git status`
* Visa förändringar i en fil: `git diff enExempelFil.js`
* Lägg till en specifik fil för nästa commit: `git add enExempelFil.js`
* Lägg till alla förändringar i nästa commit: `git add .`
* Tala om vad förändringarna gör: `git commit -m "Add login functionality"`
* Tala om vad förändringarna gör - med summering: `git commit`

Är man intresserad av att lägga till specifika rader ur en fil till en commit så är det enklast att göra med ett GUI verktyg t.ex [GitKraken](https://www.gitkraken.com/)

Försök skriva commit messages som är relevanta till förändringarna så det blir enkelt att hoppa tillbaka i historiken om det skulle behövas.

Om du inte vet vad du ska skriva i dina commit messages, se erlang's [naming convention för commit messages](https://github.com/erlang/otp/wiki/writing-good-commit-messages)

### Tester

När implementationen är klar, skriv då tester och sikta ca. 80% test coverage. Har du fullt upp med att lära dig en massa annat så kan du skippa tester, eller om du helt enkelt inte har tid för dem. Men se då till att lägga upp en issue i samband med din pull request att tester saknas.

![testcoverage](https://raw.githubusercontent.com/wiki/lan1dev/meta/imgs/workflow/testcoverage.png 'testcoverage')

### Stäng issues via commits

Issues kan (om man vill) stängas via commits `git commit -m "Implement Login (close #1)"` där "close #1" talar om för GitHub att issue #1 ska stängas.

![closeissue](https://raw.githubusercontent.com/wiki/lan1dev/meta/imgs/workflow/closeissue.png 'closeissue')

Har man redan gjort sin sista commit och i efterhand insett att man borde ha stängt issue så kan man ändra den senaste commiten man skrev genom: `git commit --amend`

Att stänga issues via commits är att rekommendera, då det gör det enkelt att i efterhand spåra vilka kodförändringar som är relaterade till ett specifikt issue.

### Hämta eventuella förändringar

Hämta ner eventuella förändringar som skett i develop medans du arbetat i din branch.

`git checkout develop`

`git pull origin develop`

### Synka in förändingar & Fixa merge conflicts

Synka in förändringarna i din branch och åtgärda eventuella merge conflicts.

`git checkout feature/login`

`git rebase develop`

### Kör tester

Innan du pushar till GitHub kör då testerna först så att du är säker på att alla går igenom.

![runtests](https://raw.githubusercontent.com/wiki/lan1dev/meta/imgs/workflow/runtests.png 'runtests')

### Pre-commit hook

Innan commit så kör en pre-commit hook automatiskt som kollar förändringar mot prettier och eslint. Är det något som inte stämmer så kommer felmeddelande visas som måste åtgärdas innan man kan utföra en commit.

![precommit](https://raw.githubusercontent.com/wiki/lan1dev/meta/imgs/workflow/precommit.png 'precommit')

### Pusha feature branch

Pusha din feature branch till GitHub: `git push origin feature/login`

### Pull Request

Skapa en pull request

![pullrequest](https://raw.githubusercontent.com/wiki/lan1dev/meta/imgs/workflow/pullreq.png 'pullrequest')

### Code Review

Tilldela code review till en lead developer (Johan, Francis, Beppe. @GitHub = JohanG2012, Beppek, fmenkes) samt en utav de övriga utvecklarna så att alla får vara med på att ge code reviews.

När den är klar så kommer din branch antingen mergas in i develop. Eller så kan man få kommentarer och/eller frågor som kan behöva åtgärdas.

![createpullrequest](https://raw.githubusercontent.com/wiki/lan1dev/meta/imgs/workflow/createpullreq.png 'createpullrequest')

### Pipeline

När koden mergas in i develop så kommer den passera genom en Continues Integration Pipeline som automatiskt kollar alla tester, linters etc. Sedan postas ett "success" eller ett "failure" meddelande i Slack från CI Boten. Så håll ett öga på Slack så att du ser att din build går igenom pipeline som den ska.
