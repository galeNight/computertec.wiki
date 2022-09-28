# Installation af Hyper-v via Cmd eller PowerShell
![instalation af hyper-v via cmd rettet](https://user-images.githubusercontent.com/97892095/192280895-cbc2f2fa-063a-47d1-8975-9e2ea4e8851c.png)

Her har vi installeret hyper-v via cmd man kan også gøre det via PowerShell ved brug af kommandoen Enable-windowsoptionalFeature -online -FeatureName Microsoft-hyper-v -All

# Installation af wls via PowerShell
![instaliton af wls via powershell rettet](https://user-images.githubusercontent.com/97892095/192340520-8ffa8599-8fde-4bb6-bce2-061de9511218.png)

Her blev brugte vi wsl ti installere Ubuntu sub system til Windows via PowerShell ved brug af domsmanden wsl --install -b ubuntu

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

# Instalation af dotnet6
![dotnet6install](https://user-images.githubusercontent.com/97892095/192431236-331114f6-3515-45b2-a7de-5cfb44057187.png)

her visse hvordan vi installeret detnet6 

# forkert filepath
![wrongFilePath](https://user-images.githubusercontent.com/97892095/192431591-da1976b4-c61c-4c3c-897e-b602c211722e.png)

På dette billede visses at koden der laver json filen ikke bliver lavet som kunden påstod

# Linux error message
![linuxErrorMessage1](https://user-images.githubusercontent.com/97892095/192432229-e1135f33-0cb2-4f1b-b1b3-0488e4bb6b2c.png)

på dette billede visse at koden ikke virker på grund af koden ikke er lavet til cross platform og at på et Linux system der ikke kan ragere på input der bliver givet

# Filepath
![path](https://user-images.githubusercontent.com/97892095/192480814-436c80f5-688b-4858-aeb0-9d969e2cfe9a.png)

for at få coden til at lave filen spotiflixData.json bliver man ned til at om kode path koden så den ikke gemmer i c drev som linux ikke har nu gæmmer den i linux userprofile

# save file
![save success](https://user-images.githubusercontent.com/97892095/192460123-c9ccfa1b-a462-4d8c-9b21-d1e8da4c5401.png)

når man har ændret path wayen så kan den genarare en file og gemme den i det valgte sted

# SDK dotnet install 
![sdk install start](https://user-images.githubusercontent.com/97892095/192457599-df447595-a09b-4927-b0b5-7e749dc8b07f.png)

her vissen hvad man skal instalere SDK dotnet 6 på lunix for at få c# til at virke på linux

# Dotnet build og run
![dotnet build](https://user-images.githubusercontent.com/97892095/192452113-6ede9b7f-2ed2-463d-8f34-0e05d24f2e6e.png)
![dotnet run](https://user-images.githubusercontent.com/97892095/192452120-646bf195-2b21-4e45-9870-4d7e56ce35b2.png)

Her har vi commanden på hvordan man builder og køre programmet i llinux

# virsual code install c#
![install vs code](https://user-images.githubusercontent.com/97892095/192458326-6022e788-cae9-41f0-b9bb-d7d47f5b36a1.png)

for at kunne bruge virsual code skal man instalere en c# extantion for at programmet virker og at virsual code kan snakke sammen med dotnet

# Terminal
![New Terminal](https://user-images.githubusercontent.com/97892095/192453720-0eb28479-7d35-4e13-ad04-16ebad5a5d3e.png)

for at kunne bruge vs code på en linux system bliver man ned til at bruge terminal eller run for at teste koden og vise at det virker 

# instalation af docker 
![docker instalation](https://user-images.githubusercontent.com/97892095/192714362-38790dff-6dab-4b7b-b843-c92e93cce6f1.png)
for at download docker gå ind på docker.com og vælg download docker desktop

![docker instalation2](https://user-images.githubusercontent.com/97892095/192714365-eee00f51-7a0d-4c31-9e63-ac72e071fb19.png)
clik på og vent på at filerne bliver udpakket og instaleret

![docker instalation3](https://user-images.githubusercontent.com/97892095/192714375-531478b7-a9c0-41b7-94f2-c434a4acd669.png)

clik på close og nu er doker instaleret