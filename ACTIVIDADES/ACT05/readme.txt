============================================================
ACTIVITAT 5: SISTEMA DE RESERVES AMB BOOTSTRAP
============================================================

CONTINGUT D'AQUESTA CARPETA:
----------------------------
- reserves.html: Pàgina amb estructura HTML (sense classes Bootstrap)
- reserves.css: CSS personalitzat opcional (tot comentat)
- README.txt: Aquest fitxer amb instruccions


*** IMPORTANT: ORGANITZACIO DEL PROJECTE ***
---------------------------------------------------

AQUESTA ACTIVITAT ES INDEPENDENT DE LES ANTERIORS!

CREA UNA CARPETA NOVA SEPARADA:

  Cognom_Nom_Act5_Bootstrap/
  - reserves.html
  - reserves.css
  - document_reflexiu.pdf

NO AFEGEIXIS aquesta pagina al projecte de les activitats 2, 3 o 4.
NO MESCLIS fitxers de diferents activitats.
CADA ACTIVITAT ES UN PROJECTE SEPARAT.

PERO SI QUE POTS REUTILITZAR per coherencia visual:
  - Variables CSS del :root (copia-les de l'Act 2 al reserves.css)
  - Link de Google Fonts (copia'l del head de l'Act 2)
  - Colors i tipografia del teu restaurant
  - Codi HTML de seccions reutilitzables de les activititats anteriors.


OBJECTIU DE L'ACTIVITAT:
-------------------------
Crear un sistema de reserves per al teu restaurant utilitzant
BOOTSTRAP 5 per accelerar el desenvolupament i obtenir un
resultat professional ràpidament.


ABANS DE COMENÇAR:
-------------------
1. Llegeix la documentació de Bootstrap 5:
   https://getbootstrap.com/docs/5.3/getting-started/introduction/

2. Explora el Bootstrap Cheat Sheet:
   https://bootstrap-cheatsheet.themeselection.com/

3. Revisa els exemples oficials:
   https://getbootstrap.com/docs/5.3/examples/

4. Repassa conceptes de les activitats anteriors:
   - CSS Variables (Act 2)
   - Flexbox (Act 3)  
   - Grid (Act 4)


FITXER RESERVES.HTML:
---------------------
El fitxer HTML conte l'estructura SENSE classes Bootstrap:
- Bootstrap 5 CDN enllachat (CSS i JS)
- Estructura HTML completa (navbar, hero, cards, form, modal, footer)
- Scripts de validacio i confirmacio JA PROPORCIONATS
- Comentaris TODO amb les classes que has d'afegir

LA TEVA FEINA (IMPORTANT!):
1. AFEGIR CLASSES BOOTSTRAP a tots els elements (segueix els TODO)
2. Personalitzar els textos amb el teu restaurant
3. Fer funcionar la navbar (classes navbar-*)
4. Aplicar grid a cards i footer (row, col-*)
5. Estilitzar formulari (form-control, form-label...)
6. Fer funcionar el modal (classes modal-* i data-bs-*)
7. (OPCIONAL) Personalitzar colors amb reserves.css
8. Assegurar que tot es responsive


FITXER RESERVES.CSS:
--------------------
Aquest fitxer conté CSS personalitzat OPCIONAL per:
- Canviar colors de Bootstrap (variables CSS)
- Personalitzar tipografia (fonts de les Act 2-4)
- Millorar animacions i transicions
- Mantenir coherència visual amb activitats anteriors

ESTÀ TOT COMENTAT! Descomen ta el que vulguis usar.

PER MANTENIR COHERÈNCIA AMB LES ACTIVITATS ANTERIORS:
1. Obre el styles.css de l'Activitat 2
2. Copia tot el bloc :root { ... } amb les teves variables
3. Enganxa'l al reserves.css (està preparat amb una secció per això)
4. Descomen ta i ajusta si cal


COMPONENTS BOOTSTRAP UTILITZATS:
---------------------------------
- Navbar (navbar, navbar-expand-lg, navbar-toggler)
- Grid (container, row, col-*, g-4)
- Cards (card, card-body, card-title, h-100, shadow)
- Badges (badge, bg-success, bg-warning, bg-danger)
- Buttons (btn, btn-primary, btn-lg, w-100)
- Forms (form-control, form-label, form-select, form-check)
- Modal (modal, modal-dialog, modal-content)
- Alerts (alert, alert-success, alert-dismissible)
- Utilities (m-*, p-*, text-*, bg-*, d-flex)


SISTEMA DE GRID DE BOOTSTRAP:
------------------------------
Bootstrap divideix l'espai en 12 columnes:

Exemples:
- col-12 = 12/12 (100% de l'ample)
- col-6  = 6/12 (50% de l'ample)
- col-4  = 4/12 (33.33% de l'ample)
- col-3  = 3/12 (25% de l'ample)

Responsive:
- col-12 col-md-6 col-lg-4
  → Mòbil: 100% | Tablet: 50% | Desktop: 33.33%

Breakpoints:
- (sense prefix) = Totes les mides
- sm = ≥576px (mòbil horitzontal)
- md = ≥768px (tablet)
- lg = ≥992px (desktop)
- xl = ≥1200px (desktop gran)
- xxl = ≥1400px (desktop molt gran)


UTILITIES DE BOOTSTRAP:
------------------------
Espaiat (Margin i Padding):
- m-3 = margin 1rem a tots els costats
- mt-5 = margin-top 3rem
- p-4 = padding 1.5rem
- px-3 = padding left i right 1rem
- py-5 = padding top i bottom 3rem
- mb-0 = margin-bottom 0

Mides: 0, 1, 2, 3, 4, 5
0 = 0, 1 = 0.25rem, 2 = 0.5rem, 3 = 1rem, 4 = 1.5rem, 5 = 3rem

Colors:
- text-primary, text-success, text-danger, text-muted
- bg-primary, bg-light, bg-dark
- btn-primary, btn-secondary, btn-success

Text:
- text-center, text-start, text-end
- fw-bold, fw-normal (font-weight)
- fs-1 a fs-6 (font-size)

Display:
- d-none, d-block, d-flex
- d-md-block (visible només en md i més gran)

Flexbox:
- d-flex, justify-content-between, align-items-center


PASSOS PER COMPLETAR L'ACTIVITAT:
----------------------------------

PAS 1: Navbar
  - Afegeix classes: navbar, navbar-expand-lg, navbar-dark, bg-dark
  - Contenidor: container
  - Logo: navbar-brand, fw-bold
  - Boto hamburguesa: navbar-toggler, navbar-toggler-icon
  - Afegeix data-bs-toggle="collapse" data-bs-target="#navbarNav"
  - Contenidor links: collapse, navbar-collapse
  - Llista: navbar-nav, ms-auto
  - Items: nav-item, nav-link, active
  - Prova que funciona en mobil!

PAS 2: Hero Section 
  - Section: bg-primary, text-white, text-center, py-5
  - Contenidor: container
  - Titol: display-3, fw-bold, mb-3
  - Paragraf: lead, mb-4
  - Boto: btn, btn-light, btn-lg
  - Afegeix data-bs-toggle="modal" data-bs-target="#reservaModal"

PAS 3: Cards amb Grid
  - Section: py-5
  - Contenidor: container
  - Titol: text-center, mb-5
  - Grid contenidor: row, g-4
  - Cada card contenidor: col-12, col-md-6, col-lg-4
  - Card: card, h-100, shadow
  - Card cos: card-body
  - Header card: d-flex, justify-content-between, align-items-center, mb-3
  - Titol: card-title, mb-0
  - Badge: badge, bg-success (o bg-warning, bg-danger)
  - Text: card-text, text-muted
  - Preu destacat: fw-bold, text-success (o text-warning, text-danger)
  - Boto: btn, btn-primary, w-100 (o btn-secondary si disabled)

PAS 4: Formulari
  - Section: bg-light, py-5
  - Titol: text-center, mb-4
  - Paragraf: text-center, text-muted, mb-5
  - Grid: row, justify-content-center
  - Columna: col-md-8, col-lg-6
  - Card: card, shadow
  - Card body: card-body, p-4
  - Form: needs-validation
  - Camps: mb-3
  - Labels: form-label
  - Inputs: form-control
  - Select: form-select
  - Checkbox contenidor: mb-3, form-check
  - Checkbox input: form-check-input
  - Checkbox label: form-check-label
  - Missatges error: invalid-feedback
  - Asteriscs: text-danger
  - Boto: btn, btn-primary, w-100, btn-lg

PAS 5: Modal
  - Modal: modal, fade
  - Dialog: modal-dialog, modal-dialog-centered
  - Content: modal-content
  - Header: modal-header, bg-primary, text-white
  - Titol: modal-title
  - Boto tancar: btn-close, btn-close-white, data-bs-dismiss="modal"
  - Body: modal-body, p-4
  - Camps form igual que abans (form-control, form-label...)
  - Row per data/hora: row + col-md-6, mb-3
  - Alert: alert, alert-info, mb-0
  - Footer: modal-footer
  - Botons: btn btn-secondary (cancel·lar), btn btn-primary (confirmar)
  - Afegeix data-bs-dismiss="modal" al boto cancel·lar

PAS 6: Footer
  - Footer: bg-dark, text-white, py-5, mt-5
  - Contenidor: container
  - Grid: row, g-4
  - Columnes: col-md-4
  - Titols: mb-3
  - Text: text-white-50
  - Llistes: list-unstyled
  - Items llista: mb-2
  - Xarxes: text-white, me-3, fs-4
  - Separador: my-4, bg-white, opacity-25
  - Copyright: text-center, text-white-50, mb-0

PAS 7: Textos
  - Canvia [Nom Restaurant] pel teu restaurant
  - Personalitza horaris de disponibilitat
  - Ajusta horari del footer
  - Canvia contacte

PAS 8: Prova tot
  - Navbar: hamburguesa funciona?
  - Hero: boto obre modal?
  - Cards: es veuen be? Responsive?
  - Formulari: validacio funciona?
  - Modal: s'obre i es tanca?
  - Footer: grid responsive?

PAS 9: Personalitzacio (opcional)
  - Obre reserves.css
  - Descomenta variables CSS
  - Copia colors Act 2
  - Descomenta tipografia
  - Prova animacions


COMPONENTS QUE NECESSITEN JAVASCRIPT:
--------------------------------------
- Navbar collapse (hamburguesa)
- Modal (obrir i tancar)
- Alert dismissible (boto X per tancar)
- Validacio de formularis

TOT AIXO JA ESTA IMPLEMENTAT!
El JavaScript esta al final del reserves.html.


COM FUNCIONA EL MODAL:
----------------------
1. Botó amb data-bs-toggle="modal" i data-bs-target="#id"
2. Modal amb id="reservaModal"
3. Bootstrap JS fa la màgia
4. Script confirmarReserva() crea alert de confirmació


COM FUNCIONA LA VALIDACIÓ:
---------------------------
1. Form amb classe "needs-validation"
2. Inputs amb atribut "required"
3. Divs amb classe "invalid-feedback" (missatges d'error)
4. Script al final activa validació HTML5
5. Classe "was-validated" mostra errors


CHECKLIST ABANS DE LLIURAR:
----------------------------
- Tots els textos personalitzats (no [corxets])
- Navbar funciona (hamburguesa en mobil)
- Hero te boto que obre modal
- Cards mostren disponibilitat amb badges
- Formulari de contacte valida camps
- Modal s'obre i es tanca correctament
- Alert de confirmacio apareix despres de reservar
- Footer te informacio completa del restaurant
- Tot es responsive (provat amb DevTools)
- (Opcional) Colors personalitzats amb reserves.css
- (Opcional) Tipografia coherent amb Act 2-4
- HTML validat (W3C Validator)
- Document reflexiu completat


ERRORS COMUNS I SOLUCIONS:
---------------------------
X Navbar no desplega en mobil
- Comprova que Bootstrap JS esta abans de </body>
- Comprova id="navbarNav" coincideix amb data-bs-target

X Modal no s'obre
- Comprova Bootstrap JS esta enllachat
- Comprova data-bs-toggle="modal"
- Comprova data-bs-target="#reservaModal" coincideix amb id

X Validacio no funciona
- Comprova classe "needs-validation" al form
- Comprova atributs "required" als inputs
- Comprova script de validacio al final

X Les cards no son responsive
- Comprova classes: col-12 col-md-6 col-lg-4
- No oblidis la classe "row" al contenidor

X Els colors no canvien
- reserves.css ha d'anar DESPRES de bootstrap.css
- Descomenta les variables CSS a reserves.css
- Potser necessites !important per sobreescriure


DIFERÈNCIES AMB ACTIVITATS ANTERIORS:
--------------------------------------
Act 2 (CSS Pur):
  - Tu fas tot el CSS des de zero
  - Tens control total
  - Més lent però aprens més

Act 3 (Flexbox):
  - Tu fas layouts 1D amb Flexbox
  - Bon control i flexible
  - Per nav, menús, components

Act 4 (Grid):
  - Tu fas layouts 2D amb Grid
  - Perfecte per galeries
  - Més potent per layouts complexos

Act 5 (Bootstrap):
  - Components ja fets
  - MOLT més ràpid
  - Menys control però més productive
  - Combina grid + utilities + components


QUAN USAR BOOTSTRAP?
---------------------
- Prototips rapids
- Projectes amb poc temps
- Quan necessites responsive rapid
- Components estandard (navbar, modal, forms)
- Projectes corporatius estandard

NO USAR:
- Dissenys molt personalitzats
- Webs minimalistes (pesa molt)
- Quan vols aprendre CSS a fons


RECURSOS ÚTILS:
---------------
Documentació oficial:
- Getting Started: https://getbootstrap.com/docs/5.3/getting-started/
- Components: https://getbootstrap.com/docs/5.3/components/
- Utilities: https://getbootstrap.com/docs/5.3/utilities/
- Examples: https://getbootstrap.com/docs/5.3/examples/

Cheat Sheets:
- https://bootstrap-cheatsheet.themeselection.com/
- https://hackerthemes.com/bootstrap-cheatsheet/

Validadors:
- HTML: https://validator.w3.org/
- Bootstrap CDN: https://www.bootstrapcdn.com/

Templates gratuïtes:
- https://startbootstrap.com/
- https://bootswatch.com/ (temes per Bootstrap)

YouTube:
- "Bootstrap 5 Crash Course" - Traversy Media
- "Bootstrap Tutorial" - Net Ninja


CONSELLS FINALS:
----------------
- Bootstrap es una EINA, no un substitut del coneixement
- Has apres CSS, Flexbox i Grid primer (base solida) 
- Bootstrap accelera, pero has de saber el que fas
- Consulta SEMPRE la documentacio oficial
- Copia exemples i modifica'ls
- Combina Bootstrap amb CSS custom quan calgui
- No tinguis por d'experimentar!


LLIURAMENT:
-----------
Carpeta comprimida AMB NOMES AQUESTS FITXERS:
  - reserves.html (completat amb classes Bootstrap)
  - reserves.css (encara que estigui tot comentat)
  - document_reflexiu.pdf

Nom del zip: Cognom_Nom_Act5_Bootstrap.zip

NO INCLOGUIS:
  X Fitxers de les activitats 2, 3 o 4
  X Carpetes de projectes anteriors
  X Fitxers extra

NOMES ELS 3 FITXERS D'AQUESTA ACTIVITAT!
