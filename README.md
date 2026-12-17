# scenare.nosko.sk

Interaktívny model elektrizačnej sústavy SR 2010–2050 (Andrej Nosko), samostatná stránka pre GitHub Pages.

## Nasadenie

1. Na GitHube vytvorte verejný repozitár (napr. `scenare`) a nahrajte doň všetky súbory z tohto priečinka.
2. Settings → Pages → Source: *Deploy from a branch*, branch `main`, priečinok `/ (root)`.
3. Settings → Pages → Custom domain: `scenare.nosko.sk` (súbor `CNAME` ho už obsahuje), po overení zapnúť *Enforce HTTPS*.
4. V DNS pre nosko.sk (Forpsi) pridať záznam: `scenare` CNAME `<používateľ>.github.io.`
5. V Google Search Console (doména nosko.sk je už overená) odoslať `https://scenare.nosko.sk/sitemap.xml`.

Stránka je kópia verejného Claude artifactu „Scenáre elektrizačnej sústavy SR“, doplnená o `lang="sk"`, titulok, meta popis, kanonickú adresu, Open Graph, štruktúrované dáta, GA4 (G-GJWT7NCLQJ) a pätičku s odkazom na www.nosko.sk.
