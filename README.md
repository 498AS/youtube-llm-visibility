# YouTube para visibilidad en LLMs — archivo de conocimiento GEO

> Cómo y por qué YouTube se ha convertido en el canal de mayor leverage para que una marca aparezca citada por ChatGPT, Perplexity, Google AI Overviews, Gemini y Copilot. Datos, estudios oficiales, tácticas accionables, plan de implementación y reglas de integración con content-factory.
>
> Fecha: 2026-05-13
> Autor: Carlos Ortet · 498A / Zoopa
> Categoría: GEO knowledge base

---

## TL;DR

1. **YouTube es la fuente de vídeo más citada por LLMs en una proporción de 200:1** vs cualquier otro canal de vídeo (TikTok, Vimeo, Twitch, Dailymotion).
2. En 2025, YouTube apareció en el **29,5% de las AI Overviews de Google** (BrightEdge); en queries de marca enterprise llegó al **60%**.
3. **94% de las citas YouTube en respuestas LLM van a vídeos long-form (5-20 min)**, no a Shorts (OtterlyAI, 2026).
4. **El número de visualizaciones, likes y suscriptores no correlaciona con citaciones** (r ≈ -0,03). El **40,83% de los vídeos citados tenían menos de 1.000 visualizaciones**.
5. **Los LLMs no ven los vídeos: leen las transcripciones, los chapters y la metadata.** El vídeo es solo el envoltorio.
6. **Ventana de oportunidad GEO en YouTube alta**: solo el 14% de los marketers usa tracking de citaciones AI (HubSpot, 2026), pero el 43% lo declara estrategia core para 2026 → la mayoría sabe que importa pero aún no actúa.

---

## Parte 1 — Por qué YouTube domina las citaciones LLM

### 1.1 Los datos duros (2025-2026)

| Plataforma | Cuota YouTube en respuestas con cita | Fuente |
|---|---|---|
| Google AI Overviews | **29,5%** (avg) — hasta 60% en queries de marca | BrightEdge 2025 |
| Google AI Overviews (citas sociales) | 36,6% del mix de citas YouTube | OtterlyAI 2026 |
| Google AI Mode | 19,6% del mix de citas YouTube | OtterlyAI 2026 |
| Perplexity | **38,7%** del mix de citas YouTube; 22,7% del mix social | OtterlyAI 2026 |
| ChatGPT | 4,4% YouTube / 9,5% del mix social (Reddit domina al 53,6%) | OtterlyAI 2026 |
| Microsoft Copilot | 0,5% YouTube (LinkedIn lidera al 43,8%) | OtterlyAI 2026 |
| Gemini | 0,2% YouTube | OtterlyAI 2026 |

**Interpretación crítica:** YouTube es el canal **dominante en el ecosistema Google** (AI Overviews + AI Mode + Gemini consumer products), **competitivo en Perplexity**, y **secundario en ChatGPT/Copilot** (donde Reddit y LinkedIn pesan más). Esto significa que YouTube no es una bala de plata: es la mejor apuesta si tu audiencia consulta principalmente Google y Perplexity.

### 1.2 Topic categories donde YouTube arrasa

- **Salud:** Google AI Overviews cita YouTube **más que cualquier hospital site** para queries médicas (Search Engine Journal 2026).
- **Demos, walkthroughs, tutoriales, comparativas:** formato natural del vídeo.
- **Conferencias, lectures, interviews, case studies:** long-form ideal.
- **How-to y "what is X / how does X work":** queries informativas con alta tasa de cita YouTube.

### 1.3 Por qué los LLMs eligen YouTube

**No es por el vídeo. Es por la estructura del texto que lo rodea.**

YouTube ofrece a los LLMs lo que ningún otro canal de vídeo da:

1. **Transcripciones automáticas (auto-generated o uploaded)** — texto plano indexable.
2. **Metadata estructurada** — título, descripción, tags, categorías, timestamps.
3. **Chapters con timestamps** — segmentación semántica que permite citas a momentos específicos del vídeo.
4. **Comentarios** — señal social y contexto adicional que los LLMs ingieren.
5. **Subtítulos multi-idioma** — amplían el corpus en varios idiomas desde un solo asset.
6. **API pública de Google** — los LLMs (especialmente Gemini, AI Overviews) acceden vía pipeline directo del propietario.

> *"Los LLMs no ven tus vídeos. Leen las transcripciones."* — Brainlabs Digital 2026

