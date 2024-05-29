## Ma 27-05-2024
### Analyseren
Na wat feedback van onder andere Charley en Krijn, maar ook van Jason en Christopher over de carousel heb ik gekeken voor eventuele veranderingen. Ik zag dat er verwaring was vanwege de carousel en de "Read more" button.

<img  width="500px" height="300px" src="https://github.com/Jesse-Kramer/pleasurable-ui/assets/91184609/295fa2e9-e472-4ac4-8b8e-13384ae34794">

### Bouwen
Ik heb de "Read more" button weggehaald en hiervoor in de plaats een "Meer {category}" knop voor toegevoegd in de banner. Hierdoor ziet het er sowieso "cleaner" uit en het scheelt een hoop verwaring.

<img  width="650px" height="200px" src="https://github.com/Jesse-Kramer/pleasurable-ui/assets/91184609/dbc01ab5-62d9-49ab-9132-14a714e41b0c">

### Integreren
Via een [pull-request](https://github.com/christoph3r3w/pleasurable-ui/pull/54) heb ik mijn interactie naar de main branch gepushed.

## Di 28-05-2024

### Analyseren
Vandaag heb ik bekeken wat ik heb gedaan en hoe ik dit kan beschrijven in mijn Wiki.

## Wo 29-05-2024
### Analyseren
Vandaag kreeg ik te horen dat de darkmode functie afgemaakt moest worden. Jason was hier mee begonnen alleen had hulp nodig met de JavaScript. Aangezien ik hier meer kennis van had heb ik dit opgepakt.

Eerst heb ik even gekeken hoe de HTML en CSS in elkaar zat. Zo wist ik precies hoe het in elkaar zat en hoe ik dit kon bouwen. Ik zag dat Jason buttons had gemaakt in een `details` element. Deze button hadden een function met daarin de theme kleur (ex. OS, dark of light).

### Bouwen
Ik ben gaan bouwen en eigenlijk ging dit erg goed. Eerst heb ik een functie gebouwd die kijkt wat je OS theme kleur is. Hierdoor kan ik op basis daarvan de thema kleur bepalen. De volledige uitleg is te lezen in de [pull-request](https://github.com/christoph3r3w/pleasurable-ui/pull/63). 

```JS
// Darkmode
var themeColor = localStorage.getItem('themeColor') || 'light';
console.log("Default theme:", themeColor);

document.documentElement.setAttribute("data-theme", themeColor);

function checkTheme() {
    console.log("Check theme activated");

	// Use local storage to override the ThemeColor
    if(localStorage.getItem("themeColor")){
        if(localStorage.getItem("themeColor") == "dark"){
            var themeColor = "dark";
        }
    } else {
        checkOSTheme();
    }

    changeTheme(themeColor);
}

function checkOSTheme () {
    if (!window.matchMedia) {
        console.log("matchMedia not supported");
        return false; // Check if matchMedia is supported
    } else if (window.matchMedia("(prefers-color-scheme: dark)").matches) {
        themeColor = "dark"; // Check if OS default is dark
        console.log("OS is dark");
        document.documentElement.setAttribute("data-theme", "dark");
        localStorage.setItem('themeColor', 'dark');
    }

    return themeColor;
}

function changeTheme(theme) {
    themeColor = theme || document.documentElement.getAttribute("data-theme");
    console.log("Changing theme to:", themeColor);
    if (theme === "os") {
        checkOSTheme();
        themeColor = document.documentElement.getAttribute("data-theme");
        console.log("Theme changed to OS, theme is", themeColor);
    } else if (theme === "dark") {
        themeColor = "dark";
    } else if (theme === "light") {
        themeColor = "light";
    }

    document.documentElement.setAttribute("data-theme", themeColor);
    localStorage.setItem('themeColor', themeColor);
}

checkTheme();
```

### Testen
Ik heb de interactie getest. Ik kwam er bij de eerste test achter dat de thema kleur niet wordt opgeslagen als je van pagina naar pagina gaat. Daarom heb ik een de thema kleur opgeslagen in een local storage. Zo blijft hij altijd opgeslagen. Hierna werkte alles gelukkig.

### Integreren
Via een [pull-request](https://github.com/christoph3r3w/pleasurable-ui/pull/63) heb ik mijn interactie naar de main branch gepushed.

## Do 30-05-2024
### Feedback opdrachtgever

## Vr 31-05-2024
### Review
Het is weer vrijdag! Dat betekent dat we weer een "Weekly Review" doen. Lees [hier](https://github.com/christoph3r3w/pleasurable-ui/wiki/Weekly-Reviews#31-mei---iteration-3) hoe de review is gegaan.