# Dokumenter i jeres dagbog/rapport med tekst/screenshots, installation processen af hypervisor, samt oprettelse af en VM med Linux OS.


## 1. Beskriv med tekst/screenshots hvad i har valgt at sætte af hardware ressourcer (diskplads, hukommelse, processor når i opretter en VM).
Vi har valgt at give den virtuelle maskine 20GB diskplads da det var hvad blev anbefalet. I hukommelse ville vi gerne have givet den de 4GB anbefalede RAM, men grundet den fysiske maskines begrænsede resurser valgte vi kun at give den 2GB ram, og af samme årsag har vi valgt kun at give maskinen en processor kerne

[Billag til spørgsmål 1](https://github.com/galeNight/computertec/wiki/Bilag#oprettelse-af-virtuel-maskine-via-hyper-v)

## 2. Beskriv ogå med tekst i jeres dagbog/rapport, hvilket type hypervisor i har valgt/brugt (type 1 eller. type 2).
Vi har valgt at bruge Hypervisor type 1, "Hyper-V". Hyper-V er en indbygget virtualiserings funktion i Windows. Hyper-V kan aktiveres i en Command prompt, eller Powershell.

## 3. Beskriv også med tekst i jeres dagbog/rapport, hvilket hypervisor i ville have valgt hvis i havde en Linux maskine og skal teste jeres app i Windows.
I modsætning til Windows, så har Linux styresystemer ikke en indbygget virtualiserings funktion som Hyper-V. I tilfældet af et Linux styresystem ville man være nød til at downloade ekstern software, den her software ville kvalificere som type 2 Hypervisor






## Afprøv om kundens påstand er sand via hypervisor - (Oracle)
Vi har også benyttet os af Hypervisor type 2, som er typen der ikke er indbygget i alle styresystemer. Type 2 Hypervisor kan bruges af alle versioner af Windows siden det er ekstern software. Vi har valgt at gøre det via VMM'en Oracle da dette kan benyttes af selv Windows home edition brugere. Neden under ses en gennemgang af installationen:

### Installation af oracle
Først tilgås Oracles hjemmeside, hvor der vælges hvilken version der skal downloades.
![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/Oracle%20Install.PNG)

Efter downloaden er fuldendt, køres wizarden. Wizarden køres med de ønskede indstillinger, vi har valgt at gå med de helt prædefinerede indstillinger til vores install.
![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/Oracle%20Wiz.PNG)

Når installationen er færdig og programmet åbnes, vil det ligne dette billede:
![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/Oracle%20manager.PNG)

### Opsætning af virtuelle maskiner

For at lave en ny virtuel maskine, skal man klikke på knappen "new". Her vil der være en guidet opsætning som man kan følge, man kan evt. vælge at bruge expert mode, hvor man får alle de forskellige indstillinger med det samme.

(guided mode)

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/Oracle%20Ops%C3%A6tning/Create%20VM.PNG) 

(expert mode)

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/Oracle%20Ops%C3%A6tning/Expert%20mode.PNG)

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/Oracle%20Ops%C3%A6tning/expert%20v2.PNG)

(Færdig installation)

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/Oracle%20Ops%C3%A6tning/install%20done.PNG)

Her kan man desuden se, at der er oprettet 2 virtuelle maskiner. Det er vigtigt at vælge den rigtige når man enten vil starte den virtuelle maskine, eller ændre indstillinger på den virtuelle maskine.

Hvis man gerne vile have at ens virtuelle maskine arbejder hurtigere, kan man ændre på antallet af cpu-kerner den har til rådighed. For at gøre dette skal man tilgå settings på den virtuelle masken og derefter gå til "system" og derefter "processor". Her er der en slider hvor man kan forøger eller formindske antallet af processors. Dette kan ikke gøres mens den virtuelle maskine er i brug.

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/Core%20_%20Cap%20_%20No%20_%20Virtualization%20_%20BIOS.PNG)

På billedet her kan jeg ikke ændre på slideren, men det er ikke fordi min vm kører. Det er fordi jeg ikke har slået virtualization til i mit bios. For at tilgå bios kan jeg benytte mig af "advanced startup" og tilgå bios her ved at restarte min host computer. Når man kommer til sit bios vil det se anderledes ud alt afhængigt af ens computer, men for mig skulle jeg tilgå advanced settings --> cpu og finde virtualization.

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/Change%20BIOS%20_%20Virtualization.jpg)

Herefter kunne antallet af processors ændres.

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/vtx%20not%20enabled.PNG)

Denne fejlkode opstod desuden før jeg havde slået virtualization til, hvilket betyder at virtualization skal være slået til før man kan benytte sig af vm'en. Desuden er diverse windows features også slået til hvilket ses her:

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/Windows%20Features.PNG)

Nu kan jeg ændre på antallet af aktive cores, som ses her:

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/Oracle%20Ops%C3%A6tning/Cores%20enabled.png)

Den sidste vigtige ting at gøre, inden man starter sin vm, er at koble sin iso fil til ens vm. Dette gøres i settings --> Storage

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/Valgt%20Iso.PNG)

### Installation af Linux / Ubuntu
Når man åbner sin nye VM med ubuntu på, vil den først gå i gang med at installere OS'et til vm'en. Her får man nogle forskellige muligheder for hvordan det skal installeres. Her har vi valgt Try Install Ubuntu.

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/Ubuntu%20Install.PNG)

