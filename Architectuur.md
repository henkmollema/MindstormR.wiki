## MindStormR project architectuur

- [MindstormR.MonoBrick](https://github.com/henkmollema/MindstormR/tree/master/src/MindstormR.MonoBrick)  
Bevat de source code van de [MonoBrick library](http://www.monobrick.dk/) die wordt gebruikt om verbinding te maken met de robot en deze aan te sturen met commando's.
- [MindstormR.Core](https://github.com/henkmollema/MindstormR/tree/master/src/MindstormR.Core)  
Het Core project bevat een wrapper om de MonoBrick library om de robot op een makkelijke manier aan te sturen via de webserver.
- [MindstormR.Konsole](https://github.com/henkmollema/MindstormR/tree/master/src/MindstormR.Konsole)  
Test console applicatie om de robot mee aan te sturen via het `Core` project.
- _MindstormR.Server_  
Webserver gemaakt met [ASP.NET Web API](http://www.asp.net/web-api) of [NancyFx](http://nancyfx.org/) die als endpoint dient waarmee de robot aangestuurd kan worden via het `Core` project.
- _MindstormR.Client.Web_  
Webapplicatie die de `MindstormR.Server` gebruikt om de robot aan te sturen.