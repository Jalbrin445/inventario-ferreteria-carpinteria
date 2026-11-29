# Sistema de Gestión de Inventario - Ferretería y Carpintería

Aplicación de escritorio nativa multiplataforma (**Windows, MacOS y Linux**) diseñada para gestionar el inventario híbrido de una ferretería y taller de fabricación de muebles y cocinas en tableros **RH** (resistentes a la humedad) y madera.

El proyecto está desarrollado siguiendo las fases formales del **Ciclo de Vida del Desarrollo de Software (SDLC)**, integrando ingeniería de requisitos, modelado UML, diseño relacional normalizado en **PostgreSQL** alojado en **HVQ Cloud**, desarrollo bajo arquitectura en capas y pruebas automatizadas.

---

## Arquitectura y Stack Tecnológico

- **Lenguaje Core:** Python 3.11+
- **Interfaz Gráfica Nativa (UI):** PySide6 (Qt6) - empaquetable como ejecutable nativo multiplataforma.
- **Base de Datos:** PostgreSQL 16+ desplegado en **HVQ Cloud** con conexión cifrada (`SSL/TLS`).
- **ORM y Driver de Datos:** SQLAlchemy 2.0 + Psycopg 3 (con gestión de _connection pooling_).
- **Generación de Reportes:** Pandas / OpenPyXL (Excel `.xlsx`) y ReportLab / WeasyPrint (PDF).
- **Aseguramiento de Calidad (QA):** Pytest (pruebas unitarias y de integración).

---

## Estructura del Repositorio

```text
inventario-ferreteria-carpinteria/
├── docs/                                # Artefactos de Ingeniería de Software
│   ├── 01_elicitacion/                  # Entrevistas, observación y hallazgos de negocio
│   ├── 02_requisitos/                   # Documento de Visión y SRS (estándar IEEE 830)
│   ├── 03_diseno_uml_bd/                # Diagramas UML, MER y scripts DDL PostgreSQL
│   └── 04_pruebas_y_manuales/           # Plan de pruebas, manual técnico y de usuario
├── src/                                 # Código fuente (Arquitectura en capas)
│   ├── config/                          # Configuración de entorno y pool SSL a HVQ Cloud
│   ├── models/                          # Entidades y mapeo ORM (SQLAlchemy)
│   ├── repositories/                    # Capa de acceso a datos y transacciones ACID
│   ├── services/                        # Lógica de negocio (Kardex, alertas, reportes)
│   └── ui/                              # Vistas, componentes y recursos gráficos PySide6
├── tests/                               # Suite de pruebas automatizadas (Pytest)
│   ├── unit/                            # Pruebas de reglas de negocio y validaciones
│   └── integration/                     # Pruebas de persistencia y consultas PostgreSQL
├── scripts/                             # Scripts de utilidad (seeders, test de conexión)
├── .env.example                         # Plantilla de variables de entorno
├── .gitignore
├── requirements.txt
└── README.md
```

## Fase de Desarrollo (Hoja de Ruta)

* [x] **Fase 0:** Definición de arquitectura, estructura del repositorio y entorno en HVQ Cloud.
* [] **Fase 1 - Análisis de Requisitos:** Elicitación en campo, Documento de Visión y Especificación de Requisitos (SRS).
* [] **Fase 2 - Planeación y Diseño:** Diagramas UML (Casos de Uso, Clases y Secuencia), Modelo Entidad-Relación (3FN) y prototipos de interfaz.
* [] **Fase 3 - Implementación:** Construcción de esquemas en PostgreSQL, capa de servicios en Python e interfaz nativa en PySide6.
* [] **Fase 5 - Despliegue:** Compilación de ejecutables nativos y entrega de manuales operativos.

## Configuración del Entorno Local

1. Clonar el repositorio:
```bash
git clone [https://github.com/Jalbrin445/inventario-ferreteria-carpinteria.git](https://github.com/Jalbrin445/inventario-ferreteria-carpinteria.git)
cd inventario-ferreteria-carpinteria
```
2. Crear y activar el entorno virtual:
```bash
python3 -m venv .venv
source .venv/bin/activate  # En Windows: .venv\Scripts\activate
```
3. Instalar dependencias:
```bash
pip install -r requirements.txt
```
4. Configurar variables de entorno:
Copia `.env.example` a `.env` y completa las credenciales de tu instancia PostgreSQL en HVQ Cloud:
```bash
cp .env.example .env
```
5. Ejecutar la aplicación:
```bash
python -m src.main
```
