# Sistema de Aceleración Profesional — Guía de Uso (V4)

> **Versión:** V4 (Arquitectura Omni-Industria con Proof of Work y Vault Aislado)
> **Agentes activos:** RRHH-01 · DES-05 · MKT-02 · NET-03 · FBK-04
> **Aplicable a:** Cualquier profesión o industria

---

## ¿Qué es este sistema?

Un pipeline de 4 agentes de IA especializados que trabajan en secuencia para:
1. Construir un CV técnico, limpio y competitivo (Fase 1: Texto)
2. Diseñar un CV visual Premium en HTML/CSS listo para PDF (Fase 1.5: UI/UX)
3. Validar tu posición en el mercado real e hibridar tu nicho
4. Desplegar tu candidatura mediante estrategias "Proof of Work"
5. Analizar resultados y corregir (Feedback)

---

## Archivos del sistema

```
.agents/workflows/
└── maestro.md          ← El Orquestador. Empieza aquí siempre.

carpeta-Skills/
├── RRHH-01.md          ← Agente CV (Texto) y Brújula de Orientación
├── DES-05.md           ← Agente Diseñador Visual de Perfiles (Nuevo V4)
├── MKT-02.md           ← Agente Mercado, Búsqueda Asistida y Nicho
├── NET-03.md           ← Agente Despliegue, Portales y Proof of Work
└── FBK-04.md           ← Agente Feedback y Re-entrada Delta

plantillas-Sistema/
├── README.md           ← Esta guía
├── tracking.md         ← Plantilla de seguimiento de outreach
└── Master_Dossier_Career_PLANTILLA.md  ← Estructura del dossier final
```

---

## Cómo usar el sistema — Paso a paso

### 1. Preparación (antes de empezar)

- Ten tu CV en formato texto (Word, PDF exportado como texto, o escrito directamente)
- Ten claro el rol y la industria a la que aspiras
- Copia la plantilla `tracking.md` a la raíz del proyecto con tu nombre

### 2. Inicio del sistema

Copia el contenido de `maestro.md` en tu IA preferida (ChatGPT, Claude, Gemini) y escribe:

```
INICIO
```

El sistema te pedirá tu rol objetivo y tu CV. A partir de ahí, sigue las instrucciones.

---

## Comandos disponibles

| Comando | Cuándo usarlo |
|---|---|
| `INICIO` | Para arrancar el sistema desde cero |
| `COMANDO DES-05` | Cuando RRHH-01 ha terminado y aprobaste el texto del CV |
| `COMANDO MKT-02` | Cuando DES-05 ha terminado de programar tu CV visual |
| `COMANDO NET-03` | Cuando MKT-02 ha terminado el análisis de mercado y nicho |
| `COMANDO FBK-04` | Después de un tiempo ejecutando Proof of Work en plataformas |
| `COMANDO REINICIO` | Para empezar un ciclo nuevo (rol diferente o cambio estructural) |

---

## Flujo visual del sistema

```
[INICIO] (Fase 0: Brújula)
    │
    ▼
[RRHH-01] ──► CV Texto Limpio + .handoff.json
    │
    │  COMANDO DES-05
    ▼
[DES-05]  ──► CV HTML Premium + Validación Foto + .handoff.json
    │
    │  COMANDO MKT-02
    ▼
[MKT-02]  ──► Pivot Nicho + Targeting Web + .handoff.json
    │
    │  COMANDO NET-03
    ▼
[NET-03]  ──► Dossier + Proof of Work + .handoff.json [EN_PAUSA]
    │
    │  (2-3 semanas de outreach real)
    │
    ├──► COMANDO FBK-04
    │        │
    │        ▼
    │   [FBK-04] ──► Diagnóstico Delta ──► Re-entrada en el punto exacto
    │
    └──► COMANDO REINICIO
             │
             ├── Cambio parcial ──► FBK-04
             └── Cambio total ──► [INICIO] limpio
```

---

## Reglas de uso

1. **Usa siempre un modelo potente:** GPT-4o, Claude Sonnet/Opus, Gemini 1.5 Pro o superior.
2. **No saltes fases:** El sistema es secuencial. Cada agente necesita el JSON del anterior.
3. **Espera 2-3 semanas antes de FBK-04:** Necesitas datos reales de outreach para que el diagnóstico sea útil.
4. **Actualiza `tracking.md` manualmente** después de cada contacto realizado.
5. **No pidas contraseñas en el chat.** El sistema tiene un Vault para gestionar accesos externos.
6. **Archiva, no borres:** Cuando reinicies, guarda los archivos anteriores con sufijo de fecha.

---

## Preguntas frecuentes

**¿Puedo usar solo un agente sin pasar por todos?**
Sí. Cada agente es autónomo. Puedes cargar solo `NET-03.md` si solo necesitas reescribir tus scripts de outreach. Pero sin el JSON de los agentes anteriores, tendrás que proporcionar el contexto manualmente.

**¿Qué pasa si la IA no tiene acceso a internet para analizar el mercado?**
MKT-02 tiene un Fallback: te pedirá que copies y pegues ofertas de trabajo reales para extraer los datos. No inventará cifras.

**¿Con qué frecuencia debo ejecutar FBK-04?**
Cada 2-3 semanas de outreach activo, o cuando detectes un patrón claro de rechazo antes de ese plazo.

**¿Puedo usar este sistema para diferentes profesiones?**
Sí. El sistema es Omni-Industria. Funciona para tecnología, medicina, derecho, diseño, logística, etc.
