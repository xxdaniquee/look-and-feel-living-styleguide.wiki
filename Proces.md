# Analyseren
Dit is een deel taak van sprint 4: Look and Feel. <br>
Wij maken screenshots van huisstijl onderdelen van De Hallen en deze verzamelen wij in de interface inventory op Miro.<br>
[Link naar Miro](https://miro.com/app/board/uXjVNPzrshI=/) <br><br>
![Interface inventory](https://github.com/xxdaniquee/look-and-feel-living-styleguide/assets/128936068/14b778bd-a2dd-45d1-bbc4-66861da2b632)

# ontwerpen 
Na de analysefase verzamelde ik de belangrijkste informatie en schetste ik het menu als ondersteuning van het bouwen. 
![Screenshot 2023-11-21 at 17 39 20](https://github.com/xxdaniquee/look-and-feel-living-styleguide/assets/128936068/1133757d-aaf4-44df-bfb0-3eecca4271ec)

# Bouwen
Na het schetsen ga ik de pagina bouwen met HTML en CSS. Er stond al een opzet klaar, dus daar ben ik mee begonnen.<br>
Ik heb dit aangepast naar mijn huisstijl en plaats al een aantal HTMl elementen waarvan ik zeker weet dat ik ze ga <br>
gebruiken, zoals header, sections, h1, p en footer. Vervolgens maak ik elke section compleet door content en<br>
CSS toe te voegen.

```
:root {
  /* COLORS */
  --white: #ffffff;
  --grey: #dfe4e5;
  --light-green: #d4e9db;
  --green: #46aa64;
  --dark-green: #2A633B;
  --button-green: #8AC59F;
  --blue: #0a3250;
  --dark-blue: #062026;
  --black: #111111;

  /* TRANSITION */
  --transition: 0.4s ease;
}

```
```
 <header>
        <p>Style guide</p>
        <img src="./assets/Logo/de_hallen_logo.png" alt="Logo van De Hallen">

      <nav>
          <ul>
              <li><a href="#logo">Logo</a></li>
              <li><a href="#Kleur">Kleur</a></li>
              <li><a href="#Typografie">Typografie</a></li>
              <li><a href="#icons">Icons</a></li>
              <li><a href="#buttons">Buttons</a></li>
              <li><a href="#Navigatie">Navigatie</a></li>
              <li><a href="#Formulieren">Formulieren</a></li>
           </ul>
        </nav>
    </header>
```

# Integratie

# Testen
> Lighthouse test <br>

![Screenshot 2023-11-21 at 18 07 58](https://github.com/xxdaniquee/look-and-feel-living-styleguide/assets/128936068/53fa375d-3016-4704-bfda-954203bd263d)



