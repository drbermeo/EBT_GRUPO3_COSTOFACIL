# CostoFácil · Estado del proyecto (EBT II, paralelo B)

Actualizado: 11 de noviembre de 2026

## Equipo
- Diana Bermeo: investigación de mercado (Parte 1, historias de usuario)
- Génesis Gonzáles: investigación del problema (taller semana 1, hackathon, pruebas con usuarios)
- Augusto Valentino Dávila Robles: coordinación e integración, líder técnico (prototipo, arquitectura, desarrollo)

## Enlaces
- Prototipo en Figma: https://www.figma.com/design/A8g0fwkdfzJKwV8HWrQFtL (falta poner "Anyone with the link can view")
- Código base existente: Control Financiero (Tauri 2 + React 19 + TypeScript + Vite + Tailwind v4 + SQLite), carpeta Downloads\control-financiero
- MVP v1 (calculadora, artefacto de Claude): https://claude.ai/artifact/ShpiykdBz9f8zMqBL77pYp (privado: compartir desde Share antes de usarlo en otro dispositivo o cuenta)
  - Código fuente: documento del proyecto claude/costofacil-mvp.html (HTML + JavaScript en un solo archivo)
  - Guarda en la cuenta del usuario (db por usuario); si no hay cuenta, en el navegador del equipo
  - Cálculo: materiales (cantidad × precio) + horas × valor hora + otros gastos = costo; precio = costo × (1 + % ganancia); montos en centavos
  - Pendiente para la Parte 3: pasar a React + Supabase + Cloudflare Pages según la arquitectura de la 2.4 y subir a GitHub

## Decisiones tomadas
- Producto: app web progresiva (sirve en celular y computadora) para calcular costo y precio de muebles a pedido.
- Pantallas: Mis productos → Producto (materiales, mano de obra, otros) → Cuánto cobrar (% de ganancia, desglose, enviar por WhatsApp).
- Identidad visual: naranja teja #C2410C, naranja #F76707, crema #FFEEDF, tinta #1F2937, verde ganancia #2B8A3E; tipografía Plus Jakarta Sans.
- Arquitectura objetivo: React + TS + Vite + Tailwind; Supabase (PostgreSQL + Auth, región us-east-1); Cloudflare Pages; envío por enlace wa.me.
- Montos en centavos (enteros), como en Control Financiero.
- Precio (hipótesis de la Parte 1): versión gratuita + suscripción de USD 5/mes.
- Demanda (Parte 1): 175 talleres (INEC 2010) → 123 → 80 → 12 talleres de pago el primer año (supuestos 70 %, 65 %, 15 %).
- Capacidad: 12 × 60 % × 25 % ≈ 2 usuarios simultáneos; costo $0 en MVP, $25/mes (Supabase Pro) al lanzar.
- Historias imprescindibles del MVP v1: 1 a 4 (guardar productos, costo total, precio con ganancia, enviar por WhatsApp). La 5 (actualizar precio de un material en todos los productos) queda para la v2.

## Evidencia disponible
- Ficha del taller de la semana 3 (imagen en la Parte 1) con 3 frases textuales:
  - Carpintero A, taller en el sur de Loja, 02/11/2026: «El mes pasado coticé un juego de comedor de seis sillas en 380 dólares y, cuando terminé de comprar la madera, la laca y los tornillos, ya me había gastado como 300. Casi no gané nada.»
  - Carpintero B, taller en el centro de Loja, 02/11/2026: «La semana pasada una señora me pidió por WhatsApp el precio de un closet. Le respondí a los tres días porque tuve que ir a la maderera a preguntar precios, y ya lo había mandado a hacer en otro lado.»
  - Carpintero C, taller en el norte de Loja, 03/11/2026: «Yo anoto todo en este cuaderno: medidas, cuántas tablas y lo que cuesta cada una. La mano de obra la pongo al último, lo que me parezca, y la luz nunca la cuento.»
- Tabla 1.2 de la Parte 1: las 5 filas son "reconstrucción ilustrativa, no cita recuperada". No valen como evidencia hasta hacer entrevistas reales.

## Pendientes
- [ ] 5 entrevistas reales (o pasar las 3 frases de la ficha a la tabla 1.2 y hacer 2 más)
- [ ] Fotos de la hoja del hackathon (2.1)
- [ ] Carpeta de evidencias en Drive y su enlace en la portada
- [ ] Fila 3 de la tabla 2.2 con lo observado en el taller del 12/11
- [ ] Confirmar paralelo (los documentos de la Parte 1 decían A; el mensaje de la semana 6 es del B)
- [ ] Parte 2: entregar en PDF hasta el domingo 15/11, 23:59
- [ ] Parte 3 (MVP v1 publicado + prueba con 5 usuarios + BMC + forma legal SAS): domingo 22/11
- [ ] Demo del MVP: jueves 26/11 · Portafolio integrado: domingo 29/11
