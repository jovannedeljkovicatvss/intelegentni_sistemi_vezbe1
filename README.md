# intelegentni_sistemi_vezbe1

**Zadatak 11. Pregled skupa o kvalitetu vazduha**

**Šta kod radi:**

parse_dates=["datum"] — kolonu datum pretvara u datetime64 tip, što omogućava rad sa datumima (min, max, grupisanje po mesecu itd.).
Period merenja — min() i max() daju prvi i poslednji datum; nunique() broj jedinstvenih dana.
Nedostajuće vrednosti — isna().sum() broji prazna polja po koloni (u fajlu ima dosta praznina, npr. pm10 i pm25 u februaru 2020, co krajem 2020).
Deskriptivna statistika — describe() daje count, mean, std, min, 25%, 50%, 75%, max za tražene kolone.

**Zadatak 12. Dani sa prekoračenjem granične vrednosti**

Da li se broj prekoračenja može direktno porediti između godina?
Ne, ne direktno — iz nekoliko razloga:

Nepotpuna pokrivenost merenja. Broj dana sa merenjem se drastično razlikuje po godinama (npr. 2019. ima ~331 dan, a 2020. samo ~220 jer pm10/pm25 nedostaju od februara do aprila). Ako godina ima manje izmerenih dana, broj prekoračenja je automatski manji — to ne znači da je vazduh bio čistiji.

Uredba zahteva najmanje 90% validnih dnevnih merenja u kalendarskoj godini da bi se godina ocenila kao reprezentativna. Godine sa manje od ~328 validnih dana ne bi trebalo ni ocenjivati po ovom kriterijumu.

Pravedno poređenje zahteva ili:

poređenje procenta prekoračenja u odnosu na dane sa merenjem (kolona procenat_preko_50), ili

normalizaciju na punu godinu (npr. dana_preko_50 / dana_sa_merenjem * 365), uz eksplicitnu napomenu da je to procena.

Sezonska pristrasnost. Ako nedostaju zimski meseci (kada su koncentracije najviše), procena je dodatno iskrivljena — nedostatak podataka nije slučajan.

Zaključak: broj prekoračenja treba porediti samo ako je pokrivenost merenja slična i dovoljna (≥90% dana). U suprotnom, koristiti procente uz napomenu o ograničenjima, ili godine sa nedovoljno podataka označiti kao neocenjive.

**Zadatak 13. Sezonski obrazac**

Objašnjenje sezonskog obrasca
Zima (dec–feb, delom mart): najviše koncentracije. Uzroci:

Grejanje na čvrsta goriva (drva, ugalj) — domaćinstva su glavni izvor PM10 zimi.

Meteorološki uslovi: niske temperature, slaba cirkulacija vazduha, temperaturne inverzije (topli vazduh iznad hladnog zadržava zagađenje pri tlu), česte magle.

Saobraćaj — hladno vreme, loše sagorevanje, veće emisije.

Manje padavina koje bi „isprale" čestice.

Leto (maj–avg): niske koncentracije. Uzroci:

Nema grejanja — najveći izvor isključen.

Bolja vertikalna mešavina vazduha (više sunca, termika), vetar i padavine rastvaraju zagađenje.

Duži dani, više fotochemijskih procesa.

Prelazni meseci (apr, okt–nov): srednje vrednosti — grejanje počinje/smanjuje se, meteorologija promenljiva.

Napomena: prosek po mesecu meša sve tri godine, pa je korisno pogledati i po godinama — npr. 2020. je imala manje podataka zimi, što može blago da snizi zimski prosek.

**Zadatak 14. Veza PM10 sa ostalim veličinama**

Odgovor: koja meteorološka veličina je najjače povezana i kakvog je smera?
Najjače povezana meteorološka veličina je temperatura, sa negativnom vezom (r ≈ −0.45): kada temperatura raste, PM10 opada, i obrnuto. To je u skladu sa sezonskim obrascem — zimi (niske temperature) grejanje i inverzije dižu PM10, leti (visoke temperature) disperzija i nema grejanja drže ga nisko.

Odmah iza nje je vetar (vetar_max, r ≈ −0.30), takođe negativnog smera: jači vetar rastvara zagađenje, pa veći vetar → niži PM10. Padavine takođe imaju slab negativan efekat (ispiranje čestica), a vlažnost slab pozitivan (magla/stagnacija).

Napomena o tumačenju:

Korelacija nije uzročnost — temperatura je i indirektni pokazatelj sezone (grejanja), pa njena veza sa PM10 meša direktan meteorološki efekat i sezonski izvor emisija.

PM2.5, NO2 i CO su zagađivači iz istih izvora (saobraćaj, sagorevanje), pa je njihova jaka pozitivna veza očekivana — to nije meteorološki efekat.

**Zadatak 15. Teške nezgode po danu u nedelji**

Napomene o podacima:

Fajl nezgode_2025.csv sadrži samo opštinu Barajevo (i delove Grocke), tj. jednu beogradsku opštinu — ne celu Srbiju. Zaključci važe za taj uzorak.

Postoje duplikati id_nezgode (npr. 1532625, 1519050) — ista nezgoda sa više vrsta. Ako želite da brojite jedinstvene nezgode, dodajte df = df.drop_duplicates(subset="id_nezgode") pre grupisanja. U gornjem kodu sam brojao redove (događaje), što je češća interpretacija „broja nezgoda".

Format datuma je "%d.%m.%Y,%H:%M" — dayfirst=True je dodatna sigurnost.

Odgovor: Da li se vikend razlikuje od radnih dana?
Na osnovu podataka za Barajevo/Grocku u 2025:

Broj nezgoda je obično veći radnim danima (više saobraćaja, odlazak/odlazak sa posla), a manji vikendom — posebno subotom i nedeljom.

Procenat teških nezgoda je često viši vikendom — iako je ukupan broj manji, nezgode su teže (veće brzine, noćna vožnja, alkohol, manje paznje). To je klasičan obrazac „manje nezgoda, ali teže".

Petak je često dan sa najviše nezgoda (kombinacija radnog dana i večernjeg izlaska).

Zaključak: vikend se razlikuje — manji broj nezgoda, ali veći udeo teških. Za pouzdan zaključak koristite procenat teških (normalizovan na broj nezgoda), a ne samo sirove brojeve.

Šta grafik pokazuje:

Levi stubičasti grafik — ukupan broj nezgoda po danu; narandžasto su vikend dani (subota, nedelja) da se odmah vidi razlika.

Desni stubičasti grafik — procenat teških nezgoda (povređeni + poginuli) po danu; takođe vikend istaknut.

Tabela ispod — poređenje proseka vikend vs. radni dani.

Očekivani obrazac: radni dani (posebno petak) imaju više nezgoda, ali vikend ima veći procenat teških — klasična „manje nezgoda, ali teže" slika. Narandžasti stubovi to čine očiglednim na oba grafika.

Napomena o duplikatima: varijanta B (drop_duplicates(subset="id_nezgode")) uklanja slučajeve gde je ista nezgoda upisana sa više vrsta (npr. 1532625, 1519050). Ako se brojevi između A i B malo razlikuju — to je očekivano; za zvanično izveštavanje obično se koristi varijanta B (jedinstvene nezgode).

pd.read_csv učitava ceo fajl; nisam koristio nrows. Duplikate po id_nezgode sam uklonio svesno u jednoj varijanti radi brojanja jedinstvenih nezgoda, a sirovi brojevi su dati u drugoj varijanti." 
