Dokumentere i jeres dagbog/rapport med tekst/screenshots, installation processen af hypervisor, samt oprettelse af en VM med Linux OS.
1. Beskriv med tekst/screenshots hvad i har valgt at sætte af hardware ressourcer (diskplads, hukommelse, processor når i opretter en VM). 
2. Beskriv ogå med tekst i jeres dagbog/rapport, hvilket type hypervisor i har valgt/brugt (type 1 eller. type 2). 
3. Beskriv også med tekst i jeres dagbog/rapport, hvilket hypervisor i ville have valgt hvis i havde en Linux maskine og skal teste jeres app i Windows.


## nr 1
Dag 1 gik ud på at aktivere hyper-v og installere Ubuntu på en virtuel maskine samt installation af Ubuntu styresystem og dotnet 6 installering imens der blev taget af screenshot til forklaring og derefter validering af kundens problem

## nr 2
Vi har valgt at bruge hypervisor type 1 som hedder hyper-v og re indbygget i windows system og skal aktiveres med en command i (cmden) command propen eller powershell

## nr 3
Vis vi havede et linux styresystem så vil vi bruge hyperviser type 2 fordi det ikke er indbygget in i selve styresystemet og på grund af det bliver man ned til at instalere et program for at bruge det og det er kun windows 10 og op efter at der er inbygget en hypervisor så fra tidliger versioner af window bliver man nød til at bruge type 2






## Afprøv om kundens påstand er sand via hypervisor - (Jonas med oracle)
Vi har også benyttet hypervisor type 2, hvilket er typen der ikke er hardcoded ind i computeren. Dette kan bruges af alle versioner af windows, og vi har valgt at gøre det via VMM'en oracle da dette kan benyttes af selv windows home edition brugere. Neden under ses en billed gennemgang af installationen:

### Installation af oracle
Først tilgås oracles hjemmeside, hvor der vælges hvilket version der skal downloades.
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


