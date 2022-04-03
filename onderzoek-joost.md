# Registration E-Mails

Als extra Back-End onderzoek heb ik besloten om aan de slag te gaan met het versturen van registratie mailtjes naar de gebruiker die een profiel aanmaakt.
De beste manier om dit te doen binnen NodeJS is met [Nodemailer](https://nodemailer.com/about/), dus hier ga ik dan ook mee aan de slag.

## Nodemailer inplementeren
De eerste stap is het installeren van het nodemailer pakket binnen je applicatie:
```
npm install nodemailer
```
Vervolgens maak je bovenin je app.js bestand een variabele aan waarin je nodemailer 'required':
```
const nodemailer = require('nodemailer');
```
Nu kan de setup van nodemailer in de code toegevoegd worden, ik heb hiervoor het volgende gedaan:
```
const transporter = nodemailer.createTransport({
  service: 'gmail',
  auth: {
    user: process.env.GMAIL_EMAIL,
    pass: process.env.GMAIL_PASSW
  }
});
```
Zoals je ziet werk ik met gmail, aangezien dit mijn favoriete mailprovider is en het goed werkt met nodemailer. De variabelen die gebruikt worden bij `user` en `pass` zijn gedefinieerd in mijn `.env` bestand. Deze mogen uiteraard niet online komen, dus dit bestand staan dan ook in mijn `.gitignore`.

Nu moet er natuurlijk ook een invoerveld zijn voor het mailadres van de gebruiker, deze voeg ik toe aan de form van onze 'Make Profile' functie. Vervolgens wordt ten eerste, binnen de post route van deze pagina, opgesteld hoe de mail opgebouwd is en wat erin staat.
```
const mailOptions = {
        from: 'match-a-pet@gmail.com',
        to: req.body.mail,
        subject: 'Registratie Match-A-Pet',
        text: 'Uw registratie bij Match-A-Pet is voltooid, veel succes met het vinden van uw perfecte match!'
    };
```
Tot slot moet de mail verstuurd worden, ook dit gebeurt in de post route, en wordt ondersteund met wat simpele Error Handling.
```
transporter.sendMail(mailOptions, function(error, info){
        if (error) {
            console.log(error);
        } else {
            console.log('Email sent: ' + info.response);
        }
    });
```
En dat is het! Nodemailer is nu officieel geimplementeerd binnen de applicatie. Eén probleempje is dat deze mails volgens Gmail afkomstig zijn van een zogenaamde Third Party, dus dat het volgens Gmail niet veilig is om deze mails te ontvangen. Om ze te ontvangen moet je deze instelling aanpassen in je Google account, en dan kan je de mailtjes binnen krijgen. 

Het betreffende mailtje wat de gebruiker nu krijgt ziet er als volgt uit:
![image](https://user-images.githubusercontent.com/82580473/161451286-4d97626f-f7cb-4a15-b03e-349b53aa6af4.png)


## Gebruikte Bronnen
F. (2022, 6 januari). How To Use Nodemailer With Gmail to Send e-mails? - Geek Culture. Medium. Geraadpleegd op 29 maart 2022, van https://medium.com/geekculture/how-to-use-nodemailer-with-gmail-to-send-e-mails-7198e707025dMalek

P. (2021, 5 mei). Nodemailer Gmail Tutorial | Mailtrap Blog. Mailtrap. Geraadpleegd op 29 maart 2022, van https://mailtrap.io/blog/nodemailer-gmail/Reinman

A. (2020). Nodemailer :: Nodemailer. Nodemailer. Geraadpleegd op 29 maart 2022, van https://nodemailer.com/about/