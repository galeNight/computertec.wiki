# installation af Hyper-v via Cmd eller PowerShell
![instalation af hyper-v via cmd rettet](https://user-images.githubusercontent.com/97892095/192280895-cbc2f2fa-063a-47d1-8975-9e2ea4e8851c.png)

Her har vi installeret hyper-v via cmd man kan også gøre det via PowerShell ved brug af kommandoen Enable-windowsoptionalFeature -online -FeatureName Microsoft-hyper-v -All

# installation af wls via PowerShell
![instaliton af wls via powershell rettet](https://user-images.githubusercontent.com/97892095/192340520-8ffa8599-8fde-4bb6-bce2-061de9511218.png)

Her blev brugte vi wsl ti installere Ubuntu sub system til Windows via PowerShell ved brug af domsmanden wsl --install -b ubuntu

# oprettelse af virtuel maskine via hyper-v
![hukomelse på vm rettet](https://user-images.githubusercontent.com/97892095/192340848-a976bd19-491e-4684-934b-1c5f82ce3aa8.png)
![vm hardisk rettet](https://user-images.githubusercontent.com/97892095/192340794-a07ac595-f62b-4337-83ce-4583ae1b91f0.png)
![processor rettet](https://user-images.githubusercontent.com/97892095/192340765-3e4b409d-f417-4233-a14f-49300ac18148.png)


Der blev givet 2048 mb ram til den virtuelle maskine og 20GB hukommelse med 1 processorer

# installation af Ubuntu styresystem til den virtuelle maskine
![ubunto vm instalation rettet](https://user-images.githubusercontent.com/97892095/192281573-1c2770e0-099e-4c62-986a-7ff52260622e.png)

tryk på install Ubuntu derefter vælg land og sprog tryk så continue
![ubunto vm instalation2 rettet](https://user-images.githubusercontent.com/97892095/192341270-0fe15334-5486-4a29-b902-4aed1cc4c2e7.png)

Når det er gjort vælg hvilken slask installation og hvor dan det skal gøres derefter tryk på continue
![ubunto vm instalation3 rettet](https://user-images.githubusercontent.com/97892095/192341320-87c57716-bd94-4f4c-8b11-d380a787cb36.png)

når det er gjort tryk på install now og der kan komme en Warning hvis man vil fortsætte tryk continue
![ubunto vm instalation done rettet](https://user-images.githubusercontent.com/97892095/192341383-9032ec24-48df-4b69-8c91-a37ce992e9dd.png)

når installationen er færdig kan du tilkomme den virtuelle maskine som en rigtig computer bare med Ubuntu styresystem

