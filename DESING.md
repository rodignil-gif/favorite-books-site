# Mechanický Karneval - Design Document

## 1. Název hry a High Concept

**Název:** Mechanický Karneval  
**Podžánr:** 2D Platformer Roguelike  
**Ústřední myšlenka:** Gigantický cestující mechanický cirkus existující mezi městy a dimenzemi. Hráč ovládá bývalého akrobata Téa, který zemřel během představení, ale byl vzkříšen сrdcem cirku. Znovu a znovu projde měnícími se arenami, kulisami, věžemi rekvizit a párovými mechanismy, aby sesadil režiséra Karnevalu.

---

## 2. Svět a Sužet

### Syttting
Mechanický Karneval je žijící organismus - geniální a krutý. Existuje mimo normální prostor a čas, přijíždí do měst a dimenzí jako kočovný cirkus. Všechno v něm je mechanické, párou poháněné, živé a mrtvé zároveň.

### Příběh
Téo byl hvězdným akrobatou Karnevalu. Během jednoho představení se něco pokazilo - možná sabotáž, možná neštěstí - a Téo padl. Namísto smrti byl jeho vědomí absorbováno Srdcem Karnevalu - obrovským mechanickým motorem, který pohání celou konstruksi. Téo si musí uvědomit, že je vězněm v nekonečné smyčce představení. Aby se osvobodil, musí dosáhnout Ředitele Posledního Představení.

---

## 3. Hlavní Hrdina a Klíčové Postavy

### Téo - Hlavní Postava
- Bývalý akrobat s krůmovým hákem a holí
- Obratný a elegantní v pohybu
- Částečně se stává mechanickým, čím dál, tím víc se stává součástí Karnevalu
- Paradoxně chce utéci, ale také chce hrát

### Madame Rula - Věštkyně
- Temavouhoučká věštkyně prodávající nesmělá požehnání
- Dává Téovi dočasné supernopošnosti výměnou za riziko
- Enigmatická, myší na stranách Ředitele
- Pravděpodobně i ona je věznecí v Karnevalu

### Pan Hřebík - Mechanik
- Sběrač a prodejce mechanických vylepšení
- Vinou jeho lze Téa modifikovat a zlepšit
- Ticho hovořící, komunikuje skrz stukot a škrtění
- Zná tajemství všech součástí Karnevalu

---

## 4. Nepřátelé a Bossové

### Běžní Nepřátelé
1. **Zavodní Klauni** - Humanoidní figuríny s rozhlasy a kostkami
2. **Bezliché Marionety** - Loutky bez osobnosti, kontrolované drátěnými řetězy
3. **Pároví Tvorové** - Hybridní stvoření z páry a trčícího železa
4. **Hříšné Mechaniky** - Bezjmenní roboti, kteří hlídají vstup

### Bossové
1. **Dvojčata na Laně** - Dva spoutaní akrobati, prvý Boss
2. **Orchestr Bez Dechu** - Pěti hudebních autorů v jednom těle, midgame Boss
3. **Ředitel Posledního Představení** - Finální Boss, věčný režisér Karnevalu

---

## 5. Core Gameplay Loop

1. **Vstup na Arenu** - Nové představení, nové aréna, nové topologie
2. **Akrobatika a Boj** - Skaká, hák, kombinace pohybů
3. **Sbírání Magnetů** - Padlými padou mechanické magnety
4. **Modifikace u Pana Hřebíka** - Upgrade těla a schopností
5. **Požehnání od Madame Ruly** - Risky bonusy na běh
6. **Střetnutí s Bossy** - Progrese skrze porážku ikon Karnevalu
7. **Návrat do Středu** - Metapreze a odhalení pravdy

---

## 6. Roguelike Mechaniky a Meta-Progrese

### Roguelike Prvky
- **Procedurální generace:** Nové arény a jejich rozvržení
- **Permadeath:** Smrt = návrat na start (ale meta-progrese se uchovává)
- **Run-based:** Každé představení trvá 20-50 minut

### Meta-Progrese
- **Sbírka Loutí:** Postupem se sbírají popis loutek v Karnevalu
- **Permanentní Vylepšení:** Určité modifikace jsou trvalé
- **Příběh se odhaluje:** Postupem se seznamujeme s historií Téa a Karnevalu

