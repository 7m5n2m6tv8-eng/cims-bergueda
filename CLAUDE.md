# CLAUDE.md — Club Esportiu Cims del Berguedà

Proyecto de **Izan Pimentel Pérez** (estudiante de TD2 de media montaña, Institut de l'Esport de Barcelona).
Trabajo final del módulo **MEE_4 Organització i Legislació Esportiva**: crear un club deportivo (simulado/ficticio).

## Enunciado (literal, en catalán)

> Utilitzant com a referència el temari, i simulant una situació real o bé una de fictícia, has de crear un club esportiu incloent els següents punts:
> 1. Introducció — a. Context històric · b. Ubicació · c. Objectius · d. Visió · e. Referència legislativa
> 2. Acta fundacional — data i lloc, socis fundadors, acord de constituir el club, aprovació dels estatuts, primera junta directiva i signatures, referència legislativa
> 3. Estatuts i normes de funcionament — nom, finalitat i domicili; òrgans; drets i deures; finançament, règim disciplinari i dissolució; normes internes; referència legislativa
> 4. Inscripció al registre d'entitats esportives — sol·licitud; documentació (acta, estatuts i llista de socis); obtenció de la personalitat jurídica; referència
>
> Gravació de la presentació amb veu en off. Enllaç privat de YouTube amb el compte @ieb.cat. **Durada: 4-5 minuts.**

(Versión ampliada del enunciado, 2026-12-27. La página web ya no es un punto: queda como anexo. Trabajo **individual**: Laia y Pol son ficticios.)

## Reglas de trabajo

- **Idioma de todo el contenido del club (web, documentos, guion): catalán.** Hablar con Izan en castellano.
- Todo es ficticio: personas, DNI (`XXXXXXXX-X`), dirección y correo. Mantener la nota "Entitat i dades fictícies" en la web.
- No inventar normativa. Si un dato legal no está verificado (p. ej. el importe de la tasa), escribir "taxa vigent" o dejarlo marcado como pendiente.
- La web es **un solo `index.html` autocontenido** (HTML + CSS + JS inline, sin build). Fuentes de Google Fonts (Fraunces + Inter).
- Cualquier cambio en acta/estatuts/normes debe hacerse **en todos los sitios**: la web (`#documents`), `docs/font/treball.html` (regenerar el PDF) y, si aplica, el PPTX. Deben decir lo mismo.
- `index.html` es el enlace que se entrega: **no enlazar** desde ahí la presentación, `guio.html` ni `gravar.html` (son herramientas de Izan, solo por URL directa).
- Commits en catalán o castellano, cortos. Publicación en GitHub Pages desde `main`, raíz (`/`). Hay un `.nojekyll`.

## Datos del club (fuente de verdad)

| Campo | Valor |
| --- | --- |
| Nombre | Club Esportiu Cims del Berguedà (CECB) |
| Tipo | Club esportiu de **règim general**, sin ánimo de lucro |
| Sede | Carrer del Roser, 12, 08600 Berga (local cedido por convenio con el Ajuntament) |
| Fundación | 12 de desembre de 2026, assemblea fundacional a Berga, 19.00 h |
| Modalidad principal | Excursionisme (senderisme i media muntanya) |
| Secundarias | Raquetes de neu, curses de muntanya. Futura secció de barranquisme |
| Federación | FEEC (Federació d'Entitats Excursionistes de Catalunya) |
| Junta Directiva (mandato 4 años) | President: Izan Pimentel Pérez · Secretària: Laia Serra Vilanova (ficticia) · Tresorer: Pol Casals Riu (ficticio) |
| Cuotas | Inscripción 20 € · adulto 40 €/año · jove (<25) 25 €/año · col·laborador lliure |
| Ràtio | Máx. 12 personas por técnico en media montaña |
| Zona | Serra d'Ensija, Pedraforca/Saldes, Catllaràs, Rasos de Peguera, PN Cadí-Moixeró, GR 107 |
| Correo | info@cimsdelbergueda.cat (ficticio) |

**Misió:** oferir experiències de muntanya que treguin les persones de la zona de confort, en llocs poc turístics que valen la pena, amb seguretat i la formació necessària per ser autònomes.
**Visió:** en 5 anys, club de referència de la media muntanya al Berguedà: ~150 socis, afiliat a la FEEC, secció de raquetes i futura de barranquisme; conegut a Catalunya i Espanya per web i xarxes.
**Valors:** seguretat, professionalitat, confiança, autonomia, respecte pel medi, bon tracte amb tothom.

## Normativa verificada (usar estas referencias)

- CE art. 43.3.
- **Decret legislatiu 1/2000** (Text únic de la Llei de l'esport de Catalunya).
- **Decret 58/2010**, de 4 de maig, de les entitats esportives de Catalunya (modificat pel **Decret 55/2012**).
- **Decret 34/2010**, de 9 de març, del Registre d'Entitats Esportives.
- **Llei 3/2008**, de l'exercici de les professions de l'esport (por eso las salidas las dirige un técnico).
- Mínimo **3 personas físicas** fundadoras (por eso hay 2 fundadores ficticios).
- Règim general: sin límite de socios, con Junta Directiva. Règim simplificat: ≤100 socios, solo president + secretari.
- Documentos para inscribir: acta de constitució firmada por todos los fundadores, estatuts firmados, relació de la Junta Directiva, DNI de los fundadores.
- Trámite telemático en Tràmits gencat **21441** "Inscripció al Registre d'Entitats Esportives", con certificado digital + tasa.
- Después: NIF en Agència Tributària (model 036), cuenta bancaria, seguro de RC, afiliación FEEC, libros (socis, actes, comptabilitat).
- Denominación: debe incluir "Club Esportiu" + elemento diferenciador; si cita un territorio, añadir nombre propio ("Cims").
- Personalidad jurídica: no decir que "el club existe gracias al Registro". Se constituye con el acta; la inscripción da *reconeixement legal* (art. 6.3 D. 34/2010) y acredita la personalidad ante terceros. Plazo: 3 meses, silencio estimatorio (art. 26).
- Artículos por apartado: ver las cajas `.llei` de `index.html`.
- Junta: mandato entre 4 y 8 años (art. 11.6, D. 55/2012); sufragio libre, directo, igual, presencial y secreto; paridad. Voto de censura: lo pide el 15 % y se aprueba por 2/3.
- Assemblea ordinària: al menos 1 vez al año, dentro de los 6 meses posteriores al cierre del ejercicio.

Fuentes: guía de trámites FCTT (fctt.cat/wp-content/uploads/2026/03/guia_tramits_entitats_esportives.pdf), guía del Consell Esportiu del Baix Empordà (esports.baixemporda.cat/documents/contingut/contingut1896.pdf), apuntes del módulo MEE_4 (bloc 1).

## Estructura del repo

```
cims-bergueda/
├── index.html   # web completa del club (incluye bloque «Descàrregues» en #documents)
├── guio.html    # guion VISUAL del vídeo: miniaturas de diapositivas, tiempos, texto, cronómetro, letra grande
├── gravar.html  # GRABADORA: graba la voz diapositiva a diapositiva y monta el vídeo en el navegador (Chrome)
├── img/         # capturas de la web (PDF, PPTX, og:image); img/guio/ = diapositivas 1920×1080 renderizadas desde docs/font/presentacio.html
├── docs/
│   ├── treball-cims-bergueda.pdf      # documento del trabajo (puntos 1–5 + fuentes)
│   ├── presentacio-cims-bergueda.pdf  # PRESENTACIÓN PRINCIPAL (16:9, estilo web); fuente docs/font/presentacio.html
│   ├── presentacio-cims-bergueda.pptx # mismas diapositivas como imagen + guion en las notas
│   ├── guio-video.md / .pdf           # guion voz en off, 4:42 (592 palabras); el mismo texto está en guio.html, gravar.html y notas del PPTX
│   └── font/treball.html              # fuente del PDF (Chromium → PDF A4)
├── README.md
├── CLAUDE.md    # este archivo
└── .nojekyll
```

Secciones de `index.html` (anclas): `#inici` · `#club` (història, ubicació + mapa OSM, objectius, missió, visió, valors) · `#activitats` (6 sortides temporada 2027) · `#soci` (quotes) · `#documents` (acta, estatuts, normes en `<details>`, + Junta) · `#registre` (7 passos) · `#contacte` (formulari sin backend).

Paleta en `:root`: `--pine #1f3b2d`, `--pine-2 #2c5340`, `--sun #d9822b`, `--snow #f6f4ef`, `--paper #fffdf8`.

## Enlaces

- Repo: https://github.com/7m5n2m6tv8-eng/cims-bergueda
- Web (GitHub Pages): https://7m5n2m6tv8-eng.github.io/cims-bergueda/
- Presentación en Google Slides (cuenta @ieb.cat de Izan): https://docs.google.com/presentation/d/1YP8cgjrlffDeiUGBpXIb1pyrFxFNilecspXL75rorn8/edit — **versión antigua (9/12)**; si se cambia el PPTX, el conector de Drive solo puede subir uno nuevo (no hay conector de Slides)
- Documento del trabajo (puntos 1–5 + fuentes, exportable a Word/PDF): https://claude.ai/artifact/8NCixJwY4bEaqbSsrbX8Y9

## Pendiente

- [x] Crear el repo y hacer push de `main` (2026-12-09).
- [x] Activar Pages (lo hizo Izan desde Settings → Pages, 2026-12-09) (Settings → Pages → Deploy from branch → `main` / root).
- [x] Comprobar que la web carga en la URL de Pages (y que se ve el mapa).
- [x] Guion de la presentación con voz en off (en catalán, **máx. 5 min**): `docs/guio-video.md` y notas del PPTX.
- [x] Presentación PowerPoint para grabar encima: `docs/presentacio-cims-bergueda.pptx`.
- [x] Documento del trabajo en PDF: `docs/treball-cims-bergueda.pdf`.
- [ ] Grabar y subir el vídeo a YouTube como **privado** con la cuenta **@ieb.cat** y compartir el enlace.
- [ ] Si los fundadores ficticios se cambian por compañeros reales: actualizar nombres en web + documento + este archivo.

## Comandos útiles

```bash
# vista previa local
python3 -m http.server 8000   # → http://localhost:8000

# publicar
git add -A && git commit -m "..." && git push origin main

# activar Pages con gh
gh api -X POST repos/7m5n2m6tv8-eng/cims-bergueda/pages -f "source[branch]=main" -f "source[path]=/"
```
