# Analyseren
In deze week gaan we weer opnieuw hoe we werken aan creative coding alleen zullen we meer letten op de compositie. 

## Concept roulette
Voor week 2 heb ik opnieuw de concept roulette gedaan en daaruit kreeg ik het volgende:

<img src="https://github.com/Trisjan/back-to-static-creative-coding/assets/74552944/6456f874-67d5-46b8-8063-b8dd0e4fa049" width="80%">

Om te weten hoe ik dit ga maken zal ik onderzoek doen naar:
- De thema spooky
- pop-art

### Spooky thema
Om een section spooky te maken heb ik chatgpt gevraagd wat spooky is op een website:

Pop art is an art movement that emerged in the mid-1950s in Britain and late 1950s in the United States. It was a reaction against the traditional notions of fine art and sought to incorporate elements of popular culture into artistic expression. The term "pop art" is derived from "popular art."

Key characteristics of pop art include:

- Use of Popular Culture Imagery: Pop artists often drew inspiration from everyday objects, advertisements, comic books, celebrities, and other elements of popular culture. They used these familiar images to challenge traditional ideas about what could be considered art.

- Bright Colors and Bold Designs: Pop art is known for its vibrant color palette and bold, eye-catching designs. Artists like Andy Warhol and Roy Lichtenstein, two prominent figures in the pop art movement, often employed these elements in their works.

- Repetition: Repetition of images and motifs was a common technique in pop art. Artists would repeat images of familiar objects or icons to create a sense of mass production, reflecting the influence of consumer culture.

- Mass Production Techniques: Some pop artists incorporated techniques associated with mass production, such as silkscreen printing, into their work. This further blurred the boundaries between high art and popular culture.

- Irony and Critique: Pop art often carried a sense of irony and critique of contemporary society. By elevating everyday objects to the status of art, or by reproducing mass-produced images, pop artists questioned traditional notions of artistic value and authenticity.

- Prominent pop artists include Andy Warhol, Roy Lichtenstein, Claes Oldenburg, and James Rosenquist, among others. Their works have had a lasting impact on the art world and continue to be influential in contemporary art.

### Pop-art
Om een pop art section te maken heb ik nogmaals gevraagd aan chatgpt wat ik kan doen:

Om een website een "spooky" sfeer te geven, kun je verschillende creatieve en thematische elementen toevoegen. Hier zijn enkele suggesties:

- Duistere kleurenschema's: Gebruik donkere kleuren zoals zwart, paars en diep rood om een sombere en mysterieuze sfeer te creëren.

- Griezelige afbeeldingen en achtergronden: Voeg afbeeldingen toe die passen bij het spookachtige thema, zoals spoken, spinnenwebben, vleermuizen, of andere enge figuren. Een spookachtige achtergrond kan de hele sfeer van de website beïnvloeden.

- Ongebruikelijke lettertypen: Kies lettertypen die een griezelig of gotisch gevoel oproepen. Vermijd te schattige of standaard lettertypen.

- Animaties: Voeg subtiele animaties toe, zoals bewegende schaduwen, flikkerende lichten, of zwevende objecten. Dit kan een onheilspellend effect creëren.

- Mysterieuze geluidseffecten: Integreer geluidseffecten zoals kreunen, krakende deuren of andere griezelige geluiden. Zorg ervoor dat het geluid niet te luid is en de gebruikerservaring niet verstoort.

- Verborgen berichten of verrassingen: Verstop verborgen berichten of afbeeldingen die alleen verschijnen als gebruikers bepaalde acties uitvoeren. Dit kan een element van verrassing en mysterie toevoegen.

- Griezelige navigatie: Voeg spookachtige elementen toe aan de navigatie, zoals zwevende knoppen, veranderende cursorvormen of andere onverwachte interactieve elementen.

- Spookverhaal of thema: Creëer een narratief rondom het spookthema en integreer dit in de inhoud van de website. Dit kan bijvoorbeeld een spookverhaal zijn dat de gebruiker kan ontdekken naarmate ze door de site navigeren.

Onthoud dat het belangrijk is om het thema consistent te houden en ervoor te zorgen dat de spooky elementen de gebruikerservaring niet te veel verstoren. Het moet leuk en boeiend zijn, maar niet te eng om de gebruikers af te schrikken.


# Ontwerpen
Ik wil een website gaan creëeren die dark mode heeft met een spotlight pointer. De darkmode met spotlight zal een spooky vibe geven en daarnaast zal ik een soort pop-art collage maken.

## Inspo

<img src="https://github.com/Trisjan/back-to-static-creative-coding/assets/74552944/0ef81693-7eab-4c72-9ec9-67369fd282d6" width=50%>

## Design
Ik heb het volgende gemaakt 

<img src="https://github.com/Trisjan/back-to-static-creative-coding/assets/74552944/dfc8c673-41f7-41af-92ec-c1e6221b4e31" width=50%>

