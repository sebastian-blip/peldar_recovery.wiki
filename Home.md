> Sistema de inspección visual automática para control de calidad de botellas usando 4 cámaras industriales SICK con detección de defectos basada en comparación de patrones.

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-green.svg)](https://fastapi.tiangolo.com/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-red.svg)](https://opencv.org/)

---

## 📋 Tabla de Contenidos

- [Descripción General](#-descripción-general)
- [Arquitectura del Sistema](#️-arquitectura-del-sistema)
- [Hardware y Configuración](#️-hardware-y-configuración)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Módulos Principales](#-módulos-principales)
- [API REST](#-api-rest)
- [Flujo de Inspección](#-flujo-de-inspección)
- [Configuración](#️-configuración)
- [Instalación y Ejecución](#-instalación-y-ejecución)
- [Dependencias](#-dependencias)

---

## 🎯 Descripción General

Sistema industrial de inspección visual que:

- ✅ **Captura sincronizada** de 4 cámaras SICK GigE Vision
- ✅ **Detección multi-botella** con background subtraction
- ✅ **Comparación de patrones** usando SSIM + análisis de histogramas
- ✅ **Rechazo automático** vía Modbus TCP (PLC)
- ✅ **API REST** con autenticación JWT
- ✅ **Procesamiento paralelo** con multiprocessing
- ✅ **Reportes PDF/TXT** automáticos
- ✅ **Dashboard web** en tiempo real

### Casos de Uso
- Control de calidad en líneas de producción
- Inspección de etiquetas y envases
- Detección de defectos superficiales
- Validación contra múltiples patrones de referencia

---

## 🏗️ Arquitectura del Sistema
┌─────────────────────────────────────────────────────────────┐ │ FRONTEND (Web UI) │ │ React/Vue (localhost:3000) │ └────────────────────┬────────────────────────────────────────┘ │ REST API / SSE ▼ ┌─────────────────────────────────────────────────────────────┐ │ FastAPI Backend (Port 8000) │ │ ┌──────────────────────────────────────────────────────┐ │ │ │ API Layer (Routes) │ │ │ │ Auth | Cameras | Inspections | Patterns | Diag │ │ │ └────────────────────┬─────────────────────────────────┘ │ │ ┌────────────────────▼─────────────────────────────────┐ │ │ │ Service Layer (Business Logic) │ │ │ │ • CameraService • InspectionService │ │ │ │ • DetectionService • PatternService │ │ │ │ • ModbusService • ReportService │ │ │ └────────────────────┬─────────────────────────────────┘ │ │ ┌────────────────────▼─────────────────────────────────┐ │ │ │ Repository Layer (Data Access) │ │ │ │ InspectionRepository | EventRepository │ │ │ └──────────────────────────────────────────────────────┘ │ └───────┬─────────┬─────────┬─────────┬─────────┬───────────┘ │ │ │ │ │ ▼ ▼ ▼ ▼ ▼ ┌────────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ │ SICK │ │SQLite│ │Redis │ │ PLC │ │Files │ │Cameras │ │ DB │ │Queue │ │Modbus│ │System│ │(4x GigE)│ │ │ │ │ │ 502 │ │ │ └────────┘ └──────┘ └──────┘ └──────┘ └──────┘

### Patrones de Diseño Utilizados
- **Facade Pattern**: InspectionService orquesta componentes especializados
- **Repository Pattern**: Capa de abstracción para acceso a datos
- **Strategy Pattern**: Diferentes estrategias de comparación (SSIM, Gradient, Hybrid)
- **Singleton**: Settings, CameraManager
- **Producer-Consumer**: Captura y procesamiento desacoplados

---

## ⚙️ Hardware y Configuración

### 🎥 Cámaras SICK

| Parámetro | Valor |
|-----------|-------|
| **Modelo** | SICK (GigE Vision / GenICam) |
| **Cantidad** | 4 cámaras |
| **IPs** | 192.168.0.10, 192.168.0.11, 192.168.0.12, 192.168.0.13 |
| **Resolución** | 2048 x 1536 px |
| **Sensor** | 7.066mm x 5.3mm |
| **Lente** | 8mm focal length |
| **Driver** | sick_gevgenTL.cti (Harvesters) |
| **Protocolo** | GigE Vision |
| **Trigger** | Hardware o Software |

### 🔌 PLC (Modbus TCP)

| Parámetro | Valor |
|-----------|-------|
| **IP** | 192.168.0.110 |
| **Puerto** | 502 |
| **Coil de rechazo** | 17 |
| **Duración de pulso** | 500ms |

### 💾 Base de Datos

| Parámetro | Valor |
|-----------|-------|
| **Tipo** | SQLite |
| **Archivo** | inspection.db |
| **ORM** | SQLAlchemy |

### 🔄 Cola de Procesamiento

| Parámetro | Valor |
|-----------|-------|
| **Sistema** | Redis |
| **URL** | redis://localhost:6379 |
| **Uso** | Procesamiento asíncrono |

---

## 📁 Estructura del Proyecto
peldar_inspection/ ├── main.py # Entry point (FastAPI app) ├── inspection.db # SQLite database ├── .env # Environment variables │ ├── app/ │ ├── api/ # API Layer │ │ ├── router.py # Main router │ │ └── routes/ │ │ ├── auth.py # Authentication endpoints │ │ ├── cameras.py # Camera control │ │ ├── inspections.py # Inspection CRUD │ │ ├── patterns.py # Pattern management │ │ ├── diagnostics.py # System health │ │ ├── dashboard.py # Statistics │ │ ├── dataset.py # Dataset management │ │ ├── events.py # Event logs │ │ ├── reports.py # Report generation │ │ └── system.py # System configuration │ │ │ ├── services/ # Business Logic Layer │ │ ├── camera_service.py # Camera orchestration │ │ ├── inspection_service.py # Main inspection logic │ │ ├── detection_service.py # Multi-bottle detection │ │ ├── pattern_service.py # Pattern management │ │ ├── modbus_service.py # PLC communication │ │ ├── report_service.py # Report generation │ │ ├── auth_service.py # Authentication │ │ ├── calibration_service.py # Camera calibration │ │ ├── dataset_service.py # Dataset operations │ │ ├── dashboard_service.py # Dashboard data │ │ ├── image_stitching_service.py # Image stitching │ │ ├── unwrap_service.py # Cylindrical unwarp │ │ ├── camera/ # Camera submodules │ │ │ ├── manager.py # Camera state management │ │ │ ├── processing.py # Image processing │ │ │ └── capture.py # Capture operations │ │ └── inspection/ # Inspection submodules │ │ ├── preprocessor.py # Image normalization │ │ ├── aligner.py # ORB alignment │ │ ├── comparator.py # Pattern comparison │ │ ├── reporter.py # Report generation │ │ ├── fast_rotation_comparator.py │ │ ├── simple_comparator.py │ │ ├── multi_pattern_comparator.py │ │ └── workers.py # Async workers │ │ │ ├── drivers/ # Hardware Drivers │ │ ├── sick_camera_driver.py # SICK camera manager (multiprocessing) │ │ └── sick_camera_process.py # Worker subprocess │ │ │ ├── detection/ # Detection Strategies │ │ ├── base.py # Base classes │ │ ├── strategies/ │ │ │ └── multi_bottle.py # Multi-bottle detection │ │ └── filters/ │ │ ├── area_filter.py # Area-based filtering │ │ └── aspect_ratio_filter.py │ │ │ ├── models/ # Pydantic Models │ │ ├── auth.py # Authentication models │ │ ├── camera.py # Camera models │ │ ├── inspection.py # Inspection models │ │ ├── pattern.py # Pattern models │ │ ├── diagnostics.py # Diagnostics models │ │ ├── events.py # Event models │ │ └── background.py # Background models │ │ │ ├── repositories/ # Data Access Layer │ │ ├── base.py # Base repository │ │ ├── inspection_repository.py # Inspection CRUD │ │ └── event_repository.py # Event logging │ │ │ ├── core/ # Core Infrastructure │ │ ├── database.py # SQLAlchemy setup │ │ ├── dependencies.py # FastAPI dependencies │ │ ├── exceptions.py # Custom exceptions │ │ ├── logging_config.py # Logging configuration │ │ ├── auth_deps.py # Auth dependencies │ │ └── sick_camera.py # Camera exports │ │ │ ├── config/ # Configuration │ │ ├── settings.py # Main settings │ │ ├── inspection_config.py # Inspection parameters │ │ └── advanced_settings.py # Advanced/experimental │ │ │ └── utils/ # Utilities │ ├── image_processing.py # CV2 helpers │ └── image_encoding.py # Base64/JPEG encoding │ ├── uploads/ # Captured images │ ├── debug/ # Debug images │ └── reports/ # Generated reports ├── logs/ # Application logs ├── config/ # Runtime configuration └── data/ # Persistent data
