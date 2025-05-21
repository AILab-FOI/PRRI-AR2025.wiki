# Escape Room – Time Travel Experience

## 1. Naslovna stranica

**Naziv igre:** Escape Room – Time Travel Experience  
**Datum:** 23.05.2025  
**Inačica:** 1.0  
**Članovi tima:**  
- Luka Baksa  
- Niko Ivanić  
- Simone Jurcan  
- Špiro Pravdić  
- Tin Barbarić  
- Matej Jurić  
- Marko Ivić

---

## 2. Sadržaj

Ovaj dokument pruža cjelovit pregled igre *Escape Room – Time Travel Experience*. Sadrži informacije o konceptu igre, igrivosti, narativu, vizualnom identitetu, tehničkim aspektima i razvoju igre. Dokument je namijenjen svim članovima tima, korisnicima i potencijalnim partnerima te služi kao referenca kroz cijeli razvojni proces.

---

## 3. Sažetak

**Koncept igre:**  
Igrači se nalaze na brodu *Insight*, svemirskoj letjelici opremljenoj tehnologijom putovanja kroz vrijeme. Cilj im je vratiti povijesne artefakte u njihove izvorne točke u vremenu i spriječiti kolaps stvarnosti.  

**Jedinstvenost:**  
Escape Room koristi AR tehnologiju i kroz interaktivne zagonetke simulira put kroz vrijeme. Igra kombinira retrofuturističku estetiku s edukativnim elementima i pritiskom vremenskog ograničenja (30 minuta do kolapsa stvarnosti).  

**Ciljna publika:**  
Ljubitelji escape room igara, znanstvene fantastike, povijesti i AR tehnologije. Igra je namijenjena korisnicima svih dobnih skupina koji uživaju u timskom rješavanju zagonetki i izazovima.

---

## 4. Igranje

### Osnovne mehanike igre

Unutar osnovnih mehanika igre koje se događaju van sessiona postoje i logika sessiona. To jest, mehanika lobbija i admina. Igrači se pridruže lobbiju kako bih igrali igru. Prvi koji se pridruži je admin, on može kickati ostale igrače i odlučuje kada počinje igra.

Mehanike unutar sessiona (tokom glavne igre) uključuju:
- Prepoznavanje AR markera pomoću kamere.
- Prikaz 3D modela povijesnih artefakata.
- Tajmer koji je stalno prisutan i stvara pritisak
- Logičke zagonetke temeljene na tematici skeniranog artefakta
### Zagonetke

Zagonetke su napravljene tako da svaki od 6 artefakta u igri ima jednu pridrženu zagonetku koju igrači moraju riješiti kako bi mogli nastaviti sa igrom. Zagonetke se sastoje od teksta i/ili slike, te kako bi ih se riješilo igrači moraju upisati točan odgovor. Svaka zagonetka mora biti tematski relevantna za artefakt (piramida iz gize npr ima kao zagonetku dešifriranje hijeroglifa) kako bi igra imala smislenu i konzistentnu temu putovanja kroz vrijeme i kako bismo imali raznolike vrste zagonetki. ZAGONETKE NE SMIJU BITI TIPA TRIVIA. Ne želimo da se igra svodi na to tko kakve činjenice zna, ovo je escape room a ne Potjera. Ako bi igrači znali trivia pitanje, ta zagonetka nema puno smisla jer to netko ili zna ili ne zna, ne može se "otkriti" riješenje. Sve zagonetke moraju biti osmišljene na način da se elemnti trivie inkorporiraju:<br>
A) Ne kao glavno riješenje zagonetke<br>
B) Na način da i oni koji nisu znali taj dio trivije prije ga mogu otkriti iz same zagonetke bez upotrebe vanjskih izvora.<br>

### Progresija igre

- Igra traje 30 minuta.
- Igrači moraju riješiti niz povezanih zagonetki kako bi vratili artefakte u njihove originalne točke u povijesti.
- Redoslijed je unaprijed određen, igrači pristupaju artefaktima preko "level select" ekrana

### Izazovi i nagrade

- Svaka riješena zagonetka otvara sljedeću.
- Uspješno vraćeni artefakti stabiliziraju vremensku liniju u narativu
- Završetak igre rezultira spašavanjem stvarnosti.

### Sučelje i korisničko iskustvo (UI/UX)

- Retro-futuristički dizajn inspiriran znanstvenofantastičnim filmovima iz 80-ih.
- Minimalistički HUD s naglaskom na atmosferu broda *Insight*.
- Jasno označene kontrole i intuitivna navigacija kroz scene.

---

## 5. Priča i okružje

### Narativ

Godina je nepoznata. Svemirski brod *Insight* napušten je nakon napada Ruxiana, vanzemaljske rase koja je željela iskoristiti tehnologiju putovanja kroz vrijeme. Artefakti koji su uklonjeni iz povijesti počinju destabilizirati vremensku liniju. Tim igrača mora uz pomoć tehnologije preživjelog znanstvenika vratiti sve artefakte i spasiti stvarnost.

### Postavke svijeta

- Igra se odvija isključivo na brodu *Insight*.
- Okruženje je zatvoreno, sadrži povijesne artefakte kojima se može pristupiti skenerima
- Tehnička atmosfera s skenerima, pokvarenim sustavima i klaustrofobičnim ugođajem.

