### de side bar

bij het bouwen hebben wij al een stukje code voor elk plaatje gekregen (zie analyse) 
er is ook een style.css die gelinked staat aan elk html bestand

![Schermafbeelding 2023-10-05 102959](https://github.com/J3SS3HVA/layout-in-css/assets/144009667/d0ed4d8e-d0a1-4834-ac84-2be8b072b193)

## code

hier is een stuk code van basic 1 waar ik de body (parent) een bepaalde styling heb gegeven die ervoor zorgt dat hij er hetzelfde uitziet als het plaatje

In de body heb ik de volgende highlights:
 - grid-template-columns: 1fr 1fr 1fr 1fr; Maakt 4 collumns die allemaal gelijk zijn, 100 /4 = 25% breed per collumn

 - grid-template-rows: [row1-start] 25% [row1-end] 60% [third-line] auto [last-line]; Hier heb ik 3 rows gemaakt waarbij elke rij word 
   aangegeven hoe hoog elke row word. De auto betekent dat hij de rest overneemd van wat er van de page over is

 - In grid areas word aangegeven waar elke child element moet komen. aantal childs van links naar rechts en boven naar onder hangt af 
   van hoeveel rows en collumns er zijn 


``` css
    * {
        box-sizing: border-box;
      }
      :root {
        font-size: min(calc(1em + 1vw), 4em);
      }
      body {
        min-height: 100vh;
        font-family: sans-serif;
        display: grid;
        grid-template-columns: 1fr 1fr 1fr 1fr;
        grid-template-rows: [row1-start] 25% [row1-end] 60% [third-line] auto [last-line];
        grid-template-areas:
          "header header header header"
          "nav main main main"
          "footer footer footer footer";
        gap: 20px;
      }
      body > * {
        min-height: 1em;
      }
      header {
        background: cyan;
        grid-area: header;
      }
      header > h1 {
        margin: 0;
      }
      nav {
        background: magenta;
        grid-area: nav;
      }
      main {
        background: yellow;
        grid-area: main;
      }
      footer {
        background: black;
        color: white;
        grid-area: footer;
      }
```

