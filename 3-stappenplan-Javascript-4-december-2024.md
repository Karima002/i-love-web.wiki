
# Javascript drie stappenplan

Bronnen:
- https://css-tricks.com/videos/150-hey-designers-know-one-thing-javascript-recommend/
- https://github.com/fdnd-task/fix-the-flow-interactive-website/blob/main/docs/programming-user-interaction.md#het-3-stappenplan-waarmee-je-bijna-alles-kan

### STAP 1: SELECTEREN ELEMENT
```javascript
let openButton = document.querySelector('header > .button-menu-open'); 
let deNav = document.querySelector('nav');
```

In JavaScript kun je het HTML element (of de class) selecteren met document.querySelector(). Het resultaat kun je in een variabele opslaan, die je net als bij CSS custom properties kunt noemen zoals je wilt (hier heb ik het showMoreButton genoemd). 

***



### STAP 2: EVENT EN FUNCTIE TOEVOEGEN

EVENT
```javascript
openButton.addEventListener('click', openMenu);
```

FUNCTIE
```javascript
function openMenu (){
    deNav.classList.toggle('toonMenu');
}
```


* `addEventlistener`: alle dingen die mensen doen op moment dat ze een site gebruiken: klik, rotate bijv. je luistert naar de event in een browser. Hiermee voeg je een event toe aan het element.
* openMenu is een aangemaakte _functie_ (die je ook hier kunt noemen zoals je wilt). Met addEventListener hebben we die functie gekoppeld aan het click event. 
* Hierdoor wordt de toonMenu class aangemaakt, zodra iemand op de button klikt. 

### STAP 3: FEEDBACK AAN GEBRUIKER

In Stap 3 geef je feedback aan de gebruiker. Vaak doe je dit door iets te veranderen op de pagina, iets toe te voegen, iets te animeren, ergens heen te scrollen, iets te openen, een geluidje af te spelen, etc. In de meeste gevallen wil je de CSS van een bepaald HTML element veranderen, of een class aan- of uitzetten.

```CSS
nav.toonMenu { /*aangemaakte class in javascript*/
    translate: 0% 0%; /*Menu komt in beeld*/
}
```

### Volledige Javascript:
``` JS
// stap 1: zoek de menu-button op en sla die op in een variabele
let openButton = document.querySelector('header > button--menu-open'); //hiermee wordt de de button menu opgezocht. //In JavaScript wordt const gebruikt om een variabele te declareren die niet hernoemd of opnieuw toegewezen kan worden.
let deNav = document.querySelector('nav');
let sluitButton = document.querySelector('header > button--menu-sluit');  //sluitbutton in de navigatiebar wordt opgezocht

// stap 2: laat de menu-button luisteren naar kliks en voer dan een functie uit
openButton.addEventListener('click', openMenu); // Zo ga je een event (actie) toevoegen. We moeten nog wel zeggen wat de click gaat doen:


// stap 3: voeg in de functie een class toe aan de nav
function openMenu (){
    deNav.classList.toggle('toonMenu');
}

sluitButton.addEventListener('click', sluitMenu);

// stap 4 - in de functie verwijder de class van de nav
function sluitMenu() {
    deNav.classList.remove('toonMenu');
}

