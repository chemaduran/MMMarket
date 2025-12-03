# Proyecto Multidisciplinar: "MMMarket (Martínez Montañés Market) - De la Idea a tus Manos"

## 🎯 **CONCEPTO GENERAL**

Crear un **ecosistema de emprendimiento real** que simula una empresa completa de e-commerce y producción, donde el instituto fabrica, gestiona y vende productos propios a través de plataformas digitales. Este proyecto de **ABP (Aprendizaje Basado en Proyectos) transversal** conecta todos los ciclos formativos en un flujo de trabajo profesional real.

**🏛️ Toque identitario:** Al estar en Sevilla, podéis incorporar diseños inspirados en la ciudad (azulejos sevillanos, Giralda, naranjas, flamenco) y productos de huerta típicos andaluces.

---

## 🔄 **CICLO DE VIDA DEL PRODUCTO (Flujo Completo)**

```
1. PRODUCCIÓN → 2. DIGITALIZACIÓN → 3. VENTA → 4. GESTIÓN → 5. ENTREGA
     ↓                   ↓                ↓           ↓            ↓
   Huerto          Escaneo 3D        Web/App    Dashboard    Logística
 Máquinas 3D      Fotografía        Pedidos    Analytics    Packaging
 Serigrafiado     Catalogación      Pagos      Marketing     Envío
```

---

## 📋 **DISTRIBUCIÓN DE ROLES POR CICLO**

### **1. DESARROLLO DE APLICACIONES WEB (DAW) - "El Cerebro"**

**Responsabilidades principales:**

#### **A) Tienda Pública (Frontend)**
- E-commerce completo con catálogo dinámico
- Filtros avanzados (categoría, precio, temporada del huerto)
- **Visualización 360º** de productos escaneados en 3D
- **Personalización on-demand**: Subir diseños para serigrafía
- Carrito con cálculo de envío en tiempo real
- Pasarela de pago (simulada o real con Stripe/Redsys)

#### **B) Backend & API REST**
- Base de datos centralizada (PostgreSQL/MySQL)
- API que sirva tanto a la web como a las apps móviles
- Sistema de autenticación (JWT)
- Gestión de pedidos y estados
- Sistema de notificaciones

#### **C) Panel de Administración (Dashboard) - CLAVE**
Esta es la herramienta principal para **Comercio/Marketing** y **Logística**:

- **Gráficos analíticos en tiempo real:**
  - Ventas por producto/categoría/periodo
  - Mapas de calor de navegación
  - Productos más vistos vs. más vendidos
  - Tasa de conversión y abandono de carrito
  
- **Gestión de inventario:**
  - Stock actualizado en tiempo real
  - Alertas de stock bajo
  - Previsión de demanda
  
- **Módulo de catalogación rápida:**
  - Escanear código QR/Barras
  - Subir fotos en batch
  - Formularios guiados para crear productos

**Tecnologías sugeridas:**
- Backend: Node.js + Express, Spring Boot, o Laravel
- Frontend: React/Vue.js/Angular
- Base de datos: PostgreSQL con Redis para caché
- Hosting: Servidor del centro o AWS/Azure capa gratuita

---

### **2. DESARROLLO DE APLICACIONES MULTIPLATAFORMA (DAM) - "La Experiencia Móvil"**

**Responsabilidades principales:**

#### **A) App de Cliente (Android/iOS)**
- Versión móvil optimizada de la tienda
- **Realidad Aumentada "Ver en mi espacio":**
  - Visualizar cómo queda una maceta 3D en tu mesa
  - Probar camisetas virtualmente antes de comprar
- Notificaciones push inteligentes:
  - "¡Nuevos tomates del huerto disponibles!"
  - Ofertas personalizadas según historial
- Escáner QR para descuentos en el instituto
- Programa de fidelización con gamificación
- Pago móvil integrado (Google Pay/Apple Pay)

#### **B) App de Gestión de Almacén (Uso Interno) ⭐ INNOVADOR**
Esta app es **fundamental** para conectar el mundo físico con el digital:

