## Ma 13-05-2024
### Analyseren
We zijn begonnen met het doornemen van het project en de instructies. Hierna zijn we eigenlijk gelijk een planning en afspraken gaan opzetten. Hieruit hebben we een concreet plan gemaakt van wat onze doelen zijn in dit project.

Gezamenlijk zijn we begonnen met het stellen van een aantal einddoelen, teamverdeling voor deze week en verschillende code conventions.

Project doelen:   
**Important:** Mobile first! en handig. (Idea: Scroll to top button?)
* Re-design for home page and post/detail page
* Make the homepage more alive by adding multiple animations like scroll driven ones and designing a modern layout.
* Pleasurable interactions.
* Scroll driven animations.
* Site needs to be 10/10 by the end of the sprint.

Team verdeling:
* Jason (Main Designer)
* Christopher & Jesse (Main Developers)

Code conventions and others:
* Design: Sitemap, Wireframe, wireflow & breakdown
* HTML: Semantisch, Mobile first
* JS: camelCase
* CSS: kebab-case, nesting, variables
* Features maken in partials
* Alles bouwen aan de hand van Progressive Enhancement.
* Vraag stellen aan elkaar als je er niet uit komt.

Hierna heeft Christopher het project board opgezet in overleg met Jason en mij.

### [Projectboard - Elite Pers](https://github.com/users/christoph3r3w/projects/7)   
Bekijk hier ons projectboard.

***

Hierna zijn Jason en ik begonnen met inspiratie zoeken voor het nieuwe ontwerp. Hieruit konden we over gaan naar het ontwerpen.

### Ontwerpen
We hebben verschillende ideeën uitgewerkt in Figma. Hierdoor kregen we gelijk een goed beeld van want we precies wilde maken.

## Di 14-05-2024
### Ontwerpen
Jason is verder gegaan met het ontwerpen van de mobiele en desktop website. Christopher was nog bezig met het opzetten van de server.js. Helaas viel er voor mij nog niet zoveel te doen dan alleen Jason te helpen met ontwerpen en feedback daarop te geven.

## Wo 15-05-2024
### Analyseren
Voordat ik kon beginnen met bouwen heb ik eerst wat research gedaan. Ik wilde de pagina zo mooi mogelijk zonder teveel code. 

### Bouwen
Ik heb eerst de custom Red Pers fonts toegevoegd en de kleuren in variables gezet.
```CSS
:root{
	/* Global colors */
	--main-bg-color: #F7F7F5;
	--secondary-bg-color: #FFFFFF;
	--text-color: #000000;
	--accent-color: #E84340;
	--secondary-accent-color: #F2D930;
	--tertiary-accent-color: #5340E8;

	/* Global fonts */
	--medium-text: 'Tiempos-Headline-Medium', sans serif;
	--regular-text: 'Tiempos-Headline-Regular', sans serif;
	--content-text: 'Inter', sans serif;
}

body {
	background-color: var(--main-bg-color, white);
}
```

Vervolgens heb ik een highlight sectie gemaakt in EJS en deze gestyled.
```EJS
    <section id="cat-highlight">
        <% posts.slice(0, 5).forEach(post => { %>
            <article class="highlighted-post">
                <a href="/detail/<%-post.id%>" class="post-link">
                    <div class="post-image" style="background-image: url('<%= post.jetpack_featured_media_url %>');">
                        <h2 class="post-title"><%- post.title.rendered %></h2>
                        <div class="post-meta">
                            <span><%= post.date_gmt %> - <%= post.yoast_head_json.author %></span>
                            <span><%= post.readingTime %></span>
                        </div>
                        <div class="overlay"></div>
                    </div>
                </a>
            </article>
        <% }) %>
    </section>
```

