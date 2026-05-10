# 1ACC0216-TB1-2026-1
## Análisis Exploratorio de Datos — Hotel Booking Demand

Trabajo Parcial 1 (TB1) del curso **1ACC0216 — Fundamentos de Data Science** de la Universidad Peruana de Ciencias Aplicadas (UPC).

---

## 🎯 Objetivo del trabajo

Realizar un **Análisis Exploratorio de Datos (EDA)** sobre el conjunto de datos *Hotel Booking Demand* utilizando **R / RStudio**, con el fin de:

- Identificar patrones de comportamiento en las reservas hoteleras.
- Preparar y limpiar los datos (manejo de valores faltantes, duplicados y outliers).
- Generar visualizaciones que respondan preguntas de negocio relevantes.
- Extraer conclusiones iniciales que sirvan de base para la toma de decisiones en hotelería, marketing y agencias de viajes.

---

## 👥 Integrantes del Grupo N° 1

| Nombre | Código |
|---|---|
| Ordaz Hoyos, Carlos Jesús | U20201B873 |
| Icaza Brocos, Orianna Milagros | U202417651 |
| Diaz Lopez, Juan Manuel | U202317485 |

**Curso:** 1ACC0216 — Fundamentos de Data Science
**NRC:** 16685
**Docente:** Nérida Isabel Manrique Tunque
**Ciclo:** 2026-1

---

## 📊 Descripción del dataset

El conjunto de datos **Hotel Booking Demand** proviene del artículo científico *"Hotel booking demand datasets"* publicado por **Nuno Antonio, Ana de Almeida y Luís Nunes** en la revista *Data in Brief* (vol. 22, febrero de 2019). Recopila información sobre la demanda de un **hotel urbano (City Hotel)** y un **hotel vacacional (Resort Hotel)** ubicados en Portugal, entre **julio de 2015 y agosto de 2017**.

- **Registros originales:** 119,390 reservas
- **Variables originales:** 32 columnas
- **Versión utilizada:** dataset modificado (con NA y outliers introducidos para fines académicos), descargado desde Kaggle.
- **Registros tras limpieza:** 87,230 filas y 36 columnas (incluye variables derivadas: `arrival_date`, `total_nights`, `has_kids`, `arrival_month_num`).

Las variables abarcan dimensiones **temporales** (fechas, año, mes, semana), **demográficas** (adultos, niños, bebés, país de origen), **comerciales** (segmento de mercado, canal de distribución, tarifa diaria) y **operativas** (tipo de habitación, estado de la reserva, cancelaciones).

📄 Para mayor detalle ver `data/1ACC0216-TB1-Enunciado.pdf` y el informe entregable.

---

## 📁 Estructura del repositorio

```
1ACC0216-TB1-2026-1/
├── data/
│   ├── hotel_bookings.csv             # Dataset original con ruido (NA y outliers)
│   └── hotel_bookings_clean.csv       # Dataset final limpio y preparado
├── code/
│   └── upc-grupo1-tb1.R               # Script de carga, inspección,
│                                      # pre-procesamiento y visualización
└── README.md
```

---

## 🔍 Preguntas de análisis

El EDA responde las siguientes preguntas mediante visualizaciones:

1. ¿Cuántas reservas se realizan por tipo de hotel (no canceladas)? ¿Cuál es el preferido?
2. ¿Está aumentando la demanda con el tiempo?
3. ¿Cuáles son las temporadas de reservas (alta, media, baja)?
4. ¿Cuál es la duración promedio de las estancias por tipo de hotel?
5. ¿Cuántas reservas incluyen niños y/o bebés?
6. ¿Es importante contar con espacios de estacionamiento?
7. ¿En qué meses del año se producen más cancelaciones?
8. **(Pregunta del equipo)** ¿Qué canal de mercado tiene la mayor tasa de cancelación?

---

## ✅ Conclusiones

- **Tipo de hotel preferido:** El **City Hotel** concentra el mayor volumen de reservas no canceladas (37,239 vs. 25,982 del Resort), siendo el tipo preferido por los clientes.
- **Duración de estancias:** El **Resort Hotel** registra estancias promedio más largas (4.44 noches) frente al City Hotel (3.16 noches), coherente con su perfil vacacional.
- **Estacionalidad:** Existe un patrón estacional claro:
  - **Temporada alta:** julio y agosto (>6,000 reservas/mes).
  - **Temporada media:** marzo–junio y septiembre–octubre.
  - **Temporada baja:** enero, febrero, noviembre y diciembre.
- **Perfil del cliente dominante:** Adulto sin niños (89.56% de las reservas no incluyen menores), lo que sugiere un viajero individual, en pareja o de negocios.
- **Estacionamiento:** Es un servicio **crítico para el Resort Hotel** (16% de solicitudes) pero **secundario para el City Hotel** (3.6%), debido a las distintas formas de movilidad de cada perfil de huésped.
- **Cancelaciones:** La tasa promedio es del **27.5%**, con picos en junio (39.1%) y julio (38.9%). Existe una **correlación directa entre demanda y riesgo de cancelación**.
- **Canales de venta:** **Online TA (35.4%)** y **Groups (27.1%)** presentan las tasas más altas de cancelación, mientras que **Direct** y **Corporate** se mantienen por debajo del 15%, mostrando mayor compromiso del cliente.

### Recomendaciones derivadas

- Aplicar políticas de depósito o tarifas no reembolsables en los canales **Online TA** y **Groups**.
- Reforzar la fidelización en los canales **Direct** y **Corporate**.
- Ajustar la capacidad operativa según la estacionalidad detectada.
- No priorizar inversión en estacionamiento para el hotel urbano.
- Diseñar paquetes diferenciados: estancias cortas para City Hotel y vacacionales para Resort Hotel.

---

## 🛠️ Tecnologías utilizadas

- **R** y **RStudio**
- Librerías: `dplyr`, `ggplot2`, `tidyr`, `lubridate`, `readr`

---

## ▶️ Cómo reproducir el análisis

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/<usuario>/1ACC0216-TB1-2026-1.git
   ```
2. Abrir el proyecto en **RStudio**.
3. Verificar que el archivo `data/hotel_bookings.csv` esté en su ubicación.
4. Ejecutar el script `code/upc-grupo1-tb1.R` paso a paso para reproducir la carga, limpieza, pre-procesamiento y visualizaciones.
5. El archivo limpio se guarda automáticamente como `data/hotel_bookings_clean.csv`.

---

## 📜 Licencia

Este proyecto se distribuye bajo la **Licencia MIT**, lo que permite su libre uso, modificación y redistribución con atribución a los autores. Ver el archivo `LICENSE` para más detalles.

El dataset original *Hotel Booking Demand* es de dominio público y se distribuye bajo licencia **CC BY 4.0** (Antonio, de Almeida & Nunes, 2019).

---

> 📌 *Trabajo desarrollado con fines académicos para el curso 1ACC0216 — Fundamentos de Data Science — UPC, 2026-1.*