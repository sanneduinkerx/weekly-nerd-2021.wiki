# Progressive Enhancement - wat is het en waarom is het belangrijk?

Progressive enhancement is een methode die gebruikt wordt binnen web development. Hiermee bouw je in lagen en concentreer je je als eerste op de content en de belangrijkste functies. Zo zijn de hoofdfuncties voor iedereen beschikbaar (wikipedia contributors, 2021). Wat fijn is aan progressive enhancement is dat je eerst bedenkt en schetst wat de belangrijkste functionaliteiten zijn en hiermee eerst een vaste bouwgrond hebt om mee te beginnen. Hier val je op terug als een feature niet werkt op een bepaalde browser. Omdat je zelf niet weet wie van je gebruikers wat voor apparaat gebruiken is dit een goede methode om te gebruiken, en hierdoor gebruikers altijd de basis content kunnen gebruiken (Dwyer, 2009). 

## Laag 1: De functionele laag 📄
De eerste laag is de functionele laag, deze laag moet beschikbaar zijn op alle browsers en te gebruiken zijn door iedereen. Bij deze laag moet je gaan nadenken wat je grootste doel is binnen je website (Gustafson, 2008). Dat kan zijn een formulier invullen. Hierbij moet het formulier dus ingevuld kunnen worden en verstuurt. Je begint dan bij de HTML ofwel de content:

    <form action="/" method=”post”>
       <label for="voornaam">Voornaam</label>
       <input type="text" id="voornaam" name="voornaam" placeholder="Voornaam...">
 
       <label for="achternaam">Achternaam:</label>	
       <input type="text" id="achternaam" name="achternaam"     
       placeholder="Achternaam...">
 
       <button type="submit">Verstuur</button>
     </form>

<img width="182" alt="Screenshot 2021-06-06 at 18 55 21" src="https://user-images.githubusercontent.com/60745348/120937206-8764d780-c70c-11eb-8157-cc22fda111c3.png">

De belangrijkste functie is dus dat de gebruiker zijn/haar naam kan invullen en versturen naar de server. Dit moet kunnen op alle browsers. 

## Laag 2: De Usable laag 🎨

Bij deze laag voeg je de smaak toe. Je verbeterd hiermee de ervaring voor de gebruiker. Op deze laag is het gebruiken van het formulier al een stuk fijner om te gebruiken. Nu voegen we de CSS toe om de ervaring aangenamer te maken. 

`* {
   font-family: 'Poppins', sans-serif;
}`
 
`form {
   margin: auto;
   display: flex;
   flex-direction: column;
   width: 250px;
   margin-top: 250px;
   background-color: antiquewhite;
   padding: 3em;
   border-radius: 10px;
   border: dashed rgb(178, 177, 177) 2px;
}`
 
`form input{
   display: block;
   margin-bottom: 10px;
   border: black solid 1px;
   border-radius: 5px;
   padding: 5px;
   font-weight: 300;
}`
 
`form button {
   font-weight: 700;
   padding: .5em 2em;
   border: none;
   background-color: coral;
   border-radius: 5px;
   box-shadow: 2px 2px 0px rgb(227, 227, 227);
}`

<img width="400" alt="Screenshot 2021-06-06 at 19 19 03" src="https://user-images.githubusercontent.com/60745348/120937259-e296ca00-c70c-11eb-97ab-10dfee1dbc38.png">

Dit formulier ziet er al een stuk beter uit. Nu kan de gebruiker fijner het formulier gebruiken.

## Laag 3: Pleasurable laag ⚙️
Dit is de laatste laag, de kers op de taart. Met deze laag heb je de beste ervaring en mis je niks. Als voorbeeld heb ik een script file aangemaakt met daarin code om de input value van het formulier in de local storage op te slaan. Dus zodra de gebruiker zijn/haar naam invult wordt dit meteen opgeslagen in de local storage. En als de gebruiker dan per ongeluk herlaad wordt het formulier netjes weer ingevuld met de voor- en achternaam wat net ervoor is opgeslagen. Als iemand geen script aan heeft staan, mist deze functie bij die gebruiker. Maar de hoofdfunctie is er nog. 


     const formInput = document.querySelectorAll('input');
 
     formInput.forEach(item => {
          item.addEventListener('change', function addLS(){
              const key = this.name;
              const value = this.value;
              localStorage.setItem(`${key}`, `${value}`);
          });
      })
 
      window.addEventListener('load', function getItems() {
 
          const voornaam = localStorage.getItem("voornaam");
          const achternaam = localStorage.getItem("achternaam");
          const Vnaam = document.querySelector(`input[name=voornaam]`);
          const Anaam = document.querySelector(`input[name=achternaam]`);
      
          if(voornaam === null){
                 // do nothing
          } else{
              Vnaam.value = `${voornaam}`;
          }
 
          if(achternaam === null){
              // do nothing
          } else{
             Anaam.value = `${achternaam}`;
          }
       })

