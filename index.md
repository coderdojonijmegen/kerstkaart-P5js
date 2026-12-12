---
title: "Maak je eigen kerstkaart-animatie met P5.js! 🎄 🌟"
date: 2024-12-03T20:51:01+02:00
draft: false
toc: true
headercolor: "teal-background"
onderwerp: P5js
guided: true
---

Zo kort voor kerst gaan we een kerstkaart programmeren, compleet met een kerstboom, kerstballen, sneeuw en een leuke kerstwens. Kun jij de sneeuwvlokken echt laten vallen?

<!--more-->

Met p5.js 2.x teken je een kerstboom en schrijf je een kerstwens. Daarna laat je kerstballen verschijnen met een muisklik en programmeer je sneeuw die valt en blijft liggen.

## Wat heb je nodig?

- Een computer met een webbrowser en internet.
- De [online p5.js-editor](https://editor.p5js.org/) met p5.js 2.x. Je kunt meteen beginnen. Een account is alleen nodig als je je kaart online wilt opslaan of bestanden wilt uploaden.

## Stappen

### Maak je eerste kerstboom! 🎄

#### Open de p5.js-editor

 Ga naar [editor.p5js.org](https://editor.p5js.org/).

 In het venster links kun je programmeren.
 Als je op de afspeelknop linksbovenaan klikt dan wordt je code uitgevoerd. Je ziet het resultaat in het venster rechts. Probeer het maar eens.

#### Maak de achtergrond zwart

 - Laten we beginnen door de achtergrond zwart te maken. Dat doe je door de functie `background()` een waarde van 0 te geven.
 - Voor wat we zo gaan doen is het belangrijk dat `background()` in `setup()` staat en niet in `draw()`. Selecteer die hele regel, knip en plak hem op een regel direct onder `createCanvas()`.
 - Maak je kerstkaart passend door de nummers in `createCanvas(400, 400)` te veranderen.
 Je kunt ook de nummers vervangen door `windowWidth` en `windowHeight`, dan krijgt je kaart bij het starten de grootte van het voorbeeldvenster. Maak je het venster later groter of kleiner? Klik dan opnieuw op de afspeelknop.
 - Je hele script ziet er dan zo uit:
   ```javascript
   function setup() {
     createCanvas(windowWidth, windowHeight);
     background(0);
   }

   function draw() {
   }
   ```
 - Klik op de afspeelknop om te kijken of het goed werkt.

#### Begin met een kerstboom tekenen

- Een kerstboom heeft een stam en groene takken.
- Voor de stam kunnen we een rechthoek tekenen met de functie `rect()`. Zet deze code in het script, ná `background()` en boven de gekrulde haak `}` die `setup()` afsluit:
   ```javascript
   rect(90, 100, 20, 20); // x, y, breedte, hoogte
   ```
 - De takken kun je tekenen met een driehoek. Gebruik daarvoor `triangle()`:
   ```javascript
   triangle( 60,100, 100,10, 140,100 ); // links, top, rechts
   ```

#### Bekijk je eerste kerstboom

Klik op de afspeelknop. Zie je een driehoek met een rechthoek eronder?

#### Lees de coördinaten in P5.js 🖼️

Zoals je ziet gebruikt P5.js een **coördinatenstelsel** om vormen te tekenen op een bepaalde plek op het scherm. Dit zijn de belangrijkste punten om te begrijpen:

- Coördinaten worden weergegeven als `(x, y)`. `x` is de horizontale positie,`y` de verticale positie.
- Het **linkerbovenhoekpunt** van het venster is het beginpunt. De coördinaten van dit punt zijn `0,0`.
- **x** betekent 'zoveel pixels vanaf de linkerkant'. Hoe groter het getal voor x, des te verder naar rechts het is.
- **y** betekent 'zoveel pixels vanaf de bovenkant'. Hoe groter het getal voor y, des te verder naar beneden het is.

<!-- Als je deze `print()` toevoegt aan `draw()` dan zie je linksonderin de coördinaten van je muis als je die over je animatie beweegt:
```javascript
print("x:", mouseX, "  y:", mouseY);
``` -->

{{< vraag type="single" >}}
Je wilt de stam lager op de kaart zetten. Welk getal in `rect(90, 100, 20, 20)` maak je groter?

- [ ] Het eerste getal, 90
- [x] Het tweede getal, 100
- [ ] Het laatste getal, 20
{{< /vraag >}}

#### Maak de kerstboom een heel stuk groter! 🎄

 Maak de kerstboom bijna even hoog als het venster. Begin met de takken.

 - Een driehoek teken je door in `triangle()` de coördinaten op te geven van drie hoekpunten.
 - Om een mooie grote driehoek te tekenen moet je even zoeken naar de juiste getallen. Het is een kwestie van uitproberen. Verander dus de coördinaten voor de drie punten in ```triangle()```.
     ```javascript
     triangle( x,y, x,y, x,y );
     ```
 - Als je wil kun je je boom ook tekenen met drie overlappende driehoeken van verschillende grootte, door nog twee regels met ```triangle()``` toe te voegen.

#### Verplaats de stam 🪵

 - Om de rechthoek weer onder de driehoek te plaatsen verander je de eerste twee argumenten van `rect()`:
     - het eerste getal is `x`, het aantal pixels naar rechts
     - het tweede getal is `y`, het aantal pixels naar beneden.
     - Deze coördinaten zijn de **linkerbovenhoek** van de rechthoek.

 - Om de grootte van de rechthoek te veranderen pas je de laatste twee argumenten van `rect()` aan.
    ```javascript
    rect(x, y, breedte, hoogte);
    ```
<!-- verplaatsen van de rechthoek komt vóór de driehoek. eerst één set getallen aanpassen zodat ze zien wat het doet. -->

### Kleur je kerstkaart in 🌈
Geef nu je kerstboom wat kleur om er wat leven in te blazen!

#### Wat betekenen `fill()` en `stroke()`

- Met `fill(r, g, b)` geef je de vormen een kleur.
- `stroke(r, g, b)` bepaalt de randkleur.
- `strokeWeight()` maakt de rand dikker of dunner.

 Je kunt kleuren opgeven met een getal tussen 0 en 255. 255 betekent 'helemaal aan' en 0 betekent 'helemaal uit'. Dus als je bijvoorbeeld een vorm fel rood wil kleuren, dan zet je er een `fill()` boven met rood vol aan en groen en blauw op 0:
 ```javascript
  fill(255, 0, 0);
 ```

#### Probeer het

- Voeg dit toe na `background(0)` in de code:
  ```javascript
  stroke(255, 0, 0); // Rode randen
  strokeWeight(4); // Maak de randen dikker

  fill(255, 200, 255); // lichtroze
  ```

#### Ronde randen

- Als je dat mooier vindt, kun je `strokeJoin(ROUND);` gebruiken om de boom afgeronde randen te geven.
- Als je een vorm helemaal geen rand wil geven dan kun je er `noStroke();` boven zetten.

#### Speel met de kleuren

- Probeer andere getallen bij `fill()` (bijvoorbeeld bruin `fill(139, 69, 19);`).
- Geef de stam, de takken en de rand elk een andere kleur.
- Op de website <a href="https://rgbcolorpicker.com/" target="_blank">rgbcolorpicker.com</a> kun je gemakkelijk kleuren uitkiezen. Als je een Mac hebt, kun je de app Color Picker gebruiken.

### Voeg kerstballen toe! 🎅🔮
Laten we kerstballen toevoegen als je klikt met de muis.

#### Teken een kerstbal bij elke klik

Kopieer deze code onderaan je script.

```javascript
function mousePressed() {

  let r = random(255); // willekeurig rood
  let g = random(255); // willekeurig groen
  let b = random(255); // willekeurig blauw

  let grootte = random(10, 30); // willekeurige grootte

  fill(r, g, b); // Gebruik de random kleuren
  noStroke(); // Geen rand

  circle(mouseX, mouseY, grootte); // Teken een bal op de muispositie
}
```
(Zorg dat je deze code helemaal onderaan zet, dus ná de gekrulde haak `}` die de `draw()`-functie afsluit.)

#### Klik op de boom! 🌲

- Zie je hoe elke klik een kerstbal toevoegt?
- `mousePressed()` is een functie die P5.js uitvoert elke keer dat je op de muis klikt.
- De functie `random()` geeft een willekeurig getal tussen 0 en het nummer dat je opgeeft. Elke kerstbal krijgt dus andere mix van kleuren.
- Als je twee getallen opgeeft bij `random()` dan krijg je een willekeurig getal tussen die twee waarden. Op die manier zijn de kerstballen dus steeds een andere grootte, maar niet kleiner dan 10 pixels en niet groter dan 30.

{{< vraag type="multiple" >}}
Klik een paar keer op de boom. Welke eigenschappen van de kerstballen kiest de code met `random()`?

- [x] De kleur
- [x] De grootte
- [ ] De plek waar je klikt
{{< /vraag >}}

#### Goudkleurige rand? 🌟

 Als je de kerstballen een goudkleurige rand wil geven, vervang `noStroke()` dan door:
 ```javascript
 stroke(190,166,40);
 strokeWeight(3);
 ```

### Voeg een kerstwens toe! 🎁
Een kerstkaart is niet compleet zonder een kerstwens!

#### Schrijf je kerstwens met `text()`

- Voeg dit toe aan de `setup()` functie, **ná het tekenen van je kerstboom**:
  ```javascript
  noStroke();                    // geen rand
  textSize(30);                  // grootte van de letters
  fill(246, 246, 255);           // tekstkleur
  text("Fijne kerst!", 50, 50);  // Tekst en positie
  ```
 - (Als je deze regels bóven de `rect()`en `triangle()` zou zetten dan zou de kerstboom over je tekst heen kunnen vallen.)

#### Bekijk je kerstwens

Klik op de afspeelknop. Zie je de tekst bovenaan?

#### Maak de tekst groot en kleurig

 - Hoe groter het getal in `textSize();` des te groter de tekst groter. Maak je kerstwens lekker beeldvullend!
 - Verander de coördinaten in `text()` om de tekst in het midden van je kerstkaart te zetten. Gebruik `height/2` als de y-positie om de tekst automatisch in het midden van het venster te zetten.
 - Pas `fill()` aan om de kleur van de tekst wat meer kerstig te maken.

#### Gebruik een lettertype van Google Fonts! ✍🏼 𝒦ℰℛ𝒮𝒯

- We halen ons lettertype rechtstreeks van [Google Fonts](https://fonts.google.com/). Je hoeft niets te downloaden of te uploaden en je hebt geen account nodig.
- Maak helemaal bovenaan je script een variabele voor het lettertype:
   ```javascript
   let myFont;
   ```
- Verander de bestaande regel `function setup() {` in `async function setup() {`. Maak dus geen tweede `setup()`.
   ```javascript
   async function setup() {
   ```
- Zet direct onder `createCanvas()` deze regels om het lettertype **Agrave Pro** te laden en te gebruiken:
   ```javascript
   myFont = await loadFont("https://fonts.googleapis.com/css2?family=Agrave+Pro:wght@100..700&display=swap");
   textFont(myFont);
   ```
- `await` betekent: wacht tot het lettertype geladen is voordat je verdergaat. Daarvoor staat er `async` voor `function setup()`. Laat de code voor je boom en kerstwens eronder staan. Je hoeft geen `preload()` te maken.
- Klik op de afspeelknop. Zie je jouw kerstwens nu in het nieuwe lettertype? Als het niet lukt, controleer dan of je de hele link hebt overgenomen en of je internetverbinding werkt.

#### Probeer een ander lettertype

- Vervang de link in `loadFont()` bijvoorbeeld door deze link voor **Berkshire Swash**:
   ```text
   https://fonts.googleapis.com/css2?family=Berkshire+Swash&display=swap
   ```
- Klik opnieuw op de afspeelknop en vergelijk de letters. Welk lettertype past het beste bij jouw kaart?
- Bekijk meer lettertypen op [Google Fonts](https://fonts.google.com/). Vraag een mentor om te helpen de CSS-link voor jouw favoriete lettertype te vinden. Gebruik de link die met `https://fonts.googleapis.com/css2?family=` begint.

### Laat het sneeuwen! ❄️❄️❄️

Nu wordt het pas echt interessant. We gaan het laten sneeuwen, en daarvoor gaan we **objecten** gebruiken.

Het helpt als je een beetje de ruimte hebt om te programmeren, dus klik op **∨** naast 'clear' om het console-venster weg te klikken, en schuif het preview-venster wat verder naar rechts.

#### Wat is een object? 🛠️

 - Objecten zijn een manier om variabelen en functies bij elkaar te houden die bij één onderdeel in je programma horen. (In ons geval is dat een sneeuwvlok.)

#### Waarom gebruiken we objecten

 Een rondje tekenen is in P5.js heel makkelijk. Dat zag je net al bij de kerstballen. Om zo'n rondje als een sneeuwvlok naar beneden te laten gaan heeft hij een paar dingen nodig:
 - **eigenschappen**: Waar is de vlok? Hoe groot is hij?
 - **gedrag**: Wat kan de vlok doen? (Bijvoorbeeld vallen.)

 We kunnen variabelen maken om de x- en y-positie van dat rondje te onthouden en die positie elke keer dat `draw()` wordt uitgevoerd een klein beetje veranderen. Op die manier kunnen we rondjes naar beneden laten vallen.

 Dat is best eenvoudig, maar het wordt veel ingewikkelder als we een flinke sneeuwbui willen. Dan hebben we een **paar honderd sneeuwvlokken** nodig die allemaal een eigen positie, grootte en snelheid hebben. Daarvoor hebben we ook honderden variabelen nodig en die willen we niet één voor één klaarzetten want dat is veel te veel werk.

 Daarom gaan we voor elke sneeuwvlok een apart object maken, zodat elke sneeuwvlok zelf kan onthouden waar hij is en weet waar hij heen moet.

#### Maak een sjabloon voor je objecten

 - Een `class` is een soort **sjabloon**, in ons geval van hoe een sneeuwvlok eruitziet. We hoeven het sjabloon maar één keer te maken en dan kunnen we op basis daarvan heel veel objecten maken die hetzelfde zijn.

 - We noemen onze class 'Sneeuwvlok'. Zet hem helemaal onderaan in je script, dus ná de gekrulde haak van `mousePressed`:

   ```javascript
   class Sneeuwvlok {

     constructor() {
       this.startX = random(windowWidth);
       this.posX = this.startX;
       this.posY = 0;
       this.grootte = random(1, 5);
       this.valsnelheid = random(1, 5);
     }

   }
   ```
 - De `constructor` is een functie die alleen uitgevoerd wordt als een nieuw object wordt aangemaakt op basis van deze `class`.
 - In deze constructor zetten we variabelen klaar (in een `class` heten dat **attributen**). Dit zijn ze:
   - `startX` voor de startpositie; elke sneeuwvlok begint op een andere willekeurige horizontale plek tussen 0 en de breedte van het venster.
   - `posX` is steeds de horizontale positie. We kunnen straks de sneeuwvlok laten dwarrelen, maar hij begint op de startpositie.
   - `posY` is de verticale positie en die begint bovenaan, dus op 0.
   - `grootte` onthoud hoe groot deze sneeuwvlok is, en dat kan verschillen tussen 1 en 5 pixels breed.
   - `valsnelheid` wisselt ook tussen de 1 en 5 pixels, zodat de sneeuwvlokken niet allemaal even snel vallen.
 - `this.` voor elke variabele betekent 'we bedoelen de variabele van **dit** object'. We hebben tenslotte een heleboel sneeuwvlokken uit elkaar te houden!

#### Geef de class functies

 - Nu we attributen hebben gedefiniëerd voor onze sneeuwvlokken, gaan we functies toevoegen. Functies in een `class` worden **methoden** genoemd.
 - Met de methoden zorgen we dat de sneeuwvlokken ook iets kunnen doén, namelijk vallen. 😆
 - Zet de methoden `verplaats()` en `teken()` in de class, direct onder de gekrulde haak die de constructor afsluit:
   ```javascript
   verplaats() {
     this.posY += this.valsnelheid;
     this.posX += random(-2, 2);
   }

   teken() {
     fill(255);
     noStroke();
     circle(this.posX, this.posY, this.grootte);
   }
   ```
 - Elke keer dat `verplaats()` wordt aangeroepen, wordt de y-positie groter met het aantal in `this.valsnelheid`.
 - We verplaatsen `posX` twee pixels naar links of naar rechts om de sneeuw een beetje te laten dwarrelen.
 - Elke keer dat `teken()` wordt aangeroepen, wordt een witte cirkel (zonder rand) getekend op de positie `posX,posY` met de opgegeven grootte.

{{< vraag type="text" antwoord="posY" >}}
Welke eigenschap van de sneeuwvlok verandert om hem te laten vallen? Typ alleen de naam met dezelfde hoofdletters als in de code, zonder `this.`.
{{< /vraag >}}

#### Maak objecten op basis van de class

 - Helemaal bovenaan in je script zetten we een lijst klaar waar we nieuwe objecten aan toe kunnen voegen:
   ```javascript
   let sneeuwvlokken = [];
   ```
 - Nu kun je in `draw()` steeds opnieuw een nieuwe sneeuwvlok toevoegen aan de lijst:
   ```javascript
   sneeuwvlokken.push(new Sneeuwvlok());
   ```

#### Laat maar komen die sneeuwstorm

☃️

 - Om je sneeuwvlokken allemaal te laten zien, moeten we ze in `draw()` steeds opnieuw verplaatsen en tekenen. Dat doen we door met een for-loop alle objecten in de lijst af te gaan en de methoden van elk object aan te roepen:
   ```javascript
   for (let s = sneeuwvlokken.length - 1; s >= 0; s--) {

     sneeuwvlokken[s].verplaats();
     sneeuwvlokken[s].teken();

   }
   ```
 - De lus begint bij de laatste sneeuwvlok en telt terug naar 0. Dat is straks handig als we sneeuwvlokken uit de lijst gaan verwijderen.
 - Run je code maar eens!
 - Hé, maar nu zie je alleen maar strepen! Meer een soort natte sneeuw 😧 Dat kun je fiksen door bovenaan in `draw()` steeds opnieuw een nieuwe achtergrond te tekenen voordat je de sneeuwvlokken tekent:
   ```javascript
   background(0);
   ```
 - Run je code opnieuw! Mooier zo? (Het klopt dat de rest van de kerstkaart nu weg is, dat gaan we zo fiksen. 👩🏻‍💻)
 - Hoe kun je het harder laten sneeuwen? Er is een makkelijke manier om twee keer zo vaak een sneeuwvlok te maken...

{{< vraag type="single" >}}
Waarom verdwijnen de strepen als je aan het begin van elke `draw()` opnieuw de achtergrond tekent?

- [x] De nieuwe achtergrond bedekt de sneeuw van het vorige beeld.
- [ ] De achtergrond maakt de sneeuwvlokken kleiner.
- [ ] Elke sneeuwvlok stopt met bewegen.
{{< /vraag >}}

#### Sneeuw combineren met de rest van de kerstkaart ☃️

 - Nu hebben we er dus wel een probleem bij: de rest van de kerstkaart is verdwenen. Dat komt doordat we nu in `draw()` steeds de achtergrond opnieuw tekenen en alles dat we daarvoor getekend hebben uitwissen.
 - We gaan dat probleem oplossen door een plaatje te bewaren van onze kerstkaart, en die steeds opnieuw te tekenen vóórdat we de sneeuwvlokken tekenen.
 - Maak een variabele aan om het plaatje op op te slaan, helemaal bovenaan je script:
   ```javascript
   let kerstwens;
   ```

   In `setup()`, ná het tekenen van de kerstboom en kerstwens:
   ```javascript
   kerstwens = createGraphics(width, height);
   kerstwens.image(get(), 0, 0);
   ```
 - En in `draw()` laat je steeds opnieuw dat plaatje zien:
   ```javascript
   background(0); // deze regel mag je weer weghalen
   image(kerstwens, 0, 0);
   ```
 - Probeer het maar, als het goed is dan zie je nu de sneeuw over je kerstkaart heen!
 - De kerstballen zijn nog steeds niet te zien, omdat die niet bestonden toen we het plaatje van je kerstkaart maakten. Dat kun je oplossen door ze aan dat plaatje toe te voegen. Dat doe je door `kerstwens.` voor de functies te zetten in `mousePressed()`:
   ```javascript
     kerstwens.fill(r, g, b);
     kerstwens.stroke(190, 166, 40);
     kerstwens.strokeWeight(3);
     kerstwens.circle(mouseX, mouseY, grootte);
   ```

#### Waarom sneeuwt het steeds langzamer

 - Je ziet dat de animatie al gauw heel traag wordt. Dat komt doordat er in hoog tempo sneeuwvlokjes bij komen, ongeveer 60 per seconde (zo vaak wordt `draw()` uitgevoerd).

 - De lijst waar al die objecten in wordt bijgehouden, de variabele `sneeuwvlokken`, wordt dus ook steeds langer.

 - De oplossing voor dit probleem is een **if-statement**. Daarmee kun je P5.js een vraag laten stellen. In dit geval is die vraag: heeft de onderkant van een sneeuwvlok de onderkant van mijn kaart bereikt? Als het antwoord *ja* is dan halen we dat object uit de `sneeuwvlokken`-lijst.

 - We stoppen het if-statement in een nieuwe methode `sneeuwruimen()` in de class `Sneeuwvlok`:
   ```javascript
   sneeuwruimen() {
     if (this.posY >= height - this.grootte / 2) {
       this.posY = height - this.grootte / 2;
       return true;
     }
   }
   ```
 - `sneeuwruimen()` vertelt nu dus of het waar is dat dat sneeuwvlokje al gevallen is. Met `height - this.grootte / 2` zetten we het rondje precies op de grond. Zo blijft het straks zichtbaar als we de sneeuw laten liggen.
 - Nu kunnen we in de for-loop in `draw()` deze nieuwe methode aanroepen, direct na de regel met `teken()`. Dat ziet er dan zo uit:
   ```javascript
     for (let s = sneeuwvlokken.length - 1; s >= 0; s--) {
       sneeuwvlokken[s].verplaats();
       sneeuwvlokken[s].teken();

       let gevallen = sneeuwvlokken[s].sneeuwruimen();
       // als het vlokje gevallen is, verwijder het object dan uit de lijst
       if (gevallen == true) {
         sneeuwvlokken.splice(s, 1);
       }
     }
   ```
 - Doordat we achteruit door de lijst gaan, slaan we bij het verwijderen geen sneeuwvlokken over.
 - Werkt de animatie nu soepeler?

### Mooiere sneeuw! 🌨️

#### Sneeuw hoort te dwarrelen, toch

 - We laten de sneeuw nu een klein beetje dwarrelen met de `random`-functie, maar het ziet er veel mooier uit als je `noise()` gebruikt.
 - Voeg dit toe aan de constructor:
   ```javascript
   this.xoff = random(3000);
   ```
 - In `verplaats()`:
   ```javascript
   this.posX += random(-2, 2); // deze regel haal je weg
   this.posX = this.startX + map(noise(this.xoff), 0, 1, -250, 250);
   this.xoff += 0.002;
   ```
 - Je kunt de sneeuw wilder laten dwarrelen met een hogere waarde in de laatste regel, bijvoorbeeld 0.008.
 - Als je meer wil weten over hoe `noise()` werkt, kijk dan [deze video over Perlin noise](https://www.youtube.com/watch?v=Qf4dIN99e2w) van Daniel Shiffman (in het Engels, maar je kunt de automatische vertaling en ondertitels aanzetten). Je kunt ook de voorbeelden op [p5js.org](https://p5js.org/reference/p5/noise/) bekijken.

#### De sneeuw laten liggen

☃️

 - Eigenlijk heb je pas echt iets aan sneeuw als het lekker blijft liggen. Laten we zorgen voor een pak sneeuw op de boom, de letters en de grond!
 - Om te beginnen maken we een variabele aan, helemaal bovenaan ons script:
   ```javascript
   let paksneeuw;
   ```
 - In `setup()` vertellen we P5.js dat `paksneeuw` een plaatje moet worden met dezelfde afmetingen als ons venster:
   ```javascript
   paksneeuw = createGraphics(width, height);
   ```
 - Dat plaatje gaan we in `draw()` elke keer laten zien, nádat we het plaatje met de boom en de kerstwens hebben neergezet:
   ```javascript
     image(kerstwens, 0, 0); // deze staat er dus al
     image(paksneeuw, 0, 0); // deze komt er nu bij
   ```
 - In de functie `sneeuwruimen()` vragen we al of de sneeuwvlok de onderkant van de kaart heeft bereikt. Daar voegen we nu aan toe of de sneeuwvlok de boom of de tekst raakt.
 - Dat doen we op een heel slimme manier: we vragen met de functie `get()` aan P5.js wat de kleur is áchter de sneeuwvlok. Als dat géén zwart is, dan zal de sneeuwvlok wel iets geraakt hebben!
 - Voeg de volgende code toe ná het if-statement in `sneeuwruimen()`, maar nog binnen de methode:
   ```javascript
   let c = kerstwens.get(this.posX, this.posY);
   if (brightness(c) != 0) {
     return true;
   }
     ```
 - Als we in `draw()` zien dat de sneeuwvlok gevallen is, dan voegen we hem toe aan het plaatje dat we net gemaakt hebben:
   ```javascript
   paksneeuw.noStroke();
   paksneeuw.fill(255);
   paksneeuw.circle(sneeuwvlokken[s].posX, sneeuwvlokken[s].posY, sneeuwvlokken[s].grootte);
   ```
 - Dat doen we één regel boven de regel met `splice()`, want als we het object eenmaal verwijderd hebben dan weten we niet meer waar die vlok getekend moet worden.
 - Die hele for-loop ziet er dus nu zo uit:
   ```javascript
   for (let s = sneeuwvlokken.length - 1; s >= 0; s--) {
     sneeuwvlokken[s].verplaats();
     sneeuwvlokken[s].teken();

     let gevallen = sneeuwvlokken[s].sneeuwruimen();
     if (gevallen == true) {

       // voeg het gevallen vlokje toe aan het plaatje
       paksneeuw.noStroke();
       paksneeuw.fill(255);
       paksneeuw.circle(sneeuwvlokken[s].posX, sneeuwvlokken[s].posY, sneeuwvlokken[s].grootte);

       // verwijder vlokje uit de lijst
       sneeuwvlokken.splice(s, 1);

     }
   }
   ```
 - Probeer het maar! Als het goed is blijft de sneeuw nu liggen, omdat we de gevallen sneeuwvlokken steeds toevoegen aan het plaatje, en dat plaatje laten we elke keer opnieuw zien. Wacht even: zie je sneeuw op de boom, op de letters en onderaan de kaart?

## Uitdagingen

Gefeliciteerd! Je hebt een eigen kerstkaart-animatie gemaakt! 🎄✨

Hier zijn een paar optionele stappen die je kunt volgen om je kerstanimatie nog specialer te maken, en hem te delen met je familie en vrienden om de kerstvreugde te verspreiden! 🎁

---

### Deel je kerstkaart met familie en vrienden! 🥰

   Als je een account aanmaakt op [p5js.org](https://editor.p5js.org/signup) dan kun je je schets opslaan en hem aan anderen laten zien.

   - Klik rechtsbovenaan in het scherm van je animatie op 'sign up' om een account aan te maken.
   - Als dat gelukt is, sla dan je animatie op.
   Je kerstkaart krijgt dan een eigen weblink en die kun je naar familie en vrienden sturen!
   - Eventueel kun je je hele project ook kopiëren naar [Openprocessing.org](https://openprocessing.org/). Daar opent je kerstkaart zich beeldvullend en ook daar krijg je een weblink als je een account aanmaakt.
   - Voeg een extra kerstwens toe ('Groeten van ..').

### Laat een belletje klinken bij sneeuwvlokken 🔔

Wil je een vrolijk belgeluid horen als een sneeuwvlok op de grond valt? Hier is hoe je dat doet!

(Je hebt hiervoor een account nodig op [p5js.org](https://editor.p5js.org/signup). Klik rechtsbovenaan je script op 'sign up' als je niet al ingelogd bent. Sla anders deze stap over.)

1. **Download een belgeluid**:
   - Vind online een belgeluidje (zoek bijvoorbeeld op [bigsoundbank.com](https://bigsoundbank.com/) met het woord 'bel'). Het werkt het best als het een heel kort geluidje is.
   - Download het in MP3- of WAV-formaat.
   - Sla het geluidsbestand op op je computer (bijvoorbeeld als `bel.wav`).

2. **Voeg het geluid toe aan je project**:
   - Klik in je P5.js-editor op het pijltje onder de afspeelknop, dus naast 'sketch.js'. Je ziet nu de bestanden van je animatie. Klik op het pijltje naast **Sketch Files** bovenaan het lijstje en kies **Upload file**. Sleep je geluidsbestand naar het venster dat nu opent (of klik erop om een venster te openen waarmee je je bestand kunt zoeken).

3. **Laad en speel het geluid in je code**:
   - Maak een variabele klaar om je geluid in op te slaan, helemaal bovenaan je script:
        ```javascript
     let geluid;
     ```

   - Klik op het tandwiel rechtsboven (**Settings**) en kies **Library Management**. Controleer dat de versie van P5.js met `2.` begint en zet **p5.sound.js Add-on Library** op **On**. De **1.x Compatibility**-opties mogen uit blijven. Sluit daarna Settings.
   - Verander je bestaande `function setup() {` in `async function setup() {`, als je dat bij het lettertype nog niet gedaan hebt. Zet direct onder `createCanvas()` deze regel, met de naam van jouw geluidsbestand:
      ```javascript
      geluid = await loadSound('bel.wav');
      ```
   - Gebruik dezelfde `setup()` voor je lettertype, geluid en kerstkaart. Maak geen tweede `setup()` of `preload()`.
   - Je browser mag pas geluid maken nadat je zelf geklikt hebt. Voeg daarom bovenaan je bestaande `mousePressed()` deze regel toe en laat de code voor de kerstballen eronder staan:
      ```javascript
      userStartAudio();
      ```

   - Speel het geluid af als een sneeuwvlok ergens op valt door `geluid.play()` toe te voegen aan het if-statement in `draw()` dat checkt of een sneeuwvlok is gevallen:
     ```javascript
     geluid.play();
     ```

4. **Test je animatie**:
   - Run je code, wacht tot de kaart te zien is en klik op de kaart. Luister naar het belletje wanneer een sneeuwvlok op de boom, de letters of de onderkant valt. 🎵

5. **Iets minder vaak graag 🙄**
    - Ok dat zijn wel heel veel belletjes. Als je het belletje minder vaak wil horen, gebruik dan een if-statement met de `random()`-functie om bijvoorbeeld een kans van 1 op 200 te hebben dat het geluid te horen is:
      ```javascript
      // laat soms een geluidje horen
      if (random(200) < 1) {
        geluid.play();
      }
      ```

### Laat het aantal objecten zien
  - Als je het leuk vindt om te weten hoeveel sneeuwvlokken er steeds in beeld zijn, kun je als tekst laten zien hoeveel objecten er in de lijst met sneeuwvlokken staan. Zet deze code onderaan in `draw()`:
    ```javascript
    textFont('Arial');
    textSize(13);
    textAlign(RIGHT, TOP);
    noStroke();
    fill(255);
    text(sneeuwvlokken.length + " sneeuwvlokken", width - 5, 5);
    ```
  - Met een extra variabele kun je ook nog laten zien hoeveel sneeuwvlokken er in totaal zijn gevallen.

### Nog meer magie! ✨
- Laat een tekstje 'klik op mij' zien op de kerstboom zolang er nog niet geklikt is voor de kerstballen. Dit kun je doen met een extra variabele en een if-statement.
- Laat de sneeuw ook pas vallen als er geklikt is.
- Maak speciale kerstballen met verschillende vormen.
- Geef sommige sneeuwvlokken de eigenschap (dus met een extra variabele in het object) dat ze *niet* neerslaan op de boom of de tekst. Je kunt met een if-statement zorgen dat die vlokken voor de boom en de tekst langs zweven.
- Laat de hele tijd een kerstig achtergrondmuziekje spelen.
- Als je nog meer mooie dingen wil maken met P5.js dan kan dat natuurlijk! Zie onze andere [instructie voor P5.js](https://coderdojo-nijmegen.nl/instructies/p5.js-art/).

## Voorbeeld ##
Als je een voorbeeld wil zien dan kun je [mijn kerstkaart bekijken](https://editor.p5js.org/Jaap7M/sketches/vjVI0_XpC). Dit oudere voorbeeld gebruikt P5.js 1.x en `preload()`. Volg voor je eigen kaart met P5.js 2.x de laadstappen hierboven met `async` en `await`.

## Licentie
Deze instructies worden, net als alle andere instructies van CoderDojo Nijmegen, aangeboden onder een [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International Licentie](http://creativecommons.org/licenses/by-nc-sa/4.0/).
