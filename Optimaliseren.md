# Optimaliseren: 

Het optimaliseren is belangrijk zodat een website/ app snel inlaad bijvoorbeeld. 
er zijn verschillende manieren van oplitmailzn en minifyen zo kan je bijvoorbeeld 

- Css bestanden kleiner maken en samen voegen. 
- Afbeeldingen verkleinen  
- Javascript verkleinen  


## Css
het verkleinen van de css kan met cssnano en dan post css dit moet je in de cli installeren als volgt 

`npm install cssnano postcss --save-dev` 

Vervolgens: 

`npm install --save-dev postcss-cli`

als dit je is gelukt moet je een apart bestand aan maken in de root van je mappen 
genaamd:  `postcss.config.js` dit bevat andere plugins die je misschien nodig hebt voorbeeld:

`module.exports = {
    plugins: [
        require('cssnano')({
            preset: 'default',
        }),
    ],
};`

na deze stappen kan je je css bestanden  minify door middel van dit 

`npx postcss input.css > output.css`

## Afbeeldingen
voor het verkleinen van afbeeldingen heb je verschillende websites, waar je een foto kan in laden en die wordt verkleind. Wij proberen zoveel mogelijk afbeeldingen te gebruiken die niet absurd groot zijn, om zo de laatsnelheid goed en snel te houden. 

## Javascript 
De javascript wordt geoptimaliseerd met behulp van UglifyJS (zie kopje Uglifyjs). Dit zorgt ervoor dat onnodige spaties worden weggehaald, en onnodige tekens uit de code worden verwijderd. Dit zorgt ervoor dat bestanden sneller kunnen worden gelezen waardoor de site sneller aanvoelt. (hier heeft Marijn veder onderzoek naar gedaan) 

Zie het onderzoek omtrent [UglifyJS](https://github.com/MarijnMolenaar/team-5-repo/wiki/onderzoek-marijn) voor meer informatie hierover.
 