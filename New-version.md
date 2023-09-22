## Profile Card
- [Version 1.0](https://your-tribe-for-life-profile-card-my-app-mv57.vercel.app/)
- [Version 2.0](https://profile-card-bay-iota.vercel.app/)

<img width="300" alt="Schermafbeelding 2023-09-22 om 11 33 37" src="https://github.com/EmonaSantiago/your-tribe-for-life-profile-card/assets/90447045/da9d5e76-9732-41fc-a1f2-916c7c1a539d">
<img width="300" alt="Schermafbeelding 2023-09-22 om 11 34 48" src="https://github.com/EmonaSantiago/your-tribe-for-life-profile-card/assets/90447045/50ae5925-7438-4bb4-aae3-5bc71dcb5015">

## Navigeer door deze pagina heen. 
* 👀 [Analyse](https://github.com/EmonaSantiago/your-tribe-for-life-profile-card/wiki/New-version#analyse-fase)
* 📐 [Ontwerp](https://github.com/EmonaSantiago/your-tribe-for-life-profile-card/wiki/New-version#ontwerp-fase)
* 🔨 [Bouwen](https://github.com/EmonaSantiago/your-tribe-for-life-profile-card/wiki/New-version#bouwen)
* 🔌 [Testen](https://github.com/EmonaSantiago/your-tribe-for-life-profile-card/wiki/New-version#testen)

## Analyse-Fase
- Week 1 :
Dit project ben ik begonnen door eerst de instructies door te nemen. Zo heb ik een inzicht van de benodigde punten. Dit houd k allemaal bij in mijn notion app. Verder heb ik slice machine bestudeert door Tutorials als documentaties en filmpjes te bekijken. 
    
Bronnen tutorials:
— https://www.youtube.com/watch?v=IIsvqQ_LLwM 

— https://prismic.io/docs/svelte-install

- Start Profile-Card
    
###  Het Data Model
    
    UID : Uid
    
    Title: Naam
    
    Link: link
    
    Rich-Text: Bio
    
    Image: Image
    
Na het uitoefenen van Prismic en Slicemachine is het mij wel duidelijk geworden.
- Na het analyseren komt het ontwerp fase.

## Ontwerp-Fase
- First schetsen 
<img width="400" alt="Schermafbeelding 2023-09-21 om 11 59 01" src="https://github.com/EmonaSantiago/your-tribe-for-life-profile-card/assets/90447045/19e23832-c7cd-44cc-9801-da9e1ceb3e08">
<img width="400" alt="Schermafbeelding 2023-09-21 om 11 59 57" src="https://github.com/EmonaSantiago/your-tribe-for-life-profile-card/assets/90447045/fdcfbe02-4bcd-43fa-8683-a39ccf84f6bb">
<img width="400" alt="Schermafbeelding 2023-09-21 om 12 01 35" src="https://github.com/EmonaSantiago/your-tribe-for-life-profile-card/assets/90447045/cbe8b0bd-8db7-40c7-a1ee-ee2d56789434">

        
- Figma Ontwerpen
<img width="400" alt="Schermafbeelding 2023-09-21 om 12 07 47" src="https://github.com/EmonaSantiago/your-tribe-for-life-profile-card/assets/90447045/b0a7d546-bc20-45c6-a832-1d031ff2460c">
<img width="400" alt="Schermafbeelding 2023-09-21 om 12 08 16" src="https://github.com/EmonaSantiago/your-tribe-for-life-profile-card/assets/90447045/ed7a4fde-4d5f-4849-90c4-657be8772e0f">      
<img width="400" alt="Schermafbeelding 2023-09-21 om 12 08 30" src="https://github.com/EmonaSantiago/your-tribe-for-life-profile-card/assets/90447045/169503c6-4d9d-4519-a18c-c3db24e5e465">
<img width="400" alt="Schermafbeelding 2023-09-21 om 12 08 46" src="https://github.com/EmonaSantiago/your-tribe-for-life-profile-card/assets/90447045/8f28b315-51ee-4f0f-8330-e341acae08ba">

- Profile card Versie 1.0
https://github.com/EmonaSantiago/your-tribe-for-life-profile-card/wiki/Ontwerp

## Bouwen 
### Het Data Model
    
    UID : Uid
    
    Title: Naam
    
    Link: link
    
    Rich-Text: Bio
    
    Image: Image
    
- Ik heb de volgende webtechnologie moeten toepasssen:
    
    - Sveltekit
    - [Prismic.io](http://prismic.io/)
    - Slice-machine
    
- Component-Library
    - Header
    - Image
    - Introduction
    - Info

### Set-up Slicemachine
<img width="400" alt="Schermafbeelding 2023-09-19 om 14 31 55" src="https://github.com/EmonaSantiago/your-tribe-for-life-profile-card/assets/90447045/ec86c0b9-c15d-4bf6-ab6b-e949ce3ba819">
<img width="400" alt="Schermafbeelding 2023-09-19 om 14 32 00" src="https://github.com/EmonaSantiago/your-tribe-for-life-profile-card/assets/90447045/074e528e-3c91-492d-9f69-599277014bd4">
<img width="400" alt="Schermafbeelding 2023-09-19 om 14 32 40" src="https://github.com/EmonaSantiago/your-tribe-for-life-profile-card/assets/90447045/a79e8432-0e94-4027-9641-51a7369f18f2">
<img width="400" alt="Schermafbeelding 2023-09-19 om 15 17 19" src="https://github.com/EmonaSantiago/your-tribe-for-life-profile-card/assets/90447045/a48c3e0e-a2ce-49d2-ac3b-be21bccbb857">


## Testen
    
- Stappen Start Project
    
1. npx @slicemachine/init@latest --repository profilecard13 --starter sveltekit-starter-prismic-minimal

2. cd <your-project-name>

3. npm run dev

4. Running at [http://localhost:9999/](http://localhost:9999/)

5. Local: http://localhost:5173/

- Bron:
- https://prismic.io/docs/content-modeling

### Error 
In progress... 