---

## 7. Areny a Akty

1. **Hlavní Манжа** - Centrální aréna pod kupolou
2. **Kulisny a Zákulisí** - Chaos pískovyсh pozic a dráu za scénou
3. **Věž Rekvizit** - Vertikální výzva s padajícím nářadím
4. **Srdce Karnevalu** - Jádro stroje, pulzující a živé
5. **Sál Zrcadel** - Iluze a hlasy z minulosti
6. **Poslední Představení** - Finální aréna s Ředitelem

---

## 8. Art-Styl

- **Estetika:** Steampunk-Theater hybris
- **Inspirace:** Art Deco + Victorian Grotesque + Reddy to Wear robotika
- **Portrétování:** Ozbrojeny dekoratívní prvky se železem, mosazí a dřevem
- **Osvětlení:** Teplé zářivky a reflektory, studené stíny

---

## 9. Paleta Barev

- **Primární:** #2d1b3d (hluboká fialová), #d4af37 (zlatá)
- **Sekundární:** #8B4513 (hnědá-měď), #2F4F4F (tmavě modrolezavá)
- **Akcentu:** #FF6B35 (oranžová-paprika), #1B3A3E (petrolejová)
- **Background:** #1a0f1a (tmavá čokoláda)
- **UI elementy:** Kované rohy, ozdobné rámce, vzhled vstupenek

---

## 10. UI/UX Styl

- **Estetika:** Viktoriánský teater + mechanické prvky
- **Ikony:** Stylizované na cirkusové a mechanické symboly
- **Interface:** Tmavý s mosazným zdobením, vzhled vstupenek a plakátů
- **Feedback:** Zvukové efekty, skřípající zvuky, zvony
- **Podání:** Přírodní a elegantní, bez barvy, která by selhala

---

## 11. Animace a Motion Language

- **Pohyb Téa:** Elegantní, ovládaný, s akcenty na akrobatiku
- **Přechody:** Párou, kouřem a mechanickými kliknuty
- **Efekty:** Kouř, páry, reflektory, stíny
- **Kamera:** Kinematická, sledující dramatické momenty
- **UI animace:** Orientální motiv, kulesa, páry

---

## 12. Typografie

- **Primární:** Elegant sans-serif jako Art Deco (Arial Black nebo podobně)
- **Textury:** Zdobné, art nouveau prvky, ciferníky
- **Kontrast:** Zlatý a bílý na tmavém pozadí
- **Hierarchie:** Odstupňovaná, s elegancí a tím

---

## 13. Hudební Nálada

- **Žánr:** Jazz + Orchestral + Industrial + Circus-like
- **Tempo:** 100-130 BPM, živý a energický
- **Instrumentace:** Orchestrální, saxofony, trubky, mechanické zvuky
- **Zvukový design:** Propletení hudby s mechanickým klikem a párou

---

## 14. Struktura Webové Stránky

1. Header s logem a navigací
2. Hero sekce - velká scéna v Karnevalu
3. O Karnevalu - lore a atmosféra
4. Téův Příběh - Kdo je Téo a proč hraje
5. Personáže - Madame Rula, Pan Hřebík, Bossové
6. Areny a Akty - galerie představení
7. Mechaniky - akrobatika, modifikace, požehnání
8. Proč Hrát - unikátní prodejní body
9. Roadmapa - plánované aktualizace
10. CTA - Wishlist
11. Footer

---

## 15. Nápady na CTA Blok

1. "Kup si Vstupenku" - Buy/Wishlist
2. "Přihlášení k odběru novinek"
3. "Podpořit na Patreon"
4. "Discord komunita"

---

## 16. Nápady na Dekorační Prvky

- Kouň a páry animace
- Rotující ozubená kola
- Reflektory a stíny
- Vintage cirkulové plakáty
- Vstupenky a tržní lístky
- Ciferníková grafika
- Elegantní hranice a rámce

---

**Design Document Verze:** 1.0  
**Napsáno pro:** Mechanický Karneval - Indie Game Promo Website