## Do 16-05-2024
### Bouwen
Vandaag heb ik de carousel gebouwd voor mobiel en deze gestyled. Daarnaast heb ik voor desktop alvast buttons toegevoegd zodat deze op desktop bruikbaar is. De buttons zijn standaard hidden en deze wil ik laten zien via JS. Zo werkt dit alleen als JavaScript aan staat. **De carousel voor mobiel werkt eigenlijk helemaal zonder JavaScript!**
``` EJS
    <% categories.forEach(category => { %>
        <a class="category-banner" href="/category/<%-category.slug%>">
            <div><%-category.name%></div> 
            <div class="category-readmore">
                Meer <%-category.name%>
                <svg xmlns="http://www.w3.org/2000/svg" fill="#fff" height="512" viewBox="0 0 24 24" width="512"><path d="m12 2.25c-5.376 0-9.75 4.374-9.75 9.75s4.374 9.75 9.75 9.75 9.75-4.374 9.75-9.75-4.374-9.75-9.75-9.75zm0 18c-4.549 0-8.25-3.701-8.25-8.25s3.701-8.25 8.25-8.25 8.25 3.701 8.25 8.25-3.701 8.25-8.25 8.25zm2.53-8.781c.293.293.293.768 0 1.061l-3 3c-.146.146-.338.22-.53.22s-.384-.073-.53-.22c-.293-.293-.293-.768 0-1.061l2.47-2.47-2.47-2.46995c-.293-.293-.293-.76803 0-1.06103s.768-.293 1.061 0z" fill="rgb(255,255,255)"></path></svg>
            </div>
        </a>
        <section class="carousel">
            <ul>
                <% const categoryPosts = posts.filter(post => post.categories.includes(category.id)).slice(0, 5); %>
               <% categoryPosts.forEach(post => { %>
                    <li>
                        <a href="/detail/<%- post.id%>">
                            <img class="post-image" src="<%= post.jetpack_featured_media_url %>" alt="">
                            <h2 class="post-title"><%- post.title.rendered %></h2>
                            <span class="post-meta"><%= post.meta %></span>
                        </a>
                    </li>
                <% }) %>
            </ul>
            <button class="prevBtn" aria-label="Vorige slide" hidden>
                <svg width="64px" height="64px" viewBox="0 0 15 15" fill="#fff" xmlns="http://www.w3.org/2000/svg" transform="matrix(-1, 0, 0, 1, 0, 0)"><g id="SVGRepo_bgCarrier" stroke-width="0"></g><g id="SVGRepo_tracerCarrier" stroke-linecap="round" stroke-linejoin="round"></g><g id="SVGRepo_iconCarrier"> <path d="M8.14645 9.14645L7.79289 9.5L8.5 10.2071L8.85355 9.85355L8.14645 9.14645ZM10.5 7.5L10.8536 7.85355L11.2071 7.5L10.8536 7.14645L10.5 7.5ZM8.85355 5.14645L8.5 4.79289L7.79289 5.5L8.14645 5.85355L8.85355 5.14645ZM8.85355 9.85355L10.8536 7.85355L10.1464 7.14645L8.14645 9.14645L8.85355 9.85355ZM10.8536 7.14645L8.85355 5.14645L8.14645 5.85355L10.1464 7.85355L10.8536 7.14645ZM10.5 7H4V8H10.5V7Z" fffill="fff"></path> </g></svg>
            </button>
            <button class="nextBtn" aria-label="Volgende slide" hidden>
                <svg width="64px" height="64px" viewBox="0 0 15 15" fill="#fff" xmlns="http://www.w3.org/2000/svg" transform="matrix(1, 0, 0, 1, 0, 0)"><g id="SVGRepo_bgCarrier" stroke-width="0"></g><g id="SVGRepo_tracerCarrier" stroke-linecap="round" stroke-linejoin="round"></g><g id="SVGRepo_iconCarrier"> <path d="M8.14645 9.14645L7.79289 9.5L8.5 10.2071L8.85355 9.85355L8.14645 9.14645ZM10.5 7.5L10.8536 7.85355L11.2071 7.5L10.8536 7.14645L10.5 7.5ZM8.85355 5.14645L8.5 4.79289L7.79289 5.5L8.14645 5.85355L8.85355 5.14645ZM8.85355 9.85355L10.8536 7.85355L10.1464 7.14645L8.14645 9.14645L8.85355 9.85355ZM10.8536 7.14645L8.85355 5.14645L8.14645 5.85355L10.1464 7.85355L10.8536 7.14645ZM10.5 7H4V8H10.5V7Z" fffill="fff"></path> </g></svg>
            </button>
        </section>
    <% }) %>
```

## Vr 17-05-2024
### Bouwen
Vandaag heb ik de mobiele pagina afgerond. Ik heb nog een category banner toegevoegd boven de articles.

### Testen
Ik heb de mobiele carousel getest. Alles werkt!

### Integreren
Via een [pull-request](https://github.com/christoph3r3w/pleasurable-ui/pull/18) heb ik mijn interactie naar de main branch gepushed.

### Review
Het is weer vrijdag! Dat betekent dat we weer een "Weekly Review" doen. Lees [hier](https://github.com/christoph3r3w/pleasurable-ui/wiki/Weekly-Reviews#17-mei---iteration-1) hoe de review is gegaan.


