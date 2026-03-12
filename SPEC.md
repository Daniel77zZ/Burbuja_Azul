# SPEC.md — AguaRuta App
> Documento vivo del proyecto. Actualizar después de cada decisión arquitectónica importante.
> Versión: 0.1 — Fecha: 2025-01

---

## 1. Descripción del Proyecto

**AguaRuta** es una aplicación móvil para gestionar la distribución de bidones de agua.
Permite a repartidores ver su ruta diaria, gestionar entregas, cobros, stock de bidones
y la comunicación previa con clientes.

**Problema que resuelve:** Eliminar el registro manual en hojas de papel, automatizar
la comunicación previa a la ruta, y dar visibilidad en tiempo real del trabajo diario.

---

## 2. Usuarios del Sistema

| Rol | Descripción | Acceso |
|-----|-------------|--------|
| `repartidor` | Usuario principal. Ve su ruta, registra entregas y pagos | App móvil |
| `admin` | Gestiona clientes, zonas, asignaciones y reportes | App móvil + futuro panel web |

**Cantidad inicial:** menos de 5 usuarios (2 repartidores + administrador/es)

---

## 3. Stack Tecnológico

| Capa | Tecnología | Justificación |
|------|-----------|---------------|
| Frontend | Flutter (Dart) | Cross-platform Android/iOS |
| Backend/DB | Supabase (PostgreSQL) | Auth, RLS, Realtime, Storage |
| Estado | Riverpod 2.x | Declarativo, testeable, escalable |
| Navegación | GoRouter | Deep links, rutas protegidas |
| Mapas | flutter_map + OpenStreetMap | Sin costo por uso |
| HTTP extra | Dio | Interceptores, retry, logs |
| WhatsApp | URL Launcher (fase 1) → API Business (fase 2) | Progresivo |
| Local storage | Hive / Isar | Cache offline |

---

## 4. Plataformas Objetivo

- **Android** (prioridad 1)
- **iOS** (prioridad 2)
- **Web/Admin panel** (fase futura)

---

## 5. Arquitectura — Clean Architecture Modular

```
lib/
├── core/                          # Compartido entre módulos
│   ├── config/                    # Variables de entorno, constantes
│   ├── errors/                    # Tipos de error, failures
│   ├── network/                   # Dio client, interceptors
│   ├── router/                    # GoRouter config, guards
│   ├── theme/                     # Colores, tipografías, estilos
│   └── utils/                     # Helpers, extensiones, formatters
│
├── features/                      # Módulos de negocio
│   ├── auth/                      # Login, sesión, roles
│   │   ├── data/
│   │   │   ├── datasources/       # Supabase auth calls
│   │   │   └── repositories/      # Implementación concreta
│   │   ├── domain/
│   │   │   ├── entities/          # User, Session
│   │   │   ├── repositories/      # Contratos (interfaces)
│   │   │   └── usecases/          # Login, Logout, GetCurrentUser
│   │   └── presentation/
│   │       ├── providers/         # Riverpod notifiers
│   │       ├── screens/           # LoginScreen
│   │       └── widgets/           # Formularios, botones auth
│   │
│   ├── clientes/                  # Gestión de clientes
│   │   └── [misma estructura data/domain/presentation]
│   │
│   ├── ruta/                      # Ruta del día, mapa, orden
│   │   └── [misma estructura]
│   │
│   ├── entregas/                  # Registro de entregas y bidones
│   │   └── [misma estructura]
│   │
│   ├── pagos/                     # Cobros, deudas, historial
│   │   └── [misma estructura]
│   │
│   └── notificaciones/            # Avisos previos WhatsApp
│       └── [misma estructura]
│
└── main.dart
```

---

## 6. Base de Datos — Supabase (PostgreSQL)

### Tablas Principales

#### `usuarios`
```sql
id          uuid PRIMARY KEY DEFAULT gen_random_uuid()
email       text UNIQUE NOT NULL
nombre      text NOT NULL
rol         text CHECK (rol IN ('admin', 'repartidor'))
activo      boolean DEFAULT true
created_at  timestamptz DEFAULT now()
```

