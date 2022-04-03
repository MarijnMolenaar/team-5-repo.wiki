# Error handling
Voor het vak backend moesten wij een topic kiezen om toe te passen in de applicatie en onderzoek naar te doen. Ik heb gekozen voor error handling, dit leek mij namelijk erg nuttig voor in de toekomst en er is veel over te vinden. wel heb ik het een beetje onderschat, ik dacht omdat er veel over te vinden is het niet al te ingewikkeld zal zijn. Nou had ik er nog best wel veel moeite mee en was ik er langer mee bezig dan ik geplant had. 

Er zijn 2 verschillende manieren van error handling. Namelijk de client side en server side. 



## Wat is error handling? 
Het is een manier om bugs/ errors in je code te kunnen zien. Met error handling kan je deze bugs vinden en zo snel mogelijk oplossen. 

## Waarom heb je error handling nodig? 
Je het oplossen van bugs zo makkelijk mogelijk maken. Ook kan het helpen om cleaner code te schrijven. It centralizes all errors and lets you enable alerting and notifications so you know when and how your code breaks.

## Express validator 
Om het niet nog heel veel meer ingewikkelder te maken dan dat het al voor mij is heb ik gebruik gemaakt van een express validator. Dit is een npm package die eerste controleert wat voor data de gebruiker invoert voor het naar de database wordt gestuurd. De gebruiker kan niet alle data in het formulier zetten. Als de gebruiker toch data in het formulier plaatst dat onjuist is komt er een foutmelding in beeld (op de browser). Deze foutmelding/ bericht geeft aan wat voor soort data er dan wel ingevuld moet worden. 

om gebruik te maken van express validator moet je hem eerst isntalen dat doe je zo 


`npm install --save express-validator`

daarna heb ik een javascript bestand gemaakt die user.js heet. in de bestand komt de code van express validator te staan. je krijgt te maken met verschillende functies en methodes om data uiteindelijk te kunnen valideren: 


`check():`  Express validator gaat opzoek naar de data naam die ingevoerd moet worden via het formulier

`isEmpty().withMessage('een foutmelding'):` Als de input veld leeg is bij het submiten dan komt het volgende bericht te staan. 

`-withMessage(): `De foutmelding kun je hierin schrijven en deze kan je naar de client sturen. zodat de gebuiker weet wat er mis is gegaan. 

`isLength( min: 3, max: 20):` Bekijkt of de ingevulde data voldoet aan het aantal karakters.


