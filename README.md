# Demanda laboral y formación tecnológica en Ecuador

¿Qué carreras y competencias solicitan las empresas en Ecuador? Este proyecto estudia los requisitos de las ofertas de empleo para orientar el diseño de programas de formación técnica y tecnológica por provincia y cantón.

**Fase 1 · Evaluación de fuentes.** Estamos revisando la cobertura de Jooble Ecuador y Multitrabajos y las condiciones para el uso estadístico de los anuncios. El acceso a la API de Jooble está pendiente. Aún no se publican resultados.

## Preguntas de investigación

- ¿Qué ocupaciones admiten expresamente títulos técnicos o tecnológicos?
- ¿Qué carreras, herramientas y años de experiencia se solicitan para cada ocupación?
- ¿Cómo varían estos requisitos entre localidades y cómo se relacionan con la oferta académica existente?

## Piloto propuesto

El piloto abarcará Quito, Guayaquil, Cuenca, Ambato y Puyo.

1. **Recopilación.** Consultar fuentes autorizadas y registrar el portal, la fecha de consulta, los filtros y la ubicación publicada.
2. **Depuración.** Normalizar cargos y localidades con Python y pandas. Revisar posibles duplicados entre portales por empresa, cargo, ubicación y fecha.
3. **Clasificación.** Extraer los requisitos mediante procesamiento de lenguaje natural y validar una muestra manualmente. Registrar cada carrera aceptada y distinguir requisitos obligatorios de preferencias.
4. **Análisis.** Comparar los perfiles identificados con la oferta académica y visualizar los resultados por territorio y ocupación en Power BI.

## Cómo interpretar los indicadores

La unidad de análisis será el anuncio único. Una publicación puede ofrecer varias plazas o aceptar distintas carreras. Si el texto omite el nivel educativo, se registrará como desconocido. Por ejemplo, el cargo de asistente contable por sí solo no demuestra que la empresa exija un título en Contabilidad.

Para cada localidad se informará cuántos anuncios se analizaron y qué proporción especifica el nivel educativo. Los resultados describirán la demanda publicada en las fuentes consultadas. Su cobertura puede variar entre ciudades y sectores.

## Uso de datos

El estudio tiene fines de investigación de mercado y planificación educativa. La recopilación y conservación de información dependerán de las condiciones de cada fuente. El repositorio público se destina a metodología, código y resultados agregados. Se excluirán claves de acceso, datos personales y copias íntegras de los anuncios.

## Fuentes en evaluación

- [Jooble Ecuador](https://ec.jooble.org/api/about)
- [Multitrabajos Ecuador](https://www.multitrabajos.com/)