#### `zonas`
```sql
id          uuid PRIMARY KEY DEFAULT gen_random_uuid()
nombre      text NOT NULL             -- Ej: "Zona Norte"
descripcion text
activo      boolean DEFAULT true
```

#### `dias_reparto`
```sql
id          uuid PRIMARY KEY DEFAULT gen_random_uuid()
nombre      text NOT NULL             -- Ej: "Lunes", "Martes"
orden       int                       -- Para ordenar en UI
```

#### `clientes`
```sql
id              uuid PRIMARY KEY DEFAULT gen_random_uuid()
nombre          text NOT NULL
telefono        text                  -- Para WhatsApp
direccion       text NOT NULL
latitud         decimal(10,8)         -- Coordenada GPS
longitud        decimal(11,8)
zona_id         uuid REFERENCES zonas(id)
repartidor_id   uuid REFERENCES usuarios(id)
activo          boolean DEFAULT true
notas           text
created_at      timestamptz DEFAULT now()
```

#### `cliente_dias`  ← Qué días corresponde a cada cliente
```sql
id          uuid PRIMARY KEY DEFAULT gen_random_uuid()
cliente_id  uuid REFERENCES clientes(id)
dia_id      uuid REFERENCES dias_reparto(id)
```

#### `bidones_cliente`  ← Estado actual de bidones por cliente
```sql
id                  uuid PRIMARY KEY DEFAULT gen_random_uuid()
cliente_id          uuid REFERENCES clientes(id)
tipo_bidon          text              -- Ej: "20L", "12L"
cantidad_en_uso     int DEFAULT 0    -- Bidones que tiene el cliente
cantidad_a_recoger  int DEFAULT 0    -- Pendientes de devolución
updated_at          timestamptz DEFAULT now()
```

#### `entregas`  ← Registro de cada visita
```sql
id                  uuid PRIMARY KEY DEFAULT gen_random_uuid()
cliente_id          uuid REFERENCES clientes(id)
repartidor_id       uuid REFERENCES usuarios(id)
fecha               date NOT NULL
bidones_entregados  int DEFAULT 0
bidones_recogidos   int DEFAULT 0
monto_cobrado       decimal(10,2) DEFAULT 0
estado              text CHECK (estado IN ('pendiente','completada','no_quiso','ausente'))
notas               text
created_at          timestamptz DEFAULT now()
```

#### `pagos`  ← Historial financiero
```sql
id              uuid PRIMARY KEY DEFAULT gen_random_uuid()
cliente_id      uuid REFERENCES clientes(id)
entrega_id      uuid REFERENCES entregas(id)
monto           decimal(10,2) NOT NULL
tipo            text CHECK (tipo IN ('cobro','deuda','ajuste'))
descripcion     text
fecha           date NOT NULL
created_at      timestamptz DEFAULT now()
```

#### `avisos_previos`  ← Gestión del mensaje pre-ruta
```sql
id              uuid PRIMARY KEY DEFAULT gen_random_uuid()
cliente_id      uuid REFERENCES clientes(id)
repartidor_id   uuid REFERENCES usuarios(id)
fecha_reparto   date NOT NULL
estado_respuesta text CHECK (estado_respuesta IN ('pendiente','confirmado','cancelado','sin_respuesta'))
mensaje_enviado boolean DEFAULT false
fecha_envio     timestamptz
notas           text
```

### Seguridad (RLS — Row Level Security)

```sql
-- REGLA BASE: repartidor solo ve sus propios clientes
-- REGLA ADMIN: ve todo

-- Ejemplo para clientes:
CREATE POLICY "repartidor_ve_sus_clientes" ON clientes
  FOR SELECT USING (
    repartidor_id = auth.uid()
    OR EXISTS (
      SELECT 1 FROM usuarios WHERE id = auth.uid() AND rol = 'admin'
    )
  );
```

