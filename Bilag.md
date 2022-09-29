# Installation af Hyper-v via Cmd eller PowerShell
![instalation af hyper-v via cmd rettet](https://user-images.githubusercontent.com/97892095/192280895-cbc2f2fa-063a-47d1-8975-9e2ea4e8851c.png)

Her har vi installeret hyper-v via cmd man kan også gøre det via PowerShell ved brug af kommandoen Enable-windowsoptionalFeature -online -FeatureName Microsoft-hyper-v -All

# Installation af wls via PowerShell
![instaliton af wls via powershell rettet](https://user-images.githubusercontent.com/97892095/192340520-8ffa8599-8fde-4bb6-bce2-061de9511218.png)

Her bruger vi WSL til at installere Ubuntu sub system til Windows via PowerShell ved brug af domsmanden wsl --install -b ubuntu

# Oprettelse af virtuel maskine via hyper-v
![hukomelse på vm rettet](https://user-images.githubusercontent.com/97892095/192340848-a976bd19-491e-4684-934b-1c5f82ce3aa8.png)
![vm hardisk rettet](https://user-images.githubusercontent.com/97892095/192340794-a07ac595-f62b-4337-83ce-4583ae1b91f0.png)
![processor rettet](https://user-images.githubusercontent.com/97892095/192340765-3e4b409d-f417-4233-a14f-49300ac18148.png)


Der blev givet 2048 mb ram til den virtuelle maskine og 20GB hukommelse med 1 processorer

# Installation af Ubuntu styresystem til den virtuelle maskine
![ubunto vm instalation rettet](https://user-images.githubusercontent.com/97892095/192281573-1c2770e0-099e-4c62-986a-7ff52260622e.png)

Tryk på install Ubuntu derefter vælg land og sprog tryk så continue
![ubunto vm instalation2 rettet](https://user-images.githubusercontent.com/97892095/192341270-0fe15334-5486-4a29-b902-4aed1cc4c2e7.png)

Når det er gjort vælg hvilken slask installation og hvor dan det skal gøres derefter tryk på continue
![ubunto vm instalation3 rettet](https://user-images.githubusercontent.com/97892095/192341320-87c57716-bd94-4f4c-8b11-d380a787cb36.png)

Når det er gjort tryk på install now og der kan komme en Warning hvis man vil fortsætte tryk continue
![ubunto vm instalation done rettet](https://user-images.githubusercontent.com/97892095/192341383-9032ec24-48df-4b69-8c91-a37ce992e9dd.png)

Når installationen er færdig kan du tilkomme den virtuelle maskine som en rigtig computer bare med Ubuntu styresystem

# Installation af dotnet6
![dotnet6install](https://user-images.githubusercontent.com/97892095/192431236-331114f6-3515-45b2-a7de-5cfb44057187.png)

Her visse hvordan vi installeret detnet6 

# Forkert filepath
![wrongFilePath](https://user-images.githubusercontent.com/97892095/192431591-da1976b4-c61c-4c3c-897e-b602c211722e.png)

På dette billede visses at koden der laver json filen ikke bliver lavet som kunden påstod

# Linux error message
![linuxErrorMessage1](https://user-images.githubusercontent.com/97892095/192432229-e1135f33-0cb2-4f1b-b1b3-0488e4bb6b2c.png)

På dette billede visse at koden ikke virker på grund af koden ikke er lavet til cross platform og at på et Linux system der ikke kan ragere på input der bliver givet

# Filepath
![path](https://user-images.githubusercontent.com/97892095/192480814-436c80f5-688b-4858-aeb0-9d969e2cfe9a.png)

For at få coden til at lave filen spotiflixData.json bliver man nød til at om kode path kode delen så den ikke gemmer i c drev som Linux ikke har, men gemmer den i Linux userprofile

# Save file
![save success](https://user-images.githubusercontent.com/97892095/192460123-c9ccfa1b-a462-4d8c-9b21-d1e8da4c5401.png)

Når man har ændret path way så kan den genarare en file og gemme den i det valgte sted

# SDK dotnet Installation
![sdk install start](https://user-images.githubusercontent.com/97892095/192457599-df447595-a09b-4927-b0b5-7e749dc8b07f.png)

Her visses hvad man skal installere SDK dotnet 6 på Linux for at få c# til at virke på Linux

# Dotnet build og run
![dotnet build](https://user-images.githubusercontent.com/97892095/192452113-6ede9b7f-2ed2-463d-8f34-0e05d24f2e6e.png)
![dotnet run](https://user-images.githubusercontent.com/97892095/192452120-646bf195-2b21-4e45-9870-4d7e56ce35b2.png)

Her har vi kommandoen på hvordan man builder og køre programmet i linux

# Virtual code installer c#
![install vs code](https://user-images.githubusercontent.com/97892095/192458326-6022e788-cae9-41f0-b9bb-d7d47f5b36a1.png)

For at kunne bruge Visual code skal man installere en c# extension for at programmet virker og at Visual code kan snakke sammen med dotnet

# Terminal
![New Terminal](https://user-images.githubusercontent.com/97892095/192453720-0eb28479-7d35-4e13-ad04-16ebad5a5d3e.png)

For at kunne bruge vs code på en Linux system bliver man ned til at bruge terminal eller run for at teste koden og vise at det virker 

# Installation af Docker 
![docker instalation](https://github.com/galeNight/computertec/blob/main/billeder/DockerDownload.png)

For at download Docker gå ind på docker.com og vælg download Docker desktop

![docker instalation2](https://github.com/galeNight/computertec/blob/main/billeder/DockerConfig.png)

Click på og vent på at filerne bliver ud pakket og installeret

![docker instalation3](https://github.com/galeNight/computertec/blob/main/billeder/DockerDone.png)

Click på Close og nu er Docker installeret

# Publish Docker
![publich to docker](https://user-images.githubusercontent.com/97892095/192728617-f9fd9804-d9d8-4165-9382-4104e5bcee94.png)

Click på build in Visual studio og vælg select publish selection

![publich to docker2](https://user-images.githubusercontent.com/97892095/192728623-acb9ac16-aa81-4f14-b31c-41b63934a247.png)

Vælg Docker container registry

![publich to docker3](https://user-images.githubusercontent.com/97892095/192729026-13499fd0-6691-49e9-8b0f-500a8be85b68.png)

Vælg Docker hub

![public to docker4](https://user-images.githubusercontent.com/97892095/192729048-923b05fd-4d33-4f69-b3c8-59f794cd10d4.png)

Login med Docker name og password

![public to docker5](https://user-images.githubusercontent.com/97892095/192729067-5ffab85b-7ec6-4be0-9d21-acde6e0e01b6.png)

Vænt indtil at den er færdig med at op loade og derefter click publish

# Download Docker image
![dockerhub](https://user-images.githubusercontent.com/97892095/192730858-ed625d39-ce79-4816-898e-173abaceb60b.png)

Her kan man clike på Docker pull og få et link som man sæter in i en cmd eller PowerShell

![dockerhub pull](https://user-images.githubusercontent.com/97892095/192730876-89287ded-8f3b-4ea6-9ba2-eaba68ee0142.png)

Her i PowerShell kan man skrive kommandoen docker pull navn/image for at downloade det til Docker desktop

![docker running](https://user-images.githubusercontent.com/97892095/192732537-ee095eae-02f9-4421-af1a-d273bd7fc006.png)
image running efter download
