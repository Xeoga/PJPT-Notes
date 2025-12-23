##  Active Directory Overview:
Active Directory:

Serviciu de directoare dezvoltat de Microsoft pentru gestionarea rețelelor de domeniu Windows. stochează informații despre obiecte (computere, utilizatori, imprimante, grupuri etc.). gândește-te la el ca la o carte de telefon pentru mediul Windows.Autentifică utilizatorii folosind bilete Kerberos. Dispozitive non-Windows (de ex. maşini Linux, firewall-uri etc.) pot de asemenea să se autentifice în Active Directory prin RADIUS sau LDAP.Obiectele (users, computers, groups) au atribute care pot fi căutate/gestionate prin LDAP. Kerberos oferă autentificare securizată; dacă vezi Kerberos în loguri, înseamnă că procesul de autentificare e tipic AD. Dacă integrezi echipamente non-Windows, verifică suportul pentru LDAP/RADIUS și mapping-ul atributelor (ex: uid ↔ sAMAccountName).

Pentru inceput trebuie de inteles ca Active Directory permite implementarea si sitemelor non-Windows cu `Kerborius` print `LDAP` sau `Radius`

### Physical Active Directory Components:
- **Data store**                        - conține fișierul NTDS.dit, baza de date principală a Active Directory. Important deoarece păstrează toate informațiile despre utilizatori, grupuri, parole hash-uite, și obiectele din domeniu.
- **Domain Controllers(DC)**            - servere care stochează și gestionează copia bazei AD și procesează autentificările utilizatorilor.
- **Global catalog server**             - server special care conține o copie parțială a tuturor obiectelor din forest; permite căutări rapide între domenii.
- **Read-Only Domain COntroller(RODC)** - versiune de DC care oferă doar citire; utilizat în locații nesigure (nu poți modifica obiectele AD local).
### Logical Active Directory Components: 
- **Partitions**                        - segmente logice din baza de date AD (Schema, Configuration, Domain, Application). separă tipuri diferite de date pentru replicare mai eficientă.
- **Schema**                            - definește structura și atributele obiectelor (ex: user are sAMAccountName, mail, etc.). este ca un "model de date" pentru tot AD-ul.

Schema AD DS
- Definește fiecare tip de obiect care poate fi stocat în director.
- Impune reguli privind crearea și configurarea obiectelor.

| Tip obiect (Object Types)             | Funcţie (Function)                         | Exemple (Examples)                         |
| ------------------------------------- | ------------------------------------------ | ------------------------------------------ |
| **Obiect de clasă (Class Object)**    | Ce obiecte pot fi create în director       | Utilizator (User), Calculator (Computer)   |
| **Obiect atribut (Attribute Object)** | Informații care pot fi atașate unui obiect | Nume afișat (Display name), email, telefon |

- **Domains**                           - unități administrative principale care conțin obiecte (utilizatori, calculatoare, grupuri). fiecare are propria bază de date și politici de securitate. 

| Funcție                                    | Descriere                                                                                          |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| **Graniță administrativă**                 | Permite aplicarea politicilor (Group Policies) asupra grupurilor de obiecte.                       |
| **Graniță de replicare**                   | Controlează replicarea datelor între controlerele de domeniu (Domain Controllers).                 |
| **Graniță de autentificare și autorizare** | Definește limitele pentru accesul la resurse – determină cine se poate conecta și la ce are acces. |

Exemplu:
contoso.com — un domeniu tipic Active Directory care conține utilizatori, calculatoare și politici specifice companiei.

- **Domain trees**                      - grupuri de domenii conectate printr-o relație ierarhică (parent/child). domeniile din același tree împart același namespace DNS.

| Caracteristică                                   | Descriere                                                                                                                                        |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Spațiu de nume comun (namespace)**             | Domeniile din același arbore împart un namespace continuu cu domeniul părinte (ex: `emea.contoso.com`, `na.contoso.com`).                        |
| **Domenii copil (child domains)**                | Fiecare domeniu poate avea propriile subdomenii.                                                                                                 |
| **Trusturi transitive bidirecționale implicite** | Domeniile din același arbore creează automat relații de încredere bidirecționale (two-way transitive trust), permițând autentificarea între ele. |