---

## 7. Módulos y Funcionalidades

### M1 — Autenticación
- Login con email/password (Supabase Auth)
- Sesión persistente
- Guards de ruta por rol

### M2 — Ruta del Día
- Lista de clientes del día actual filtrada por repartidor y día de la semana
- Ver solo clientes que confirmaron (o no cancelaron)
- Orden sugerido por zona / proximidad

### M3 — Mapa de Ruta
- Visualización en mapa de los clientes del día
- Marcadores con estado (pendiente / visitado / cancelado)
- Opción: lista O mapa (el repartidor elige)
- Navegación tipo Uber (ruta trazada entre puntos)

### M4 — Gestión de Entregas
- Al llegar a un cliente: registrar bidones entregados y recogidos
- Ver historial de bidones del cliente (los que tiene, los que debe devolver)
- Notas rápidas

### M5 — Gestión de Pagos
- Ver saldo del cliente (deuda o a favor)
- Registrar cobro al momento de la entrega
- Historial de pagos por cliente

### M6 — Avisos Previos (WhatsApp)
**Fase 1 (MVP):**
- La app genera el mensaje y abre WhatsApp con `url_launcher`
- El repartidor marca manualmente si el cliente confirmó, canceló o no respondió
- La ruta del día refleja ese estado

**Fase 2 (futura):**
- Integración con WhatsApp Business API
- Envío automático y captura de respuesta

### M7 — Gestión de Clientes (Admin)
- CRUD completo de clientes
- Asignar zona, días, repartidor
- Ver historial de un cliente

---

## 8. Flujo Principal del Repartidor

```
[Login] 
  → [Pantalla Principal: Clientes de Hoy]
      → [Ver como Lista] o [Ver en Mapa]
          → [Seleccionar Cliente]
              → [Detalle Cliente: bidones, deuda, historial]
                  → [Registrar Entrega]
                      → [Registrar Pago]
                          → [Marcar como Completado]
  → [Pantalla Avisos: ver quiénes confirmaron mañana]
```

---

## 9. Convenciones de Código

- **Idioma del código:** inglés (variables, funciones, clases)
- **Idioma de comentarios:** español
- **Nomenclatura:**
  - Clases: `PascalCase`
  - Variables/funciones: `camelCase`
  - Archivos: `snake_case.dart`
  - Constantes: `kNombreConstante`
- **Providers:** sufijo `Provider` o `Notifier` según tipo
- **Repositories:** sufijo `Repository` en interfaz, `RepositoryImpl` en implementación
- **Use Cases:** verbo + sustantivo → `GetClientesDelDia`, `RegisterEntrega`

---

## 10. Decisiones Arquitectónicas Registradas

| Fecha | Decisión | Motivo |
|-------|----------|--------|
| 2025-01 | Riverpod sobre Bloc | Menos boilerplate, más adecuado para equipo pequeño |
| 2025-01 | flutter_map sobre Google Maps | Sin costo por requests, OSM es suficiente |
| 2025-01 | WhatsApp manual en MVP | Evitar complejidad de API Business al inicio |
| 2025-01 | RLS en Supabase desde el inicio | Seguridad no se agrega después |

---

## 11. Pendientes / Decisiones Abiertas

- [ ] Confirmar estructura de zonas con el cliente
- [ ] Definir tipos de bidones disponibles
- [ ] Decidir si hay modo offline (cache local de ruta del día)
- [ ] Confirmar plataforma iOS (requiere Mac para build)
- [ ] Revisar y ajustar esquema DB existente en Supabase

---

## 12. Cómo Usar Este Documento con Agentes IA

Al inicio de cada sesión con Cursor u otro agente, pegá esto:

```
Lee el archivo SPEC.md antes de escribir cualquier código.
Seguí la arquitectura definida en la sección 5.
Usá las convenciones de la sección 9.
No cambies decisiones de la sección 10 sin consultarme.
```
