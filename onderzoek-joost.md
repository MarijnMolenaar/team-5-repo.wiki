# Registration E-Mails

Als extra Back-End onderzoek heb ik besloten om aan de slag te gaan met het versturen van registratie mailtjes naar de gebruiker die een profiel aanmaakt. Om dit te doen maak je gebruik van een extensie of een API binnen NodeJS, welke je moet installeren en vervolgens moet instellen. Er zijn verschillende soorten extensies en manieren die gebruikt kunnen worden voor het versturen van mailtjes naar de gebruiker. 

De eerste manier waarop mails verstuurd kunnen worden is met een SMTP (Simple Mail Transfer Protocol) Server, waarmee je via een server een mail van de ene mailprovider naar de andere stuurt. Je kan hierbij zelf kiezen welke host je gebruikt, denk bijvoorbeeld aan Gmail, Hotmail of Yahoo. Het voordeel van een SMTP server is dat het erg gemakkelijk te implementeren is, en dat je zelf volledig de controle hebt over de instellingen wat betreft de mails die je zal versturen. Het nadeel is echter dat de veiligheid niet optimaal is, en dat je dus risico loopt dat het te hacken is, daarbij zullen sommige mail providers deze mails ook blokkeren en moet je je instellingen aanpassen om ze te ontvangen. Ook is het sturen van mails via een SMTP server een stuk trager dan via alternatieven, aangezien er veel over-en-weer verkeer tussen servers nodig is. 

Een andere, en iets lastigere manier om mailing te implementeren is via een [Transactional Email API](https://www.courier.com/blog/best-transactional-email-api-service/). Via deze manier worden je mailtjes behandeld door de gebruikte Third Party wie de API ontwikkeld hebben. Deze API's werken erg snel, zijn betrouwbaar, veilig en hebben een erg grote opslag, waarmee je op grote schaal een mailsysteem kan implementeren. Ook hebben ze vaak een brede en duidelijke uitleg wat betreft het implementeren van de API binnen je applicatie. Nadelen van deze API's zijn dat je niet alle controle in eigen hand hebt, aangezien je mails worden behandeld door een derde partij. Ook vragen de makers van de API soms een maandelijkse bijdrage om hun extensie te mogen gebruiken.
Een voorbeeld van zo'n API is [Courier](https://www.courier.com/), al is deze API nog iets uitgebreider, aangezien deze naast mailtjes ook WhatsApp'jes en pushberichten kan verzorgen. Dit noem je dan weer een 'multi-channel notification service'.

Voor mij zal de beste en voor nu gemakkelijkste manier om het te doen binnen NodeJS met [Nodemailer](https://nodemailer.com/about/) zijn, aangezien we maar op kleine schaal werken, dus hier ga ik dan ook mee aan de slag.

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
const transport = {
    host: 'smtp.gmail.com',
    port: 465,
    secure: true,
    auth: {
        user: process.env.GMAIL_EMAIL,
        pass: process.env.GMAIL_PASSW
    }
};

const transporter = nodemailer.createTransport(transport)
transporter.verify((error, success) => {
    if (error) {
        console.error(error);
    } else {
        console.log('Ready to send mail');
    }
})
```
Zoals je ziet werk ik met gmail, aangezien dit mijn favoriete mailprovider is en het goed werkt met nodemailer. Na de SMTP van gmail als host te definiëren kies ik een port uit waarop mijn mailserver gaat draaien. Ook zorg ik ervoor dat mijn mailserver secure is, waarmee deze zal werken met TLS (Transport Layer Security). Hiermee zal de data die verstuurd wordt over de server 'encrypted' worden, waarmee dit moeilijker te hacken valt en dus veiliger is. De variabelen die gebruikt worden bij `user` en `pass` zijn gedefinieerd in mijn `.env` bestand. Deze mogen uiteraard niet online komen, dus dit bestand staan dan ook in mijn `.gitignore`.

Nu moet er natuurlijk ook een invoerveld zijn voor het mailadres van de gebruiker, deze voeg ik toe aan de form van onze 'Make Profile' functie. Vervolgens wordt ten eerste, binnen de post route van deze pagina, opgesteld hoe de mail opgebouwd is en wat erin staat.
```
const mailOptions = {
        from: process.env.GMAIL_EMAIL,
        to: req.body.mail,
        subject: 'Registratie Match-A-Pet',
        text: 'Uw registratie bij Match-A-Pet is voltooid, veel succes met het vinden van uw perfecte match!'
    };
```
Tot slot moet de mail verstuurd worden, ook dit gebeurt in de post route, en wordt ondersteund met wat simpele Error Handling.
```
transporter.sendMail(mailOptions, function (error, info) {
        if (error) {
            res.json({
                status: 'fail',
            })
        } else {
            res.json({
                status: 'success',
            })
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

De Oliveira, D., Bongers, C., & Nnamdi, C. (2021, 6 mei). How To Build an SMTP Mail Server with Express, Node, and Gmail. DailyDev. Geraadpleegd op 10 april 2022, van https://daily.dev/blog/how-to-build-an-smtp-mail-server-with-express-node-and-gmail

How to Send Emails with Node.js [3 Different Ways + Code Tutorials]. (2021). Courier. Geraadpleegd op 10 april 2022, van https://www.courier.com/blog/how-to-send-emails-with-node-js/

StackShare. (2021). What are some alternatives to Nodemailer? - StackShare. Geraadpleegd op 10 april 2022, van https://stackshare.io/nodemailer/alternatives#:%7E:text=Twilio%20SendGrid%2C%20Mailgun%2C%20Amazon%20SES,alternatives%20and%20competitors%20to%20Nodemailer.