### 1.4 La paradoja virality vs citation

OtterlyAI 2026 es el estudio más concluyente:

- **Views vs citas:** correlación r ≈ -0,03 (cero).
- **Likes vs citas:** r ≈ -0,02.
- **Subscribers vs citas:** r ≈ -0,03.
- **40,83% de vídeos citados tenían <1.000 visualizaciones.**
- **36% tenían <15 likes.**
- **35% de canales citados tenían <10.000 suscriptores.**
- **50% de canales citados tenían menos de 41 vídeos totales.**

**Implicación brutal:** un canal nuevo con 5 vídeos bien estructurados puede competir en citaciones LLM contra un MrBeast con 1B vistas. Los LLMs valoran **referencia y claridad**, no popularidad.

---

## Parte 2 — Cómo funciona la indexación (la mecánica)

### 2.1 Pipeline de ingestión LLM → YouTube

```
Vídeo subido a YouTube
   ↓
Auto-transcripción (whisper-style)  ←─ uploaded transcript override (recomendado)
   ↓
Indexación por Google Search + YouTube API
   ↓
Disponible en:
   - Google Search (resultados orgánicos vídeo)
   - Google AI Overviews + AI Mode + Gemini (acceso privilegiado)
   - Crawlers de Perplexity, ChatGPT, Copilot (vía YouTube público + transcripción)
   ↓
Cita en respuesta LLM cuando:
   1. La transcripción contiene la respuesta directa a la query
   2. Los chapters/timestamps coinciden con la pregunta
   3. La metadata (título/descripción) refuerza la entidad
```

### 2.2 Qué leen los LLMs (en orden de peso)

1. **Título** — primera señal semántica.
2. **Descripción** (primeras 150-300 palabras especialmente) — peso alto.
3. **Chapters / timestamps** — definen segmentos citables (78% de vídeos con timestamps son citados repetidamente, 2-5 chapters distintos).
4. **Transcripción completa** — corpus principal.
5. **Tags y categoría** — refuerzo entidad.
6. **Comentarios destacados** — señal social.
7. **Closed captions multi-idioma** — extensión de alcance.

**Lo que NO leen:** thumbnails, edición visual, música, gráficos en pantalla (salvo si están textualmente en transcripción/captions).

### 2.3 Citas con timestamp: el unlock del ecosistema Google

- **73% de las citas con timestamp aparecen en Google AI Overviews.**
- **27% en Google AI Mode.**
- **0% en ChatGPT, Copilot, Gemini, Perplexity.**

→ Si tu audiencia objetivo está en Google AI Overviews, **chapters bien marcados duplican o triplican la superficie de cita por vídeo**.

---

## Parte 3 — Tácticas accionables

### 3.1 Estructura de vídeo que maximiza citas

| Elemento | Recomendación validada |
|---|---|
| **Duración** | 5-20 min (cluster mayor: 10-20 min con 32,1%; 5-10 min con 26,1%) |
| **Formato** | Long-form reference (tutorial, walkthrough, explainer, lecture, case study) |
| **Estructura** | 3-7 chapters claramente marcados, ≥10s/chapter, primer chapter en 00:00 |
| **Frase apertura** | Primeros 30s = respuesta directa a la query objetivo, snippet-friendly |
| **Idioma hablado** | EN para máxima cobertura LLM; ES si la audiencia es local |
| **Subtítulos** | EN + ES + idiomas relevantes (multiplica corpus para LLMs multi-idioma) |

### 3.2 Optimización de transcripción

**No te conformes con auto-transcripción.** Sube transcripción pulida manualmente:

1. **Corrige nombres de marca, productos, conceptos técnicos** que la auto-transcripción rompe.
2. **Inserta puntuación natural** (auto-transcripción la suele perder).
3. **Mantén el lenguaje conversacional** (mejor para query-matching: la gente pregunta a los LLMs como habla).
4. **Repite la entidad/marca de forma natural** 3-5 veces a lo largo del vídeo.
5. **Reformula la pregunta target** dentro de la respuesta ("La razón por la que [query] sucede es…").

### 3.3 Metadata: la palanca infravalorada

**Título:**
- Estructura ganadora: `[Query exacta o reformulación cercana] | [Diferenciador o contexto]`
- Ejemplos: `"How does GEOradar measure brand visibility in LLMs? | 2026 walkthrough"` · `"Cómo aparece tu marca en ChatGPT (y cómo medirlo) | GEOradar demo"`

