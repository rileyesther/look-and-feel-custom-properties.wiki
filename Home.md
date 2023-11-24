
## Levenscyclus van Websiteontwikkeling en Implementatie van Custom Properties

Hey daar! 👋 Ik ga je meenemen door de levenscyclus van het ontwikkelen van onze geweldige website en het implementeren van custom properties.

## 1. **Plannen van het Ontwerp:**
Voordat ik de code indook, heb ik eerst de Living Styleguide geanalyseerd. Elementen zoals kleuren, lettertypen en lay-out die zouden profiteren van custom properties werden geïdentificeerd. In dit project richt ik me op primaire, secundaire en accentkleuren.

## 2. **Opzetten van Custom Properties:**
In de `:root` selector van mijn CSS-bestand heb ik de custom properties gedefinieerd. Ik heb gekozen voor `--primary-color`, `--secondary-color`, en `--accent-color` om mijn kleurenschema te vertegenwoordigen. Hierdoor kan ik gemakkelijk een consistente uitstraling behouden.

```css
:root {
  --primary-color: #4285F4;
  --secondary-color: #34A853;
  --accent-color: #EA4335;
  --font-family: 'Arial', sans-serif;
}
```

## 3. **Structureren van de HTML:**
Ik heb de HTML gestructureerd met een header met navigatie, een hoofd inhouds gebied, een zijbalk en een voettekst. De navigatie heeft nu een overzichtelijke lijst met links. Ook heb ik spaties tussen het stukje code van de header en main bijvoorbeeld zodat het wat makkelijker leest.
Ik heb mijn code in een semantische vorm geschreven zodat dat ook wat meer overzicht geeft.

```html
<header>
  <h1>Welkom op onze website</h1>
  <nav>
    <ul class="nav-list">
      <li><a href="#">Home</a></li>
      <li><a href="#">Over ons</a></li>
      <li><a href="#">Diensten</a></li>
      <li><a href="#">Contact</a></li>
    </ul>
  </nav>
</header>
```

## 4. **Toepassen van Custom Properties in CSS:**
Nu komt het leuke gedeelte! Ik heb de custom properties gebruikt in mijn CSS-bestand om consistente stijling toe te passen. Bijvoorbeeld, de achtergrondkleur van de header gebruikt nu `var(--primary-color)`.

```css
header {
  background-color: var(--primary-color);
  color: white;
  text-align: center;
  padding: 1em;
}
```

## 5. **Een Beetje Flair Toevoegen:**
Ik besloot een complementair kleurenpalet toe te voegen om de visuele aantrekkingskracht te vergroten. De `--accent-color` geeft nu een vleugje rood aan de navigatielinks.

```css
.nav-list a {
  text-decoration: none;
  color: var(--accent-color);
}
```

## 6. **Review en Documentatie:**
Na het voltooien van de implementatie heb ik de site beoordeeld om ervoor te zorgen dat alles eruitziet en zich gedraagt zoals verwacht. Daarnaast heb ik de custom properties en hun gebruik gedocumenteerd in de projectwiki.

Dat is alles! ik heb nu een strakke website met een consistent kleurenschema dankzij custom properties! 😊✨
```
