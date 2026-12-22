# Kalkulator momentu dokręcenia złącza z uszczelnieniem czołowym

Prosty kalkulator w przeglądarce, który liczy, jakim momentem dokręcić nakrętkę złącza gwintowanego z płaską uszczelką czołową, żeby **gaz nie uciekał, a uszczelka nie została zgnieciona**.

**▶ Uruchom:** https://ty-mech-engineer.github.io/Tightness-of-the-seal/

Działa jako jeden plik HTML: bez instalacji i bez serwera, także na telefonie.

## Co uwzględnia

| Element | Dane wejściowe |
|---|---|
| Gwint | G (BSPP), metryczny drobnozwojny, UNF albo własny: średnica, skok, kąt zarysu |
| Wytrzymałość gwintu | długość gwintu w zaczepie, materiał nakrętki i korpusu (Rm, τB/Rm), wymagany zapas |
| Nakrętka i smarowanie | tarcie w gwincie μG, tarcie pod nakrętką μK, średnice oparcia nakrętki |
| Uszczelka | wymiary, nacisk min i maks z karty **albo** nieszczelność z karty (jeden punkt lub krzywa 2–3 punktów), relaksacja [%] |
| Gaz | rodzaj gazu, ciśnienie robocze, współczynnik bezpieczeństwa k |

## Co pokazuje

- moment dokręcenia i **okno montażowe** od momentu minimalnego (szczelność) do maksymalnego (zgniot uszczelki),
- siłę docisku oraz nacisk na uszczelkę przy montażu i w pracy,
- zapas na ścięcie gwintu nakrętki i korpusu; gdy gwint jest słabszy od uszczelki, ogranicza on górną granicę okna montażowego,
- szacowaną nieszczelność złącza w mg/s i ml/min oraz wykres nieszczelności w funkcji momentu,
- porównanie momentu przy różnym smarowaniu,
- podział momentu: docisk, tarcie w gwincie, tarcie pod nakrętką,
- **obliczenia krok po kroku** z podstawionymi liczbami,
- ostrzeżenia, np. olej przy tlenie albo zacieranie stali nierdzewnej na sucho.

## Metoda

```
A_G   = π/4·(Dz² − Dw²)                    pole uszczelki
F_p   = π/4·G²·p                           siła od ciśnienia, G = (Dz + Dw)/2
F     = k·(Q_min·A_G + F_p) / (1 − R)      wymagana siła docisku
F_max = Q_max·A_G                          maksymalna siła dla uszczelki

M = F·( P/(2π) + μG·d₂/(2·cos(α/2)) + μK·D_Km/2 )      VDI 2230

Ścięcie gwintu (L – długość w zaczepie, τB = (τB/Rm)·Rm):
A_n = π·L·d·(1/2 + tan(α/2)·(d − d₂)/P)        nakrętka
A_k = π·L·D₁·(1/2 + tan(α/2)·(d₂ − D₁)/P)      korpus
zapas = min(A_n·τB,n ; A_k·τB,k) / F ≥ S
```

**Tryb nieszczelności.** Wartość z karty, zmierzona np. wg DIN 3535-6 lub EN 13555, jest przeliczana na złącze przy założeniu przepływu lepkiego:

```
L = L_ref · (U/U_ref) · (b_ref/b) · (M/η)/(M/η)_ref · (p₁² − p₀²)/(p₁,ref² − p₀²)
```

- Przy jednej wartości z karty nacisk z badania pełni rolę nacisku minimalnego.
- Przy krzywej kalkulator dopasowuje zależność L = a·Q⁻ⁿ i szuka najmniejszego nacisku, przy którym złącze spełnia wymaganą nieszczelność.

## Ograniczenia

- To narzędzie do **szacowania**. Jeśli producent złącza podaje moment, obowiązują dane producenta.
- Współczynniki tarcia mają rozrzut ±20–30% i to one najbardziej wpływają na wynik.
- Model zakłada sztywne złącze i równomierny nacisk na całej powierzchni uszczelki.
- Sprawdza ścięcie zwojów gwintu przy równomiernym obciążeniu zwojów. Nie sprawdza rozerwania korpusu ani nakrętki poza gwintem.
- Wartości przy materiałach (naciski, relaksacja) są orientacyjne. Zastąp je danymi z karty producenta.
- Po montażu instalacji gazowej zawsze wykonaj próbę szczelności.

## Źródła

- VDI 2230 Blatt 1: obliczanie połączeń śrubowych (moment dokręcenia, współczynniki tarcia)
- DIN 3535-6: uszczelki do instalacji gazowych (badanie nieszczelności)
- EN 13555: parametry uszczelek do obliczeń połączeń kołnierzowych
- ASME BPVC Section VIII Div. 1, Mandatory Appendix 2: współczynniki uszczelek m, y

## Licencja

MIT. Szczegóły w pliku [LICENSE](LICENSE).

---

*Tightening torque calculator for threaded unions with flat face-seal gaskets in gas service (VDI 2230, DIN 3535-6, EN 13555). UI in Polish.*
