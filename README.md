# Jornada, vacaciones, permisos y conciliación

> Plugin `formularios-jornada-vacaciones-y-permisos` · **87 formularios** · normativa revisada el 25-11-2026 · requiere Jurisprudenciator

## Para qué sirve

Para el tiempo de trabajo: jornada y horario, registro de jornada, horas extraordinarias y trabajo nocturno, vacaciones, permisos retribuidos y no retribuidos, reducción de jornada y adaptación por conciliación, excedencias y reingreso, suspensiones del contrato y trabajo a distancia.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el documento en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del documento (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el documento con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/formularios-jornada-vacaciones-y-permisos:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de usarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/formularios-jornada-vacaciones-y-permisos
/plugin install formularios-jornada-vacaciones-y-permisos@formularios-jornada-vacaciones-y-permisos
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/formularios-jornada-vacaciones-y-permisos`.

## Formularios

Este plugin trae 87 formularios. La lista completa, con el código y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/formularios-jornada-vacaciones-y-permisos:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