**Funcionalidades:**
- **Escáner de productos:** Usar la cámara del móvil para escanear códigos de barras/QR generados por etiquetas
- **Actualización de stock en tiempo real:** Al escanear, actualiza la BD de DAW instantáneamente
- **Alertas de pedidos:** Notificación cuando hay un nuevo pedido para preparar
- **Picking guiado:** La app indica qué productos coger y de qué estantería
- **Control de calidad:** Fotografiar producto antes de enviar
- **Gestión de producción:** Ver qué productos están en fabricación en las máquinas

**Tecnologías sugeridas:**
- Kotlin (Android nativo) o Flutter/React Native (multiplataforma)
- Firebase para notificaciones push y sincronización
- Integración con cámara y ZXing/ML Kit para escaneo QR/Barras

---

### **3. COMERCIO Y MARKETING - "El Motor del Negocio"**

**Responsabilidades principales:**

#### **A) Diseño y Producción de Productos**
- **Merchandising tecnológico:**
  - Camisetas/sudaderas con identidad sevillana
  - Llaveros 3D personalizados
  - Tazas, mochilas, mascarillas reutilizables
  
- **Productos Huerto + Impresión 3D (SINERGIA):**
  - Macetas biodegradables impresas para plantas
  - Marcadores decorativos para el huerto
  - Sistemas de riego por goteo personalizados
  - Kits "Cultiva tu propio huerto" con maceta 3D + semillas

- **Serigrafía On-Demand:**
  - El cliente sube su diseño en la web
  - Marketing recibe la orden y serigrafía bajo demanda
  - Reduce stock innecesario y permite personalización total

#### **B) Digitalización de Productos**
- Usar el **Escáner 3D** para crear modelos digitales:
  - Tomate del huerto escaneado que rota 360º en la web
  - Productos 3D listos para visualización AR en la app
- Fotografía profesional con lightbox
- Crear fichas técnicas completas

#### **C) Marketing Digital**
- Campañas en RRSS (Instagram, TikTok, LinkedIn)
- Marketing de contenidos: "Del huerto a tu mesa", "Así fabricamos tu camiseta"
- Email marketing segmentado
- SEO local (Sevilla + instituto)
- Colaboración con influencers locales o alumni

#### **D) Analítica y Estrategia**
- Usar el Dashboard de DAW para:
  - Analizar qué productos funcionan mejor
  - Ajustar precios dinámicamente
  - Crear promociones basadas en datos
  - A/B testing de campañas

---

### **4. TRANSPORTE Y LOGÍSTICA - "El Flujo Físico"**

**Responsabilidades principales:**

#### **A) Gestión de Almacén**
- Organizar espacios de almacenaje:
  - Zona de materias primas (filamentos, tintas, semillas)
  - Zona de productos terminados (merchandising)
  - Cámara frigorífica para productos del huerto
- Sistema de etiquetado con códigos QR
- Control de caducidades (productos perecederos)
- Inventario físico vs. digital

#### **B) Preparación de Pedidos**
- **Picking:** Recibir alerta de la app, localizar productos
- **Control de calidad:** Verificar estado del producto
- **Packing:** Embalaje sostenible (cajas recicladas, relleno biodegradable)
- Generar etiqueta de envío
- Documentación (albaranes, facturas)

#### **C) Distribución**
- **Opciones de entrega:**
  - Recogida en el instituto (click & collect)
  - Envío local (mensajero del instituto)
  - Correos/MRW para envíos fuera de Sevilla
- Optimización de rutas (software o manual)
- Seguimiento de envíos en tiempo real

#### **D) Logística Inversa**
- Gestión de devoluciones
- Reciclaje de materiales defectuosos
- Reutilización de embalajes

---

## 🛠️ **LÍNEAS DE PRODUCTO Y USO DE MAQUINARIA**

### **Categoría 1: Merchandising Tecnológico**