**Descripción:**
- **Primeras 40-60 palabras = respuesta directa al título.** OtterlyAI encontró r ≈ 0,31 (correlación moderada) entre longitud y descripción y citaciones.
- Recomendación: 150-400 palabras de descripción real (no solo timestamps + links).
- Incluir 3-5 entidades clave (marca, producto, conceptos asociados).
- Hashtags al final (3-5 max, relevantes).

**Chapters:**
- Mínimo 3, idealmente 5-8.
- **Primer chapter siempre en 00:00.**
- Cada chapter ≥10 segundos.
- **Nombre del chapter = pregunta o concepto clave**, no "Intro" o "Parte 2".

**Tags:**
- 5-15 tags. Mezcla de short-tail (`GEO`, `AI search`) y long-tail (`how to track brand mentions in ChatGPT`).

### 3.4 La frecuencia importa menos que la consistencia

- **El 50% de canales citados tienen <41 vídeos totales.** No necesitas un canal masivo.
- **5-10 vídeos bien estructurados sobre tu nicho** pueden generar citas LLM consistentes.
- **Evita ráfagas:** 1-2 vídeos/mes durante 12 meses > 24 vídeos en 1 mes y silencio.

---

## Parte 4 — Casos de éxito documentados

### 4.1 Salud: YouTube > webs hospitalarias

**Estudio:** Search Engine Land + Search Engine Journal, 2026.
**Hallazgo:** Google AI Overviews citan YouTube más que cualquier sitio hospitalario para queries médicas. Mayo Clinic, Cleveland Clinic, NHS aparecen menos que canales YouTube de divulgación médica.
**Implicación:** la autoridad institucional no protege si el formato es texto-en-web vs vídeo-en-YouTube.

### 4.2 SaaS: 6× crecimiento en trials atribuidos a IA en 7 semanas

**Caso:** Discovered (case study Discovered Labs, 2026).
**Resultado:** 575 → 3.500+ trials atribuidos a recomendaciones de ChatGPT, Claude y Perplexity en 7 semanas.
**Táctica:** mix de optimización on-site + clustering de contenido + creación de assets vídeo de referencia.

### 4.3 TRM: 8.337% crecimiento en referrals desde ChatGPT en 90 días

**Caso:** TRM (The RankMasters), 2026.
**Resultado:** crecimiento de 8.337% en referrals desde ChatGPT en 90 días aplicando GEO.
**Detalle público limitado** — caso comercial.

### 4.4 SaaS B2B: 20+ free trials/mes desde citas ChatGPT

**Caso:** SaaS anónimo via Virayo (2026).
**Resultado:** 20+ free trial signups/mes directamente desde citas en ChatGPT.
**Táctica:** doubling-down en clustering de contenido + tipos correctos de contenido + internal linking.

### 4.5 Brands cited 6,5× más por terceros que por dominio propio

**Hallazgo:** estudio agregado citado por Stackmatix 2026.
**Implicación:** tu propio sitio web es relativamente débil para conseguir citas LLM. **YouTube + Reddit + Quora + Wikipedia** generan 6,5× más citas por unidad de contenido que tu .com.

---

## Parte 5 — Plan de implementación para Zoopa / 498A / Carlos Ortet

### 5.1 Setup inicial (semana 0)

**Decisión de canal:**

| Opción | Pros | Contras | Recomendación |
|---|---|---|---|
| Canal personal Carlos Ortet | Voz humana, GEO authority signal | No escala más allá de Carlos | Núcleo (semana 1) |
| Canal Zoopa Smart Studio | Brand authority, scaling | Reddit-style hostility no aplica a YouTube | Sí, fase 2 |
| Canal GEOradar (producto) | Tutorial-first, demo-rich | Audiencia más nicho | Sí, fase 2 |

**Recomendación:** empezar por **canal personal Carlos Ortet** (rápido, low-friction). Semana 4 lanzar canal GEOradar para demos producto. Canal Zoopa más adelante si la oferta GEO-Reddit/Quora se materializa.

**Configuración mínima de canal:**
- Banner profesional con value prop clara.
- Bio: nombre, cargo, vínculos a zoopa.es / georadar.app / 498as.com.
- Channel keywords (SEO YouTube): `GEO`, `LLM visibility`, `AI search`, `generative engine optimization`, `brand visibility AI`.
- Playlist por topic (no cronológica).

