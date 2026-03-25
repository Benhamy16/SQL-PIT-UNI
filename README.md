# Estudiantes del Programa de Iniciación Tecnológica-PIT Mayo2024 a Junio2025

**Consultas y Documentación**

https://www.datosabiertos.gob.pe/dataset/estudiantes-del-programa-de-iniciaci%C3%B3n-tecnol%C3%B3gica-pit-mayo2024-junio2025

_"Este proyecto procesa y analiza el dataset del programa PIT (mayo 2024–junio 2025). Se importó y limpió el CSV, se construyeron dimensiones (dim_usuario, dim_universidad, dim_curso, dim_fecha) y la tabla de hechos (fact_cursos). Con estas tablas se calculan métricas clave: número de matriculados, tasa de certificación, rendimiento por curso y evolución temporal. Resultados clave: ~154,431 alumnos únicos; ~3,964,792 registros en hechos; 6,776 alumnos con al menos un certificado (4.39%). Recomendaciones: estandarizar tipo_certif, validar entradas de calificaciones y fechas, y revisar cursos/universidades con baja tasa de certificación._

**Tablas principales:** `tb_hechos`, `dim_usuario`, `dim_universidad`, `dim_curso`, `dim_fecha`, `fact_cursos`.

Ejecuta `USE [Proyect-SQL];` antes de las consultas. Ajusta nombres de columnas si tu esquema difiere.

![image](/images/1.png)

**1) ¿Cuántos estudiantes únicos se matricularon en el programa PIT?**
```sql
SELECT COUNT(DISTINCT id_usuario) AS estudiantes_unicos
FROM tb_hechos;
```
_Cantidad total de estudiantes únicos: Esto representa el número de estudiantes que participaron en el programa en todo el rango de tiempo._

![image](/images/p1.png)

_Cantidad total de matrículas: Esto incluye todas las inscripciones, incluso si un estudiante se matriculó en más de un curso._

_Estudiantes únicos por año: Número de estudiantes distintos que participaron en cada año._

_Diferencia entre estudiantes únicos totales y estudiantes únicos por año: Esto nos ayuda a identificar estudiantes que participaron en múltiples años._

![image](/images/p1_12.png)

**2) ¿Cuántas matrículas provienen de cada universidad?**
```sql
SELECT COUNT(*) AS Matriculados, u.nom_univ
FROM tb_hechos h
INNER JOIN dim_universidad u ON h.id_universidad = u.id_universidad
GROUP BY u.nom_univ
ORDER BY Matriculados DESC;
```
_Agrupa las matrículas por universidad y cuenta el total de matrículas para cada una._

![image](/images/p2_1.png)

**3) ¿Cuántos estudiantes provienen de cada departamento del país?**
```sql
SELECT COUNT(DISTINCT h.id_usuario) AS Matriculados, u.ubic_dpto
FROM tb_hechos h
INNER JOIN dim_universidad u ON h.id_universidad = u.id_universidad
GROUP BY u.ubic_dpto
ORDER BY Matriculados DESC;
```
_Identifica el número de estudiantes únicos provenientes de cada departamento, agrupando por el nombre del departamento._

![image](/images/p3_1.png)

**4) ¿Cuáles son los 5 cursos con mayor número de estudiantes matriculados?**
```sql
SELECT TOP 5 COUNT(*) AS Matriculados, c.nom_curso
FROM tb_hechos h
INNER JOIN dim_curso c ON h.cod_curso = c.cod_curso
GROUP BY c.nom_curso
ORDER BY Matriculados DESC;
```
_Recupera los 5 cursos con el mayor número de matrículas, ordenados de forma descendente._

![image](/images/p4.png)

**5) Estudiante con mayor número de cursos matriculados y cantidad de cursos certificados**
```sql
SELECT
	u.id_usuario,
	COUNT(*) AS cursos_matriculados,
	SUM(CASE WHEN UPPER(LTRIM(RTRIM(t.tipo_certif))) = 'CERTIFICADO' THEN 1 ELSE 0 END) AS cursos_certificados,
	MAX(t.calif) AS calificacion_maxima
FROM tb_hechos t
JOIN dim_usuario u ON t.id_usuario = u.id_usuario
GROUP BY u.id_usuario
ORDER BY cursos_matriculados DESC;
```
_Identifica al estudiante con el mayor número de matrículas y cuenta sus certificaciones._

