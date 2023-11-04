Na het bouwen van deze homepagina ben ik de toegankelijkheid gaan testen door middel van de Lighthouse test en een aantal handmatige tests.
Ik heb tijdens het bouwen van deze homepagina niet echt nagedacht over toegankelijkheid in de code, dus ik was benieuwd naar de score. 

# Lighthouse Test

Om mee te beginnen heb ik de Lighthouse Test gedaan en de score die hieruit is gekomen is 66. Dit is niet zo goed, dus dit moest snel verbeterd worden. 

> <img width="600" alt="Scherm­afbeelding 2023-11-04 om 20 18 56" src="https://github.com/zainablfz/all-human-accessible-website/assets/144009548/6fbfbaa1-697d-4517-8570-fcc0ffe03b92">

## Errors

### Names and labels
<img width="600" alt="Scherm­afbeelding 2023-11-04 om 20 51 24" src="https://github.com/zainablfz/all-human-accessible-website/assets/144009548/4748acfd-845e-49dd-8f0b-9b94915f401f">

Hierbij gaat het om de hallen logo linksboven op de pagina. Het heeft geen alt attribuut en geen goede naam voor de link. Bovendien is het contrast niet goed want het is niet zo goed te zien.

<img width="400" alt="Scherm­afbeelding 2023-11-04 om 20 26 48" src="https://github.com/zainablfz/all-human-accessible-website/assets/144009548/3b72d276-94d0-466e-bf9a-9014b9089daa">

Achteraf heb ik dit logo weggehaald aangezien de opdrachtgever liever niet wilde dat de hallen logo op de homepagina komt te staan. Dit veranderde al veel in de Lighthouse score, namelijk ging het naar 88 nadat ik het logo had weggehaald.

## Contrast
<img width="600" alt="Scherm­afbeelding 2023-11-04 om 20 52 06" src="https://github.com/zainablfz/all-human-accessible-website/assets/144009548/f19aadf6-6278-4819-ade9-e6a23f1d7471">

Hierbij gaat het om de tekst van de kaartjes onder heading element. Dit had ik lichtgrijs gemaakt om een goede onderscheid te geven van de titel en de tekst. Ik heb dit opgelost door dit een wat donkerdere grijs te geven.

<img width="500" alt="Scherm­afbeelding 2023-11-04 om 20 27 21" src="https://github.com/zainablfz/all-human-accessible-website/assets/144009548/3a02eb91-8e91-4f6c-8225-2c3c6bf202b2">


## Navigation
<img width="600" alt="Scherm­afbeelding 2023-11-04 om 20 53 04" src="https://github.com/zainablfz/all-human-accessible-website/assets/144009548/2c2c1fb4-5e7e-458a-a212-147af5511dc7">

Dit betreft de navigatie met de heading elementen. Bij de kaarten die ik hierboven heb laten zien is de h3 element niet goed. Dit heb ik opgelost door dit een h2 element te geven

***

Na het oplossen van de errors die zijn verschenen heb ik de test opnieuw gedaan en heb ik nu een Lighthouse score van 100. 

<img width="1000" alt="Scherm­afbeelding 2023-11-04 om 21 12 55" src="https://github.com/zainablfz/all-human-accessible-website/assets/144009548/8bf7aa75-c163-46f2-80f7-77da7be8f202">


# Handmatige tests

## Keyboard navigation test
Met de tab knop is het best goed te navigeren. Er komt een rode omlijning om de buttons heen en zo kan je goed zien waar je bent, enkel bij de kaartjes 'wat is er te doen' gebeurt dit niet.

<img width="150" alt="Scherm­afbeelding 2023-11-04 om 21 25 32" src="https://github.com/zainablfz/all-human-accessible-website/assets/144009548/4e28a242-a968-4941-a155-db19205943a7">

## Screenreader 

Met de screenreader is dit net zoals hierboven best goed te doen, alleen slaat hij de tweede sectie over. 

## Interactive elements

In de ``<nav>``, de ``<header>`` en bij de kaartjes heb ik gebruik gemaakt van interactive elements. Ze krijgen alle drie bij een hover state een effect. Bij de list in de nav krijgen ze een groene underline, de button wordt de background groen en bij de kaartjes krijgt het een box shadow om te laten zien dat je erop kan klikken. 

> <img width="200" alt="Scherm­afbeelding 2023-11-04 om 21 32 56" src="https://github.com/zainablfz/all-human-accessible-website/assets/144009548/4569bcaa-b027-4cbc-bf97-f91079d47d2f">

> <img width="200" alt="Scherm­afbeelding 2023-11-04 om 21 33 32" src="https://github.com/zainablfz/all-human-accessible-website/assets/144009548/77e4909c-2dd8-44a6-be5e-b63fd182c0de">

> <img width="200" alt="Scherm­afbeelding 2023-11-04 om 21 33 52" src="https://github.com/zainablfz/all-human-accessible-website/assets/144009548/462fb329-2b54-4207-8616-fdd4412e2ebb">