### 5.2 Plan de contenido — primeros 12 vídeos (3 meses)

**Mix recomendado (3 vídeos/mes durante 4 meses):**

| Bloque | # vídeos | Duración | Topic ejemplo |
|---|---|---|---|
| **Explainer** ("What is X") | 4 | 8-12 min | "What is GEO and why your brand needs it" |
| **Walkthrough/Demo** | 4 | 10-20 min | "How to audit your brand in ChatGPT in 30 minutes" |
| **Comparison** | 2 | 8-15 min | "GEOradar vs Profound vs Peec: tested" |
| **Case study / lecture** | 2 | 15-25 min | "How [Client] grew AI citations 10× in 90 days" |

**Idioma:** EN para 9 de 12 (audiencia técnica internacional). ES para 3 estratégicos (mercado local).

### 5.3 Cadencia operativa

- **1-2 vídeos/mes** mínimos durante 12 meses (consistencia > volumen).
- **Producción ágil:** estilo "talking head" + screen recording. No production value alto. OtterlyAI confirma que la calidad de producción no correlaciona con citas.
- **Tiempo estimado por vídeo:** 3-5h (script + grabación + edición ligera + transcripción pulida + upload optimizado).

### 5.4 Reglas de oro YouTube-GEO

1. **Cada vídeo responde a 1 query objetivo clara**. Si no puedes formular la pregunta a la que responde, no lo grabes.
2. **Primeros 30 segundos = respuesta directa.** Asume que el LLM citará solo ese fragmento.
3. **Nunca uses auto-transcripción sin revisar.** Sube versión pulida en EN + ES.
4. **Chapters obligatorios.** Sin chapters, pierdes el ecosistema Google.
5. **Long-form (>5 min).** Shorts solo como teasers de tráfico, no para GEO.
6. **Menciona la entidad/marca 3-5 veces de forma natural** en el vídeo.
7. **Una imagen/diagrama clave** que se mencione verbalmente para que la transcripción la describa.
8. **Descripción de 200+ palabras** con respuesta directa, entidades y links útiles.

---

## Parte 6 — Anti-patrones (qué NO hacer)

- **Vlogs y company updates** sin "espina informativa" → cero citas.
- **Thought leadership genérico** sin respuestas directas a queries.
- **Vídeos "tips" superficiales** sin explicación profunda.
- **Producción audiovisual elaborada sin contenido denso** (mucha edición, poca info).
- **Shorts** como estrategia GEO (canal de awareness, no de cita).
- **Solo auto-transcripción** sin pulir.
- **Sin chapters.**
- **Títulos clickbait** que no coinciden con la query objetivo.
- **Comentarios deshabilitados** (perder señal social ingerida por LLMs).
- **Subir vídeos en ráfagas y luego silencio** (algoritmo penaliza inconsistencia).

---

## Parte 7 — Integración con content-factory

### 7.1 YouTube como output channel

**Archivos generados por source.md:**

```
youtube_script_ready.md          → Script completo del vídeo (8-12 min target)
youtube_transcript_ready.txt     → Transcripción pulida para upload (post-grabación)
youtube_metadata_ready.txt       → Título, descripción, chapters, tags, categoría
youtube_thumbnail_brief.md       → Brief visual para diseñador
```

### 7.2 Flujo desde source.md a YouTube publicado

1. Content-factory genera **script + metadata** desde source.md.
2. Carlos/equipo graba (3-5h totales).
3. Edición ligera (Descript / DaVinci / CapCut).
4. Upload con metadata pre-generada.
5. Sustituir auto-transcripción por la transcripción pulida.
6. Añadir chapters según script.
7. Publicar.
8. **Output adicional automático:** `youtube_promo_ready.txt` para distribuir el vídeo en LinkedIn, Substack, X, Reddit.

### 7.3 Repurposing cross-channel desde un vídeo

Cada vídeo YouTube genera (vía content-factory):

- 1 post LinkedIn (con embed o screenshot + insight).
- 1 issue Substack (transcripción condensada + análisis).
- 1 thread X.
- 2-3 respuestas Quora derivadas (vinculando al vídeo cuando proceda).
- 1 post Medium (cross-post).
- N comentarios Reddit en hilos relevantes (sin spam, solo si aporta).

→ **Un vídeo YouTube alimenta el stack completo de canales.** Es el asset de mayor leverage en GEO.

---

## Parte 8 — KPIs y medición

