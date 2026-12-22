# MEC-LDA_TRICOT

**[English](#english)** | **[Español](#español)** | **[Categories / Categorías](#categories--categorías)**

## English

This repository contains the **code, JSON codebooks and figures** to reproduce the **means–end chain (MEC)** analysis that links **attributes (A)** → **consequences (C)** → **values (V)** and produces **hierarchical value maps (HVM)**. The input is the open-ended answers of farmers who explained why they **rejected** or **accepted** cassava product concepts.

The **A–C–V taxonomy** was induced with an **LLM (ChatGPT)** from a stratified sample of answers. It was then applied to all the answers with a **deterministic** method, **TF-IDF + cosine similarity**. The **exact prompts** and the **versioned JSON files** are in this repository.

Farmers answered in Spanish, so the code and the codebooks work with Spanish text. The bilingual codebooks give the name and definition of each category in both languages.

### Files

| File | Content | Language |
| --- | --- | --- |
| [`acceptance_codebook_bilingual.json`](acceptance_codebook_bilingual.json) | Codebook of the reasons for accepting a concept | Spanish and English |
| [`rejection_codebook_bilingual.json`](rejection_codebook_bilingual.json) | Codebook of the reasons for rejecting a concept | Spanish and English |
| `taxonomia_MEC_best_request_v2.json` | Acceptance codebook read by the notebook | Spanish |
| `mec_schema_v02_fixed.json` | Rejection codebook read by the notebook | Spanish |
| `Promt_Acceptance.rtf`, `Promt_Rejection.rtf` | Prompts used to induce the taxonomy, with the sample of answers | Spanish ([English translation](#prompt)) |
| `MEC_Aceptación.ipynb`, `MEC_Rechazo.ipynb` | Notebooks that code the answers, count the links between categories and draw the maps | Comments in Spanish, maps in both languages |
| `aceptance_en_MEC.png`, `Focus_value_en.png` | Acceptance: complete map, and chains that lead to sustained profitability | English |
| `rejection_en_MEC.png`, `rentabiliad sostenida.png` | Rejection: complete map, and chains that lead to sustained profitability | Spanish (the English version is in the last two cells of `MEC_Rechazo.ipynb`) |
| `requirements.txt` | Python packages | English |

### How to read the codebooks

Each JSON file has three lists: `A` (attributes), `C` (consequences) and `V` (values). Each category has these fields:

- `name` and `definition`: Spanish original. In the bilingual files, `name_en` and `definition_en` are the English translation.
- `include_terms`: words and phrases that point to the category.
- `exclude_terms`: words and phrases that belong to another category.
- `examples`: short answers from farmers, when available.

### Prompt

Both prompts give the same instructions. This is the English translation:

> I want a taxonomy for a means–end chain in Spanish. Define three sets of categories:
> - A (Attributes): observable variables of the product.
> - C (Consequences): perceived effects of using or buying it.
> - V (Values): underlying personal goals or values.
>
> Task:
> 1. From these open-ended answers (text below), propose lists A, C and V.
> 2. For each category, give: name; definition (1–2 sentences, operational and not redundant); include_terms (10–25 key words or phrases from the corpus); exclude_terms (if applicable); 2–3 short examples from the corpus.
> 3. Avoid overlap. If two categories are similar, merge them and say why.
> 4. Keep 10–18 A categories, 8–15 C categories and 6–12 V categories.
> 5. Strict JSON output with the fields {"A":[...], "C":[...], "V":[...]} and no extra text.

### Quick links

- **LDA topic model, reasons for acceptance:** <https://lataborda.github.io/LDApreference.github.io/>
- **LDA topic model, reasons for rejection:** <https://lataborda.github.io/LDARejection.github.io/>

---

## Español

Este repositorio contiene el **código, esquemas JSON y figuras** para reproducir el análisis **Means–End Chain (MEC)** que vincula **Atributos (A)** → **Consecuencias (C)** → **Valores (V)** y genera **Hierarchical Value Maps (HVM)**, a partir de explicaciones abiertas de agricultores sobre **rechazo** y **aceptación** de conceptos de producto (yuca).  
La **inducción de la taxonomía A–C–V** se realizó con un **LLM (ChatGPT)** sobre una muestra estratificada; la **aplicación** al corpus completo fue **determinista** mediante **TF-IDF + similitud del coseno**. El **prompt exacto** y los **JSON versionados** están en Anexos (ver arriba).

### Archivos

| Archivo | Contenido | Idioma |
| --- | --- | --- |
| [`acceptance_codebook_bilingual.json`](acceptance_codebook_bilingual.json) | Libro de códigos de las razones de aceptación | Español e inglés |
| [`rejection_codebook_bilingual.json`](rejection_codebook_bilingual.json) | Libro de códigos de las razones de rechazo | Español e inglés |
| `taxonomia_MEC_best_request_v2.json` | Libro de códigos de aceptación que lee el cuaderno | Español |
| `mec_schema_v02_fixed.json` | Libro de códigos de rechazo que lee el cuaderno | Español |
| `Promt_Acceptance.rtf`, `Promt_Rejection.rtf` | Prompts con los que se indujo la taxonomía, con la muestra de respuestas | Español |
| `MEC_Aceptación.ipynb`, `MEC_Rechazo.ipynb` | Cuadernos que codifican las respuestas, cuentan los enlaces entre categorías y dibujan los mapas | Comentarios en español, mapas en los dos idiomas |
| `aceptance_en_MEC.png`, `Focus_value_en.png` | Aceptación: mapa completo y cadenas que llevan a la rentabilidad sostenida | Inglés (la versión en español está en `MEC_Aceptación.ipynb`) |
| `rejection_en_MEC.png`, `rentabiliad sostenida.png` | Rechazo: mapa completo y cadenas que llevan a la rentabilidad sostenida | Español |
| `requirements.txt` | Paquetes de Python | Inglés |

### Cómo leer los libros de códigos

Cada archivo JSON tiene tres listas: `A` (atributos), `C` (consecuencias) y `V` (valores). Cada categoría tiene estos campos:

- `name` y `definition`: original en español. En los archivos bilingües, `name_en` y `definition_en` son la traducción al inglés.
- `include_terms`: palabras y frases que señalan la categoría.
- `exclude_terms`: palabras y frases que pertenecen a otra categoría.
- `examples`: respuestas cortas de los agricultores, cuando las hay.

### Enlaces rápidos

- **GitHub Pages (sitio del proyecto):** <https://github.com/Lataborda/MEC-LDA_TRICOT>
- **LDA Acceptance (externo):** <https://lataborda.github.io/LDApreference.github.io/>
- **LDA Rejection (externo):** <https://lataborda.github.io/LDARejection.github.io/>

---

## Categories / Categorías

<details>
<summary>Reasons for acceptance / Razones de aceptación (32)</summary>

| Level / Nivel | English | Español |
| --- | --- | --- |
| Attribute / Atributo | Field yield | Rendimiento en campo |
| Attribute / Atributo | Postharvest shelf life | Durabilidad postcosecha |
| Attribute / Atributo | Harvest speed (short cycle) | Rapidez de cosecha (ciclo corto) |
| Attribute / Atributo | Climate adaptation | Adaptación al clima |
| Attribute / Atributo | Soil/land adaptation | Adaptación al suelo/terreno |
| Attribute / Atributo | Pest/disease resistance | Resistencia a plagas/enfermedades |
| Attribute / Atributo | Use/market segment (dual purpose) | Segmento de uso/mercado (doble propósito) |
| Attribute / Atributo | Culinary quality | Calidad culinaria |
| Attribute / Atributo | Pulp color (white) | Color de pulpa (blanco) |
| Attribute / Atributo | External visual appeal | Atractivo visual externo |
| Attribute / Atributo | Root diameter/size | Calibre/contextura de raíz |
| Attribute / Atributo | Varietal familiarity | Familiaridad varietal |
| Attribute / Atributo | Certification/assurance | Certificación/garantía |
| Consequence / Consecuencia | Higher effective productivity | Mayor productividad efectiva |
| Consequence / Consecuencia | Better marketability/market outlet | Mejor comercialización/salida al mercado |
| Consequence / Consecuencia | Higher profitability/earnings | Mayor rentabilidad/ganancia |
| Consequence / Consecuencia | Fewer postharvest losses | Menores pérdidas postcosecha |
| Consequence / Consecuencia | Time efficiency in the field | Eficiencia temporal en campo |
| Consequence / Consecuencia | Lower phytosanitary costs/risks | Reducción de costos/riesgos fitosanitarios |
| Consequence / Consecuencia | Market versatility | Versatilidad de mercado |
| Consequence / Consecuencia | Culinary benefit | Beneficio culinario |
| Consequence / Consecuencia | Health and nutrition | Salud y nutrición |
| Consequence / Consecuencia | Reduced waste | Reducción de desperdicios |
| Consequence / Consecuencia | Lower adoption risk | Menor riesgo de adopción |
| Value / Valor | Sustained profitability | Rentabilidad sostenida |
| Value / Valor | Security & certainty | Seguridad y certeza |
| Value / Valor | Time efficiency | Eficiencia temporal |
| Value / Valor | Market acceptance | Aceptación del mercado |
| Value / Valor | Household wellbeing & health | Bienestar y salud del hogar |
| Value / Valor | Self-sufficiency & flexibility | Autosuficiencia y flexibilidad |
| Value / Valor | Productive continuity | Continuidad productiva |
| Value / Valor | Consumption quality & satisfaction | Calidad y satisfacción del consumo |

</details>

<details>
<summary>Reasons for rejection / Razones de rechazo (35)</summary>

| Level / Nivel | English | Español |
| --- | --- | --- |
| Attribute / Atributo | Pulp color | Color de pulpa |
| Attribute / Atributo | Taste type (sweet vs bitter) | Tipo de sabor (dulce vs amarga) |
| Attribute / Atributo | Field yield | Rendimiento en campo |
| Attribute / Atributo | Culinary quality | Calidad culinaria |
| Attribute / Atributo | Postharvest shelf life | Vida útil postcosecha |
| Attribute / Atributo | Cycle length | Longitud del ciclo |
| Attribute / Atributo | Soil adaptation | Adaptación al suelo |
| Attribute / Atributo | Climate/zone adaptation | Adaptación al clima/zona |
| Attribute / Atributo | Local diffusion/knowledge | Difusión y conocimiento local |
| Attribute / Atributo | Use/market segment | Segmento de uso/mercado |
| Attribute / Atributo | Perceived soil impact | Impacto percibido en el suelo |
| Attribute / Atributo | Input requirements | Exigencia de insumos |
| Attribute / Atributo | Root size/shape | Calibre/forma de raíz |
| Attribute / Atributo | External visual appeal | Atractivo visual externo |
| Attribute / Atributo | Trait variability | Variabilidad del rasgo |
| Consequence / Consecuencia | Marketing difficulty | Dificultad de comercialización |
| Consequence / Consecuencia | Lower income due to low price | Menor ingreso por bajo precio |
| Consequence / Consecuencia | Low productivity | Baja productividad |
| Consequence / Consecuencia | Risk due to unfamiliarity | Riesgo por desconocimiento |
| Consequence / Consecuencia | Consumer rejection | Rechazo del consumidor |
| Consequence / Consecuencia | Low-value destination | Destino de bajo valor |
| Consequence / Consecuencia | Higher handling cost/effort | Mayor costo/esfuerzo de manejo |
| Consequence / Consecuencia | Adaptation failures | Fallas de adaptación |
| Consequence / Consecuencia | Postharvest deterioration/losses | Deterioro y pérdidas postcosecha |
| Consequence / Consecuencia | Negative soil impact | Impacto negativo en el suelo |
| Consequence / Consecuencia | Limited rotation opportunity | Oportunidad de rotación limitada |
| Value / Valor | Sustained profitability | Rentabilidad sostenida |
| Value / Valor | Security & certainty | Seguridad y certeza |
| Value / Valor | Market acceptance | Aceptación del mercado |
| Value / Valor | Quality for household consumption | Calidad para consumo familiar |
| Value / Valor | Soil care & sustainability | Cuidado del suelo y sostenibilidad |
| Value / Valor | Time efficiency | Eficiencia temporal |
| Value / Valor | Compatibility with local conditions | Compatibilidad con condiciones locales |
| Value / Valor | Ease of handling | Simplicidad de manejo |
| Value / Valor | Performance stability | Estabilidad del desempeño |

</details>