![image](/images/p5.png)

**6) Tasa de certificación del programa (porcentaje de estudiantes que obtuvieron al menos 1 certificado)**
```sql
WITH certificados_por_alumno AS (
  SELECT id_usuario,
    SUM(CASE WHEN UPPER(LTRIM(RTRIM(tipo_certif))) = 'CERTIFICADO' THEN 1 ELSE 0 END) AS cantidad_certificaciones
  FROM TB_HECHOS
  WHERE FEC_INI_CURSO BETWEEN '2024-05-18' AND '2024-08-21'
  GROUP BY id_usuario
)
SELECT
  COUNT(*) AS total_alumnos,
  SUM(CASE WHEN cantidad_certificaciones > 0 THEN 1 ELSE 0 END) AS alumnos_con_certificado,
  CAST(100.0 * SUM(CASE WHEN cantidad_certificaciones > 0 THEN 1 ELSE 0 END) / NULLIF(COUNT(*),0) AS DECIMAL(6,2)) AS Porcentaje_alumnos_certificados
FROM certificados_por_alumno;
```
_Calcula el porcentaje de estudiantes que obtuvieron al menos una certificación en el programa._

![image](/images/p66.png)

**7) ¿Qué cursos tienen mayor número de estudiantes que obtuvieron certificación?**
```sql
SELECT COUNT(*) AS estudiantes_certificados, c.nom_curso
FROM tb_hechos h
INNER JOIN dim_curso c ON h.cod_curso = c.cod_curso
WHERE UPPER(LTRIM(RTRIM(h.tipo_certif))) = 'CERTIFICADO'
GROUP BY c.nom_curso
ORDER BY estudiantes_certificados DESC;
```
_Lista los cursos con el mayor número de certificaciones, agrupados por el nombre del curso._

![image](/images/p7.png)

**8) ¿Cuál es el promedio de calificación final obtenido por los estudiantes en cada curso?**
```sql
SELECT c.cod_curso, c.nom_curso, AVG(h.calif) AS promedio_calificacion
FROM tb_hechos h
INNER JOIN dim_curso c ON h.cod_curso = c.cod_curso
GROUP BY c.cod_curso, c.nom_curso
ORDER BY promedio_calificacion DESC;
```
_Calcula el promedio de calificaciones finales de los estudiantes en cada curso._

![image](/images/p8.png)

**9) ¿Qué universidades presentan el mayor promedio de calificación de sus estudiantes?**
```sql
SELECT u.id_universidad, u.nom_univ, AVG(h.calif) AS promedio_calificacion
FROM tb_hechos h
INNER JOIN dim_universidad u ON h.id_universidad = u.id_universidad
GROUP BY u.id_universidad, u.nom_univ
ORDER BY promedio_calificacion DESC;
```
_Identifica las universidades con el promedio más alto de calificaciones entre sus estudiantes._

![image](/images/p9.png)

**10) Evolución de matrículas mes a mes (mayo 2024 — junio 2025), con nombre de mes y orden cronológico**
Opción recomendada (usar `dim_fecha`):
```sql
SELECT
	d.anio,
	d.mes,
	d.nombre_mes,
	FORMAT(d.fecha, 'yyyy-MM') AS mes_ano,
	COUNT(*) AS matriculas
FROM tb_hechos h
INNER JOIN dim_fecha d ON h.fec_ini_curso = d.fecha
WHERE d.fecha >= '2024-05-01' AND d.fecha <= '2025-06-30'
GROUP BY d.anio, d.mes, d.nombre_mes, FORMAT(d.fecha, 'yyyy-MM')
ORDER BY d.anio, d.mes;
```
_Rastrea la evolución de las matrículas mes a mes dentro del período especificado._

![image](/images/p10.png)

