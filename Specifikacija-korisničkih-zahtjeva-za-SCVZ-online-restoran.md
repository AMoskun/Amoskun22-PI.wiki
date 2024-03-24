# 1. UVOD
## 1.1. Svrha
Ovaj dokument treba služiti programerima koji će raditi na programskom riješenju Sustava za praćenje narudžbi u studentskom restoranu kao popis specifikacija koje programsko riješenje treba ispuniti.

## 1.2. Opseg
Programsko riješenje ovog projekta, na koje će se ovaj dokument od sada nadalje referirati imenom "SCVZ online restoran", implementirati će se kao nadogradnja postojećoj SCVZ web stranici za studentski restoran. Novi sustav SCVZ online restoran će omogučiti korisnicima da jela koja su naručili u Studentskom restoranu Varaždin ocijene na skali od 1 do 5 i daju svoja mišljenja osoblju restorana. Uz to SCVZ online restoran će omogućiti pregled rezultata ocjenjivanja mogućih jela te naručivanje jela iz Studentskog restorana Varaždin online. Ove funkcije korisnicima će olakšati davanje feedback-a o jelima Studentskog restorana Varaždin, smanjiti gužve u restoranu i time uvelike povečati zadovoljstvo korisnika restorana.

## 1.3. Definicije, akronimi, skraćenice
* SCVZ - "Studentski Centar Varaždin" 
* UNIZG - "Sveučilište u Zagrebu"
* ISVU - "Informacijski sustav visokih učilišta"

## 1.4. Reference
1. Web stranica SCVZ-a _https://www.scvz.unizg.hr/_
2. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841
3. Dokument s korisničkim zahtjevima

## 1.5.	Struktura dokumenta
2. poglavlje: Dokument će staviti SCVZ online restoran u kontekst te opisati njegovu okolinu. Opisati će korisnike koji će se služiti sustavom te druge Sustave s kojima će SCVZ online restoran komunicirati. Također će opisati i funkcije koje će SCVZ online restoran obavljati, bez da ulazi u detalje. Na kraju će u dokumentu biti navedeni mogući problemi i poteškoće u izradi SCVZ online restorana.
3. poglavlje: Dokument će navesti sve bitne funkcije i detaljno opisati kako svaka pojedina funkcija mora raditi, kako ju testirati te za koju verziju sustava je planirana.
4. poglavlje: Dokument će definirati sve nefunkcionalne zahtjeve koje krajnji proizvod mora zadovoljiti.
5. poglavlje: Dokument će prikazati skice zaslona koje pokazuju kako će vizualno izgledati interakcija SCVZ online restorana s korisnikom.


# 2. OPĆENITI OPIS
## 2.1. Perspektiva proizvoda
SCVZ online restoran biti će dio web stranice Studentskog restorana Varaždin na adresi _https://www.scvz.unizg.hr/jelovnik-varazdin/_. Na toj adresi, gdje korisnici trenutno mogu pogledati jelovnik za svaki dan, naručitelj traži da se na stranicu doda novi sustav koji vodi korisnika u proces narudžbe. Sustav SCVZ online restoran koristiti će se podatcima iz sustava za praćenje transakcija i baze podataka Studentskog restorana Varaždin, kao što su cijenik i trenutni broj narudžbi. SCVZ narudžbe se također moraju služiti stranim sustavima za online bankovno plaćanje.

## 2.2. Funkcije proizvoda
SCVZ online restoran mora ponuditi korisniku interaktivni cijenik dostupnih jela. Iz cjenika bi korisnik mogao odabrati proizvode te ih naručiti ili ocijeniti, ako je to moguće. Sustav SCVZ online restoran poslao bi recenziju ili narudžbu u bazu podataka restorana i, ako je korisnik naručio jelo, otvorio bi praćenje stanja narudžbe uživo.

## 2.3. Karakteristike korisnika
Korisnici SCVZ online restorana biti će isključivo studenti. Od tih studenata očekuje se osnovno razumijevanje računalnih sustava i korištenja rličitim softverima. Studenti će također imati očekivanja od softvera temeljena na prijašnjim iskustvima s online kupovinom.

