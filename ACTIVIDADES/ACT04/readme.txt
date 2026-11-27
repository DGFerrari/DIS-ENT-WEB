============================================================
ACTIVITAT 4: GALERIA INSTAGRAM AMB CSS GRID
============================================================

CONTINGUT D'AQUESTA CARPETA:
----------------------------
- galeria.html: Estructura HTML completa de la galeria Instagram
- styles.css: Fitxer CSS amb comentaris guia (a completar)
- README.txt: Aquest fitxer amb instruccions


OBJECTIU DE L'ACTIVITAT:
-------------------------
Crear una galeria estil Instagram per al teu restaurant utilitzant
CSS GRID per organitzar les fotos en un layout de 4 columnes
responsive, amb fotos destacades que ocupen més espai (2x2).


ABANS DE COMENÇAR:
-------------------
1. Completa CSS Grid Garden (mínim fins al nivell 20):
   https://cssgridgarden.com/#ca

2. Llegeix la guia de CSS-Tricks sobre Grid:
   https://css-tricks.com/snippets/css/complete-guide-grid/

3. Revisa els recursos de l'enunciat

4. Repassa Flexbox (l'usaràs per nav, filtres, overlay)


PASSOS A SEGUIR:
----------------

FASE 1: PREPARACIÓ 
  - Obre galeria.html i personalitza tots els textos [entre corxets]
  - Canvia les descripcions de les fotos amb el teu restaurant
  - Ajusta les categories segons el teu tipus de restaurant
  - Copia el link de Google Fonts de les Act 2/3 al <head>

FASE 2: VARIABLES CSS 
  - Obre el styles.css de l'Activitat 2 o 3
  - Copia tot el bloc :root { ... } amb les teves variables
  - Enganxa-les al styles.css de l'Act 4
  - Verifica que els colors i fonts són correctes

FASE 3: NAVEGACIÓ I HERO 
  - Tasca 2: Navegació amb Flexbox (reutilitzar Act 2/3)
  - Tasca 3: Hero section amb Flexbox
  - Tasca 4: Filtres amb Flexbox

FASE 4: GALERIA AMB CSS GRID 
  - Tasca 5: Grid principal (4 columnes, gap) 
  - Tasca 6: Fotos destacades (grid-column/row span 2) 

FASE 5: OVERLAY I EFECTES 
  - Tasca 7: Overlay amb informació (hover effect)

FASE 6: RESPONSIVE 
  - Tasca 8: Media queries (4→3→2→1 columnes)
  - Prova amb DevTools en diferents mides



ESTRUCTURA HTML PROPORCIONADA:
-------------------------------
- Header amb navegació (reutilitzar de Act 2/3)
- Hero section (títol + descripció)
- Filtres de categoria (5 botons)
- Galeria amb 20 fotos:
  - 3 fotos destacades 2x2 (classe .destacada)
  - 17 fotos normals 1x1
- Overlay amb likes, comentaris i descripció
- Footer amb info i xarxes socials

Categories: plats (9), ambient (5), equip (3), events (2), altres (1)


ELEMENTS HTML CLAU:
-------------------
Classes importants per estilitzar:
- nav, .logo, .nav-menu
- .hero
- .filters-section, .filters, .filter-btn
- .galeria-section, .galeria-grid (aquí apliques Grid!)
- .galeria-item (cada foto)
- .galeria-item.destacada (fotos 2x2) 
- .placeholder (emoji si no tens imatge)
- .galeria-overlay (apareix en hover)
- .overlay-stats, .overlay-description
- footer, .footer-content


PROPIETATS CSS GRID CLAU:
--------------------------
Contenidor grid (.galeria-grid):
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 15px;

Fotos destacades (.galeria-item.destacada):
  grid-column: span 2;     Ocupa 2 columnes
  grid-row: span 2;        Ocupa 2 files

Responsive (media queries):
  @media (max-width: 1200px) {
    grid-template-columns: repeat(3, 1fr);  // 3 columnes
  }
  
  @media (max-width: 768px) {
    grid-template-columns: repeat(2, 1fr);  // 2 columnes
  }
  
  @media (max-width: 480px) {
    grid-template-columns: 1fr;  // 1 columna
  }


DIFERÈNCIES AMB FLEXBOX (Activitat 3):
---------------------------------------
FLEXBOX (Act 3):
  - 1 dimensió (fila O columna)
  - Ideal per: nav, filtres, overlay
  - justify-content, align-items

CSS GRID (Act 4):
  - 2 dimensions (files I columnes alhora)
  - Ideal per: galeries, layouts complexos
  - grid-template-columns, grid-column, grid-row

NO SÓN ENEMICS! Els combines:
  - Grid per la galeria principal
  - Flexbox per nav, filtres i overlay

CONSELLS IMPORTANTS:
--------------------
- Grid Inspector: Obre DevTools (F12), inspecciona .galeria-grid,
  veuràs un botó "grid" que mostra les línies del grid
- Comença pel bàsic: primer aconsegueix 4 columnes iguals
- Després afegeix les fotos destacades amb span
- Prova CONSTANTMENT amb DevTools responsive mode
- aspect-ratio: 1/1 és clau per mantenir fotos quadrades
- gap és molt millor que margins
- span 2 vol dir "ocupa 2 espais"
- Combina Grid (galeria) + Flexbox (nav, filtres, overlay)


RECURSOS ÚTILS:
---------------
Teoria:
- CSS-Tricks Grid Guide: https://css-tricks.com/snippets/css/complete-guide-grid/
- MDN CSS Grid: https://developer.mozilla.org/es/docs/Web/CSS/CSS_Grid_Layout
- Grid by Example: https://gridbyexample.com/

Pràctica:
- CSS Grid Garden: https://cssgridgarden.com/#ca
- Grid Generator: https://cssgrid-generator.netlify.app/

Validadors:
- HTML: https://validator.w3.org/
- CSS: https://jigsaw.w3.org/css-validator/

DevTools:
- Obre amb F12
- Mode responsive: Ctrl+Shift+M
- Grid Inspector: Botó "grid" al inspector


ERRORS COMUNS:
--------------
- Oblidar display: grid al contenidor
- Usar grid-column sense span: usa span 2, no 1/3
- No definir grid-template-columns (no veuràs columnes)
- Confondre Grid amb Flexbox (són diferents!)
- No provar en mòbil (sempre prova responsive!)
- Oblidar aspect-ratio i les fotos es deformen
- Usar marges en lloc de gap
- No copiar les variables CSS de les activitats anteriors


PREGUNTES FREQÜENTS:
--------------------
P: Puc usar Flexbox en lloc de Grid per la galeria?
R: NO. Grid és obligatori per la galeria. Però SÍ uses Flexbox
   per nav, filtres, overlay, etc.

P: Com faig que una foto ocupi 2x2?
R: Afegeix la classe .destacada a l'HTML:
   <div class="galeria-item destacada">
   I al CSS:
   .destacada { grid-column: span 2; grid-row: span 2; }

P: He de posar imatges reals?
R: Opcional. Pots deixar els emojis (placeholders) o afegir imatges.

P: Quantes fotos destacades mínim?
R: L'HTML ja té 3 fotos .destacada (recomanat mínim).

P: Com sé si estic usant Grid correctament?
R: Obre DevTools, inspecciona .galeria-grid. Si té display: grid,
   veuràs un botó "grid" que mostra les línies.

P: Puc fer fotos de diferents mides (1x2, 2x1)?
R: Sí! Experimenta amb diferents valors de span.

P: Hi ha buits estranys al grid?
R: Normal si no tens suficients fotos. Afegeix més fotos o prova
   grid-auto-flow: dense;

P: L'overlay no funciona en mòbil?
R: En mòbil no hi ha hover. Usa :active o mostra sempre part
   de la info.


CONCEPTE CLAU:
--------------
Grid és per LAYOUTS 2D (files I columnes)
Flexbox és per LAYOUTS 1D (fila O columna)

Grid organitza l'ESPAI
Flexbox organitza els ELEMENTS

Grid: "Vull 4 columnes iguals i que aquest element ocupi 2x2"
Flexbox: "Vull aquests elements en fila, centrats, amb espai entre ells"

Els uses JUNTS en projectes reals!


LLIURAMENT:
-----------
Carpeta comprimida amb:
  - galeria.html (personalitzat)
  - styles.css (completat amb Grid)
  - document_reflexiu.pdf

Nom del zip: Cognom_Nom_Act4_Grid.zip

============================================================
Que gaudeixes creant amb CSS Grid! 
Grid és una de les eines més potents de CSS modern!
============================================================