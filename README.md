Ya tengo tu archivo `ventas-por-factura.csv`, y con base en él, te voy a crear un **README profesional tipo proyecto de portafolio**, dividido en **dos niveles (Intermedio y Avanzado)**.  
El enfoque será completamente **realista y atractivo para LinkedIn o GitHub**, como si lo hubiera hecho un **Data Analyst Jr./Semi Sr.** en una empresa.

---

# 🧾 Proyecto: _Análisis de Ventas y Desempeño Comercial – Tienda Global_

## 📘 Descripción general

Este proyecto analiza un conjunto de datos de ventas por factura de una tienda minorista ficticia.  
El objetivo es **transformar datos en bruto en información clara y accionable**, aplicando funciones y herramientas vistas en la **Semana 1 – Fundamentos + Excel**.

A través de este análisis, se busca responder preguntas clave del negocio:

- ¿Cuáles son los productos o categorías más rentables?
    
- ¿Cómo varía el desempeño por mes, cliente o región?
    
- ¿Existen patrones de ventas que ayuden a planificar inventarios o promociones?
    

---

## 🎯 Objetivo general

Transformar un dataset de ventas en bruto en un **dashboard analítico en Excel**, con métricas, visualizaciones y hallazgos relevantes para la toma de decisiones.

---

## ⚙️ Dataset

Archivo: `ventas-por-factura.csv`  
Cada fila representa una venta o línea de factura, incluyendo campos como:

- `Fecha`
    
- `Factura`
    
- `Cliente`
    
- `Producto`
    
- `Categoría`
    
- `Cantidad`
    
- `Precio Unitario`
    
- `Descuento`
    
- `Total Venta`
    

_(Los nombres exactos pueden variar; adáptalos según tu dataset real.)_

---

## 🧩 Nivel Intermedio: _Análisis Operativo de Ventas_

### 🎯 Objetivo

Practicar funciones, fórmulas y tablas dinámicas para generar un **reporte operativo de ventas**, sin usar macros ni Power BI.

### 📚 Pasos propuestos

1. **Limpieza y preparación**
    
    - Verifica tipos de datos (fechas, numéricos, texto).
        
    - Corrige duplicados o valores faltantes.
        
    - Crea una **tabla estructurada de Excel** con nombre (`tblVentas`).
        
2. **Columnas calculadas**
    
    - Crea `Total sin Descuento = Cantidad * Precio Unitario`.
        
    - Crea `Descuento aplicado = Total sin Descuento * % Descuento`.
        
    - Crea `Total Final = Total sin Descuento - Descuento aplicado`.
        
3. **Análisis descriptivo**
    
    - Calcula KPIs con fórmulas:
        
        - Total de ventas
            
        - Venta promedio por factura
            
        - Producto más vendido
            
        - Categoría con mayor ingreso
            
4. **Funciones de búsqueda y condicionales**
    
    - Usa `BUSCARV` o `XLOOKUP` para traer información de una tabla auxiliar de productos o clientes.
        
    - Clasifica cada venta:
        
        - “Alta” si Total > promedio
            
        - “Media” si está entre 50%–100% del promedio
            
        - “Baja” si < 50% del promedio
            
5. **Tabla dinámica**
    
    - Crea una tabla dinámica con:
        
        - Filas → Categoría o Producto
            
        - Valores → Total Final
            
        - Filtros → Mes o Cliente
            
    - Inserta un gráfico dinámico con las 5 categorías más vendidas.
        

### 💡 Entregable final

Un **reporte de Excel profesional** con:

- Hoja “Resumen Operativo” con KPIs y gráficos.
    
- Hoja “Datos Limpios”.
    
- Hoja “Tablas Dinámicas”.
    

---

## 🧠 Nivel Avanzado: _Análisis Comercial y Dashboard Ejecutivo_

### 🎯 Objetivo

Simular un trabajo de analista real, construyendo un dashboard ejecutivo con métricas, segmentaciones y análisis temporal.

### 📚 Pasos propuestos

1. **Modelado de datos**
    
    - Crea una tabla auxiliar “Calendario” (con funciones de fecha: `HOY()`, `MES()`, `AÑO()`).
        
    - Usa `MES()` y `TEXTO()` para generar el nombre del mes.
        
    - Relaciona ambas tablas usando `BUSCARV` o `XLOOKUP` para asociar cada venta con su mes.
        
2. **KPIs principales**
    
    - Ingreso total
        
    - Margen de descuento promedio
        
    - Nº de facturas emitidas
        
    - Ticket promedio por cliente
        
    - Ventas mensuales acumuladas
        
3. **Funciones avanzadas**
    
    - Usa `SUMAR.SI.CONJUNTO()` para medir ventas:
        
        - Por categoría
            
        - Por cliente
            
        - Por mes
            
    - Crea una tabla de “Top 10 productos por ingreso” usando ordenamiento descendente.
        
4. **Dashboard ejecutivo**
    
    - Combina:
        
        - **Gráfico de columnas:** Ventas mensuales.
            
        - **Gráfico circular:** Distribución por categoría.
            
        - **KPI cards:** Total ventas, promedio mensual, nº de facturas.
            
        - **Segmentadores:** Año, Mes, Categoría.
            
5. **Diseño visual**
    
    - Usa colores sobrios (azul, gris, blanco).
        
    - Añade tu logo o nombre.
        
    - Título principal: _“Desempeño Comercial – Tienda Global”_
        
    - Incluye fecha de actualización automática con `=HOY()`.
        

---

## 💼 Valor para tu portafolio

🔹 Muestra dominio de:

- Limpieza y modelado de datos en Excel.
    
- Funciones de búsqueda, condicionales y de texto.
    
- Análisis descriptivo y visualización.
    
- Pensamiento analítico orientado al negocio.
    

🔹 Además, refleja **madurez analítica** y **comunicación ejecutiva**: tu entrega final es una historia de datos, no solo fórmulas.

---

## 🧱 Estructura recomendada en GitHub

```
📁 Proyecto_Ventas_TiendaGlobal/
│
├── 📄 README.md
├── 📘 Reporte_Intermedio.xlsx
├── 📗 Dashboard_Avanzado.xlsx
├── 🗂️ data/
|   └── ventas-por-factura.csv
└── 📸 screenshots/
    ├── dashboard_preview.png
    ├── tabla_dinamica.png
    └── resumen_kpis.png
```

---

## ✨ Ejemplo de presentación para LinkedIn

> 🚀 Nuevo proyecto en mi portafolio:  
> _“Análisis de Ventas y Desempeño Comercial – Tienda Global”_
> 
> Apliqué funciones, búsquedas, condicionales y tablas dinámicas en Excel para convertir 60k registros de ventas en un dashboard ejecutivo con KPIs y visualizaciones interactivas.
> 
> 📊 Herramientas: Excel, Tablas Dinámicas, XLOOKUP, SUMAR.SI.CONJUNTO
> 
> 💡 Insights: Identifiqué categorías clave y comportamientos mensuales que podrían optimizar estrategias comerciales.

---

¿Quieres que te prepare **el archivo base de Excel** con estructura limpia y pestañas preconfiguradas (`Datos`, `KPIs`, `Dashboard`) para que solo llenes las fórmulas y lo uses como plantilla del proyecto?