| Producto | Máquina | Diseñado por | Peculiaridad |
|----------|---------|--------------|--------------|
| Camisetas/Sudaderas IES | Serigrafiadora | Marketing | Diseños sevillanos (azulejos, Giralda) |
| Llaveros personalizados | Impresora 3D | Marketing/DAM | Con nombre del comprador |
| Macetas decorativas | Impresora 3D | Marketing | Biodegradables, con logo IES |
| Soportes móvil | Impresora 3D | DAM | Diseño ergonómico |
| Bolsas de tela | Serigrafiadora | Marketing | 100% algodón orgánico |

### **Categoría 2: EcoLine - Productos del Huerto**

| Producto | Proceso | Innovación |
|----------|---------|------------|
| Verduras/hortalizas de temporada | Huerto | Etiquetas QR con trazabilidad completa |
| Kits "Cultiva tu huerto" | Huerto + 3D | Maceta impresa + semillas + guía |
| Conservas artesanales | Huerto + Cocina | Mermeladas, salsas en tarros serigrafados |
| Cestas ecológicas suscripción | Huerto | Box mensual con productos de temporada |

### **Categoría 3: Productos Especiales**

- **Packs de bienvenida** para nuevos alumnos (camiseta + libreta + llavero + planta)
- **Regalos corporativos** para empresas colaboradoras
- **Ediciones limitadas** con diseños de alumnos destacados
- **Productos solidarios** (% beneficios a ONGs)

---

## 💡 **IDEAS INNOVADORAS - DIFERENCIADORES CLAVE**

### **1. Realidad Aumentada Completa**
- **"Ver en mi mesa"** (AR): Antes de comprar una maceta 3D, verla en tu escritorio
- **"Prueba virtual"**: Camisetas sobre tu cuerpo usando la cámara
- **"Recorrido virtual"**: Tour 360º del huerto y taller de producción

### **2. IoT + Huerto Inteligente** 🌱🤖
**Proyecto para DAM/DAW avanzado:**
- Instalar sensores Arduino en el huerto:
  - Humedad del suelo
  - Temperatura
  - Luminosidad
- **La App muestra en tiempo real:**
  - "Las lechugas necesitan agua"
  - "Tomates listos para cosechar en 3 días"
- Dashboard en web con gráficas históricas
- **Marketing lo usa:** "Nuestros tomates monitorizados 24/7"

### **3. Blockchain & Trazabilidad** 🔗
**Proyecto avanzado DAW:**
- Cada producto del huerto tiene un código QR único
- Al escanearlo, ves:
  - Fecha de siembra
  - Tratamientos aplicados (0 pesticidas)
  - Fecha de cosecha
  - Alumno responsable
- Certificación digital de producto ecológico

### **4. Gamificación & Fidelización**
**En la App (DAM):**
- **Sistema de puntos:**
  - 1€ gastado = 10 puntos
  - 100 puntos = descuento 5€
- **Insignias:**
  - "Eco-warrior": Compró 10 productos del huerto
  - "Early adopter": Primer pedido del año
  - "Influencer IES": Compartió en RRSS
- **Ranking mensual** de clientes TOP (con premios)

### **5. Modelo de Suscripción**
- **"EcoBox Mensual":** Cesta del huerto + producto sorpresa 3D
- **"MerchClub":** 1 camiseta exclusiva cada trimestre
- Ingresos recurrentes y predecibles

### **6. NFTs de Ediciones Limitadas** 🎨
**Muy innovador para DAM/DAW:**
- Crear 10 camisetas únicas diseñadas por alumnos de Arte
- Cada una viene con un NFT digital (certificado de autenticidad)
- El comprador tiene la camiseta física + el NFT
- Uso educativo de blockchain sin criptomonedas complejas

### **7. B2B (Business to Business)**
- Vender merchandising a:
  - Otros institutos de Sevilla
  - Empresas locales para eventos
  - Ayuntamiento para regalos institucionales
- Pedidos mínimos de 50 unidades con descuento

