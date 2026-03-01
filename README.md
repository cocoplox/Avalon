# 🧠 Avalon  
### Asesor Estratégico Externo para Stellaris

**Avalon** es un asesor estratégico externo diseñado para asistir al jugador durante una partida de **Stellaris** en tiempo real (mediante análisis periódico de archivos de guardado).

Avalon analiza el estado actual del imperio, economía, flotas, diplomacia y entorno galáctico para ofrecer recomendaciones estratégicas adaptadas al contexto de la partida.

> Proyecto experimental orientado a testing con IAs gratuitas y arquitectura limpia basada en DDD + SOLID.

# Objetivo del Proyecto

Crear un sistema externo que:

- Lea automáticamente el archivo de guardado más reciente.
- Extraiga y modele la información relevante del juego.
- Analice el estado estratégico actual.
- Genere recomendaciones tácticas y estratégicas.
- Permita distintos modos de análisis FogOfWar(el agente solo ve lo que el jugador ve) Omniscent(el agente tiene contexto pleno de todos los ambitos de la partida).

Avalon **no modifica el juego** ni interactúa con su memoria.  
Opera exclusivamente leyendo los archivos de guardado exportados.

---

# Arquitectura

El proyecto seguirá:

- **DDD (Domain-Driven Design)**
- Principios **SOLID**
- Separación estricta de capas
- Clean Architecture

# Requisitos

- .NET 10 runtime
- 7zip
- Agent api key (only in paid agents)