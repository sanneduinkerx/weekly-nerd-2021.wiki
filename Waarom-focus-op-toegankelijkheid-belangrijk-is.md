# Toegankelijkheid op het web 🧑🏼

Toegankelijkheid betekent binnen design dat het te gebruiken is door en voor iedereen. Dit zijn niet alleen mensen met een beperking zoals iemand die een visuele beperking of motorische beperking heeft. Maar zijn ook mensen met een tijdelijke beperking zoals een gebroken arm of de zon schijnt op het scherm en je ziet minder. Daarnaast hebben andere mensen dark mode als preference aan staan of gebruiken liever hun toetsenbord dan de muis om te navigeren. Iedereen gebruikt en ervaart het web anders. Helaas wordt dit vaak vergeten en hierbij zijn vele websites niet toegankelijk voor iedereen. Veel design teams kijken hier pas naar als laatste of wordt zelfs vergeten (Birchall, B., 2019). 

Het blijft jammer om te horen dat veel mensen een slechte ervaring hebben met het web omdat het gewoon niet toegankelijk is voor iedereen en hier moet een verandering in komen. Binnen dit artikel bespreek ik een aantal dingen waar je op moet letten om het web toegankelijker te maken voor iedereen.  

## Waar moet je op letten als je een website ontwerpt met focus op toegankelijkheid? ✍🏻

### Links en knoppen 🔗

Als eerst moeten alle links en knoppen toegankelijk zijn met het toetsenbord. De tricky part is dat in de nieuwste versie van firefox buttons niet toegankelijk zijn met het toetsenbord, dit is een standaard instelling. Dus probeer hier rekening mee te houden, je kunt dit oplossen door een heel klein formulier te maken en de actie is dan een get request die je gewoon naar de volgende pagina stuurt. Zoals hieronder:


   ` 
`   <form method= “get” action =”/nextpage”>`
      `<button type=”submit”>begin met spelen!</button>`
   `</form>``

In chrome zijn links en buttons automatisch toegankelijk, dus ga dit ook niet uit te zetten om de een of andere reden. Wat ook belangrijk is is dat je goede benamingen gebruikt bij links en buttons en niet alleen neerzet ‘klik’, als een screenreader hier doorheen gaat is er geen feedforward wat er gebeurt als je erop klikt. Geef duidelijk aan waar de link voor is zoals ‘ lees hier meer over toegankelijkheid’.

### Afbeeldingen 🖼

Als je afbeeldingen gebruikt is het belangrijk om een goede alt text te schrijven, Alt text is een beschrijving voor een afbeelding als de afbeelding niet laad of voor screenreaders.  Zet niet neer:

 `<img src=”somePicture” alt=”afbeelding van een persoon”>`

Dat zegt nog steeds heel weinig over de afbeelding. En zet liever ook niet ‘afbeelding van…’ ervoor. Omschrijf precies wat je ziet zoals ‘een close-up van een meisje die buiten speelt’. En als de afbeelding alleen decoratief is hoef je er geen alt text bij te zetten (supercool., 2020). 

### Screenreaders en headings 👩🏼‍💻
Voor screenreaders is het makkelijk scannen door de verschillende headings en articles. Daarom is het belangrijk om goede semantische HTML te schrijven. Gebruik h1 of belangrijke titels en h2 voor iets minder belangrijke titels. Gebruikers gebruiken verschillende headings om te scannen door de content en search engines gebruikt dit als index (w3school, z.d.). 


### Contrast 🎨

Contrast is ook een belangrijk punt om aan te denken. Er zijn verschillende tools die je kunt downloaden om contrast te checken. Houd er rekening mee dat bijvoorbeeld de tekst niet te licht is op een lichte achtergrond. Een goede website is, https://webaim.org/resources/contrastchecker/ om de contrast te checken:

<img width="500" alt="Screenshot 2021-06-06 at 16 28 33" src="https://user-images.githubusercontent.com/60745348/120928892-def04c80-c6e6-11eb-8363-e6d21b917919.png">

Je kunt ook een chrome extensie downloaden zoals Color Contrast Checker:

<img width="800" alt="Screenshot 2021-06-06 at 16 32 27" src="https://user-images.githubusercontent.com/60745348/120928894-e0217980-c6e6-11eb-8b64-357ede494602.png">

### Dark Mode en personaliseren 🌗

Om te checken of iemand dark mode heeft, zodat je ook de styling automatisch omzet naar dark mode, kan met de volgende CSS code:

`
   @media (prefers-color-scheme: dark) {
      dark mode styling
   }
`

Zodra een gebruiker dark mode heeft aanstaan op zijn/haar apparaat, ziet de browser dit en wordt de styling omgezet naar dark mode. Hiermee voorkom je dat de gebruiker een felle witte website opent terwijl hij/zij dark mode aan heeft staan. Het is dus verstandig ook een stukje dark mode styling hebt (Rendle, R., 2018). 

Als laatste kan je de optie geven om zelf de website aan te passen zoals bijvoorbeeld de font-size aanpassen voor mensen die liever grotere tekst hebben of zelf aanpassen van dark mode. Hierdoor maak je de website persoonlijker voor de gebruiker. 

Dit zijn een aantal dingen om aan te denken. Ik hoop met dit artikel dat je meer bewust bent geworden over toegankelijkheid op het web. Toegankelijk is belangrijk zodat iedereen het web kan gebruiken en als we dit als eerste stap nemen binnen een ontwerp maken we het voor iedereen makkelijker. 

### Bronnenlijst:

1. Birchall, B. (2019, 7 juni). Web Accessibility In Context. Smashing Magazine. [https://www.smashingmagazine.com/2019/06/web-accessibility-context/](https://www.smashingmagazine.com/2019/06/web-accessibility-context/)
2. Fischer, C. (2021, 16 maart). Good, Better, Best: Untangling The Complex World Of Accessible Patterns. Smashing Magazine. [https://www.smashingmagazine.com/2021/03/good-better-best-untangling-complex-world-accessible-patterns/](https://www.smashingmagazine.com/2021/03/good-better-best-untangling-complex-world-accessible-patterns/)
3. Rendle, R. (2018, 14 november). Dark Mode in CSS. CSS-Tricks. [https://css-tricks.com/dark-modes-with-css/](https://css-tricks.com/dark-modes-with-css/)
4. Supercool. (2020, 14 juli). How To: Write Good Alt Text. Supercool. [https://supercooldesign.co.uk/blog/how-to-write-good-alt-text](https://supercooldesign.co.uk/blog/how-to-write-good-alt-text) 
5. w3schools. (z.d.). HTML Accessibility. Geraadpleegd op 6 juni 2021, van [https://www.w3schools.com/html/html_accessibility.asp](https://www.w3schools.com/html/html_accessibility.asp) 

