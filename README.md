# Bellezas de la Caligrafía — TEI Digital Edition

A scholarly digital edition of selected pages from Ramón Stirling's *Bellezas de la caligrafía* (1844), produced as part of the M.A. Digital Humanities programme at Georg-Augustus-Universität Göttingen.

---

## What this project is

This edition encodes a ten-page corpus from Stirling's 19th-century Spanish calligraphy manual in the Text Encoding Initiative (TEI) standard, making it available for computational reuse, scholarly inquiry, and digital access. The text is treated simultaneously as pedagogy, material culture, and graphic design.

The corpus covers:
- Six pages of the *Escritura inglesa* section (printed pp. 1–5 and 8)
- Four calligraphic plates, including the ornamental title plate and copybook plates (pp. 10–12)

---

## Files

| File | Description |
|---|---|
| `index.xml` | TEI/XML source — the canonical encoded text |
| `Digital_Edition_-_Bellezas_de_la_Caligrafia_-_Rocio_Castro_Pinto.html` | HTML rendering generated from the XML via TEI XSLT stylesheets |
| `ODD_-_Bellezas_de_la_Caligrafia_-_Rocio_Castro_Pinto.xml` | ODD (One Document Does it all) — schema customization and processing model |

---

## Editorial approach

The edition is **semi-diplomatic with light normalization**:

- Historical 19th-century spellings that do not change meaning are encoded with `<orig>`/`<reg>`
- Clear misprints are recorded with `<sic>`/`<corr>`
- Line-end hyphenation is preserved with `<lb>` inside `<sic>`, with a regularized unbroken form in `<corr>`
- Page and column structure are marked with `<pb>`/`<cb>`, each linked to scanned facsimiles via `@facs`
- Repeating bottom inscriptions ("Grabado por Giraud.") are encoded as page furniture using `<fw type="imprint" place="bottom">`
- Each plate is represented both as image (`<figure>`/`<graphic>`) and as transcribed text (`<lg>`/`<l>`)

---

## ODD / Schema

The accompanying ODD (`stirling-odd`) uses the full TEI P5 module with a minimal processing model:

- `<pb>` and `<cb>` render as visible inline milestones
- `<figure>` captions (`<figDesc>`) are always shown, even when images are absent
- `<note place="foot">` renders as footnotes
- `<choice>` displays the normalized form (`<reg>`/`<corr>`) by default; originals remain accessible
- `<fw>` is treated as inline, styled via CSS renditions

---

## How to view the edition

Open `Digital_Edition_-_Bellezas_de_la_Caligrafia_-_Rocio_Castro_Pinto.html` in any browser. The HTML was generated from the XML source using TEI Consortium XSLT stylesheets (Saxon HE 12.5).

To regenerate the HTML from the XML source:
```bash
# Requires Saxon and TEI stylesheets
java -jar saxon.jar -s:index.xml -xsl:tei/stylesheet/html5/html5.xsl -o:index.html
```

---

## About the source text

**Ramón Stirling** (Barcelona, 19th century) was a prominent Spanish calligrapher. His *Bellezas de la caligrafía* (1844, Madrid: Imprenta de J. M. de la Hija) combines artistic models with systematic instruction in English round hand (*letra inglesa*) and Italian script. Stirling explicitly critiques conventional copybook pedagogy, arguing instead for a method grounded in the mechanics of hand movement.

---

## Technical stack

- TEI P5 (XML encoding)
- TEI XSLT Stylesheets v7.58.0
- Saxon HE 12.5
- ODD / RelaxNG schema customization
- CC BY 4.0 licence

---

## Author

**Rocío Castro Pinto**  
M.A. Digital Humanities (Computational Social Sciences)  
Georg-Augustus-Universität Göttingen · 2025  
[linkedin.com/in/rociocastropinto](https://linkedin.com/in/rociocastropinto)

---

## Licence

This edition is published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You are free to share and adapt the material with attribution.