### 8.1 Métricas operativas (mensual)

- Vídeos publicados.
- Vistas, watch time, retention curve (estándar YouTube).
- CTR del thumbnail.
- Comments y likes.
- Suscriptores ganados.

### 8.2 Métricas GEO (las que importan, vía GEOradar)

- **Citation lift de YouTube en respuestas LLM** (ChatGPT, Perplexity, Google AI Overviews, Gemini) para queries target.
- **Brand mentions** asociadas a vídeos del canal en respuestas LLM.
- **Share of voice** en queries del nicho GEO.
- **Vídeos específicos citados** y con qué frecuencia.

### 8.3 KPIs a 12 meses (objetivos realistas)

| KPI | Pesimista | Realista | Optimista |
|---|---|---|---|
| Vídeos publicados | 12 | 24 | 36 |
| Vistas totales canal | 5K | 50K | 500K |
| Vídeos con cita LLM ≥1 plataforma | 2-3 | 6-10 | 15-20 |
| Citation lift en GEOradar | flat | +30% | +150% |
| Suscriptores | 100 | 1.000 | 10.000 |
| Leads atribuibles | 0-2 | 10-30 | 100+ |

---

## Parte 9 — Otros canales relacionados a no descuidar

YouTube no funciona aislado. El stack GEO óptimo lo combina con:

| Canal | Peso GEO relativo | Por qué |
|---|---|---|
| **Reddit** | Alto (especialmente ChatGPT/Perplexity) | Ver plan dedicado |
| **Wikipedia** | Máximo | Establece entidad como "verdad" para LLMs |
| **Hacker News** | Alto en queries técnicas | Pesa más que LinkedIn para AI/dev |
| **Quora** | Medio-alto, long-tail | Ver plan dedicado |
| **Stack Exchange (ai.stackexchange)** | Alto en queries técnicas | Corpus clásico de training |
| **LinkedIn (artículos largos)** | Medio | Lidera en Copilot, secundario en otros |
| **Medium / Substack cross-publicado** | Medio | Authority de dominio + LLM ingestion |
| **Podcast appearances con transcripción** | Alto | Idéntica mecánica a YouTube |

→ **Un vídeo YouTube + cross-publicación en estos canales = corpus máximo para LLMs.**

---

## Parte 10 — Ventana de oportunidad

**Solo el 14% de los marketers usa tracking de citaciones AI** (HubSpot AEO data, 2026), pero **el 43% lo declara estrategia core para 2026**. Esto significa:

- La mayoría sabe que importa pero **aún no ejecuta sistemáticamente**.
- Quien empieza ahora con YouTube-GEO puede acumular **18-24 meses de ventaja** en autoridad acumulada.
- El compounding effect de YouTube (vídeos viejos siguen siendo citados años después) **multiplica el ROI temprano**.

**Riesgo si no actúas:** los competidores que sí ejecuten capturarán las queries de tu nicho de forma cuasi-permanente en los modelos.

---

## Anexo: comparativa rápida YouTube vs Reddit vs Quora para GEO

| Dimensión | YouTube | Reddit | Quora |
|---|---|---|---|
| Vida útil de pieza | 5-10 años | Días-semanas | 5-10 años |
| Esfuerzo por pieza | Alto (3-5h) | Bajo (15 min) | Medio (30-60 min) |
| Peso GEO Google AI | **Máximo** | Medio | Alto |
| Peso GEO ChatGPT | Bajo | **Máximo** | Medio |
| Peso GEO Perplexity | Alto | **Máximo** | Medio |
| Peso GEO Gemini | Bajo (variable) | Bajo | Bajo |
| Riesgo ban/penalización | Bajo | **Alto** | Medio |
| Escalable cross-canal | **Sí (asset reutilizable)** | No | Parcial |
| Engagement comunidad | Bajo | **Alto** | Bajo |

**Conclusión:** YouTube es el canal **más estratégico para GEO general** por vida útil + reutilización + bajo riesgo. Reddit es **más rápido y barato** pero más arriesgado. Quora es **complementario long-tail** sin solapamiento real.

---

## Fuentes

