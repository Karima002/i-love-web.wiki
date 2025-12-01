
# Javascript drie stappenplan

Bronnen:
- https://css-tricks.com/videos/150-hey-designers-know-one-thing-javascript-recommend/
- https://github.com/fdnd-task/fix-the-flow-interactive-website/blob/main/docs/programming-user-interaction.md#het-3-stappenplan-waarmee-je-bijna-alles-kan

### STAP 1: SELECTEREN ELEMENT
```javascript
let openButton = document.querySelector('header > button--menu-open');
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