---

## 🏗️ **ARQUITECTURA TÉCNICA INTEGRADA**

### **Stack Tecnológico Completo**

```
┌─────────────────────────────────────────────────────────┐
│                    FRONTEND WEB (DAW)                    │
│              React/Vue + Tailwind CSS                    │
│         Visualización 3D (Three.js) + AR (WebXR)        │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│                   API REST (DAW)                         │
│           Node.js + Express / Spring Boot                │
│              JWT Auth + Rate Limiting                    │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│              BASE DE DATOS CENTRAL                       │
│          PostgreSQL + Redis (Caché)                      │
│     Tablas: Productos, Pedidos, Stock, Usuarios         │
└──────────────────────┬──────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
┌───────▼────────┐ ┌──▼────────┐ ┌──▼──────────┐
│  APP CLIENTE   │ │ APP ALMACÉN│ │ DASHBOARD   │
│   (DAM)        │ │   (DAM)    │ │  ADMIN(DAW) │
│ Flutter/Kotlin │ │ Kotlin/RN  │ │ React+Chart │
│ AR + Pagos     │ │ Escáner QR │ │ Analytics   │
└────────────────┘ └────────────┘ └─────────────┘
```

### **Integraciones Clave**

1. **Escáner 3D → Modelos 3D:**
   - Software: Meshroom (código abierto)
   - Formato: OBJ/GLB para web
   - Librería: Three.js para renderizado

2. **IoT Huerto → Dashboard:**
   - Arduino + ESP8266 (WiFi)
   - Protocolo: MQTT
   - Visualización: Chart.js

3. **Códigos QR:**
   - Generación: Backend (librería qrcode)
   - Lectura: ZXing (Android) / QuaggaJS (Web)

4. **Pasarela de Pago:**
   - Simulada: Modo sandbox Stripe
   - Real: Redsys (bancos españoles) o PayPal

---

## 🏆 **METODOLOGÍA DE TRABAJO - SCRUM ADAPTADO**

### **Organización en Squads Multidisciplinares**

En lugar de trabajar por ciclos aislados, crear **equipos mixtos** (Squads):

**Squad 1: "Product Team"**
- 2 alumnos DAW (1 frontend, 1 backend)
- 1 alumno DAM
- 2 alumnos Marketing
- 1 alumno Logística

**Squad 2: "Growth Team"**
- Similar composición
- Enfocado en marketing y nuevas funcionalidades

### **Mecánica de Trabajo**

#### **Sprints de 2 semanas:**
**Lunes (Sprint Planning):**
- Reunión de 1h con todos los squads
- Profesor actúa como **Product Owner**
- Definir objetivos del sprint:
  - Ejemplo: "Implementar visualización 3D de productos"

**Diario (Daily Stand-up - 15 min):**
- ¿Qué hice ayer?
- ¿Qué haré hoy?
- ¿Tengo bloqueos?

**Viernes (Sprint Review + Retrospectiva):**
- Demostración de lo conseguido
- ¿Qué funcionó? ¿Qué mejorar?