### Estudios y datos primarios
- [OtterlyAI — YouTube AI Citation Study 2026](https://otterly.ai/blog/the-youtube-citation-study-2026/) — estudio principal, +100M citas analizadas
- [BrightEdge data via Brainlabs Digital](https://www.brainlabsdigital.com/youtube-is-taking-over-ai-search-results/) — 29,5% AI Overviews
- [PikaSEO — YouTube overtakes Reddit (2026)](https://pikaseo.com/articles/youtube-overtakes-reddit-ai-citations)
- [Superlines — YouTube vs Reddit AI citations](https://www.superlines.io/articles/youtube-vs-reddit-ai-citations/)
- [WebFX — Why AI Search Engines Cite YouTube](https://www.webfx.com/blog/ai/youtube-ai-citations/)

### Cobertura industria
- [Search Engine Land — YouTube no longer optional in age of AI Overviews](https://searchengineland.com/youtube-seo-ai-overviews-467253)
- [Search Engine Land — AI search engines cite Reddit, YouTube, LinkedIn most](https://searchengineland.com/ai-search-engines-cite-reddit-youtube-and-linkedin-most-study-473138)
- [Search Engine Journal — Google Health AI Overviews cite YouTube > hospitals](https://www.searchenginejournal.com/google-health-ai-overviews-cite-youtube-more-than-any-hospital-site/565110/)
- [Fast Company — Google AI gets health advice from YouTube](https://www.fastcompany.com/91481019/where-does-googles-ai-get-its-health-advice-a-study-points-to-youtube)
- [eWEEK — YouTube leads Google AI Overviews health citations](https://www.eweek.com/news/youtube-google-ai-health-searches/)
- [Exchange4media — YouTube is now AI's go-to source](https://www.exchange4media.com/digital-news/youtube-is-now-ais-go-to-source-forcing-brands-to-rethink-visibility-152380.html)

### Guías tácticas
- [Writesonic — Do YouTube Videos Help Brands Appear in AI Answers](https://writesonic.com/blog/youtube-videos-for-aeo)
- [JCT Growth — YouTube Best Practices for SEO and LLM Success 2026](https://jctgrowth.com/youtube-seo-and-ai-strategy/)
- [vidIQ — How brands earn AI Overview citations from YouTube](https://vidiq.com/blog/post/youtube-ai-search-visibility/)
- [Am I Cited — YouTube optimization for AI](https://www.amicited.com/blog/youtube-optimization-ai-video-transcripts-citations/)
- [Six Digital — YouTube dominates AI search results 2026](https://sixsearch.co.uk/resources/blog/youtube-dominates-ai-search-results/)
- [VEED — OtterlyAI Study: 94% YouTube AI citations long-form](https://www.veed.io/learn/otterly-ai-citation-research-2026)

### Casos de éxito GEO
- [HubSpot — Answer Engine Optimization case studies 2026](https://blog.hubspot.com/marketing/answer-engine-optimization-case-studies)
- [Virayo — 10 GEO Strategies with Case Studies](https://virayo.com/blog/generative-engine-optimization-strategies)
- [TRM — GEO Case Study 8,337% growth](https://www.therankmasters.com/insights/ai-visibility/generative-engine-optimization-geo-case-study-trm-chatgpt)
- [Go Fish Digital — GEO Case Study 3X leads](https://gofishdigital.com/blog/generative-engine-optimization-geo-case-study-driving-leads/)
- [Concurate — B2B Financing AI Lift case study](https://concurate.com/generative-engine-optimization-case-study/)
- [Discovered Labs — 6× AI-referred trials in 7 weeks](https://discoveredlabs.com/blog/peec-ai-review-best-for-ai-visibility-monitoring-use-cases-limits-alternatives)

### Tools y benchmarks competitivos
- [Writesonic — PEEC AI vs Profound](https://writesonic.com/blog/peec-ai-vs-profound)
- [Stackmatix — Best AEO Tools 2026](https://www.stackmatix.com/blog/aeo-tools-software)
- [Yotpo — 15 Best LLM Monitoring Tools 2026](https://www.yotpo.com/blog/llm-monitoring-tools-brand-visibility/)
- [Adobe LLM Optimizer best practices](https://experienceleague.adobe.com/en/docs/llm-optimizer/using/essentials/best-practices)

### Guías generales SEO/AEO
- [Semrush — How to Optimize for AI Search Results 2026](https://www.semrush.com/blog/ai-search-optimization/)
- [HubSpot — AI SEO workflow](https://blog.hubspot.com/marketing/ai-seo)
- [Search Engine Land — LLM optimization 2026](https://searchengineland.com/llm-optimization-tracking-visibility-ai-discovery-463860)
