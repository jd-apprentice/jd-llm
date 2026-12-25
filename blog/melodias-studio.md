# De un video hecho a mano a un estudio en mi casa: chiptune 8-bit con una Tesla P40

> El 18 de noviembre subí el primer video de @melodias8bit hecho a mano. Unos días después el siguiente ya salió de un TUI en Rust que habla con tres servicios en mi casa. Esta es la historia de ese salto.

Si seguís la saga del lab ([corriendo LLMs con una Tesla P40](https://github.com/jd-apprentice/jd-llm/blob/main/blog/corriendo-llms-tesla-p40.md)), esto es el capítulo donde la GPU por fin sirve para algo más que benchmarks.

[melodias-studio](https://github.com/melodias8bit/melodias-studio) agarra una idea como `epic 8-bit orchestral finale` y te devuelve thumbnail + tema de 3 minutos + video 1080p + short + descripción para YouTube (Video + Short) y TikTok. Todo local.

Landing: <https://melodias8bit.github.io/melodias-studio/>

![](https://cdn.hashnode.com/uploads/covers/6415ede9f94a99cca7bd6e99/618427dc-ef8b-42c5-85d9-f163f3f3a676.png align="center")

## El primer video fue con Suno y culpa

%[https://www.youtube.com/watch?v=wqZnoVyLDG0]

Ese fue 100% a mano: thumbnail en `stable-diffusion.cpp`, música en Suno (sí, la nube, lo confieso), prompts en Qwen local y edit en ffmpeg.

El problema: yo con una P40 de 24GB haciendo de estufa y usando Suno. Es tener parrilla y pedir delivery.

## Los tres muchachos

- `llama.cpp`: escribe el prompt de la imagen y el título
- `stable-diffusion.cpp`: renderiza thumbnails con MOSS-Image
- `audio.cpp`: genera la música con ACE-Step

El binario `melodias` orquesta todo. Para audio se baja todo lo demás porque ACE-Step quiere la placa entera. Es el Diego del equipo.

![tui](https://raw.githubusercontent.com/melodias8bit/melodias-studio/main/docs/assets/tui.png align="center")

## Cómo funciona

![arquitectura](https://raw.githubusercontent.com/melodias8bit/melodias-studio/main/docs/architecture/arquitectura.png align="center")

Todo cae en `output/<slug>/`: `thumbnail.png`, `audio.mp3`, `video.mp4`, `youtube.txt`.

## El agentecito que escribe la partitura

Antes mandábamos el vibe pelado a ACE-Step: `epic 8-bit orchestral finale, instrumental`. Y ACE-Step improvisaba. A veces salía bien, a veces te enterraba la melodía en graves.

Ahora hay un agentecito en el medio. Es el mismo `llama-server` chiquito (Qwen3-4B) que escribe el prompt de imagen, pero para música. En la etapa 0 completa esta plantilla fija:

`STYLE + TEMPO AND RHYTHM + LEAD + RHYTHM SECTION + LAYERS + HARMONY + ARRANGEMENT + PRODUCTION + STRUCTURE`

El esqueleto no se negocia: el estilo (`8-bit chiptune`) y el `instrumental only` van pineados. El contenido sí lo decide el vibe. Un vibe calmo pide tempo lento y pico suave, uno épico pide fierros y climax gigante. Son 8 secciones de 30 a 60 palabras cada una.

Si el LLM devuelve las 8 secciones, se usa. Si chamuya o se corta, hay fallback local (plantilla calmo vs épico) y el run sigue igual. Después se junta `vibe + arrangement + DETAIL` y ese mismo prompt se usa para los 3 drafts y para el take final. Solo cambia duración, steps y sampler. Por eso el seed que elegís en el review sirve para el final.

Un ejemplo con el vibe `epic 8bit battle theme, 8-bit chiptune instrumental track.`

```markdown
STYLE
Instrumental 8-bit chiptune music in the world of epic 8bit battle theme: an engaging, emotionally charged piece with a strong musical identity and constant forward momentum, composed as a continuous musical journey rather than a conventional pop song. Instrumental only. No vocals. An original composition with its own melodies, riffs, chord progressions and musical identity.

TEMPO AND RHYTHM
A clear tempo and meter that fit the mood of epic 8bit battle theme, with a driving rhythmic pulse throughout the composition. Tight, punchy drums with powerful kick drum patterns, sharp snare hits, energetic cymbal crashes and active hi-hat work. The rhythm should feel precise, propulsive and full of momentum.

LEAD
One expressive lead voice as the primary melodic instrument, with a bright, defined tone, strong sustain and articulate phrasing. Build the musical identity around a memorable, repetitive melodic motif with variations, call-and-response phrases and increasingly elaborate development. Confident, expressive and unmistakably melodic, with occasional harmonized lines, layered counterpoint and short fills between phrases.

RHYTHM SECTION
A powerful bass foundation tightly locked to the kick drum, driving the low end with an active line that reinforces the rhythmic patterns while adding occasional melodic movement. Rhythmic chords alternate between sustained harmonic support and fast, repetitive patterns.

LAYERS
Supporting orchestral and synthesizer layers that reinforce the atmosphere without overpowering the lead: dramatic strings, brass-like accents, stabs and atmospheric keys, with short melodic responses, dramatic transitions and cinematic accents.

HARMONY
Strong melodic hooks, dramatic harmonic movement, tension and triumphant resolution, balancing the emotions of epic 8bit battle theme with memorable, expressive melodies. Strong motifs, energetic sequences and carefully placed harmonic changes.

ARRANGEMENT
Introduce the central motif early. Gradually add layers, increase complexity and vary the material so it never turns monotonous. Contrast reduced passages against powerful full-band returns, with dramatic transitions, fills and tightly synchronized accents.

PRODUCTION
Professional-quality modern soundtrack production: clear separation between instruments, punchy drums, tight low end, articulate lead, wide stereo imaging and controlled, detailed layering. Tasteful room ambience and moderate reverb for depth without losing clarity or rhythmic precision. A polished, energetic, full-band sound.

STRUCTURE
[Intro] A short, energetic opening with a recognizable rhythmic motif and immediate momentum. [Theme A] The central melodic motif over the driving rhythm section, establishing the identity. [Theme A variation] The motif repeated with harmonies, accents and more elaborate variations. [Theme B] A contrasting passage with different harmony, more tension and more expressive phrasing. [Development] The main ideas developed through faster runs, rhythmic variations and layered harmonies. [Break] Briefly reduced instrumentation for contrast and anticipation, keeping the rhythmic identity. [Climax] The main motif back with the full band at maximum intensity. [Finale] A powerful, memorable conclusion with a decisive resolution. [End]
```

## De un vibe sale esta carpeta

De `melodias 'epic 8bit battle theme'` sale `output/epic-8bit-battle-theme/` con esto:

```text
output/epic-8bit-battle-theme/
├── thumbnail.png
├── audio.mp3
├── video.mp4
├── video-ffmpeg.mp4
├── youtube.txt
├── meta.json
├── candidates/
│   ├── image-01.png
│   ├── image-02.png
│   ├── image-03.png
│   ├── audio-01.wav
│   ├── audio-02.wav
│   └── audio-03.wav
└── work/
    ├── source.wav
    ├── reference.wav
    ├── take.wav
    ├── master.wav
    ├── audio.mp3
    ├── score.json
    ├── video-remotion.mp4
    └── judge/
        └── verdict.json
```

Qué es cada cosa: arriba lo publicable (`thumbnail`, `audio`, `video`, `youtube.txt` + `meta.json` con seeds y prompts para repetirlo), en `candidates/` el pool que votaste en el review, en `work/` la cocina (`source`, `reference`, `take`, `master`, `score.json` y el `verdict.json` del juez). Si algo suena raro, ahí está la respuesta, no hay magia.

Los 3 JSON en una imagen cada uno, sin dumps de 200 líneas (subí estas 3 a Hashnode, te da URL cdn):

![meta.json resumido](./assets/meta-card.png align="center")

![verdict.json resumido](./assets/verdict-card.png align="center")

![score.json resumido](./assets/score-card.png align="center")

## Lo que ya salió del estudio

Galería real, ganadores de cada pool:

%[https://www.youtube.com/watch?v=fNINMiKtB-I]

%[https://www.youtube.com/watch?v=09k0HTBQdKw]

%[https://www.youtube.com/watch?v=vNjZ-F_QDT8]

Más en el canal: <https://www.youtube.com/@melodias8bit>

## Números sin humo (P40, una placa)

Pool 3 thumbs ~14 min, drafts ~1 min c/u, take final 5 a 10 min, video Remotion ~12 min.

Un run completo con review: cosa de una hora. No es instantáneo, pero corre mientras hago otra cosa y seguimos experimentando con hardware como es el objetivo de esto.

![dashboard](https://raw.githubusercontent.com/melodias8bit/melodias-studio/main/docs/assets/dashboard-home.png align="center")

## Probalo

```bash
curl -fsSL https://raw.githubusercontent.com/melodias8bit/melodias-studio/main/install.sh | bash
melodias 'epic 8-bit orchestral finale' --no-reference
```

Docs: [setup](https://github.com/melodias8bit/melodias-studio/blob/main/docs/setup.md), [usage](https://github.com/melodias8bit/melodias-studio/blob/main/docs/usage.md), [lab](https://github.com/jd-apprentice/jd-llm/blob/main/docs/melodias-studio-local-lab.md)
