# 🧊 Cubo OLAP - SH Database (SSAS)

<img width="1574" height="688" alt="image" src="https://github.com/user-attachments/assets/378e226a-6cd2-474b-885b-13f17a4f9c7a" />
<img width="921" height="393" alt="image" src="https://github.com/user-attachments/assets/a724abed-867d-4fc3-9ce0-1c3334fa2410" />
<img width="921" height="182" alt="image" src="https://github.com/user-attachments/assets/c967d23d-72fe-4c90-aa7c-1d67fbedc9fa" />




## 📌 Descripción

Proyecto de Business Intelligence desarrollado con **SQL Server Analysis Services (SSAS)** en Visual Studio. Se construyó un cubo OLAP multidimensional sobre la base de datos **SH Database**, permitiendo el análisis de ventas por canal, producto, cliente, ciudad y tiempo.

---

## 🗂️ Estructura del Proyecto

```
Practice7SSAS1/
├── Data Sources/
│   └── SH Database.ds          # Fuente de datos
├── Data Source Views/
│   └── SH Database.dsv         # Vista de la fuente de datos
├── Cubes/
│   └── SH Database.cube        # Definición del cubo OLAP
├── Dimensions/
│   ├── TIMES.dim
│   ├── PROMOTIONS.dim
│   ├── PRODUCTS.dim
│   ├── CHANNELS.dim
│   └── CUSTOMERS.dim
└── Practice7SSAS1.sln
```

---

## 🔧 Tecnologías Utilizadas

| Herramienta | Versión |
|---|---|
| SQL Server Analysis Services (SSAS) | 2019 / 2022 |
| Visual Studio | 2022 / 2026 |
| SSAS Projects Extension | 2.1.2 |
| MDX (Multidimensional Expressions) | — |

---

## 📊 Dimensiones del Cubo

- **CHANNELS** — Canales de venta (Direct Sales, Internet, Partners)
- **CUSTOMERS** — Clientes (nombre, ciudad, sexo, país)
- **PRODUCTS** — Productos (categoría, sub-categoría)
- **PROMOTIONS** — Promociones aplicadas
- **TIMES** — Dimensión temporal (año, mes, día)

## 📈 Medidas

- **AMOUNT SOLD** — Monto total vendido
- **QUANTITY SOLD** — Cantidad de unidades vendidas

---

## 🔍 Análisis Realizados

El cubo permite responder preguntas de negocio como:

- ¿Cuál canal de ventas generó mayor monto en ciudades específicas (Los Ángeles, Montreal, Valencia)?
- ¿Cuáles fueron las primeras tres categorías de productos en total de ventas?
- ¿Qué sub-categorías de productos (Cámaras, Memoria, Portátiles, Sistemas Operativos) tuvieron mayor venta?
- ¿Cuáles clientes específicos compraron PCs de escritorio y Portátiles?
- ¿Qué género realizó más compras en Tokyo?
- ¿Cuánto vendió cada canal (Internet, Direct Sales, Partners)?

---

## 🚀 Cómo usar este proyecto

### Prerequisitos

- SQL Server con SSAS instalado
- Visual Studio 2022 con la extensión **SSAS Projects 2.1.2**
- Base de datos **SH Database** restaurada en tu instancia de SQL Server

### Pasos

1. Clona el repositorio:
   ```bash
   git clone https://github.com/jesusdiazitla-lang/Practice7SSAS1.git
   ```

2. Abre `Practice7SSAS1.sln` en Visual Studio.

3. Actualiza la cadena de conexión en **SH Database.ds** apuntando a tu servidor SQL.

4. Haz clic derecho sobre el proyecto → **Deploy**.

5. Explora el cubo desde la pestaña **Browser** en el diseñador del cubo.


---

## 📄 Licencia

Este proyecto es de uso educativo y portafolio personal.
