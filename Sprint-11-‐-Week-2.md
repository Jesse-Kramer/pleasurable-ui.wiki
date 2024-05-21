## Ma 20-05-2024
### Bouwen
Vandaag ben ik verder gegaan met het bouwen van de desktop versie van de home pagina. Dit ging eigenlijk heel gemakkelijk. Doordat ik al mobile first had gebouwd met oog op desktop hoefde ik maar een paar regels CSS toe te voegen.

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
Vandaag heb ik mijn persoonlijke GitHub wiki bijgewerkt.

## Wo 22-05-2024

## Do 23-05-2024

## Vr 24-05-2024