## 2. 4. Ograničenja
SCVZ online restoran koristiti će se sustavima online bankarstva te mora imati sigurnu vezu s tim sutavima radi zaštite osobnih podatatka. Pošto su ostali podatci, kojima će se sam SCVZ online restoran koristiti, javni, ne postoje nikakva druga ograničenja koja bi mogla izazvati probleme.

## 2. 5. Pretpostavke i ovisnosti
Ne predviđaju se nikakve ekonomske ili tehnološke promjene koje bi utjecale na razvoj SCVZ online restorana.


# 3. FUNKCIONALNI ZAHTJEVI
identifikator|FZ-1
-|-
Zahtjev|Sustav će omogućiti upotrebu samo studentima
Obrazloženje|Kada korisnik želi koristiti neku od usluga sustava, sustav ga treba zatražiti za prijavu unosom podataka ISVU profila ili skeniranjem x-ice.
Način provjere|Ako su upisani valjani podatci određenog validnog profila, ili skenirana valjana X-ica sustav treba omogućiti korištenje usluge sustava. U slučaju da nisu upisani valjani podatci, ili da tijekom skeniranja nije prepoznata valjana X-ica, sustav korisniku treba javiti pogrešku i ponuditi ponovnu prijavu.
Prioritet|1
Izvor|Vlasnik Studentskog restorana Varaždin

identifikator|FZ-2
-|-
Zahtjev|Sustav će omogućiti korisnicima da daju svoje recenzije
Obrazloženje|Sustav treba dati korisnicima opciju ocjenjivanja bilo kojeg jela koje su naručili u zadnja 24 sata na skali od 1 do 5. Korisnicima se treba prvo ponuditi ocijenjivanje okusa hrane, zatim količine hrane i na kraju treba biti ponuđena sekcija za dodatne komentare. Rezultate recenzije sustav mora spremiti u bazu podataka.
Način provjere|Kada je upisana racenzija u sustav, treba provjeriti je li recenzija zapisana u bazi podataka te odgovaraju li podatci u bazi danoj recenziji.
Prioritet|1
Izvor|Vlasnik Studentskog restorana Varaždin

identifikator|FZ-3
-|-
Zahtjev|Sustav će ponuditi popis jela koja se mogu naručiti
Obrazloženje|Sustav treba prikazivati trenutnim korisnicima jela koja su dostupna u restoranu. Taj popis treba se ažurirati svaki put kada Studentski restoran Varaždin napravi neku promjenu nad svojim jelovnikom.
Način provjere|Treba provjeriti pokazuje li popis na sustavu točne podatke te ažurira li se kada se napravi promjena u bazi podataka restorana.
Prioritet|1
Izvor|Vlasnik Studentskog restorana Varaždin

identifikator|FZ-4
-|-
Zahtjev|Sustav će za svako jelo prikazati njegovu prosječnu ocjenu
Obrazloženje|Sustav treba voditi prosječnu ocjenu za svako jelo od recenzija tog jela koje su unjeli korisnici. Kod svakog jela koje je prikazano na popisu treba prikazati njegovu prosječnu ocjenu, ako postoje recenzije na to jelo. Ako za neko jelo ne postoje recenzije, umjesto prosječne ocjene sustav treba prikazati odgovarajuću poruku.
Način provjere|Kada se upisuju recenzije u sustav, provjeriti prikazuje li sustav točan prikaz pod prosječnom ocjenom.
Prioritet|1
Izvor|Vlasnik Studentskog restorana Varaždin

identifikator|FZ-5
-|-
Zahtjev|Sustav će omogućiti korisnicima da naruče jela iz Studentskog restorana Varaždin
Obrazloženje|Sustav treba imati opciju da korisnici naruče neko od dostupnih jela iz Studentskog restorana Varacdin. Prije provedbe narudžbe sustav treba provjeriti status korisnikovih studentskih prava te ga naplatiti premaprema tim pravama. Korisnik narudžbu plaća pomoću usluge online bankovnog plaćanja.
Način provjere|Kada korisnik napravi narudžbu provjeriti je li narudžba prošla do restorana i je li korisnik pravilno naplaćen.
Prioritet|1
Izvor|Vlasnik Studentskog restorana Varaždin