---

## 6. Vizuali

### Vizualni stil

- Retro-futurizam pomiješan s tamnim, klaustrofobičnim okruženjem broda.
- Inspiracija: *Alien*, *Blade Runner*, *Interstellar*.

### Dizajn likova i objekata

- AR prikazi artefakata: 2D slike i 3D modeli povijesnih predmeta od kojih svaki predstavlja jedan vremenski period (jabuka koja je pala na glavu Isaaca Newtona, Piramida iz Gize, Kipić iz drevne azije, itd.).
- Sučelje s naglaskom na funkcionalnost, ali i koje naglašava astetiku retrofuturisma i priče (gdje se brod Insight često pojavljuje u pozadini)
- Pozadinska slika se mijenja ovisno o dobrom ili lošem završetku, gdje prikazuje posljedice oba završetka

### Dizajn okružja

- Prostorije broda su direktno osmišljene kako bi se mogle prilagoditi bilo kakvom okruženju u pravom svijetu gdje se escape room održava
- Okružje sadrži 6 artefakta (markera koje treba skenirati)

---

## 7. Zvuk i glazba

### Glazba

- Naslovna tema: Atmosferska glazba s elektronskim i orkestralnim elementima.
- Pozadinska glazba u Lobbiju: Spora abijentalna glazba koja postavlja atmnosferu prije igre
- Game over jingle: Jingle koji se može čuti kada igrači izgube: naglašava osjećaj poraza
- Victory jingle: Jingle koji se može čuti kada igrači pobijede: naglašava osjećaj pobjede

---

## 8. Tehnički opis

### Stroj igre

- Web aplikacija razvijena pomoću AR.js i Three.js.
- HTML/CSS/JavaScript za UI komponente i interakciju.

### Platforme

- Desktop (web preglednici s AR podrškom).
- Mobilni uređaji (Android/iOS s podrškom za kamere).

### Sustavski zahtjevi

- Kamera (web ili mobilna).
- Stabilna internetska veza za učitavanje modela i pokretanje aplikacije.
- Suvremen preglednik s podrškom za WebXR (Chrome, Firefox, Safari).

### Mrežni sloj
- Aplikacija koristi Websockete za lobby sustav i praćenje broja igrača unutar igre

---

## 9. Plan razvoja

### Ključne točke

| Tjedan | Aktivnosti |
|-------|------------|
| 2 | Pregled zadatka, razrada koncepta, definiranje tehnologije |
| 3 | Podjela uloga, izrada detaljnog projektnog plana |
| 4–7 | Razvoj koncepta igre, dizajn UI, početni AR modeli |
| 8–10 | Glavna implementacija, marker sustav, logika igre |
| 11 | Priprema i objava igre na itch.io, optimizacija |
| 12 | Završna prezentacija i izrada završne dokumentacije |

---

## 10. Izlazi projekta

- **Igra:** Web escape room igra spremna za igranje.
- **GitHub repozitorij:** Dokumentacija, izvorni kod i resursi igre.
- **Itch.io stranica:** Igra s opisom, slikama i promotivnim materijalima.
- **Prezentacija:** Završno izlaganje s demonstracijom igre.
- **GDD dokument:** Detaljna dokumentacija igre.

---

## 11. Odgovornosti članova tima

| Ime i prezime | Uloga | Odgovornosti |
|---------------|--------|--------------|
| Luka Baksa | Voditelj projekta | Koordinacija tima, planiranje, komunikacija |
| Niko Ivanić | Programer, Dizajner | Implementacija AR mehanika, razvoj koda. Dizajn korisničkog sučelja. |
| Simone Jurcan | Programer, Tester | Funkcionalnosti igre, prikaz 3D modela |
| Špiro Pravdić | Dizajner | Vizualni identitet, dizajn sučelja |
| Tin Barbarić | Programer, Tester | Implementacija AR mehanika, razvoj koda i prijava grešaka|
| Matej Jurić | Tester, Programer | Otkrivanje i prijava grešaka |
| Marko Ivić | Programer, Zvuk i Glazba, Tester| Otkrivanje i prijava grešaka. Osmišljanje i razvoj priče escape room-a. Zagonetke. Planiranje. Obrada zvukova i glazbena kompozicija |

---

## 12. Dodaci

### Reference

- Inspiracija: *The Room* (Fireproof Games), *Outer Wilds*, *Doctor Who*, *Chrono Trigger*.
- Tehničke osnove: AR.js, Three.js, GitHub.

### Rječnik

- **AR:** Augmented Reality (proširena stvarnost).
- **Marker:** Fizički ili digitalni znak koji AR sustav prepoznaje.
- **Insight:** Svemirski brod iz igre, opremljen za vremenska putovanja.

### Dnevnik promjena

- 21.03.2025. – Inicijalna verzija GDD dokumenta
- 10.04.2025. – GDD dodan na GitHub
- 19.04.2025. - Dodana glazba na početnu stranicu
- 27.04.2025. - Spajanje više igraća u igru (lobby) uz pomoć websocketa
- 07.05.2025. - Dodane stranice zagonetka i level select za zagonetke.
- 14.05.2025. - Dodane stranice za gubitak i pobjedu igre i popratna glazba za njih.
- 19.05.2025. - Implementirane sve Zagonetke i njihova logika.