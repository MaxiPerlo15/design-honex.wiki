# Arquitectura y decisiones técnicas

## Stack y organización

Next.js 16 con App Router, React 19, TypeScript y Tailwind CSS 4. Lucide aporta iconos; Vitest y React Testing Library cubren pruebas de lógica y componentes.

```text
src/
├── app/                  # Composición de la página, estilos y metadata
├── components/landing/   # Secciones e interacciones de la landing
├── data/landing.ts       # Contenido y configuración comercial
└── test/                 # Soporte de pruebas
public/                   # Logos, imágenes y recursos estáticos
```

`src/app/page.tsx` compone las secciones. Para cambiar contenido, comenzar por `src/data/landing.ts`; para modificar una interacción, revisar el componente correspondiente en `src/components/landing/`.

## Desarrollo local

**Entorno recomendado:** Node.js 22.14 o posterior y npm. El proyecto declara npm 11.6.2 como gestor de paquetes; al usar otra versión de Node.js, comprobar también su compatibilidad con npm.

```bash
npm ci
npm run dev
```

Abrir [localhost:3000](http://localhost:3000).

El contenido comercial y los contactos se definen en el código. El diagnóstico no necesita credenciales ni un servicio externo para calcular su resultado; WhatsApp es el destino del enlace de contacto, no un servicio de mensajería implementado por la aplicación.

## Verificación y producción local

```bash
npm run test
npm run lint
npm run build
npm run start
```

`npm run start` sirve una compilación previa; no sustituye a `npm run build`.

| Comprobación | Qué revisar |
| --- | --- |
| Tests | Lógica e interacciones cubiertas por la suite de Vitest. |
| Lint y build | Análisis estático y compilación de Next.js. |
| Navegación | Acceso a secciones y menú móvil. |
| Diagnóstico | Respuestas, resultado, reinicio y mensaje contextual de WhatsApp. |
| Responsive | Legibilidad, CTA visibles y ausencia de desbordamiento en móvil, tablet y escritorio. |
| Contenido y SEO | Datos de contacto, trabajos, FAQs, metadata y URL pública coherentes con el despliegue. |

Los comandos son la ruta de verificación disponible, no una declaración de pruebas ejecutadas en la última versión. Los informes de auditoría conservan resultados históricos y deben repetirse cuando cambie la interfaz o el entorno.

---

[Inicio](https://github.com/MaxiPerlo15/design-honex/wiki) · [Siguiente: Estado y próximos pasos](https://github.com/MaxiPerlo15/design-honex/wiki/Estado-y-proximos-pasos)
