## Ma 20-05-2024
### Ontwerpen
Vandaag ben ik begonnen met het maken van de desktop versie van de home pagina. De [ontwerpen](https://www.figma.com/design/wOWjvHwU4UoCMEkeNAcjX7/RedPers-Re-design?node-id=1-70&t=u5cEPxfrcYkLbVEt-0) waren al gemaakt door Jason dus dat scheelt.

### Bouwen
Het bouwen ging eigenlijk heel gemakkelijk. Doordat ik al mobile first had gebouwd met oog op desktop hoefde ik maar een paar regels CSS toe te voegen.

Wel heb ik het aantal posts op de highlighted sectie vergroot van 3 naar 5. Hieronder zie je de paar regels CSS die eigenlijk alles responsive heeft gemaakt.

```CSS
	@media (min-width: 768px) {

	  	/* Category Highlight Section */
		section#cat-highlight {
			display: grid;
			grid-template-columns: repeat(4, 1fr);
			grid-template-rows: repeat(2, auto);
		}

	  	article.highlighted-post:first-of-type {
			grid-column: 1 / 3;
			grid-row: 1 / 3;
		}

		article.highlighted-post:first-of-type .post-image {
			min-height: 100%;
		}
	}
```

## Di 21-05-2024
### Analyseren
Vandaag heb ik bekeken wat ik heb gedaan en hoe ik dit kan beschrijven in mijn Wiki.

## Wo 22-05-2024
### Bouwen
Vandaag moest ik laatste dingen doen aan de desktop versie. Ik wilde buttons toevoegen voor de carousels. Dit was wel even zoeken. Ik kreeg de JavaScript namelijk al snel voor elkaar, alleen lukte het mij niet om de buttons te centeren. Uiteindelijk was dit gelukt met behulp van Sanne. Dit bleek achteraf niet zo lastig en best logisch. Hier heb ik weer van geleerd.

```JS
const prevButtons = document.querySelectorAll(".prevBtn");
const nextButtons = document.querySelectorAll(".nextBtn");
const carousels = document.querySelectorAll(".carousel ul");

function updateButtonVisibility(carousel, prevButton, nextButton) {
    const articles = carousel.querySelectorAll("li");
    if (articles.length > 5 && window.innerWidth >= 769) {
        prevButton.removeAttribute("hidden");
        nextButton.removeAttribute("hidden");
    } else {
        prevButton.setAttribute("hidden", true);
        nextButton.setAttribute("hidden", true);
    }
}

function updateButtonState(carousel, prevButton, nextButton) {
    if (carousel.scrollLeft <= 0) {
        prevButton.classList.add('disabled');
    } else {
        prevButton.classList.remove('disabled');
    }

    if (carousel.scrollLeft + carousel.clientWidth >= carousel.scrollWidth) {
        nextButton.classList.add('disabled');
    } else {
        nextButton.classList.remove('disabled');
    }
}

carousels.forEach((carousel, index) => {
    const prevButton = prevButtons[index];
    const nextButton = nextButtons[index];

    updateButtonVisibility(carousel, prevButton, nextButton);
    updateButtonState(carousel, prevButton, nextButton);

    carousel.addEventListener('scroll', () => {
        updateButtonState(carousel, prevButton, nextButton);
    });

    prevButton.addEventListener('click', function() {
        if (carousel.scrollLeft > 0) {
            carousel.scrollBy({
                left: -carousel.offsetWidth,
                behavior: 'smooth'
            });
        }
    });

    nextButton.addEventListener('click', function() {
        if (carousel.scrollLeft + carousel.clientWidth < carousel.scrollWidth) {
            carousel.scrollBy({
                left: carousel.offsetWidth,
                behavior: 'smooth'
            });
        }
    });
});

window.addEventListener('resize', () => { //UGLY BUT IDK HOW TO DO IT BETTER
    carousels.forEach((carousel, index) => {
        const prevButton = prevButtons[index];
        const nextButton = nextButtons[index];
        updateButtonVisibility(carousel, prevButton, nextButton);
    });
});

```

### Integreren
Via een [pull-request](https://github.com/christoph3r3w/pleasurable-ui/pull/29) heb ik mijn interactie naar de main branch gepushed.

## Do 23-05-2024
### Analyseren
Vandaag heb ik bekeken wat ik heb gedaan en hoe ik dit kan beschrijven in mijn Wiki.

## Vr 24-05-2024
### Analyseren
Ik zag dat er een probleem was met de datum parser. Dit werdt sowieso gedaan binnen de ejs template. Dit moest natuurlijk van ten voren worden gedaan in de server.js.

### Bouwen
Aangzien ik goed op weg kan met JavaScript kon ik dit heel gemakkelijk bouwen.

```JS
// metaParse
function metaParse(postsData) {
    postsData.forEach(postData => {
        const postDate = new Date(postData.date_gmt);
        
        const dateOptions = { day: 'numeric', month: 'long' };
        const timeOptions = { hour: '2-digit', minute: '2-digit' };
        
        const formattedDate = postDate.toLocaleDateString('nl-NL', dateOptions);

		const author = postData.yoast_head_json?.twitter_misc?.["Geschreven door"] ?? "N/A";

		const readingTime = postData.yoast_head_json?.twitter_misc?.["Geschatte leestijd"] ?? "N/A";
		const estimatedReadingTime = readingTime.replace("minuten", "min");

		postData.date_gmt = `${formattedDate}`; // Added this for home page

		postData.readingTime = `${estimatedReadingTime}`		
        
		postData.meta = `${formattedDate} - ${author} - ${estimatedReadingTime}`;
    });

    return postsData;
}

// dateParse
function dateParse(postData) {
    const postDate = new Date(postData.date_gmt);
    
    const dateOptions = { day: 'numeric', month: 'long' };
    const timeOptions = { hour: '2-digit', minute: '2-digit' };
    
    const formattedDate = postDate.toLocaleDateString('nl-NL', dateOptions);
    const formattedTime = postDate.toLocaleTimeString('nl-NL', timeOptions);
    
    postData.date_gmt = `${formattedDate} ${formattedTime}`;

    return postData;
}

```
### Testen
Dit was makkelijk te testen, als de data en meta niet werden geparsed dan werkte het niet. Maar! dit werkte gelukkig wel.

### Integreren
Via een [pull-request](https://github.com/christoph3r3w/pleasurable-ui/pull/48) heb ik mijn interactie naar de main branch gepushed.

### Analyseren
Het is weer vrijdag! Dat betekent dat we weer een "Weekly Review" doen. Lees [hier](https://github.com/Jesse-Kramer/pleasurable-ui/wiki/Reflection-and-Review) hoe de review is gegaan.