<img width="749" alt="Screenshot 2021-06-06 at 19 43 16" src="https://user-images.githubusercontent.com/60745348/120937345-415c4380-c70d-11eb-9ba6-06674ca8e9f4.png">

Met het voorbeeld van een formulier is kort uitgelegd hoe de 3 lagen werken en hoe je dit dan zou kunnen opbouwen. Door te werken met lagen val je terug op de vorige laag als een gebruiker bepaalde functies uit heeft staan.
 
## Feature detection 🔍

Feature detection is een methode om te checken of een browser bepaalde stukken code ondersteunt of niet. En andere code zou kunnen runnen als het stukje code niet wordt ondersteunt (Mozilla, 2021a). Er zijn een aantal dingen die je kunt doen om te checken of een browser het ondersteunt of niet. In javascript kan dat simpelweg met een if else statement of een kleine test. Bijvoorbeeld bij de 3de laag hierboven met de local storage kan je door middel van een test checken of een gebruiker cookies uit heeft staan of een browser heeft die cookies niet toestaat. Als cookies uit staan werkt de local storage niet. 

Door het volgende stukje code in je javascript bestand te plaatsen kun je testen of de browser local storage ondersteunt:

      function localStorageDetection(){
         const test = 'test';
         try {
             localStorage.setItem(test, test);
             localStorage.removeItem(test);
             return true;
         } catch(e) {
             return false;
         }
      }
      if(localStorageDetection() === true){
             // code om localstorage te gebruiken
         } else {
             //niks doen
         }

*Ik vond deze test van de local storage via deze stackoverflow pagina, [https://stackoverflow.com/questions/16427636/check-if-localstorage-is-available](https://stackoverflow.com/questions/16427636/check-if-localstorage-is-available).* 

Door middel van een kleine test om een item toe te voegen aan de local storage kan het script zien of het lukt of niet.Als de functie `localStorageDetection` false is gebeurt er niks en is de test dus false. Als er wel local storage is ondersteunt geeft de functie true terug en kan daarna in de if statement de code uitgevoerd worden met local storage. 

Je kunt feature detection ook gebruiken binnen CSS met @support. Met @support kun je  aangeven voor welke CSS functie je wilt checken of het support wordt via de browser en binnen dat stukje kan je dan die CSS functie gebruiken en als het niet wordt ondersteunt gebruik je een ander stukje CSS code (Mozilla, 2021b): 

      @support (position: sticky) {
	
	   nav{
	      position: sticky;
              top: 0;
           }
       }

als `position: sticky` niet wordt ondersteunt: 

      @support not (position: sticky) {
	
	   nav{
	      position: fixed;
              top: 0;
           }
       }

Met feature detection kan je dus testen of een bepaald block code ondersteunt wordt of niet, dat kan binnen CSS en Javascript. HTML hoort op alle browsers te werken. 

Met dit artikel hoop ik je genoeg geïnformeerd te hebben over het opbouwen in lagen van een website en te testen of verschillende functies werken. Hierdoor kunnen alle gebruikers sowieso de belangrijkste functies binnen jouw website doen. 

### Bronnenlijst:

1. Dwyer, S. (2009, 22 april). Progressive Enhancement: What It Is, And How To Use It? Smashing Magazine. 
[https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/](https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/)
2. Joe (2013, 7 mei). Check if localStorage is available. Stack Overflow. [https://stackoverflow.com/questions/16427636/check-if-localstorage-is-available](https://stackoverflow.com/questions/16427636/check-if-localstorage-is-available) 
3. Modernizr. (2018, 28 juli). Modernizr/Modernizr. GitHub. [https://github.com/Modernizr/Modernizr/blob/master/feature-detects/storage/localstorage.js](https://github.com/Modernizr/Modernizr/blob/master/feature-detects/storage/localstorage.js) 
4. Mozilla. (2021, 27 april). Implementing feature detection - Learn web development | MDN. [https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Feature_detection](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Feature_detection)
5. Mozilla. (2021b, mei 8). @supports - CSS: Cascading Style Sheets | MDN. [https://developer.mozilla.org/en-US/docs/Web/CSS/@supports](https://developer.mozilla.org/en-US/docs/Web/CSS/@supports)
6. Understanding Progressive Enhancement. (2008, 7 oktober). A List Apart. [https://alistapart.com/article/understandingprogressiveenhancement/](https://alistapart.com/article/understandingprogressiveenhancement/) 
7. Wikipedia contributors. (2021b, juni 3). Progressive enhancement. Wikipedia. [https://en.wikipedia.org/wiki/Progressive_enhancement](https://en.wikipedia.org/wiki/Progressive_enhancement)
