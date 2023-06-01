We gaan samen in één Github repository werken, daarom vinden we het belangrijk om af te spreken hoe we omgaan met git commit messages en branches. Als we dit op dezelfde manier aanpakken blijft onze repo overzichtelijk en gestructureerd. Onze git strategy hebben we opgesplitst in git commit strategy en branching strategy.

## Commit strategy
Voor de commit messages gaan wij gebruik maken van gitmoji. Hiermee kunnen we een emoji voor het bericht zetten om aan te geven wat we precies hebben gedaan. Achter de emoji plaatsen we nog een stukje tekst. Dit kan er als volgt uit komen te zien:

```bash
🎉 Project setup 
```

De gitmoji's die wij gaan gebruiken en wat deze betekenen kun je hieronder lezen:

### Project:

🎉 Er is een nieuw project gestart

🚚 Verplaatsen van bestanden

✏️ Fixen van typos

📝 Toevoegen of updaten van documentatie

⚡ Performance verbeteren

✅ Toevoegen, updaten of testen geslaagd

🚀 Deploy website

### Code:

💡 Toevoegen of updaten van comments

♿ Verbeteren van accessibility 

♻️ Refactor code

🚧 Work in progress

✨ Introductie nieuwe feature

🐛 Fixed een bug

🔥 Code of bestanden verwijderd

🎨 Verbeteren van structuur/format van de code

### Styling:

💄 Toevoegen of verbeteren van UI en style files

📱 Werken aan responsive design

### Node.js:

📦 Toevoegen of updaten van packages

➕ Dependency toevoegen

➖ Dependency verwijderen

### Git:

🙈 Iets toevoegen of updaten aan .gitignore bestand

🔀 Mergen van branches

### Console.logs:

🔊 Console.logs toegevoegd of geüpdatet 

🔇 Console.logs verwijderd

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