**11) ¿Cuáles son los cursos con mayor tasa de certificación?**
```sql
SELECT
	c.cod_curso, c.nom_curso,
	COUNT(*) AS total_matriculas,
	SUM(CASE WHEN UPPER(LTRIM(RTRIM(h.tipo_certif))) = 'CERTIFICADO' THEN 1 ELSE 0 END) AS certificados,
	CAST(100.0 * SUM(CASE WHEN UPPER(LTRIM(RTRIM(h.tipo_certif))) = 'CERTIFICADO' THEN 1 ELSE 0 END) / NULLIF(COUNT(*),0) AS DECIMAL(5,2)) AS pct_cert
FROM tb_hechos h
INNER JOIN dim_curso c ON h.cod_curso = c.cod_curso
GROUP BY c.cod_curso, c.nom_curso
ORDER BY pct_cert DESC;
```
_Calcula la tasa de certificación para cada curso y los lista en orden descendente._

![image](/images/p11.png)

**12) ¿Qué cursos presentan el promedio de calificación más bajo?**
```sql
SELECT c.cod_curso, c.nom_curso, AVG(h.calif) AS promedio_calificacion
FROM tb_hechos h
INNER JOIN dim_curso c ON h.cod_curso = c.cod_curso
GROUP BY c.cod_curso, c.nom_curso
ORDER BY promedio_calificacion ASC;
```
_identifica los cursos con el promedio de calificaciones más bajo, ordenados de forma ascendente._

![image](/images/p12.png)

**13) ¿Qué porcentaje de estudiantes se matriculó en más de un curso dentro del programa?**
```sql
WITH cursos_por_alumno AS (
	SELECT id_usuario, COUNT(*) AS cnt
	FROM tb_hechos
	GROUP BY id_usuario
)
SELECT
	SUM(CASE WHEN cnt > 1 THEN 1 ELSE 0 END) AS alumnos_varios_cursos,
	COUNT(*) AS total_alumnos,
	CAST(100.0 * SUM(CASE WHEN cnt > 1 THEN 1 ELSE 0 END) / NULLIF(COUNT(*),0) AS DECIMAL(6,2)) AS pct_alumnos_varios_cursos
FROM cursos_por_alumno;
```
_Calcula el porcentaje de estudiantes que se matricularon en más de un curso._

![image](/images/p13.png)

**14) ¿Cuántos días en promedio transcurren entre el inicio del curso y la fecha de certificación (para quienes certificaron)?**
```sql
SELECT AVG(DATEDIFF(DAY, TRY_CAST(fec_ini_curso AS DATE), TRY_CAST(fec_certif AS DATE))) AS dias_promedio
FROM tb_hechos
WHERE TRY_CAST(fec_certif AS DATE) IS NOT NULL AND UPPER(LTRIM(RTRIM(tipo_certif))) = 'CERTIFICADO';
```
_Se enfoca en los cursos de Lima y calcula sus tasas de certificación._

![image](/images/p14.png)

**15) ¿Qué departamentos presentan la mayor tasa de estudiantes certificados?**
```sql
SELECT
	u.ubic_dpto,
	COUNT(*) AS total_matriculas,
	SUM(CASE WHEN UPPER(LTRIM(RTRIM(h.tipo_certif))) = 'CERTIFICADO' THEN 1 ELSE 0 END) AS certificados,
	CAST(100.0 * SUM(CASE WHEN UPPER(LTRIM(RTRIM(h.tipo_certif))) = 'CERTIFICADO' THEN 1 ELSE 0 END) / NULLIF(COUNT(*),0) AS DECIMAL(5,2)) AS pct_cert
FROM tb_hechos h
INNER JOIN dim_universidad u ON h.id_universidad = u.id_universidad
GROUP BY u.ubic_dpto
ORDER BY pct_cert DESC;
```
_Identifica los departamentos con las tasas de certificación más altas, ordenados de forma descendente._

![image](/images/p15.png)

**Conclusiones**
- Resumen numérico: Total de alumnos únicos: 154,431. Registros en hechos: ~3,964,792. Alumnos con ≥1 certificado: 6,776 (tasa: 4.39%).

- Tasa de certificación baja: Sólo 4.39% de los alumnos obtuvieron al menos un certificado. Esto indica que la mayoría de las matrículas no llegan a certificación — revisar causas (calidad del curso, duración, criterios de certificación, problemas administrativos).

- Muchas matrículas por alumno: El número de filas de hechos es muy superior al de alumnos únicos → hay múltiples inscripciones por alumno (repetición natural del programa). Esto impacta KPIs agregados (promedios por matrícula vs por alumno).