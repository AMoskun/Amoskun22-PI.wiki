# 1. UVOD
## 1.1. Svrha
Ovaj dokument treba služiti programerima koji će raditi na programskom riješenju Sustava za praćenje narudžbi u studentskom restoranu kao popis specifikacija koje programsko riješenje treba ispuniti.


## 1.2. Opseg
Programsko riješenje ovog projekta, na koje će se ovaj dokument od sada nadalje referirati imenom "SCVZ narudžbe", implementirati će se kao nadogradnja postojećoj SCVZ web stranici za studentski restoran. Novi sustav SCVZ narudžbe će omogučiti studentima na naruče jela iz Studentskog restorana Varaždin online. Nakon implementacije sustava SCVZ narudžbe, u Studentskom restoranu Varaždin moći će se očekivati manje gužve, te stoga i veći promet i zadovoljstvo korisnika.

## 1.3. Definicije, akronimi, skraćenice
SCVZ - "Studentski Centar Varaždin" 
UNIZG - "Sveučilište u Zagrebu"

## 1.4. Reference
Web stranica SCVZ-a _https://www.scvz.unizg.hr/_

## 1.5.	Struktura dokumenta


# 2. OPĆENITI OPIS
## 2.1. Perspektiva proizvoda
SCVZ narudžbe biti će dio web stranice Studentskog restorana Varaždin na adresi _https://www.scvz.unizg.hr/jelovnik-varazdin/_. Na toj adresi, gdje korisnici trenutno mogu pogledati jelovnik za svaki dan, naručitelj traži da se na stranicu doda novi sustav koji vodi korisnika u proces narudžbe. Sustav SCVZ narudžbe koristiti će se podatcima iz sustava za praćenje transakcija i baze podataka Studentskog restorana Varaždin, kao što su cijenik i trenutni broj narudžbi. SCVZ narudžbe se također moraju služiti stranim sustavima za online bankovno plaćanje.

## 2.2. Funkcije proizvoda
SCVZ narudžbe moraju ponuditi korisniku interaktivni cijenik mogučih proizvoda. Iz cjenika bi korisnik mogao odabrati proizvode te ih naručiti i kupiti bankovnim računom. Sustav SCVZ narudžbe poslao bi narudžbu osoblju u restoranu i dao korisniku vrijeme u koje može preuzeti svoju narudžbu u restoranu.

## 2.3. Karakteristike korisnika