efter installationen er startet, vil det næste skridt være enten kun at prøve ubuntu, eller helt at installere ubuntu. Her vil vi genre lave en clean install af ubuntu og derfor vælger vi at installere det. Her kan man desuden også vælge hvilket sprog man vil have sit OS til at være I. Vi foretrækker engelsk, fordi det er lettere at troubleshoote I.

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/Type%20of%20install%20-%20ubuntu.PNG)

Derefter skal man vælge tastatur layout, her vælger vi dansk tastatur med et windows layout.

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/keyboard%20install.PNG)

Derefter kan man vælge om man vil installere nogle softwares der er klar til brug efter installationen og om man vil downloade updates imens man installere.

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/Updates%20and%20software%20-%20ubuntu%20install.PNG)

Efter dette kommer man til et valg mellem en clean install, der overskriver ens drev hvis der er noget på det i forvejen, eller om man vil lave en partition hvor man installere ubuntu. Da vi installere en vm på et tomt virtual drev, vil vi gerne oversrkive drevet. Der popper desuden en prompt op som man skal sige ja til når man går videre.

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/install%20type.PNG)

Så skal man vælge hvor man befinder sig i verden. Dette gøres for at finde ens tids-zone så klokken vises korrekt.

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/chose%20timezone.PNG)

Derefter skal man oprette en bruger.

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/Create%20user.PNG)

Nu går installationen rigtigt i gang, dette kan tage lidt tid. Når installationen er færdig skal man desuden genstarte sin VM.

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/install%20started.PNG)
![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/install%20complete.PNG)

Når man har genstartet vm'en vil man blive bedt om, at connecte sine online accounts, installere og sætte op livePatch, om man vil sende system info(diagnostics) og om man vil slå location services til. Dette kan alt skippes og man kan selv bestemme om det er noget man vil.

Nu vil man komme til et vindue hvor ubuntu har nogle forskellige softwares den anbefaler. Her er vs code i blandt, så det kan man trykke på og derefter trykke done oppe i højre hjørne.

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/ready%20to%20go!.PNG)

Derefter vil ubuntus "software" app åbnes med vs code klar til at blive installeret. Her trykke man blot install og så går installationen i gang.

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/install%20vs%20code.PNG)

### VS Code Opsætning
Når man åbner VS Code, er der en guidet opsætning der er god at følge, her kan man teste nogle af de forskellige funktioner og installere de vigtigste hjælpe software bla. git. For at installere git skrives kommandoen "sudo apt install git-all" i linux terminalen. Dette er ikke et krav, men man gør det nemmere for en selv at hente kode ned, ved at installere git.

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/git%20installing.PNG)

Derudover skal man bruge en C# extensions i VS Code for at kunne køre C# programmer. Her går man blot til extension tabben og søger på C# og installere den her.

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/c%23%20extension%20install.PNG)

Når det er installeret og man har hentet sin C# kode, vil man opdage at VS Code prompter en til at installere dotnet SDK. Dette skal bruges for at kunne køre koden i debug. 

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/get%20sdk.PNG)

her vil man komme ind på microsofts hjemmeside hvor man kan downloade .net sdk, her skal man vælge install for linux.

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/sdk%20install%20start.PNG)

Derefter bliver en ny side åbnet, her skal man trykke på linket hvor der står ubuntu

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/Install%20ubuntu%20package.PNG)

Så kommer man videre til endnu en ny side, her skal man vælge jammy 22.04LTS, endnu en side vil åbnes:

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/chose%20amd64.PNG)

Her skal man vælge amd64. Derefter åbnes endu en ny side.

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/click%20link.PNG)

Endelig vil en download starte. Når den er færdig åbner man den og vælger at køre den i "software".

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/software%20installer.PNG)

Nu skal man installere den ligesom man installerede VS Code.

### Testning af Spotiflix Program

Når man er tilbage i sin kode, skal man åbne en terminal i vs code, skrive dotenet build, vente på at den bygget koden, og til sidst skrive dotnet run hvorefter koden vil køres i terminalen.

Her skal man være opmærksom på at man er i den rigtige mappe når man skrive dotnet build og dotnet run. Man kan skifte mappe med "cd" kommandoen og få en liste over de elementer der er i den mappe man er i med kommandoen "ls".

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/dotnet%20build.PNG)
![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/dotnet%20run.PNG)

Nu kan man teste programmet. hvilket vi har gjort her:

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/1%20loop.PNG)

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/file%20saved.PNG)

Her ses det at min jason fil er blevet gemt i c drevet. Men når man kigger i drevet findes den ikke.

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/no%20c%201.PNG)
![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/no%20c%202.PNG)
![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/no%20c%203.PNG)

Istedet for at hardcode fil pathen til c drevet kan man lave path'en relativ. Dette kan gøres på forskellige måder og her er et eksempel på hvordan det kunne gøres:

![](https://github.com/galeNight/computertec/blob/main/billeder/FilePath.png)

Her findes application data folderen. på linux hedder den .config og på windows hedder den appdata. I begge tilfælde er de normalt gemt for brugeren, man kan dog slå en funktion til, så man kan se gemte filer.

hvis man køre programmet igen og gemmer, vil filen oprettes:

![](https://github.com/galeNight/computertec/blob/main/billeder/Billeder%20-%20oracle%20install/save%20success.PNG)

man burde dog her oprette en mappe så man ved hvilket program filen tilhøre.