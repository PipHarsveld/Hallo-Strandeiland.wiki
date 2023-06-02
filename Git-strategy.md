We gaan samen in één Github repository werken, daarom vinden we het belangrijk om af te spreken hoe we omgaan met git commit messages en branches. Als we dit op dezelfde manier aanpakken blijft onze repo overzichtelijk en gestructureerd. Onze git strategy hebben we opgesplitst in git commit strategy en branching strategy.

## Commit strategy
Voor de commit messages gaan wij gebruik maken van gitmoji. Hiermee kunnen we een emoji voor het bericht zetten om aan te geven wat we precies hebben gedaan. Achter de emoji plaatsen we nog een stukje tekst. Dit kan er als volgt uit komen te zien:

```bash
🎉 Project setup 
```

De gitmoji's die wij gaan gebruiken en wat deze betekenen kun je hieronder lezen:

### Project:

🎉 - `:tada:` - Er is een nieuw project gestart

🚚 - `:truck:` - Verplaatsen van bestanden

✏️ - `:pencil2:` - Fixen van typos

📝 - `:memo:` - Toevoegen of updaten van documentatie

⚡ - `:zap:` - Performance verbeteren

✅ - `:white_check_mark:` - Toevoegen, updaten of testen geslaagd

🚀 - `:rocket:` - Deploy website

### Code:

💡 - `:bulb:` - Toevoegen of updaten van comments

♿ - `:wheelchair:` - Verbeteren van accessibility 

♻️ - `:recycle:` - Refactor code

🚧 - `:construction:` - Work in progress

✨ - `:sparkles:` - Introductie nieuwe feature

🐛 - `:bug:` - Fixed een bug

🔥 - `:fire:` - Code of bestanden verwijderd

🎨 - `:art:` - Verbeteren van structuur/format van de code

### Styling:

💄 - `:lipstick:` - Toevoegen of verbeteren van UI en style files

📱 - `:iphone:` - Werken aan responsive design

### Node.js:

📦 - `:package:` - Toevoegen of updaten van packages

➕ - `:heavy_plus_sign:` - Dependency toevoegen

➖ - `:heavy_minus_sign:` - Dependency verwijderen

### Git:

🙈 - `:see_no_evil:` - Iets toevoegen of updaten aan .gitignore bestand

🔀 - `:twisted_rightwards_arrows:` - Mergen van branches

### Console.logs:

🔊 - `:sound:` - Console.logs toegevoegd of geüpdatet 

🔇 - `:mute:` - Console.logs verwijderd

## Branching strategy
Dan is het ook handig om wat afspraken over de branch namen te maken die we gaan gebruiken, zodat we niet allemaal random namen in ons project hebben. Daarom willen we voor het maken van de verschillende ideeën en uiteindelijk voor de verschillende features branches aanmaken. Dit gaan we als volgt doen.

Voor de verschillende ideeën waar we een opzet je voor gaan maken maken we de branches als volgt aan:

```bash
git checkout -b functionality-naamidee
```

Dan voor de features die we gaan maken:

```bash
git checkout -b feature-naamfeature
```

Wanneer we ons hieraan houden kunnen we makkelijk de juiste branches vinden en blijven we consistent in ons project.