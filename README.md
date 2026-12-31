# AntiFake · Top Manta

Kit complet per contrastar la informació i qüestionar els relats racistes, en català i anglès.

## Kits complets

- [Kit complet en català](kit-antifake-ca.pdf): 185 pàgines.
- [Complete toolkit in English](kit-antifake-en.pdf): 188 pages.

Totes dues versions contenen els vuit capítols íntegres, un índex clicable i marcadors de navegació. La maquetació conserva el negre, el verd llima, la tipografia i el logotip dels materials visuals de referència.

## Organització

- `antifake-01.pdf` a `antifake-08.pdf`: capítols complets en català.
- `en/antifake-01.pdf` a `en/antifake-08.pdf`: complete chapters in English.
- `textos/ca/` i `textos/en/`: textos editables per capítol.
- `materials.json`: títols, recompte de pàgines i sumes SHA-256.
- `index.html`, `app.js` i `style.css`: web estàtica, sense procés de compilació.

## Criteris editorials

El català corregeix els fragments en castellà i les errades lingüístiques dels originals. La taula desalineada del capítol 08 es presenta com a consulta per necessitats. Es mantenen els exemples, les preguntes, la llista de comprovació i les referències legals. Els conceptes jurídics del glossari que l’original identifica com a pendents de validació continuen indicats com a pendents. La versió anglesa és una traducció editorial, no una traducció jurídica jurada.


## Radar de rumors i casos reals per a l’aula

- [Banc de casos reals i criteri editorial](casos-reals.html): fitxes AntiFake, puntuació de prioritat per circulació documentada, etiquetes i filtres.
- Quan s’afegeixi un cas manualment, primer cercar almenys tres candidats de fonts de verificació fiables (si n’hi ha), comparar data de darrera circulació, mètriques o evidència qualitativa, rellevància i contrast; seleccionar el de més prioritat entre els casos recents i no duplicats. No inventar mètriques ni confondre data de verificació amb data de circulació. Si no hi ha cap rumor recent prou documentat, indicar-ho abans d’incorporar excepcionalment un cas de l’arxiu.
- Cada fitxa ha de documentar la font i data de les mètriques, plataforma si es coneix, puntuació desglossada (abast 0–4, actualitat 0–3, rellevància 0–2, contrast 0–1) i els cinc passos. Les mètriques històriques no equivalen a trànsit actual. La viralitat no determina la conclusió.
- Inserir el nou bloc al marcador `CASES: INSERT NEW CASES` de `casos-reals.html`, conservar els casos anteriors i les metadades `data-topic`, `data-mechanism`, `data-format`, `data-channel`, `data-reach`, `data-status`, `data-verdict`, `data-score` segons els valors existents als filtres. Per a cada cas, incloure fonts, límits i activitat docent. Reclassificar l’estat editorial quan una recirculació es documenti.

## Publicació

Aquesta proposta es prepara a la branca de revisió. La web de GitHub Pages no s’actualitza fins que s’integren els canvis a la branca de publicació.
