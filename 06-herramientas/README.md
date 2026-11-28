# Herramientas

Herramientas completas que se usan abriendo una sesión de Claude Code dentro de su carpeta.
No se suben a GitHub (son grandes y se reinstalan); aquí queda cómo recuperarlas.

## OpenMontage

Estudio de producción de vídeo con IA. Se instaló el 2026-11-28.

```bash
cd "06-herramientas"
git clone https://github.com/OpenMontageInc/OpenMontage.git
cd OpenMontage && make setup
```

Necesita Python 3.10+, FFmpeg y Node 22.23.4+ / 24.22.1+ / 26.12.1+. Las claves de API van en `OpenMontage/.env`
(nunca en GitHub).