Exemplu:
```bash
contoso.com
 ├── emea.contoso.com
 └── na.contoso.com
```
- **Forests**                           - colecții de unul sau mai multe domain trees care împart aceeași schemă și catalog global.

| Caracteristică                            | Descriere                                                                                        |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **Schemă comună (Common schema)**         | Toate domeniile din pădure folosesc aceeași definiție a obiectelor (schema AD).                  |
| **Partiție de configurare comună**        | Informațiile de configurare (ex: site-uri, servicii, replicare) sunt partajate între domenii.    |
| **Catalog global comun (Global Catalog)** | Permite căutarea obiectelor din toate domeniile din pădure.                                      |
| **Trusturi implicite între domenii**      | Toate domeniile din pădure au relații de încredere automate, permițând autentificarea între ele. |
| **Grupuri administrative comune**         | Grupurile „Enterprise Admins” și „Schema Admins” sunt comune pentru întreaga pădure.             |

Exemplu vizual:
```bash
🌳 Forest
 ├── contoso.com
 │    ├── emea.contoso.com
 │    └── na.contoso.com
 └── fabrikam.com
      └── eu.fabrikam.com
```
O „forest” reprezintă nivelul cel mai înalt de organizare în Active Directory — toate domeniile și arborii dintr-o pădure împart aceeași schemă, configurare și catalog global, fiind conectate prin trusturi implicite.
- **Sites**                             - grupuri de subneturi IP folosite pentru a controla replicarea AD și autentificarea utilizatorilor local. optimizează traficul de rețea între locații fizice diferite.

- **Organization units (OUs)**          - containere logice pentru organizarea obiectelor (ex: departamente). permit aplicarea de Group Policy și delegarea administrării.

| Funcție                                                  | Descriere                                                                                                 |
| -------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Reprezenta organizația într-un mod ierarhic și logic** | Structura ierarhică reflectă departamentele, birourile sau echipele reale din companie.                   |
| **Gestiona colectiv obiectele într-un mod coerent**      | Permite aplicarea acelorași politici asupra unui grup de obiecte similare (ex: toți utilizatorii din IT). |
| **Delega permisiuni de administrare**                    | Administratorii pot acorda drepturi de gestionare doar pentru o anumită unitate organizațională.          |
| **Aplica politici (Group Policies)**                     | Permite aplicarea GPO-urilor doar asupra obiectelor din OU-ul respectiv.                                  |

- **trusts**                            - relații între domenii/forests care permit autentificarea și accesul între ele. gândite ca o „încredere” între două domenii – un user dintr-un domeniu poate accesa resurse în altul.

- **Objects**                           -  Toate aceste obiecte sunt stocate și gestionate în baza de date Active Directory și pot fi organizate în OUs (Organizational Units) pentru o administrare mai eficientă.

Obiecte în Active Directory:
| Obiect                                 | Descriere                                                                                                   |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **User (Utilizator)**                  | Permite accesul utilizatorului la resursele din rețea.                                                      |
| **InetOrgPerson**                      | Similar cu un cont de utilizator; folosit pentru compatibilitate cu alte servicii de directoare (ex: LDAP). |
| **Contacts (Contacte)**                | Folosit în principal pentru a atribui adrese de e-mail utilizatorilor externi. <br>Nu oferă acces la rețea. |
| **Groups (Grupuri)**                   | Simplifică administrarea controlului de acces prin gruparea utilizatorilor.                                 |
| **Computers (Calculatoare)**           | Permite autentificarea și auditarea accesului calculatoarelor la resurse.                                   |
| **Printers (Imprimante)**              | Facilitează localizarea și conectarea la imprimantele din rețea.                                            |
| **Shared Folders (Foldere partajate)** | Permite utilizatorilor să caute foldere partajate pe baza proprietăților definite.                          |