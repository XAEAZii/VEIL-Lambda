[English](README.md) · **Čeština** · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

# VEIL/λ — Veil Lambda

> Stejné světlo. Odlišné vnímání. Jeden zamýšlený pozorovatel.

`VĚDA O ZRAKU` · `SPEKTRÁLNÍ VÝPOČTY` · `ADAPTIVNÍ OPTIKA / VÝZKUM DISPLEJŮ`

**Stav:** Výzkumný koncept před prototypem · **Verze:** 0.1 · **Licence:** Dosud nezvolena

VEIL/λ je návrh displeje se selektivní viditelností podle pozorovatele. Zkoumá, zda lze využít drobné měřitelné rozdíly v lidském zraku k zobrazení zprávy určitému člověku tak, aby ji ostatní obtížně rozpoznali, i když se dívají na stejný fyzický displej.

Ústřední myšlenkou je proměnit metamerismus pozorovatele z problému reprodukce barev na řízený komunikační kanál. Multispektrální displej, individuální psychofyzikální kalibrace a spektrální optimalizace s omezeními by hledaly rozdíl ve vnímání mezi cílovým pozorovatelem a ostatními.

**Důležité:** Jde o testovatelnou výzkumnou hypotézu, nikoliv funkční zabezpečovací produkt. Individuální zrak není prokazatelně unikátní ani kryptograficky tajný. Samotné spektrum nemůže zaručit neviditelnost pro všechny ostatní lidi nebo kamery. Pro vyšší úroveň ochrany je navržena samostatná směrová či uzavřená optická cesta.

## Obsah

