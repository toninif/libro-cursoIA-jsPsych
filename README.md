# De Google Forms a estudios web

Quarto Book de alfabetización computacional para estudiantes de grado de Psicología. El recorrido comienza con archivos, carpetas y terminal; introduce el trabajo con agentes de IA; y culmina con la construcción, verificación y publicación de un estudio en jsPsych.

## Renderizar el libro

Desde la carpeta raíz del proyecto:

```powershell
quarto render
```

El sitio generado queda en `_book/`.

Para trabajar con vista previa:

```powershell
quarto preview
```

## Organización

- `part-1/` a `part-5/`: capítulos del recorrido principal.
- `appendices/`: material de consulta.
- `proyectos/`: checkpoints del proyecto acumulativo.
- `styles.css`: identidad visual y ajustes de accesibilidad.
- `AGENTS.md`: criterios pedagógicos y de desarrollo.

## Estado

Los capítulos 1 a 28, los apéndices A a F y los checkpoints `01` a `07` están desarrollados. El código de los checkpoints se probó con jsPsych 8.3.0 en Chromium, con todos los recorridos y con un envío simulado a DataPipe. Las indicaciones sobre Codex, DataPipe y GitHub se revisaron en diciembre de 2026. Las actividades todavía no se probaron en una computadora con Windows ni con una cuenta real de DataPipe.

