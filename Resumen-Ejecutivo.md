
**Versión Python:** 3.11  
**Framework:** FastAPI + Uvicorn  
**Archivos decompilados:** 1894 archivos .py

---

## Índice

1. [Resumen Ejecutivo](#resumen-ejecutivo)
2. [Arquitectura del Sistema](#arquitectura-del-sistema)
3. [Hardware y Configuración](#hardware-y-configuración)
4. [Módulos Principales](#módulos-principales)
5. [API Endpoints](#api-endpoints)
6. [Flujo de Inspección](#flujo-de-inspección)
7. [Drivers de Cámara](#drivers-de-cámara)
8. [Servicios Clave](#servicios-clave)
9. [Modelos de Datos](#modelos-de-datos)
10. [Dependencias](#dependencias)

---

## Resumen Ejecutivo

Sistema de inspección visual automática para control de calidad de **botellas** usando **4 cámaras industriales SICK** con detección de defectos basada en comparación de patrones usando **SSIM (Structural Similarity Index)** y **análisis de histogramas**.

### Características principales:
- ✅ Inspección multi-cámara sincronizada (4 cámaras SICK)
- ✅ Detección de múltiples botellas en tiempo real
- ✅ Comparación con patrones de referencia (multi-patrón)
- ✅ Integración con PLC vía Modbus (rechazo automático)
- ✅ API REST con autenticación JWT
- ✅ Generación de reportes PDF/TXT
- ✅ Dashboard web (CORS para frontend React/Vue)
- ✅ Base de datos SQLite para historial
- ✅ Procesamiento asíncrono con Redis

---

## Arquitectura del Sistema

```text
┌���────────────────────────────────────────────────────────────┐
│ FRONTEND (Web UI)                                           │                                  │
└────────────────────┬────────────────────────────────────────┘
                     │ HTTP/REST
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ FastAPI Backend (Port 8000)                                 │
│ ┌──────────┬──────────┬──────────┬──────────┬──────────┐   │
│ │   Auth   │  Camera  │ Inspect  │ Pattern  │   Diag   │   │
│ │  Routes  │  Routes  │  Routes  │  Routes  │  Routes  │   │
│ └────┬─────┴────┬─────┴────┬─────┴────┬─────┴────┬────┘   │
│      │          │          │          │          │          │
│      │          │          │          │          │          │
│ ┌────▼──────────▼──────────▼──────────▼──────────▼─────┐   │
│ │                  Service Layer                       │   │
│ │  - CameraService - InspectionService                 │   │
│ │  - DetectionService - PatternService                 │   │
│ │  - ModbusService - ReportService                     │   │
│ └────┬──────────┬──────────┬──────────┬─────────────────┘   │
│      │          │          │          │                     │
│      └───────┼──────────┼──────────┼──────────┼────────────┘
│              │          │          │          │
│              ▼          ▼          ▼          ▼
│         ┌───────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│         │   SICK     │ │  SQLite  │ │  Redis   │ │   PLC    │
│         │  Cameras   │ │ Database │ │  Queue   │ │ Modbus   │
│         │ (4x GigE)  │ │          │ │          │ │   502    │
│         └───────────┘ └──────────┘ └──────────┘ └──────────┘
└─────────────────────────────────────────────────────────────┘
```

---

## Hardware y Configuración

### 🎥 Cámaras SICK

| Parámetro      | Valor                              |
|----------------|------------------------------------|
| Modelo         | SICK (GigE Vision / GenICam)       |
| Cantidad       | 4 cámaras                          |
| IPs            | 192.168.0.10, 192.168.0.11, 192.168.0.12, 192.168.0.13 |
| Resolución     | 2048 x 1536 px                     |
| Sensor         | 7.066mm x 5.3mm                    |
| Lente          | 8mm focal length                   |
| Driver         | `sick_gevgenTL.cti` (Harvesters)   |
| Protocolo      | GigE Vision                        |
| Trigger        | Hardware o Software                |

### 🔌 PLC (Modbus TCP)

| Parámetro       | Valor       |
|-----------------|-------------|
| IP              | 192.168.0.110 |
| Puerto          | 502         |
| Coil de rechazo | 17          |
| Duración de pulso | 500ms     |

### Base de Datos

| Parámetro | Valor      |
|-----------|------------|
| Tipo      | SQLite     |
| Archivo   | `inspection.db` |
| ORM       | SQLAlchemy |

###  Redis

| Parámetro | Valor                  |
|-----------|------------------------|
| URL       | redis://localhost:6379 |
| Uso       | Procesamiento asíncrono |

---

##  Módulos Principales

### 1. app/config/

Configuración global del sistema.

- Archivos:
  - `settings.py` - Configuración principal (SECRET_KEY, IPs, puertos)
  - `inspection_config.py` - Parámetros de inspección (umbrales, pesos)
  - `advanced_settings.py` - Configuración experimental (ROI avanzado)

- Variables clave:
```python
SECRET_KEY = "09d25e094faa6ca2556c818166b7a9563b93f7099f6f0f4caa6cf63b88e8d3e7"
ACCESS_TOKEN_EXPIRE_MINUTES = 11520  # 8 días
PASS_THRESHOLD = "93%"  # Umbral de aceptación
MAX_CAMERAS = 4
FRAME_WIDTH = 800
FRAME_HEIGHT = 1536
```

### 2. app/drivers/

Control de hardware de cámaras SICK.

- Arquitectura:
```text
SICKCameraManager (main.py)
    ├── Multiprocessing (1 proceso por cámara)
    ├── Shared Memory (transferencia sin copia)
    ├── Queue-based commands (TRIGGER, FLUSH, CONFIG)
    └── sick_camera_worker (subprocess)
            └── Harvesters (GenICam/GigE Vision)
```

- Archivos:
  - `sick_camera_driver.py` - Manager principal (multiprocessing)
  - `sick_camera_process.py` - Worker subprocess por cámara
  - `../core/sick_camera.py` - Exports

- Comandos soportados:
  - TRIGGER - Disparo manual de captura
  - FLUSH - Limpiar buffers
  - CONFIG - Cambiar trigger source (hardware/software)

- Características:
  - ✅ Buffer circular de 30 frames por cámara
  - ✅ Sincronización multi-cámara por timestamp
  - ✅ Trigger por hardware o software
  - ✅ Shared memory para alta velocidad

### 3. app/services/

Lógica de negocio.

#### camera_service.py
Orquestador de cámaras.

- Responsabilidades:
  - Gestión de estado de cámaras (start/stop)
  - Captura de imágenes (single/stream)
  - Calibración de background
  - Unwarp cilíndrico (corrección de distorsión)
  - Stitching de múltiples cámaras
  - Detección automática de ROI

- Componentes:
  - CameraManager - Estado y control
  - ImageProcessor - Procesamiento de imágenes
  - CaptureService - Captura sincronizada

#### inspection_service.py
Motor principal de inspección (Facade Pattern).

- Flujo de inspección:
  1. Validación (servicios listos)
  2. Carga de patrones (single/multi-pattern)
  3. Captura de imagen
  4. Preprocesamiento (resize, unwarp, normalización)
  5. Comparación con patrón
     - HybridComparator (SSIM + histograma)
     - FastRotationComparator (tolerancia rotación)
     - MultiPatternComparator (múltiples referencias)
  6. Detección de defectos
  7. Generación de visualización
  8. Persistencia (DB + imágenes)
  9. Rechazo PLC (si FAIL)

- Componentes delegados:
  - ImagePreprocessor - Normalización, iluminación
  - ImageAligner - Alineación ORB
  - PatternComparator - Comparación SSIM
  - ReportGenerator - PDF/TXT reports
  - HybridComparator - Histograma + estructura
  - FastRotationComparator - Rotación 0°/90°/180°/270°
  - MultiPatternComparator - Multi-patrón

- Parámetros de comparación:
```python
pass_threshold = "93%"         # Umbral de aceptación
veto_critical_area = "400 px²"
veto_max_defects = 5
min_defect_area = "35 px²"
defect_threshold = 45
histogram_weight = 0.1
structure_weight = 0.9
```

- Modos de comparación:
  - Gradient - Comparación de gradientes (rápido)
  - Template - Template matching
  - Structure - SSIM estructural
  - Hybrid - Histograma + SSIM (actual)

#### detection_service.py
Detección de múltiples botellas.

- Estrategia:
  - Background subtraction
  - Detección de contornos
  - Filtrado por área (min/max)
  - Filtrado por aspect ratio
  - Ordenamiento por posición

- Uso:
```python
result = await detection_service.detect_bottles_with_background_subtraction(
    camera_id=0,
    background_image=bg_img,
    config=DetectionConfig(
        threshold_value=25,
        min_area=1000,
        max_area=500000,
        expected_bottle_count=4
    )
)
```

#### modbus_service.py
Comunicación con PLC.

- Funcionalidad:
  - Enviar pulso de rechazo (coil 17)
  - Duración: 500ms
  - Protocolo: Modbus TCP

### 4. app/detection/

Estrategias de detección.

- Estructura:
```text
detection/
├── base.py                     # DetectionConfig, interfaces
├── strategies/
│   └── multi_bottle.py        # MultiBottleDetectionStrategy
└── filters/
    ├── area_filter.py         # Filtro por área
    └── aspect_ratio_filter.py # Filtro por proporción
```

- Configuración de detección:
```python
class DetectionConfig:
    threshold_value: int = 25
    min_area: int = 1000
    max_area: int = 500000
    expected_bottle_count: int = 4
    morph_kernel_size: int = 5
    canny_low: int = 30
    canny_high: int = 120
```

### 5. app/api/routes/

Endpoints de la API REST.

- Rutas disponibles:

| Archivo       | Prefijo            | Descripción            |
|---------------|--------------------|------------------------|
| auth.py       | /api/v1/auth       | Login, JWT tokens      |
| cameras.py    | /api/v1/cameras    | Control de cámaras     |
| inspections.py| /api/v1/inspections| CRUD inspecciones      |
| patterns.py   | /api/v1/patterns   | Gestión de patrones    |
| diagnostics.py| /api/diagnostics   | Estado del sistema     |
| dashboard.py  | /api/v1/dashboard  | Estadísticas           |
| dataset.py    | /api/v1/dataset    | Datasets               |
| events.py     | /api/v1/events     | Eventos del sistema    |
| reports.py    | /api/v1/reports    | Generación de reportes |
| system.py     | /api/v1/system     | Config sistema         |

### 6. app/models/

Modelos Pydantic.

- Archivos:
  - auth.py - Token, Usuario
  - camera.py - CameraStatus, StreamFrame, ROI
  - inspection.py - InspectionRequest, InspectionResponse, InspectionResult
  - pattern.py - PatternCreate, PatternResponse
  - diagnostics.py - SystemDiagnostics
  - events.py - EventLog
  - background.py - Background image

### 7. app/repositories/

Capa de acceso a datos (Repository Pattern).

- Archivos:
  - base.py - BaseRepository
  - inspection_repository.py - CRUD inspecciones
  - event_repository.py - Logs de eventos

### 8. app/utils/

Utilidades de procesamiento.

- Archivos:
  - image_processing.py - Funciones de CV2
  - image_encoding.py - Base64, JPEG encoding

---

## Flujo Completo de Inspección

```mermaid
graph TD
    A[Usuario solicita inspección] --> B[API: POST /api/v1/inspections]
    B --> C[InspectionService.create_inspection]
    C --> D{Modo Multi-Patrón?}
    D -->|Sí| E[Cargar todos los patrones activos]
    D -->|No| F[Cargar patrón por defecto]
    E --> G[CameraService.capture_combined_pattern]
    F --> G
    G --> H[SICKCameraManager.capture_synced]
    H --> I[Trigger 4 cámaras simultáneamente]
    I --> J[Esperar frames sincronizados por timestamp]
    J --> K[ImageProcessor: Unwarp + Stitch]
    K --> L[DetectionService: Detectar botellas]
    L --> M{Botellas detectadas?}
    M -->|No| N[FAIL - No bottles]
    M -->|Sí| O[Para cada botella]
    O --> P[Crop ROI de botella]
    P --> Q[ImagePreprocessor: Resize + Normalizar]
    Q --> R[ImageAligner: Alinear con patrón]
    R --> S[PatternComparator: SSIM + Histograma]
    S --> T{Score >= 93%?}
    T -->|Sí| U[PASS]
    T -->|No| V[FAIL - Defecto detectado]
    U --> W[Guardar resultado en DB]
    V --> X[ModbusService: Pulso rechazo PLC]
    X --> W
    W --> Y[ReportGenerator: PDF opcional]
    Y --> Z[Retornar InspectionResponse]
```

---

## API Endpoints (Principales)

### Autenticación
```http
POST   /api/v1/auth/login
POST   /api/v1/auth/register
```

### Cámaras
```http
GET    /api/v1/cameras                  # Listar cámaras
GET    /api/v1/cameras/{id}             # Estado de cámara
POST   /api/v1/cameras/{id}/start       # Iniciar cámara
POST   /api/v1/cameras/{id}/stop        # Detener cámara
POST   /api/v1/cameras/{id}/capture     # Capturar imagen
GET    /api/v1/cameras/{id}/stream      # Stream SSE
POST   /api/v1/cameras/calibrate        # Calibrar background
POST   /api/v1/cameras/trigger-source   # Cambiar trigger
```

### Inspecciones
```http
POST   /api/v1/inspections                   # Nueva inspección
GET    /api/v1/inspections/{id}              # Detalle inspección
GET    /api/v1/inspections                   # Historial
POST   /api/v1/inspections/continuous/start  # Modo continuo
POST   /api/v1/inspections/continuous/stop   # Detener continuo
POST   /api/v1/inspections/config            # Actualizar config
```

### Patrones
```http
GET    /api/v1/patterns                 # Listar patrones
POST   /api/v1/patterns                 # Crear patrón
GET    /api/v1/patterns/{id}            # Detalle patrón
PUT    /api/v1/patterns/{id}            # Actualizar patrón
DELETE /api/v1/patterns/{id}            # Eliminar patrón
POST   /api/v1/patterns/{id}/activate   # Activar patrón
```

### Diagnósticos
```http
GET    /api/diagnostics/health          # Health check
GET    /api/diagnostics/metrics         # Métricas sistema
```

---

## Dependencias Principales
```text
FastAPI >= 0.100.0
Uvicorn
Pydantic >= 2.0
SQLAlchemy
OpenCV (cv2)
NumPy
Pillow (PIL)
Harvesters (GenICam)
pymodbus
Redis
Cryptography
ORJson (fast JSON)
Click
```

---

## Autenticación

- Método: JWT (JSON Web Tokens)
- Algoritmo: HS256
- Secret Key: 09d25e094faa6ca2556c818166b7a9563b93f7099f6f0f4caa6cf63b88e8d3e7
- Expiración: 11520 minutos (8 días)

- Header requerido:
```http
Authorization: Bearer <token>
```

---

## Base de Datos (SQLite)

Tablas principales:
- `inspections` - Historial de inspecciones
- `patterns` - Patrones de referencia
- `events` - Log de eventos del sistema

---

## Ejecución
```bash
python main.py
# o
uvicorn main:app --host 0.0.0.0 --port 8000
```

Accesos:
- API Docs: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc
- API: http://localhost:8000/api/v1

---

## Estructura de Archivos
```text
uploads/           # Imágenes capturadas
reports/           # Reportes PDF/TXT
config/            # Configuración
data/              # Datos persistentes
logs/              # Logs de aplicación
inspection.db      # Base de datos SQLite
```

---

## Algoritmos de Comparación

1. SSIM (Structural Similarity Index)  
   Compara similitud estructural entre patrón e inspección.

2. Histogram Comparison  
   Compara distribución de intensidades (Chi-Square).

3. ORB Feature Matching  
   Alineación robusta de imágenes (rotación, traslación).

4. Background Subtraction  
   Detección de objetos por diferencia con fondo calibrado.

---

## Optimizaciones

- Multiprocessing: 1 proceso aislado por cámara
- Shared Memory: Transferencia de frames sin copia
- ThreadPoolExecutor: Workers para I/O y visualización
- Async/Await: FastAPI con asyncio
- OpenCV Optimized: `cv2.setUseOptimized(True)`
- Redis Queue: Procesamiento asíncrono
- Producer-Consumer: Captura desacoplada de procesamiento


# Frontend compilado (Vue 3 + Vite) extraído del ejecutable.

## Vistas

- Login
- Dashboard
- Cámaras (control de 4 cámaras SICK)
- Inspecciones
- Patrones
- Reportes
- Configuración


---

## Notas de Decompilación

- Total archivos decompilados: 1894
- Archivos parciales: ~60% (opcodes Python 3.11 no soportados)
- Archivos fallidos: <5%

Funciones incompletas identificadas:
- `main.py`: `lifespan`, `log_requests`, `health_check`
- Varios generadores async (`RETURN_GENERATOR` opcode)