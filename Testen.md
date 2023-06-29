Om te zorgen dat onze website zo toegankelijk mogelijk is hebben we vier verschillende testjes gedaan. Zo heeft Ine het kleurencontrast op de website en toetsenbord toegankelijkheid (tabben) gecontroleerd en heeft Pip met een screenreader de website doorlopen en een lighthouse controle gedaan. Hieronder zie je per test onze resultaten en verbeteringen.

## Contrast controleren
Doormiddel van een extensie heb ik het contrast per pagina gecheckt, daar kwamen de volgende punten uit:

**Formulier pagina:**

* De kleuren blauw op wit - button dialog
* De kleuren wit op blauw - wens aanmaken button
* Grijze tekst moet donkerder #595959 - tekst onder labels

**Overzicht pagina:**

* Filterbar alles wat grijs is moet donkerder
* Button deel een wens wit op blauw
* Cijfers hoeveel steunners, helpers en trekkers

**Detail pagina wens:**

* De extra tekst onder de personen, zoals ondernemer
* De buttons wit op blauw

Op de **detail pagina** van een persoon was het contrast helemaal goed.

Deze punten heb ik allemaal opgelost behalve de buttons met de kleur blauw op wit en wit op blauw. De tekst kan wel zwart, maar dat ziet er helaas niet echt mooi uit. Daarom heb ik het voor nu zo gelaten dan kan de opdrachtgever zelf kiezen wat hij liever heeft.

## Toetsenbord toegankelijkheid

Ik ben met tab door de gehele website gegaan en hier zag ik een aantal punten uit:

* De wishcards kregen geen outline wanneer deze gefocust waren
* Je tabt uit de dialog

Het punt dat er geen outline op de wishcards kwam is opgelost. Om er voor te zorgen dat je in de dialog blijft wanneer je tabt, kunnen we helaas niet meer oplossen, omdat er geen tijd meer voor is.

## Screenreader test
Er kwamen een aantal interessante punten uit deze test die ik meteen heb aangepast:
- De taal van de website staat op engels, je hoort nu telkens "voer engels in". Dit heb ik opgelost door in index.hbs de language te veranderen naar nederlands: `<html lang="nl">`
- De iconen onderin de wishcards hebben geen alttekst, waardoor alleen de nummers worden opgelezen. Door aan elk icoon een alt tekst toe te voegen als "Aantal helpers", weet de gebruiker met een screenreader ook wat het getal betekend.
- De alt tekst op de afbeelding van de cards is: Afbeelding die hoort bij de wens [Titel van de wens], meteen daarna wordt de naam van de wens opgelezen. Hierdoor krijg je dus "Afbeelding die hoort bij Sport voor iedereen, Sport voor iedereen. Dat is onprettig en de alt tekst van de afbeelding heeft op die manier weinig toegevoegde waarde dus heb ik besloten dat het beter is als de alt tekst van die afbeeldingen leeg zijn.


## Lighthouse controle
Om te kijken of we genoeg rekening hebben gehouden met prestatie en toegankelijkheid, heb ik op elke pagina een lighthouse test uitgevoerd. Dit zijn de resultaten.

### Overview page
![image](https://github.com/PipHarsveld/Hallo-Strandeiland/assets/54938035/5f2d9297-e61d-436b-908a-f3d4f6be4d28)

Opzich zijn dit prima resultaten, maar ik ben de lijst toch even doorgelopen om te kijken of er dingen waren die verbeterd kunnen worden. De volgende punten heb ik toen nog verbeterd:
- Naam gegeven aan button waarbij dat nog ontbrak
- De overview page miste een h2. Ik heb nu alle h3 op die pagina vervangen door h2 om de structuur te verbeteren
- Tekst toegevoegd aan de labels van de layoutbuttons, zodat mensen met een screenreader weten wat ze kunnen verwachten van de buttons.

Na deze veranderingen is dit de score op lighthouse:

![image](https://github.com/PipHarsveld/Hallo-Strandeiland/assets/54938035/9cf97886-3b4a-4af4-8c4d-2538a36af9be)

Er staan nog een aantal feedbackpunten om de score omhoog te brengen. Zo zijn de afbeeldingen van een groot formaat, maar helaas kunnen wij daar niets aan doen omdat de gebruikers zelf foto's uploaden. Ook is het beter om de afbeeldingen in webP formaat te hebben, maar ook hiervoor geldt dat de gebruikers zelf de afbeeldingen uploaden. De score die we nu hebben gehaald is volgens ons dan ook de hoogst haalbare score.

### Detail wens page
![image](https://github.com/PipHarsveld/Hallo-Strandeiland/assets/54938035/db35f1bd-f12d-45eb-ae22-1f1387f2f432)


### Detail persoon page
![image](https://github.com/PipHarsveld/Hallo-Strandeiland/assets/54938035/269b4729-3d14-4455-88f7-f2c28f32dfdc)


### Wens aanmaken page
![image](https://github.com/PipHarsveld/Hallo-Strandeiland/assets/54938035/4222214d-ee0c-4c64-a997-8f1ee556dafb)