1. [Vědecký základ](#1-vědecký-základ)
2. [Režimy a cíle](#2-režimy-a-cíle)
3. [Architektura](#3-architektura)
4. [Adaptivní kalibrace](#4-adaptivní-kalibrace)
5. [Spektrální kodér a matematický model](#5-spektrální-kodér-a-matematický-model)
6. [Omezení soukromí a model hrozeb](#6-omezení-soukromí-a-model-hrozeb)
7. [Hardware a software](#7-hardware-a-software)
8. [Experimentální protokol](#8-experimentální-protokol)
9. [Plán vývoje a otevřené otázky](#9-plán-vývoje-a-otevřené-otázky)
10. [Bezpečnost, etika a zdroje](#10-bezpečnost-etika-a-zdroje)

## 1. Vědecký základ

Za denního osvětlení zajišťují barevné vidění především tři typy čípků (L, M, S). Jejich spektrální citlivosti se překrývají. Oko nemá jedinou osobní vlnovou délku a ani zorné pole samo o sobě není spektrálním identifikátorem. Využitelnou vlastností by mohlo být individuální zobrazení fyzikálního spektra na vnímaný kontrast.

Propustnost čočky, makulární pigment, fotopigmenty, citlivost čípků a zpracování zrakového signálu se mezi lidmi liší. Dvě různá spektrální rozložení výkonu (SPD) mohou vypadat shodně pro člověka A, ale odlišně pro člověka B. Jde o **metamerismus pozorovatele** [1, 2]. Asanův model [1] nabízí fyziologický populační model osob s běžným barvocitem, nikoliv důkaz biometrické jedinečnosti. Metoda *silent substitution* [3] ukazuje příbuzný princip řízení aktivace fotoreceptorů více primárními spektry a individuální kalibrací, nikoli výlučnou viditelnost pro jednoho člověka.

VEIL/λ zkoumá, zda lze rozdíly záměrně zesílit při realistických omezeních jasu, prostředí a šumu. Běžná kalibrace rozdíly potlačuje; projekt je chce cíleně využít.

| Pozorovatel | Spektrum pozadí | Spektrum znaku | Žádoucí vjem |
|---|---|---|---|
| Cílový uživatel | S₀ | S₁ | Čitelný znak |
| Známý okolní pozorovatel | S₀ | S₁ | Jednolitá plocha |
| Neznámý pozorovatel | S₀ | S₁ | Nejistý; nutno měřit riziko |
| Kamera | S₀ | S₁ | Potenciálně rekonstruovatelný vzor |

V režimu sdíleného spektra jsou fyzikální spektra pro všechny stejná. Tabulka znázorňuje cíl, nikoliv naměřené výsledky.

## 2. Režimy a cíle

| Režim | Princip | Použití | Úroveň ochrany |
|---|---|---|---|
| A — Spectral Lab | Sdílené multispektrální světlo, kalibrované modely | Důkaz selektivní viditelnosti | Pouze výzkum |
| B — Adaptive Veil | Režim A, sledování změn, nejistoty a riziková brána | Kontrolované demonstrace s nízkými důsledky | Podmíněná, měřená |
| C — Private Optics | Autentizace a sledovaná pozorovací zóna nebo uzavřená optika u oka; volitelná spektrální vrstva | Vyšší úroveň soukromí | Nutné nezávislé ověření izolace |

Prvním cílem je reprodukovatelný rozdíl mezi dvěma skutečnými lidmi s běžným barvocitem, nikoliv jedinečnost na celé planetě. Následují nezávislé skupiny a odhad úniku. Režim C je samostatná architektura; nesmí být vydáván za důkaz spektrální hypotézy bez brýlí.

Mimo rozsah projektu: čtení myšlenek, zdravotní diagnostika, univerzální neviditelnost, tajné biometrické sledování, zaručená ochrana před kamerami či nahrazení autentizovaného šifrování.

## 3. Architektura

```mermaid
flowchart TD
    U[Cílový pozorovatel] --> C[Adaptivní kalibrace]
    E[Okolní světlo a sledování pohledu] --> C
    C --> P[Model pozorovatele a nejistota]
    D[Naměřená spektra a stav zařízení] --> O[Spektrální optimalizátor]
    P --> O
    B[Populační modely a známí pozorovatelé] --> O
    M[Zpráva nebo maska znaku] --> O
    O --> R[Odhad čitelnosti a úniku]
    R --> G{Riziková a bezpečnostní brána}
    A[Autentizace a optická izolace] --> G
    G -->|Podmínky splněny| X[Multispektrální vykreslení]
    G -->|Selhání nebo nejistota| N[Veřejná neutrální plocha]
    X --> V[Displej / volitelná soukromá optická cesta]
    V --> U
    V -. sdílený režim .-> Y[Ostatní lidé / kamery]
    U -->|Ověřovací odpovědi| C
    X -->|Měření výstupu a změn| D
```

Brána řídí skutečný obrazový buffer, nikoli pouhé překrytí tajné zprávy. Nezávislý hardwarový watchdog zhasne výstup při poruše řadiče, telemetrie nebo bezpečnostních limitů. Neutrální snímek neobsahuje žádná tajná data. Vyšší režim vyžaduje samostatnou kontrolu identity a optické izolace.

```mermaid
flowchart LR
    S[Stejný fyzikální obraz S0 a S1] --> T[Odezva cílového oka]
    S --> B[Odezva okolního pozorovatele]
    S --> C[Odezva kamery]
    T --> T1[Cíl: viditelný znak]
    B --> B1[Cíl: nerozpoznatelný znak]
    C --> C1[Možná rekonstrukce spektrálního rozdílu]
```

Diagramy popisují návrh, nikoli výsledky měření.

## 4. Adaptivní kalibrace

Registrace automatizuje výběr podnětů, odhad parametrů a validaci. Běžná kamera oka však nedokáže přímo určit subjektivní vjem. Uživatel poskytuje krátké psychofyzikální odpovědi. Eye-tracking slouží ke kontrole fixace, zornice a geometrie pohledu.

**Kalibrace zařízení:** Kalibrovaným spektroradiometrem změřit SPD každého kanálu při různých úrovních buzení. Vytvořit linearizační tabulky; změřit tepelný a spektrální drift, přeslechy kanálů, prostorovou uniformitu, závislost na úhlu, časování a kvantizaci. Před testy na lidech určit bezpečný provozní rozsah.

**Registrace uživatele:** Vycházet z fyziologického populačního modelu a adaptovat zrak na kontrolované neutrální pole. Náhodně předkládat porovnání barev a úlohy nucené volby ze dvou možností (2AFC), včetně snadno viditelných a prázdných kontrol. Účastník zvolí interval nebo místo se vzorem. Odhadnout nízkorozměrný individuální model, prahy kontrastu a nejistotu. Ověřit na nepoužitých spektrálních dvojicích. Podle potřeby měřit oči zvlášť, poté binokulárně. Výsledek pro jednu velikost pole nebo jas nelze automaticky přenést do jiného prostředí.

**Rekalibrace při spuštění:** Krátká necitlivá ověřovací sekvence; profil aktualizovat jen ze spolehlivých odpovědí. Sledovat okolní osvětlení, vzdálenost, pozici hlavy, pohled a teplotu zařízení. Při překročení validovaného rozsahu pozastavit chráněný obraz a vyžádat ověření. Stárnutí, změny korekce zraku, adaptace či změny oka mohou vyžadovat novou registraci. Absence odpovědi nedokazuje neviditelnost.

Profil: pseudonymní ID, verze kalibrace zařízení, efektivní matice odezvy, kovariance parametrů, prahy podle podmínek, platné rozsahy, datum, opakovatelnost, souhlas a expirace. Ukládat pokud možno lokálně a šifrovaně, umožnit smazání. Profil není autentizační tajemství.

```mermaid
stateDiagram-v2
    state "Neutrální plocha" as N
    state "Kalibrace" as C
    state "Validace" as V
    state "Připraveno" as R
    state "Zobrazení" as D
    state "Opětovná kontrola" as K
    [*] --> N
    N --> C: Souhlas a spuštění
    C --> V: Odhad modelu
    V --> R: Testy prošly
    V --> N: Nespolehlivý model
    R --> D: Brána povolila režim
    D --> K: Změna podmínek
    K --> R: Validace prošla
    K --> N: Selhání nebo nejistota
    D --> N: Porucha / stop / timeout
    R --> N: Konec relace
```

## 5. Spektrální kodér a matematický model

### Dopředný model

Pro `K` nezávisle řízených primárních spekter `p_k(λ)` a linearizované hodnoty buzení `x ∈ [0,1]^K` v aditivním kalibrovaném systému:

```text
S(λ; x) = Σ[k=1..K] x_k p_k(λ)
A_i[j,k] = ∫ q_i,j(λ) p_k(λ) dλ
r_i(x) = A_i x + r_ambient,i
```

`q_i,j` je efektivní spektrální citlivost pozorovatele `i` pro receptorový kanál `j` (zpočátku L, M, S). `A_i` je ve zjednodušeném fotopickém modelu matice `3 × K`. Skutečný systém zohledňuje adaptaci, časové a prostorové zpracování, geometrii a nelinearity. Příspěvek okolí se v lokálním rozdílu odečte jen při shodném osvětlení obou oblastí; může měnit prahy kontrastu.

Pro pozadí `x0` a znak `x1 = x0 + d` je rozdíl receptorové odezvy `A_i d`. Přibližná detekovatelnost:

```text
D_i(d, c) = || W_i(c) A_i d ||₂
```

`c` označuje podmínky pozorování, `W_i` se odhaduje z kontrastních prahů a šumu. Není univerzální barevnou metrikou; vyžaduje validaci. Jasové rozdíly, hrany, tyčinky a časové efekty mohou jednoduchý LMS model narušit.

### Nulový prostor

Pro přesnou shodu odezvy jednoho okolního pozorovatele B platí `A_B d = 0`. Pokud `K > rank(A_B)`, existuje nenulový nulový prostor. Lze v něm hledat perturbaci s `A_T d ≠ 0` pro cílovou osobu T, pokud má dostatečně jinou odezvu a dovoluje to hardware.

Pro více lidí sestavíme jejich matice pod sebe do `A_stack`. Dimenze nulového prostoru je `K - rank(A_stack)`. Hodnost může vyrůst natolik, že žádný nenulový společný přesný metamer nezbude. Další kanály pomáhají pouze tehdy, poskytují-li užitečné nezávislé stupně volnosti.

### Robustní optimalizace

Sestavit soubor známých i syntetických modelů s nejistotami. Hledat co největší minimální detekovatelnost pro cílového uživatele a současně omezit nejhorší detekovatelnost ostatních v definovaném rozsahu:

```text
maximize_d     min_{a in U_T, c in C} D_T(d, c; a)
subject to     max_{a in U_i, c in C} D_i(d, c; a) <= tau_leak  for each i
               0 <= x0 + d <= 1
               safe_output(x0, x0 + d, c) = true
               artifact_and_brightness_limits(d, c) = true
```

`U_T` a `U_i` jsou množiny možných parametrů; `C` jsou validované podmínky. `tau_leak` je předem určený experimentálně kalibrovaný práh, nikoliv záruka nulové detekce. Nutné je splnit i minimální čitelnost cíle. Při neřešitelnosti vrátit neutrální plochu. Začít SVD a analýzou nulového prostoru, potom omezenými lineárními či konvexními podúlohami pro kandidátní směry. Obecná maximalizace normy/minimax není automaticky konvexní. Kvantované kandidáty ověřit na skutečném zařízení. Populační kvantil není mez nejhoršího případu ani záruka pro neznámé lidi.

Pro masku znaku `m(u,v) ∈ [0,1]` použít `x(u,v) = x0 + m(u,v)d`. Kontrolovat mezihodnoty, vyhlazení hran, zarovnání kanálů, přechody a kvantizaci. Začít statickými dvojicemi ploch, teprve poté textem. Více personalizovaných zpráv současně přidává další omezení a nemusí být řešitelné.

## 6. Omezení soukromí a model hrozeb

**Základní omezení:** Pokud má jiný člověk stejnou efektivní spektrální odezvu a detekční práh jako cílový pozorovatel za shodných podmínek, uvidí v tomto modelu i stejný sdílený podnět. Při libovolně blízkých odezvách a nenulové rezervě čitelnosti plyne z kontinuity, že vzor mohou rozpoznat i podobní pozorovatelé. Žádná konečná databáze, počet primárních kanálů ani adaptivní kalibrace neprokazují celosvětovou jedinečnost.

| Hrozba | Opatření | Zbytkové riziko |
|---|---|---|
| Podobný či neznámý zrak | Rozmanité nezávislé skupiny, rezervy nejistoty, odmítnutí kandidáta | Únik v čistě spektrálním režimu |
| Adaptace, pohled, úhel | Krátká ověření, senzory a zhasnutí | Neměřené změny vjemu |
| RAW kamera, multispektrální senzor | Instrumentované testy, fyzické stínění v soukromém režimu | Rekonstrukce sdíleného signálu |
| Odrazy, pohled z boku, ztráta sledování | Uzavřená optika / validované zóny, měření přeslechů, zhasnutí | Odrazy, souběžný pohled a latence |
| Podvržení identity nebo krádež profilu | Samostatná autentizace, případně živost, šifrovaný profil | Kompromitace zařízení nebo autentizace |
| Opakované sledování | Test kumulovaného úniku, ochrana digitální cesty | Slabý kontrast může být rozpoznán |

Klasifikátor uživatelů není důkazem neviditelnosti obrazu. Eye-tracking neumí zjistit práh nepozorované osoby. V režimu C použít uzavřený optický kanál u oka nebo samostatně ověřenou směrovou izolaci, autentizaci a princip *fail closed*. Kamera v autorizované optické cestě zůstává hrozbou. Data při uložení a přenosu chránit běžným šifrováním a řízením přístupu. Citlivý otevřený text nikdy neposílat do sdíleného režimu.

### Koncepční pseudokód bezpečnostní brány

```python
def render(request, state):
    if not state.hardware_safe or not state.device_calibration_valid:
        return blank_output()
    if not state.profile_fresh or not state.context_in_validated_range:
        return neutral_frame()
    if not state.candidate_validated or not state.risk_gate_passed:
        return neutral_frame()
    if request.sensitive:
        if request.mode != "PRIVATE_OPTICS":
            return neutral_frame()
        if not (state.authenticated and state.optical_isolation_valid):
            return neutral_frame()
    return validated_frame(request)
```

Nejde o implementaci. Izolaci a prahy je nutné navrhnout a změřit, nelze je odvodit jen ze skóre modelu.

## 7. Hardware a software

| Komponenta | Navržený začátek | Účel |
|---|---|---|
| Spektrální zdroj | 6–12 kandidátních viditelných LED kanálů, výběr po analýze hodnosti a výkonu | Spektrální stupně volnosti |
| Optická lavice | Difuzní, odstíněné dvě plochy nebo zarovnaná projekce | Odstranění vedlejších prostorových vodítek |
| Spektroradiometr | Kalibrovaný, vhodné rozlišení a geometrie | SPD a drift |
| Budiče | Stabilní proud, dostatečná efektivní bitová hloubka (ověřit 12–16 bitů), synchronizace | Jemné opakovatelné řízení |
| Senzory | Okolní světlo, teplota, volitelně eye-tracker | Kontrola platnosti podmínek |
| Řadič | Počítač a nezávislý bezpečnostní obvod | Optimalizace a zhasnutí |
| Soukromá optika (později) | Uzavřený prohlížeč nebo charakterizovaný směrový displej | Samostatná fyzická ochrana |

Počet kanálů a bitová hloubka jsou počáteční návrhy. RGB monitor obvykle nemá dost nezávislých spektrálních stupňů volnosti. Screenshot multispektrální podnět nezachová. Začít statickým viditelným světlem nízké záře; laser, UV, intenzivní záblesky ani rychlé blikání nejsou pro první experiment potřeba.

Možný stack: Python, NumPy/SciPy, CVXPY jen pro prokazatelně konvexní formulace, PsychoPy, abstrakce řízení LED, strukturované záznamy experimentů se spektry a nejistotami. Později Rust/C++ pro real-time řadič. Jde o návrhy, nikoliv existující závislosti.

```text
veil-lambda/                 # budoucí struktura
├── README.md
├── README.cs.md
├── README.ja.md
├── README.zh-CN.md
├── models/                 # modely pozorovatelů
├── calibration/            # kalibrace zařízení a zraku
├── optimizer/              # spektra a nejistoty
├── renderer/               # masky a kvantizace
├── safety/                 # brána a bezpečnostní obvody
├── experiments/            # protokoly a analýzy
├── hardware/               # spektrální data a návrhy
└── tests/                  # simulace a testy úniku
```

V této fázi jsou dodány pouze čtyři soubory README.

## 8. Experimentální protokol

**Fáze 0 — Simulace a ověření zařízení:** Použít naměřená nebo explicitně syntetická spektra a publikovaný populační model [1]. Měnit počet kanálů, polohu spekter, výkony a podobnost pozorovatelů. Měřit četnost řešení, nejhorší únik, singulární hodnoty a citlivost na nejistoty. Oddělit optimalizační a validační modely. Simulace nejsou důkazem na lidech. Před expozicí ověřit stabilitu a bezpečnost.

**Fáze 1 — Dvě osoby:** Se souhlasem a příslušným etickým posouzením zkalibrovat dva pozorovatele. Najít spektrální dvojici shodnou pro jednoho a odlišnou pro druhého. Náhodně míchat shodné, viditelné a kandidátní podněty v kontrolovaných podmínkách. Vyměnit role, použít nezávislé pokusy a další relaci. Nejprve detekce, potom čitelnost. Zaznamenat spektra, intervaly spolehlivosti i neúspěchy.

**Fáze 2 — Skupina:** Průzkumně 20–30 souhlasících dospělých, různé věkové skupiny, později i odlišný barvocit a korekce. Oddělit trénovací a validační osoby. Kandidáty vytvářet bez profilů nezávislé skupiny. Slepé náhodné testy detekce 2AFC (náhoda 50 %), samostatná identifikace znaků a volný přepis. Prázdné i pozitivní kontroly, více relací, odchylky úhlu, osvětlení a kamery. Zohlednit závislost pokusů v rámci osoby a relace.

| Metrika | Navržený výzkumný cíl (nedosažený) |
|---|---|
| Identifikace znaku cílem | ≥ 95 % v předem definované úloze s uvedenou nejistotou |
| Detekce ostatními | Horní jednostranná mez spolehlivosti ≤ 55 % v 2AFC pro zkoumanou populaci a podmínky; kontrola individuálních odchylek |
| Dekódování ostatními | Definovat náhodnou úspěšnost a únik; mez na úrovni osob |
| Opakovatelnost | Více dní a validovaných podmínek bez nekontrolovaného driftu |
| Bezpečnostní brána | Zhasnutí v naměřené definované latenci při ztrátě platnosti nebo bezpečnosti |
| Optický/kamerový únik | Uvést rekonstrukci a přeslechy; bez tvrzení o tajnosti sdíleného režimu |

Cíle upřesnit výpočtem statistické síly a předregistrací. Nevýznamný rozdíl proti náhodě neprokazuje neviditelnost; využít ekvivalenční či vhodný jednostranný test proti předem stanovené hranici úniku. Detekce slabé hrany není čtení zprávy. Uvést i neúspěšné registrace a případy bez řešení.

**Kolik lidí?** Při nulovém počtu osob splňujících předem definované kritérium úniku u `n` nezávisle vybraných reprezentativních pozorovatelů je přesná horní jednostranná 95% binomická mez `1 - 0.05^(1/n)`, přibližně `3/n`. Pro 30 osob asi 9,5 %, pro 299 těsně pod 1 %, pro 2 995 těsně pod 0,1 %. Opakované pokusy nezvyšují počet nezávislých lidí. Výsledek závisí na výběru a spolehlivém vyhodnocení úniku; neprokazuje univerzální neviditelnost.

**Fáze 3 — Nezávislé ověření a soukromá optika:** Rozšířit reprezentativní skupinu, hledat podobné pozorovatele, testovat opakované pozorování a snímání. Nezávisle ověřit izolaci, ztrátu sledování, odrazy a přístupová práva. Publikovat i negativní výsledky a platný provozní rozsah. Neúspěch čistě spektrální hypotézy je platný výsledek; soukromá optika jej nezmění v úspěch.

## 9. Plán vývoje a otevřené otázky

- [ ] **M0 / Simulace:** spektra, modely, SVD a únik.
- [ ] **M1 / Optická lavice:** nezávislé kanály, kalibrace, posouzení bezpečnosti.
- [ ] **M2 / Dvě osoby:** slepé opakovatelné rozlišení nebo zdokumentované selhání.
- [ ] **M3 / Adaptivní kalibrace:** nejistoty, drift, ověření a neutrální fallback.
- [ ] **M4 / Nezávislá skupina:** pokrytí, únik, podobné osoby a artefakty.
- [ ] **M5 / Soukromá optika:** autentizace, izolace, přeslechy a poruchové stavy.
- [ ] **M6 / Reprodukovatelný výstup:** data v souladu se souhlasem, spektra, protokoly a licence.

Otázky: Jak velký je využitelný spektrální rozdíl mezi lidmi? Jak často neexistuje řešení? Která spektra poskytují nejlepší robustní separaci? Předpovídají modely neznámé pozorovatele? Jak jsou stabilní napříč relacemi a očima? Přidá prostorové kódování skutečně výhodu? Lze omezit únik kamerám fyzickou izolací bez nepodložených bezpečnostních slibů?

Možné využití podle výsledků: výzkum vnímání, interaktivní umění, personalizované vizuální signály a nízkorizikové demonstrace. Pro citlivá pracovní či zdravotní data je nutná samostatně validovaná soukromá cesta.

## 10. Bezpečnost, etika a zdroje

Testy s lidmi vyžadují informovaný souhlas, příslušné etické posouzení, možnost odstoupit, bezpečné limity jasu a expozice, přístupnost a ochranu fyziologických údajů. Začít statickými podněty bez rychlého blikání. Zajistit odborné posouzení fotobiologické bezpečnosti a určit použitelné normy (např. rodina IEC 62471 [5]). Tento dokument není bezpečnostní certifikát ani specifikace zdravotnického prostředku. Bez souhlasu neodvozovat identitu, zdraví ani barvocit; neprovádět skryté testy na okolních lidech.

### Odborné zdroje a související práce

1. Asano, Y., Fairchild, M. D., & Blondé, L. (2016). [Individual Colorimetric Observer Model](https://doi.org/10.1371/journal.pone.0145671). *PLOS ONE*. Model individuálních pozorovatelů.
2. [Mapping Quantitative Observer Metamerism of Displays](https://doi.org/10.3390/jimaging9100227) (2023). *Journal of Imaging*. Závislost metamerismu na displeji.
3. [Protocol for isolation of melanopsin and rhodopsin in the human eye using silent substitution](https://pmc.ncbi.nlm.nih.gov/articles/PMC10011832/) (2023). Vícekanálová kalibrace a validace.
4. RIT (2015). [Reducing Observer Metamerism in Wide-gamut Multiprimary Displays](https://www.rit.edu/spotlights/reducing-observer-metamerism-wide-gamut-multiprimary-displays). Výzkum víceprimárních displejů.
5. IEC (2023). [IEC 62471-7:2023](https://webstore.iec.ch/en/publication/68810). Fotobiologická bezpečnost převážně viditelných zdrojů; posoudit použitelnost pro aparaturu.
6. [US20220327982A1 — Metameric stabilization via custom viewer color matching function](https://patents.google.com/patent/US20220327982A1/en) (2022). Související patentová publikace o individuální kalibraci; neprokazuje selektivní soukromí ani patentovatelnost.

Jde o výzkumnou specifikaci, nikoliv systematickou rešerši nebo patentové prověření. VEIL/λ je pracovní název bez ověření ochranných známek a domén. Neexistuje deklarovaný prototyp, měření, certifikace ani zvolená licence.

---

**VEIL/λ** · Vnímání jako parametr, nikoliv slib.

[English](README.md) · **Čeština** · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)