identifikator|FZ-6
-|-
Zahtjev|Sustav će omogućiti korisnicima praćenje narudžbe uživo
Obrazloženje|Sustav treba, nakon što korisnik izvrši narudžbu, prikazati zaslon praćenja narudžbe uživo. Zaslon mora pokazivati broj narudžbi u čekanju prije dane narudžbe, predviđeno vrijeme čekanja i stanje narudžbe. Stanje narudžbe ažurira osoblje restorana a može biti u stanju slanja, stanju zaprimanja, stanju čekanja, stanju pripreme i stanju isporuke.
Način provjere|Kada se naruđba izvrši, treba provjeriti jesu li prikazani broj narudžbe, predviđeno vrijeme čekanja i stanje narudžbe ispravni.
Prioritet|2
Izvor|Vlasnik Studentskog restorana Varaždin

identifikator|FZ-7
-|-
Zahtjev|Sustav će pkoloniti bodove korisnicima nakon uspješne recenzije
Obrazloženje|Nakon uspješne recenzije, sustav treba spremiti broj bodova koji je korisnik osvojio na ISVU sustav.
Način provjere|Nakon uspješne recenzije, treba provjeriti jesu li se bodovi na korisnikovom ISVU profilu povečali za točnu vrijednost.
Prioritet|3
Izvor|Vlasnik Studentskog restorana Varaždin

identifikator|FZ-8
-|-
Zahtjev|Sustav će omogućiti korisniku da tijekom narudžbe iskoristi osvojene bodove za popust
Obrazloženje|Tijekom svake naruđbe korisnik će imati opciju da iskoristi određeni dio bodova kako bi dobio popust na tu narudžbu. Ako korisnik nema dovoljan broj bodova za popust koji je izabrao, sustav mu neće dopustiti da nastavi s narudžbom. Ako korisnik ima dovoljan broj bodova, korisnik će dobiti popust na tu narudžbu, a odgovarajući broj bodova će mu se oduzeti sa ISVU sustava.
Način provjere|Treba provjeriti dopušta li sustav da se narudžba provede ako korisnik neima dovoljan broj bodova. Ako korisnik ima dovoljan broj bodova, potrebno je provjeriti je li korisnik dobio popust na narudžu te je li mu oduzet odgovarajući broj bodova s ISVU sustava.
Prioritet|3
Izvor|Vlasnik Studentskog restorana Varaždin

identifikator|FZ-9
-|-
Zahtjev|Sustav će poslati vlasniku restorana obavijest kada recenzije jela postanu previše negativne
Obrazloženje|Ako prosječna ocjena nekog jela, koje ima više od 22 recenzije, u bilo kojem trenutku padne ispod 1.5, sustav će poslati vlasniku restorana određenu obavijest.
Način provjere|Treba provijeriti pošalje li se obavijest kada srednja ocjena nekog jela prođe ispod 1.5, kada to jelo ima manje od 23 recenzija i pošalje li se kada jelo ima više od 22 recenzije. 
Prioritet|1
Izvor|Vlasnik Studentskog restorana Varaždin


## 3.1. Dinamika realizacije zahtjeva
Zahtjevi prioriteta 1 i 2 biti će realizirani u prvoj verziji softvera dok se zahtjevi FZ-7 i FZ-8 planirani za naredne verzije softvera.

# 4. NEFUNKCIONALNI ZAHTJEVI
## 4.1. Izgled softvera
NFZ-1:  Sustav će imati grafičko sučelje kojim će se korisnik koristiti.

## 4.2. Performanse softvera
NFZ-2: Sustav će biti dostupan 24 sati svaki dan.

NFZ-3: Sustav će moći osigurati simulativno korištenje najmanje 40 osoba.


# 5. SKICE ZASLONA
## 5.1. Skica prijave u sustav
![prijava](https://github.com/AMoskun/Amoskun22-PI/assets/162801980/30370ba9-585e-4ff2-8cf1-c562afcadbfb)

## 5.2. Skica recenzije
![recenzija](https://github.com/AMoskun/Amoskun22-PI/assets/162801980/0d93776a-b310-43cc-add8-fa372eb8aee8)

## 5.3. Skica izbornika za recenziju
![Izbornik](https://github.com/AMoskun/Amoskun22-PI/assets/162801980/7f8126bf-26c0-4f52-bc6c-d570502df4b6)

## 5.4. Skica izbornika za narudžbu
![nardzba](https://github.com/AMoskun/Amoskun22-PI/assets/162801980/409df71c-42ea-4af4-8bfc-2fa00d4636b6)