#### **Herramientas de Gestión:**
- **Jira/Trello:** Gestión de tareas (backlog, in progress, done)
- **Slack/Discord:** Comunicación asíncrona por canales (#daw #dam #marketing #logistica)
- **GitHub/GitLab:** Control de versiones con ramas por feature
- **Figma:** Diseño colaborativo de interfaces
- **Google Drive:** Documentación compartida

### **Roles SCRUM:**
- **Product Owner:** Profesor coordinador
- **Scrum Master:** Alumno rotativo cada sprint (aprenden liderazgo)
- **Development Team:** El resto del squad

---

## 📅 **ROADMAP DE IMPLEMENTACIÓN**

### **FASE 0: Preparación (Septiembre - 1 mes)**
**Objetivos:**
- Formación en metodología SCRUM
- Constitución de squads
- Análisis de viabilidad
- Estudio de mercado (encuestas al alumnado)

**Entregables:**
- Documento de visión del proyecto
- Canvas de modelo de negocio
- Identidad visual básica

---

### **FASE 1: MVP (Producto Mínimo Viable) (Oct-Dic - 3 meses)**

#### **Sprint 1-2: Fundamentos**
- **DAW:** Estructura de BD + API básica
- **DAM:** Wireframes de app cliente
- **Marketing:** Diseño de 5 productos piloto
- **Logística:** Organización del almacén físico

#### **Sprint 3-4: Primera Integración**
- **DAW:** Web con catálogo estático
- **DAM:** App con login y listado de productos
- **Marketing:** Producción de primeros 3 productos
- **Logística:** Sistema de etiquetado QR

#### **Sprint 5-6: Cierre MVP**
- **DAW:** Carrito de compra funcional
- **DAM:** App de gestión de almacén (escáner QR)
- **Marketing:** Primera campaña interna
- **Logística:** Simulación de 10 pedidos

**🎯 Hito:** Lanzamiento interno (solo profesores y alumnos)

---

### **FASE 2: Mejoras y Producción (Ene-Feb - 2 meses)**

#### **Sprint 7-8: Funcionalidades Avanzadas**
- **DAW:** Dashboard con analytics
- **DAM:** Visualización 360º de productos
- **Marketing:** Escaneado 3D de 10 productos
- **Logística:** Acuerdo con Correos para envíos reales

#### **Sprint 9-10: Optimización**
- **DAW:** Pasarela de pago real
- **DAM:** Notificaciones push
- **Marketing:** Sesión fotográfica profesional
- **Logística:** Packaging definitivo

**🎯 Hito:** Beta pública (familias del instituto)

---

### **FASE 3: Lanzamiento Completo (Mar-Abr - 2 meses)**

#### **Sprint 11-12: Preparación Lanzamiento**
- **Todos:** Testing intensivo
- **Marketing:** Campaña de expectación en RRSS
- **DAW:** Optimización de rendimiento
- **Logística:** Stock de seguridad

#### **Sprint 13-14: Go Live + Soporte**
- Lanzamiento público (toda Sevilla)
- Monitoreo 24/7
- Ajustes según feedback

**🎯 Hito:** Lanzamiento oficial con evento presencial

---

### **FASE 4: Crecimiento (Mayo-Jun - 2 meses)**

#### **Nuevas Funcionalidades:**
- Realidad Aumentada (AR)
- IoT del huerto
- Programa de fidelización
- B2B para empresas

**🎯 Hito:** 500 pedidos completados

---

## 📊 **SISTEMA DE EVALUACIÓN Y MÉTRICAS**

### **KPIs Técnicos (DAW/DAM)**
| Métrica | Objetivo | Herramienta |
|---------|----------|-------------|
| Tiempo de carga web | < 3 seg | Google Lighthouse |
| Uptime | > 99% | UptimeRobot |
| Bugs críticos | 0 | Sentry |
| Cobertura de tests | > 70% | Jest/JUnit |
| Código documentado | 100% funciones | JSDoc/Javadoc |

### **KPIs Comerciales (Marketing/Logística)**
| Métrica | Objetivo Q1 | Objetivo Q2 |
|---------|-------------|-------------|
| Ventas totales | 2.000€ | 5.000€ |
| Pedidos/mes | 50 | 150 |
| Ticket medio | 25€ | 30€ |
| Tasa de conversión | 2% | 4% |
| Tiempo entrega | < 5 días | < 3 días |
| Satisfacción cliente | > 4/5 | > 4.5/5 |

### **KPIs Pedagógicos**
- **Colaboración interdepartamental:** Encuestas de satisfacción
- **Competencias adquiridas:** Rúbricas por ciclo
- **Asistencia a reuniones:** > 90%
- **Portfolio profesional:** 100% alumnos tienen proyecto documentado
- **Empleabilidad:** ¿Cuántos usan el proyecto en CV/entrevistas?

---

## 🎓 **VALOR PEDAGÓGICO Y COMPETENCIAL**

### **Competencias Técnicas**
- **DAW:** Full-stack development, APIs REST, bases de datos, DevOps
- **DAM:** Desarrollo móvil, AR, integración de hardware (cámara), UX
- **Marketing:** Marketing digital, diseño gráfico, analítica web, producción
- **Logística:** Gestión de almacenes, optimización de rutas, packaging

### **Competencias Transversales (Soft Skills)**
- Trabajo en equipo multidisciplinar
- Comunicación efectiva entre departamentos
- Resolución de conflictos
- Pensamiento crítico y toma de decisiones
- Gestión del tiempo y priorización
- Liderazgo (Scrum Masters rotativos)
- Presentación en público (Sprint Reviews)

### **Competencias Emprendedoras**
- Validación de ideas de negocio
- Análisis de mercado
- Gestión económica (costes, precios, márgenes)
- Sostenibilidad y responsabilidad social
- Adaptación al cambio (pivots según datos)

---

## 💰 **MODELO DE NEGOCIO Y SOSTENIBILIDAD**

### **Estructura de Costes**
**Iniciales:**
- Materias primas (filamentos PLA: 20€/kg, tintas serigrafía: 50€/set)
- Embalajes (cajas recicladas: 0.50€/u, relleno: 0.20€/u)
- Envíos (Correos: 3-6€ según peso)
- Hosting (AWS/Azure: 10-20€/mes)
- Marketing digital (ads: 50€/mes)

**Precio ejemplo:**
- Camiseta serigrafada:
  - Coste: 6€ (camiseta) + 2€ (tinta) + 1€ (embalaje) + 0.50€ (electricidad) = **9.50€**
  - PVP: **24.90€**
  - Margen: **62%**

### **Reinversión de Beneficios**
- 40% → Nuevos materiales
- 30% → Nuevas máquinas/mejoras
- 20% → Proyectos sociales (becas, ONGs)
- 10% → Fondo de emergencia

### **Escalabilidad**
- **Año 1:** Solo instituto y familias (mercado cautivo: ~500 familias)
- **Año 2:** Apertura a Sevilla (600k habitantes)
- **Año 3:** Venta a otros institutos (franquicia del modelo)

---

## 🌍 **IMPACTO SOCIAL Y AMBIENTAL**

### **Objetivos de Desarrollo Sostenible (ODS)**
El proyecto contribuye a:
- **ODS 4:** Educación de calidad (aprendizaje práctico)
- **ODS 8:** Trabajo decente (formación profesional)
- **ODS 9:** Industria, innovación e infraestructura
- **ODS 12:** Producción y consumo responsables (huerto ecológico, packaging sostenible)
- **ODS 17:** Alianzas (colaboración entre ciclos)

### **Iniciativas Verdes**
- **Huerto ecológico:** 0 pesticidas, 0 fertilizantes químicos
- **Filamentos biodegradables:** PLA (ácido poliláctico) compostable
- **Packaging:** Cajas recicladas + relleno papel periódico reutilizado
- **Cero emisiones locales:** Entregas en bici/patinete para Sevilla capital
- **Economía circular:** Programa de reciclaje de productos al final de vida útil

---

## 🎉 **EVENTOS Y ACTIVIDADES COMPLEMENTARIAS**

### **1. Jornadas de Puertas Abiertas (Trimestral)**
- Visitas guiadas al huerto y taller de producción
- Demostraciones en vivo de impresión 3D y serigrafía
- Talleres para niños ("Diseña tu llavero")
- Catas de productos del huerto

### **2. Hackathon "MMMarket Challenge" (Anual)**
- Invitar a otros institutos a participar
- Reto: Diseñar una nueva funcionalidad para la plataforma en 24h
- Premios: Productos gratis + visibilidad en la web

### **3. Colaboraciones Locales**
- **Universidad de Sevilla:** Charlas de profesores sobre e-commerce
- **Startups sevillanas:** Mentorías de emprendedores locales
- **Ayuntamiento:** Participar en ferias de sostenibilidad

### **4. Concursos Internos**
- "Producto del mes": Alumnos votan el mejor diseño
- "Mejor campaña de marketing": Premia creatividad
- "MVP del sprint": Reconocimiento al alumno más colaborativo

---

## 🚀 **PRÓXIMOS PASOS INMEDIATOS**

### **Semana 1-2: Kick-off**
1. **Reunión con dirección del centro:** Aprobación oficial y presupuesto
2. **Constitución del equipo motor:** 1 profesor por ciclo + coordinador
3. **Presentación a alumnos:** Explicar el proyecto y formar squads
4. **Registro de dominio:** `mmmarket.es` o similar

### **Semana 3-4: Planificación**
1. **Workshop de Design Thinking:**
   - Definir buyer personas
   - Customer journey map
   - Propuesta de valor única
2. **Inventario de maquinaria:** Verificar estado y capacidades
3. **Selección de productos piloto:** 5 productos fáciles de producir

### **Semana 5-8: Setup Técnico**
1. **DAW:** Configurar servidor, instalar BD, crear repositorio Git
2. **DAM:** Configurar entornos de desarrollo Android
3. **Marketing:** Crear manual de identidad visual
4. **Logística:** Organizar almacén y comprar primeras materias primas

---

## 📚 **RECURSOS Y DOCUMENTACIÓN**

### **Formación Recomendada**
- **SCRUM:** Curso gratuito en Scrum.org
- **E-commerce:** Cursos en Shopify Academy (conceptos aplicables)
- **Marketing Digital:** Google Activate
- **Logística:** Curso de Lean Logistics online

### **Herramientas Gratuitas**
- **Diseño:** Figma, Canva, GIMP
- **Gestión:** Trello, GitHub, Google Workspace
- **Analytics:** Google Analytics, Hotjar (heatmaps)
- **Email Marketing:** Mailchimp (plan gratuito)

### **Inspiración**
- **Casos de éxito:** AJE (Asociación de Jóvenes Empresarios) tiene proyectos similares
- **Comunidades:** Unirse a grupos de profesores innovadores en LinkedIn

---

## 🏅 **BENEFICIOS FINALES DEL PROYECTO**

### **Para los Alumnos:**
✅ Portfolio profesional real para entrevistas  
✅ Experiencia trabajando en equipo multidisciplinar  
✅ Comprensión del ciclo completo de un negocio  
✅ Certificado de participación con competencias detalladas  
✅ Posibilidad de emprendimiento post-graduación (continuar el negocio)

### **Para el Instituto:**
✅ Diferenciación y prestigio (proyecto pionero en Andalucía)  
✅ Autofinanciación parcial (beneficios reinvertidos)  
✅ Atracción de nuevos alumnos ("aquí aprenderás haciendo")  
✅ Colaboraciones con empresas e instituciones  
✅ Publicaciones y premios educativos

### **Para la Comunidad:**
✅ Productos locales y sostenibles accesibles  
✅ Apoyo a la economía circular  
✅ Inspiración para otros centros educativos  
✅ Generación de conciencia sobre consumo responsable

---

## 🎯 **CONCLUSIÓN: De la Idea a la Realidad**

Este proyecto de **"MMMarket IES"** no es solo una tienda online, es un **ecosistema de aprendizaje vivencial** donde cada alumno entiende su rol en la cadena de valor de un negocio real. Integra tecnología, sostenibilidad, emprendimiento y trabajo colaborativo en un solo proyecto tangible.

**La clave del éxito está en:**
1. **Coordinación férrea** entre ciclos (reuniones semanales obligatorias)
2. **Metodología ágil** (SCRUM adaptado con sprints cortos)
3. **Celebrar pequeños logros** (cada sprint exitoso se reconoce)
4. **Tolerar el fracaso** como parte del aprendizaje (pivots permitidos)
5. **Documentar todo** (para replicar el proyecto otros años)

---
