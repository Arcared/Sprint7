# ConnectaTel · Análisis del uso de llamadas y mensajes

Análisis exploratorio del comportamiento de uso de los clientes de **ConnectaTel** (telecomunicaciones, México y Colombia). El objetivo es entender cómo se usan las llamadas y los mensajes, validar la calidad de los datos, identificar valores atípicos y segmentar a los clientes para respaldar decisiones sobre el diseño de planes.

## Resumen ejecutivo

- **El uso es casi idéntico entre planes y edades.** Básico vs. Premium: 5.53 vs. 5.52 mensajes, 4.45 vs. 4.52 llamadas y 22.2 vs. 22.9 minutos por cliente en seis meses. Ninguna diferencia es estadísticamente significativa (Mann-Whitney, p entre 0.095 y 0.77).
- **La base se concentra en el uso medio:** 73.6 % de los clientes es de uso medio, 19.5 % de bajo uso y 7.0 % de alto uso.
- **Los valores atípicos son pocos y solo hacia arriba** (1.15 % en mensajes, 0.75 % en llamadas, 2.10 % en minutos). Coinciden con lo esperado por azar, por lo que no hay evidencia de fraude con estas variables.
- **Oportunidad comercial:** el consumo de voz y mensajes está muy por debajo de lo incluido en ambos planes. Premium (USD 25 vs. 12) debería diferenciarse por **datos (GB)**, variable que no está en las fuentes analizadas.
- **Limitación clave:** el registro trae unos 10 eventos por cliente en seis meses, lo que sugiere una muestra. Conviene validar con el tráfico completo antes de modificar precios.

## Preguntas de negocio

1. ¿Qué segmentos de clientes usan más o menos llamadas y mensajes?
2. ¿Qué usuarios muestran un comportamiento atípico (uso extremo o errores de registro)?
3. ¿Cómo varía el uso según la edad y el plan?
4. ¿Qué patrones ayudan a diseñar mejores planes y mejorar la experiencia del cliente?

## Datos

| Archivo | Contenido | Filas |
|---|---|---|
| `plans.csv` | Catálogo de planes: precio, minutos, mensajes y GB incluidos, costos por extra | 2 |
| `users_latam.csv` | Clientes: edad, ciudad, fecha de registro, plan, fecha de baja | 4,000 |
| `usage.csv` | Eventos de uso: llamadas (`duration`, minutos) y mensajes (`length`, caracteres), enero a junio de 2024 | 40,000 |

## Metodología

1. **Exploración** de los tres conjuntos de datos y de sus relaciones (`user_id`, `plan`).
2. **Calidad de datos:** nulos, valores centinela (`-999`, `"?"`, `120`, `1490`) y fechas fuera de rango.
3. **Limpieza:** centinelas sustituidos por la mediana de las edades válidas (edad) o por nulo; fechas futuras convertidas a nulo; los nulos de `duration` y `length` se confirmaron como estructurales según `type` y no se imputaron.
4. **Métricas por cliente:** `cant_mensajes`, `cant_llamadas` y `cant_minutos_llamada`.
5. **Distribuciones y atípicos:** histogramas por plan, boxplots y límites por rango intercuartílico (IQR).
6. **Segmentación:**
   - `grupo_uso`: Bajo (menos de 5 llamadas y menos de 5 mensajes), Medio (menos de 10 y menos de 10), Alto (resto).
   - `grupo_edad`: Joven (menos de 30), Adulto (menos de 60), Adulto Mayor (resto).
7. **Contraste estadístico:** Mann-Whitney entre planes, chi-cuadrado entre segmentos y comparación con una distribución de Poisson para los atípicos.
8. **Conclusiones y recomendaciones.**

## Hallazgos de calidad de datos

| Problema | Magnitud | Tratamiento |
|---|---|---|
| Edad `-999` | 55 clientes (1.4 %) | Reemplazo por la mediana de edades válidas (48) |
| Ciudad faltante (`"?"` o nula) | 565 clientes (14.1 %) | Convertida a nulo, sin imputar |
| Fecha de registro en 2026 | 40 clientes | Convertida a nulo |
| Valores relleno en `usage` (120 min / 1,490 car.) | 60 registros | Convertidos a nulo |
| Eventos anteriores al registro | 25.5 % de los eventos | Documentado; se recomienda revisar el origen |
| Cliente sin eventos de uso | 1 | Conservado con métricas en 0 |

## Segmentos de clientes

| Segmento | Clientes | % |
|---|---|---|
| Uso medio | 2,943 | 73.6 |
| Bajo uso | 779 | 19.5 |
| Alto uso | 278 | 7.0 |
| Adulto | 2,018 | 50.4 |
| Adulto Mayor | 1,222 | 30.6 |
| Joven | 760 | 19.0 |

La edad y el plan no se asocian de forma significativa con el nivel de uso (chi-cuadrado, p = 0.135 y p = 0.64).

## Recomendaciones

- Basar la diferenciación entre planes en **datos móviles** y beneficios, no en minutos ni mensajes.
- Revisar las franquicias de voz y mensajes, que están sobredimensionadas frente al consumo real.
- Dar seguimiento al segmento de **alto uso** (7 % de la base), que muestra una baja ligeramente mayor (14.0 % frente a 11.5 %), aunque la diferencia no es significativa.
- Corregir en origen los centinelas y las fechas inválidas, y validar el registro de eventos previos a la alta del cliente.
- Replicar el análisis con el tráfico completo y con datos de consumo de GB antes de cambiar precios.

## Estructura del repositorio

```
.
├── Sprint7EstudianteConectaTel.ipynb   # notebook con el análisis completo (ejecutado)
├── README.md
├── data/                              # CSV de origen (ver nota de privacidad)
│   ├── plans.csv
│   ├── users_latam.csv
│   └── usage.csv
└── outputs/                           # archivos generados al ejecutar el notebook
```

## Cómo reproducir el análisis

**Local**
```bash
python -m venv .venv && source .venv/bin/activate    # en Windows: .venv\Scripts\activate
pip install pandas numpy scipy seaborn matplotlib jupyter
jupyter notebook Sprint7EstudianteConectaTel.ipynb     # Kernel → Restart & Run All
```

**Google Colab**
1. Abre el notebook con *File → Open notebook → GitHub* y pega la URL del repositorio.
2. En la primera celda, clona el repositorio para tener la carpeta `data/`:
   ```python
   !git clone https://github.com/<tu-usuario>/<tu-repositorio>.git
   %cd <tu-repositorio>
   ```
3. Ejecuta *Runtime → Run all*.

El notebook busca los CSV en `/datasets/` y, si no existe, en la carpeta `data/`.

## Tecnologías

Python · pandas · numpy · scipy · seaborn · matplotlib · Jupyter
