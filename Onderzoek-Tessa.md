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

## Wat ik heb geprobeerd

ik heb verschillende dingen geprobeerd maar werkte allemaal niet en heb het dus uitgecomment en in de versie die online staat verwijderd wat ik allemaal heb geprobeerd is het volgende:



Const userValidation wat ik nergens uiteindelijk heb gebruikt 

<img width="691" alt="Schermafbeelding 2022-04-03 om 17 36 37" src="https://user-images.githubusercontent.com/94309218/161444322-9884fa9c-4450-4c6f-a9c2-f678577dcfd9.png">


Hiermee wilde ik een error in beeld krijgen op de browser

<img width="649" alt="Schermafbeelding 2022-04-03 om 17 35 04" src="https://user-images.githubusercontent.com/94309218/161444359-1e3320aa-6be0-44ef-8607-e6409f634728.png">


Het renderen van een fout melding, maar een json bestand werkt niet dus het moet res.render worden 

<img width="570" alt="Schermafbeelding 2022-04-03 om 17 35 16" src="https://user-images.githubusercontent.com/94309218/161444370-dea9c7d8-b3f8-4ae2-a02a-96fe52a17137.png">


Dit stond in user.js waar ik de error message uit moet halen, uiteindelijk had het helemaal geen functie

<img width="813" alt="Schermafbeelding 2022-04-03 om 17 38 26" src="https://user-images.githubusercontent.com/94309218/161444312-e997abac-245e-4440-a245-bfac21410a45.png">

## Wat werkte 

Met wat hulp is het mij uiteindelijk gelukt om werkend te krijgen. met de volgende stukken code 

UserValidation weg gehaald

<img width="599" alt="Schermafbeelding 2022-04-03 om 21 22 46" src="https://user-images.githubusercontent.com/94309218/161444564-017b82b2-5471-405f-be94-db8ac07f7fd6.png">


Daarna is het gelukt om een error op de pagina te renderen 

<img width="903" alt="Schermafbeelding 2022-04-03 om 21 22 58" src="https://user-images.githubusercontent.com/94309218/161444609-0e93ba69-2af9-4cba-a5db-d411ffbf0c7e.png">


En vervolgens moet je de error nog wel in je ijs bestand kunnen aanspreken 

<img width="374" alt="Schermafbeelding 2022-04-03 om 21 23 10" src="https://user-images.githubusercontent.com/94309218/161444647-31004acd-6c81-4489-9e0f-c1de146b20d0.png">

