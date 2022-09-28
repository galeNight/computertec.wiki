# I skal påvise til chefen, at i kan udvikle i både Linux og Windows OS fra jeres Windows PC. 
https://github.com/galeNight/computertec/wiki/_new
> * Visual Studio Code er et godt eksempel på en Linux kompatibel software. Installer, starte og køre VS Code i Linux miljøet. (I kan se at den køre i Linux miljøet når i vælger ”Open folder” og den så viser folderne fra Linux filsystemet og ikke fra Windows filsystem)..

# 1. Dokumentere i jeres dagbog/rapport med tekst/screenshots, installation processen for WSL med oprettelse af en Linux Ubuntu Terminal Virtuel Maskine på jeres Windows PC. 
I løbet af dag 2 har vi downloadet og configuret WLS i tandem med Visual studio code. Vi har også gjort vores kode kompatibel med linux miljøer og systemer. Hele proccesen er dokumenteret.

# 2. Efter installation: Vis med screenshots (og lidt beskrivende tekst) at i kan se og tilgå Linux filsystem fra Windows Stifinder. 
Her kan man se at vi kan tilgå vores linux filsystem med windows explorer ved at køre det fra vores linux terminal
![ShowExplorerInLinux](https://github.com/galeNight/computertec/blob/main/billeder/ShowExplorerInLinux.png)

for at finde linux filerne skal man bruge explorer.exe . fra en linux terminal(wls)eller ubuntu on winwows
# 3. Vis med screen shot at i nu kan køre jeres konsol app i Linux miljø fra Visual Studio IDE (eller VS Code). 
![dotnet build](https://user-images.githubusercontent.com/97892095/192518807-357e4b22-fcb9-483c-b885-7c1823405401.png)
![dotnet run](https://user-images.githubusercontent.com/97892095/192518818-dc080858-f47a-49e1-8c2d-c5aee2f2cc0a.png)

her bruger vi commandet dotnet build og dotnet run for at køre det i virsual code forat gøre vores program

# 4. Vis med screenshot hvordan i kan starte/køre en Linux kompatibel software i Linux miljøet på jeres Windows PC.
![lunux i windowspng](https://user-images.githubusercontent.com/97892095/192519791-f4129e84-793f-4b4e-9305-aaf6f09fd2c6.png)

det er mulig at køre linux progammer på windows da det er cross platform men kun fra window 10 op op efter




## Installation af WSL på Windows 10 Home edition
### Installation af ubuntu terminal til windows

For at installere WSL på windows 10 home edition, skal man først ind og slå windows subsystem for linux til. Dette gøres i "Turn windows features on or off". Her finder man "windows subsystem for linux" og slår den til i en checkbox. Når man har gjort dette skal ens pc genstarte.

Når computeren er genstartet skal man instalelre det linux subsystem man gerne vil køre, vi har valgt at installere ubuntu. En nem måde at gøre dette på, er at åbne microsoft store og søge på ubuntu, her kan man vælge en specifik version hvis det ønskes, og installere den.

Nu kan man åbne en ubuntu terminal ved at åbne ubuntu appen man har installeret.

Man kan desuden installere WSL på en nem måde i command prompt eller bash. Her skal man blot indtaste kommandoen "wsl --install".

### WSL på VS Code

Hvis man har installeret wsl og vs code, skal man installere en extension som findes [her](https://aka.ms/vscode-remote/download/extension)

Nu kan man åbne wsl på 2 forskellige måder:

I cmd/bash kan man skrive kommandoen "wsl" for at åbne wsl, nu kan man navigere til det repo man gerne vil åbne med vs code. Når man har fundet sit repo, skal man skrive "code ." hvorefter vs code vil åbne. VS CODE vil installere nogle forskellige ting for at kunne virke. For opsætning af vs code i linux se dag 1.

når man vil benytte sig af wsl kan man enten bruge ovenstående metode, men der burde meget gerne være dukket et grønt symbol op på windows VS code hvor der står wsl. Dette kan man klikke på og vælge new window for at åbne wsl med et standard distro(ubuntu i vores tilfælde).

Hvis man støder på dette problem under installationen:

[2019-11-09 01:04:18.721] Starting server: /home/mellowd/.vscode-server/bin/86405ea23e3937316009fc27c9361deee66ffbf5/server.sh --port=0 --fileWatcherPolling=0
[2019-11-09 01:04:18.721] /bin/gzip: 10: Syntax error: "(" unexpected
[2019-11-09 01:04:18.721] tar: Child returned status 2
[2019-11-09 01:04:18.721] tar: Error is not recoverable: exiting now
[2019-11-09 01:04:18.721] /bin/gzip: 10: Syntax error: "(" unexpected
[2019-11-09 01:04:18.721] tar: Child returned status 2
[2019-11-09 01:04:18.721] tar: Error is not recoverable: exiting now
[2019-11-09 01:04:18.721] ERROR: Unpacking failed: Files expected: 0, is 1
[2019-11-09 01:04:18.721] /mnt/c/Users/mellowd/.vscode/extensions/ms-vscode-remote.remote-wsl-0.40.2/scripts/wslServer.sh: 60: /home/mellowd/.vscode-server/bin/86405ea23e3937316009fc27c9361deee66ffbf5/server.sh: not found
[2019-11-09 01:04:18.721] VS Code Server for WSL closed unexpectedly.

kan man køre denne kommando "echo -en '\x10' | sudo dd of=/usr/bin/gzip count=1 bs=1 conv=notrunc seek=$((0x189))" for at få det til at virke.

Derefter kan man køre kommandoerne 

"wget https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb 
rm packages-microsoft-prod.deb"

og

"sudo apt-get update && \ sudo apt-get install -y dotnet-sdk-6.0"

I vs code terminalen for at installere sdk og åbne de nødvendige porte.
