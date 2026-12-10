# Gestiune_Biblioteca
# Gestionarea unei biblioteci

## Descrierea proiectului
„Gestionarea unei biblioteci” este un proiect de aplicație desktop destinat evidenței fondului de carte, cititorilor și împrumuturilor. Scopul său este să centralizeze catalogul de cărți, să permită urmărirea exemplarelor disponibile și a împrumuturilor active și să faciliteze înregistrarea împrumuturilor și a retururilor.

Funcționalitățile prevăzute sunt:
* Căutarea cărților după titlu sau autor și filtrarea catalogului („Filtre”), alături de indicatorii „Titluri în catalog”, „Cărți disponibile” și „Împrumuturi active”.
* Înregistrarea unei cărți noi („Înregistrare carte”) prin introducerea titlului și a autorului, cu butoanele „Adaugare”, „Eliminare”, „Anulează” și „✓ Confirmă”.
* Înregistrarea împrumuturilor și a retururilor („Împrumut/retur”) prin comutarea între „Împrumut nou” și „Înregistrează retur”, selectarea cărții și a cititorului și confirmarea acțiunii.
* Consultarea listei de cititori („Cititori”) și a cărților asociate fiecăruia.

Prototipul interactiv și ecranele sunt realizate în Figma:
* **Link Figma:** [Deschide prototipul în Figma](https://www.figma.com/design/Lx0kn61ELRGNYOeAZjsvsR/Untitled?node-id=0-1&t=c69Ogdsz3QhKNRCI-1)

## Prototipul interfeței grafice (Figma)

| Ecran / Cadru | Conținut și acțiuni principale |
| :--- | :--- |
| Catalog principal (`Catalog de cărți`) | Bară de navigare („Catalog de cărți”, „Împrumuturi”, „Cititori”, „Înregistrare carte”), câmp „Caută după titlu/autor”, „Filtre”, statistici („Titluri în catalog”, „Cărți disponibile”, „Împrumuturi active”) și catalogul de cărți. |
| Împrumut / retur (`Împrumut/retur`) | Comutatoarele „Împrumut nou” și „Înregistrează retur”, câmpurile „Carte disponibilă” și „Cititor”, și butoanele „Anulează” și „✓ Confirmă”. |
| Cititori (`Cititori`) | Lista cititorilor cu codurile aferente și evidența cărților împrumutate de fiecare cititor. |
| Înregistrare carte (`Înregistrare carte`) | Formular cu câmpurile „Titlu” și „Autor”, acțiunile „Adaugare” / „Eliminare” și butoanele „Anulează” și „✓ Confirmă”. |

### Conectarea ecranelor în modul Prototype
* Setează catalogul principal ca punct de pornire (*Flow starting point*).
* Leagă acțiunea/butonul „Înregistrare carte” de ecranul/modalul pentru înregistrarea unei cărți noi; „✓ Confirmă” simulează adăugarea cărții, iar „Anulează” revine fără modificări.
* Leagă secțiunea „Împrumuturi” / „Împrumut/retur” de fluxul de împrumut/retur; „✓ Confirmă” simulează actualizarea stării, iar „Anulează” revine fără modificări.
* Leagă tab-ul „Cititori” de lista cititorilor. Datele din prototip sunt demonstrative.

## Capturi și fișiere exportate
Fișierele exportate din Figma sunt păstrate în directorul `prototype/`:
* Export PDF al ecranelor: `prototype/Biblioteca_3.pdf` (sau `prototype/Biblioteca.pdf`, în funcție de denumirea păstrată în folder).
* Dacă adaugi și capturi PNG individuale în `prototype/`, le poți afișa aici cu linkuri relative, de exemplu:
  * `![Catalog principal](prototype/01_Catalog_Principal.png)`
  * `![Împrumut și retur](prototype/02_Imprumut_Retur.png)`
  * `![Cititori](prototype/03_Cititori.png)`
  * `![Înregistrare carte](prototype/04_Inregistrare_Carte.png)`

## Diagrama UML Use Case
Diagrama de mai jos prezintă actorii (**Utilizator** și **Bibliotecar**) și cazurile de utilizare delimitate în sistemul „Gestionarea unei biblioteci” (fișier sursă draw.io și imagine în `diagrams/`):

<img width="361" height="510" alt="case_use_diagra" src="https://github.com/user-attachments/assets/29d87d4e-17ab-4087-abd9-1040497b6312" />


* **Utilizator:** vizualizare cărți împrumutate, căutare și filtrare cărți, vizualizare catalog și statistici.
* **Bibliotecar:** căutare și filtrare cărți, înregistrare carte nouă, vizualizare catalog și statistici, înregistrare împrumut nou, înregistrare retur carte, vizualizare și gestionare cititori.

## Arhitectura modulară a aplicației

| Strat | Responsabilități |
| :--- | :--- |
| Prezentare (UI) | Definește ecranele desktop, controalele de căutare/filtrare, formularele și navigarea prototipată în Figma. Colectează intrările utilizatorului/bibliotecarului, trimite comenzile către logica aplicației și afișează rezultatele. |
| Logică a aplicației (Business Logic) | Validează datele introduse (titlu, autor, selecția cărții și a cititorului), verifică disponibilitatea cărților și starea împrumuturilor active la retur și coordonează fluxurile de împrumut/retur. |
| Acces la date și stocare (Data Access / Storage) | Gestionează stocarea și interogarea evidenței pentru cărți, exemplare, cititori și împrumuturi, menținând consecvența între disponibilitatea cărților și împrumuturile active. |

## Structura repository-ului
* `prototype/` — fișierele exportate din Figma (`Biblioteca_3.pdf` și eventualele capturi `.png`).
* `diagrams/` — diagrama UML Use Case (`case_use_diagra.drawio` și `case_use_diagra.png`).
* `README.md` — documentația proiectului, diagrama UML, arhitectura modulară și linkul către prototipul Figma.
