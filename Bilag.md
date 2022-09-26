# installation af Hyper-v via Cmd eller PowerShell
![instalation af hyper-v via cmd rettet](https://user-images.githubusercontent.com/97892095/192280895-cbc2f2fa-063a-47d1-8975-9e2ea4e8851c.png)

Her har vi installeret hyper-v via cmd man kan også gøre det via PowerShell ved brug af kommandoen Enable-windowsoptionalFeature -online -FeatureName Microsoft-hyper-v -All

# installation af wls via PowerShell
![installation af wls via powershell](https://user-images.githubusercontent.com/97892095/192259769-dba08be4-67bf-4b25-b0b1-da4dd0243b27.png)

Her blev brugte vi wsl ti installere Ubuntu sub system til Windows via PowerShell ved brug af domsmanden wsl --install -b ubuntu

# oprettelse af virtuel maskine via hyper-v
![hukommelse på vm](https://user-images.githubusercontent.com/97892095/192260984-b5bd06a9-668e-4ef9-a991-21412413259d.png)
![vm hardisk](https://user-images.githubusercontent.com/97892095/192261543-f778ec4b-13b3-4983-a817-701daaf5a3b2.png)
![prosseser](https://user-images.githubusercontent.com/97892095/192261585-5c512617-27d6-42e6-9871-e97fd70cb084.png)

Der blev givet 2048 mb ram til den virtuelle maskine og 20GB hukommelse med 1 processorer

# installation af Ubuntu styresystem til den virtuelle maskine
![ubunto vm instalation rettet](https://user-images.githubusercontent.com/97892095/192281573-1c2770e0-099e-4c62-986a-7ff52260622e.png)

tryk på install Ubuntu derefter vælg land og sprog tryk så continue
![ubunto vm instalation2](https://user-images.githubusercontent.com/97892095/192261992-3a88500f-a8fb-494d-b6a8-50c5c6445c5d.png)

Når det er gjort vælg hvilken slask installation og hvor dan det skal gøres derefter tryk på continue
![ubunto vm instalation3](https://user-images.githubusercontent.com/97892095/192262006-04a08160-a203-4b3b-9e80-519055639da1.png)

når det er gjort tryk på install now og der kan komme en Warning hvis man vil fortsætte tryk continue
![Ubuntu vm installation done](https://user-images.githubusercontent.com/97892095/192262068-408e55a5-e7a3-4dbb-90b8-2fc32fde5f28.png)

når installationen er færdig kan du tilkomme den virtuelle maskine som en rigtig computer bare med Ubuntu styresystem

