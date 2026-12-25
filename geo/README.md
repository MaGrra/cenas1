# Kur tas ir?

Vietu minēšanas spēle divām komandām pie viena ekrāna. 20 vietas 20 Eiropas Savienības valstīs, no katras divas bildes.

**Spēlēt:** https://magrra.github.io/cenas1/geo/

Bez interneta: lejupielādē visu mapi `geo` un atver `index.html`.

## Gaita

1. Abas komandas skatās bildes.
2. Viena komanda ieliek kartē spraudīti, otra neskatās. Tad mainās; pirmā spraudīte ir paslēpta.
3. Karte parāda abas spraudītes, īsto vietu, attālumus un punktus.
4. Nākamajā vietā pirmā liek otra komanda. Vietas iet no vieglākām uz grūtākām.

## Punkti

Katra komanda saņem punktus tikai par savu attālumu, tāpēc tuvākā vienmēr dabū vairāk vai tikpat. Līdz 10 km ir 1000 punktu, tālāk `50 + 950 · e^(−(km − 10) / 600)`. Bez spraudītes ir 0.

| Attālums | Punkti |
|---|---|
| 50 km | 939 |
| 100 km | 868 |
| 300 km | 636 |
| 500 km | 470 |
| 1000 km | 232 |
| 2000 km | 84 |

## Taustiņi

Enter tālāk vai apstiprināt, bultiņas pabīda spraudīti, + − 0 karte tuvāk, tālāk, visa, P pauze, M skaņa, F pa visu ekrānu.

## Avoti

Bildes: Wikimedia Commons, autori un licences ir `AUTORI.md` (**tur redzamas atbildes**) un spēles beigās. Karte: Natural Earth.
