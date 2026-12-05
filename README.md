# Gestiune-Biblioteca-Desktop

Aplicație desktop pentru gestionarea activității unei biblioteci, concepută pentru administrarea catalogului de cărți, evidența împrumuturilor și retururilor, precum și gestionarea utilizatorilor.

---

## Cuprins
1. [Prezentarea proiectului](#prezentarea-proiectului)
2. [Structura repository-ului](#structura-repository-ului)
3. [Arhitectura modulară a aplicației](#arhitectura-modulară-a-aplicației)
4. [Diagrama UML – Cazuri de utilizare (Use Case)](#diagrama-uml--cazuri-de-utilizare-use-case)
5. [Prototip UI/UX (Figma)](#prototip-uiux-figma)

---

## Prezentarea proiectului

Aplicația oferă o interfață grafică intuitivă pentru **Bibliotecar** și **Administrator**, acoperind fluxurile principale ale unei biblioteci:
- **Catalogul cărților:** vizualizarea colecției, căutare după titlu/autor și filtrare rapidă după status (*Toate*, *Disponibile*, *Împrumutate*) sau după gen.
- **Adăugarea și gestionarea cărților:** înregistrarea titlurilor noi (titlu, autor, gen, anul publicării, imagine de copertă) cu validarea datelor introduse.
- **Împrumut și retur:** înregistrarea împrumuturilor (selectare utilizator, carte, data împrumutului și data estimativă a returnării), procesarea retururilor și monitorizarea împrumuturilor active.
- **Administrare:** gestionarea utilizatorilor, vizualizarea statisticilor și configurarea setărilor sistemului.

---

## Structura repository-ului

Gestiune-Biblioteca-Desktop/
├── docs/
│   └── Arhitectura_Modulara_Biblioteca.docx   # Descrierea detaliată a arhitecturii modulare
├── diagrams/
│   ├── Gestiune.Biblioteca.Desktop.drawio.png # Diagrama UML Use Case (format PNG)
│   └── Gestiune.Biblioteca.Desktop.drawio.svg # Diagrama UML Use Case (format vectorial SVG)
├── prototype/
│   ├── Biblioteca.png                         # Captură/export vizual al ecranelor principale
│   └── Biblioteca.pdf                         # Export complet al prototipului în format PDF
└── README.md                                  # Prezentarea generală a proiectului

## Arhitectura modulara a aplicatiei
+-------------------------------------------------------------------+
|               STRATUL DE PREZENTARE (UI / View)                   |
|  Ecrane: Catalog, Adăugare Carte, Împrumut/Retur, Utilizatori,    |
|  Statistici, Setări (componente vizuale și evenimente utilizator) |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|          STRATUL DE LOGICĂ A APLICAȚIEI (Business Logic)          |
|  Validare date carte, filtrare/căutare catalog, verificare        |
|  disponibilitate, calcul termene retur, actualizare status carte  |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|              STRATUL DE DATE (Data / Persistence)                 |
|  Entități (Book, User, Loan) și operații CRUD asupra stocării     |
+-------------------------------------------------------------------+

## Diagrama UML - Cazuri de utilizare (Use Case)
În diagrama de cazuri de utilizare (Use Case) a aplicației de gestiune a bibliotecii, schema surprinde:

Actorii sistemului: Bibliotecar (operează fluxurile zilnice) și Admin (moștenește acțiunile bibliotecarului și are și funcții administrative/de configurare).

Cazurile de utilizare principale:

Căutare și filtrare cărți (după titlu/autor, disponibilitate, gen),

Adăugare carte (cu includerea <<include>> de Validare date carte),

Gestionare carte,

Înregistrare împrumut (cu includerea <<include>> de Actualizare status carte),

Înregistrare retur (cu extensia opțională <<extend>> de Avertizare termen depășit),

Vizualizare împrumuturi active,

Gestionare utilizatori, Vizualizare statistici și Configurare setări.


## Prototip UI/UX (Figma)
https://www.figma.com/design/BaddPyFj8vT7QVYc3zGo5h/Biblioteca?node-id=0-1&p=f&t=Ms9NIuVHhxA9sYnO-0