Nadat de knop is ingeschakeld moet alles donker worden waardoor je met een flashlight kan navigeren.

<img src="https://github.com/Trisjan/back-to-static-creative-coding/assets/74552944/ec6ba6de-83db-4fe4-ac05-c3271bea6d98" width=50%>

Halverwege ben ik geswitcht van ontwerp midden in de bouwfase. Ik kreeg de layout niet te pakken van mijn eerst design dus ik heb het anders gemaakt ivm tijdsnood

<img src="https://github.com/Trisjan/back-to-static-creative-coding/assets/74552944/a8700bdb-8364-4fb6-813a-d3befdc35942" width=50%>

Ik heb wel de zaklamp functie gehouden omdat dat mij een leuke functie lijkt om aan te werken en dat een spooky gevoel geeft.

# Bouwen
Tijdens het bouwen heb ik de volgende technieken gebruikt:

## Zaklamp functie
Ik heb een zaklamp toegevoegd omdat dat een spooky vibe geeft alsof je in een horror spel door het donker navigeert. Om een zaklamp functie te kunnen maken moest ik een element maken in html die ik vervolgens over alles heen moest positioneren. Ik heb dus het volgende gedaan:

Onderaan de html heb ik een section aangemaakt die over alles heen gepositioneerd gaat worden

``` html
    <!-- Section for displaying light (for user interaction) -->
    <section class="light"></section>
```

Daarna heb ik hem fixed gemaakt zodat hij altijd in je scherm blijft staan en hem zo hoog en breed gemaakt als de browser. Vervolgens heb ik de background van de section zwart gemaakt om zo de duisternis na te bootsen. In de background property heb ik een circle gradient gemaakt met als positie de variabeles die ik heb benoemd in de javascript. Deze variabeles zijn de `var(--x)` en `var(--y)` en deze berekenen in de javascript de positie van mijn muis. De circle die mijn muis volt heeft een transparantie van 0 dus dat houdt in dat dat gedeelte doorzichtig is van de section waardoor je uiteindelijk de achterkant kan zien AKA de content

``` css
/* Styling for the light overlay */
.light {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    /* Background with radial gradient for light effect */
    background: radial-gradient(circle at var(--x) var(--y), transparent 0%, rgba(0, 0, 0, 0.95) 20%);
}
```

In de javascript heb ik een eventlistener die luisterd naar de bewegingen van mijn muis. Hier zet ik bereken ik waardes van de variabeles van --x en --y.

``` javascript
// Get a reference to the root element of the document (html)
var pos = document.documentElement;

// Add an event listener for mousemove events on the root element
pos.addEventListener('mousemove', e => {
    // Set CSS variables '--x' and '--y' based on mouse coordinates
    pos.style.setProperty('--x', e.clientX + 'px')
    pos.style.setProperty('--y', e.clientY + 'px')
})
```

## Licht aan en uit doen
Voor het licht aan en uit doen heb ik heel simpel een eventlistener gebruikt en een class die de display van een element op none zet en dat heb ik als volgt gedaan

``` html
            <section class="button">
                <!-- Image for the button -->
                <img src="assets_spike2/lightbulb_on.png" alt="light">
                <!-- Text for the button -->
                <h2>Click me</h2>
            </section>
```

``` css
/* CSS class for turning off an element (for javascript interaction) */
.turnoff {
    display: none;
}
```

``` javascript
// Get references to the button, light, and create an audio element
const button = document.querySelector(".button")
const light = document.querySelector(".light")

// Add a click event listener to the button
button.addEventListener("click", () => {
    // Toggle the 'turnoff' class on the light element
    light.classList.toggle("turnoff")
})
```

## Filter over images
Om de images een andere kleur te geven zoals een pop-art collage heb ik de volgende css toegepast:

``` css
/* Styling for specific images within the layout */
.popart .layout .above img:last-child {
    filter: hue-rotate(90deg);
}

.popart .layout .below img:first-child {
    filter: hue-rotate(180deg);
}

.popart .layout .below img:last-child {
    filter: hue-rotate(270deg);
}
```

# Testen
Ik heb mijn creative coding getest met lighthouse en heb de volgende tests uitgevoerd

## Accessibility
![image](https://github.com/Trisjan/back-to-static-creative-coding/assets/74552944/d0739032-c604-4805-9ce4-c397c6ceee3a)

## Best practices
![image](https://github.com/Trisjan/back-to-static-creative-coding/assets/74552944/39977f15-94fa-4783-bd3e-b4bf9ccbbfee)

Ik kreeg het volgende als error

![image](https://github.com/Trisjan/back-to-static-creative-coding/assets/74552944/a16f5678-ae74-4220-94ff-dc255cbcba2f)

Ik ga het fixen door mijn console.log weg te halen.

## Performance
![image](https://github.com/Trisjan/back-to-static-creative-coding/assets/74552944/2b967747-4157-4894-9d84-05996cf1e258)



