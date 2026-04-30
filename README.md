# HuellaMarca

Mapa de huella digital de marca: menciones, sitios que nombran la marca, presencia no controlada y contexto de exposición online.

## Qué es

**HuellaMarca** es el complemento natural de **RadarMarca**.

Si RadarMarca está orientado a la detección de riesgo, dominios sospechosos y posibles suplantaciones, HuellaMarca se centra en entender la **presencia digital real** de una marca en internet.

Su trabajo no es solo decir “esto puede ser fraude”.
También debe ayudar a responder:

- dónde aparece la marca
- quién la menciona
- qué presencia parece legítima o esperable
- qué presencia no está controlada
- qué huella pública existe aunque no sea necesariamente maliciosa

## Relación con RadarMarca

### RadarMarca
Enfoque principal:
- dominios sospechosos
- typosquatting
- phishing potencial
- señales de suplantación
- priorización de riesgo

### HuellaMarca
Enfoque principal:
- menciones de marca
- presencia pública conocida
- sitios que citan o replican contenido
- huella web no controlada
- contexto para separar ruido, legitimidad y riesgo

## Idea de producto

HuellaMarca puede servir como:

- capa de contexto para RadarMarca
- módulo independiente de brand visibility
- sistema de snapshots de presencia digital
- fuente de comparación entre presencia legítima y presencia dudosa

## Casos de uso

- descubrir webs que nombran una marca
- detectar agregadores, directorios o fichas no controladas
- ver presencia pública distribuida de una marca
- mapear activos digitales conocidos
- aportar contexto antes de clasificar una alerta como fraude
- construir una “huella base” para luego comparar desviaciones

## MVP sugerido

Un MVP razonable para HuellaMarca podría incluir:

- entrada por marca y dominio legítimo
- recolección de menciones web básicas
- listado de dominios y páginas relacionadas
- clasificación simple: oficial / tercero / desconocido
- snapshots por marca
- diff entre snapshots
- exportación JSON / CSV / HTML

## Encaje comercial

HuellaMarca no reemplaza a RadarMarca.
Lo refuerza.

Una lectura simple sería:

- **RadarMarca** = protección y riesgo
- **HuellaMarca** = contexto y visibilidad

## Repositorio hermano

- RadarMarca: `https://github.com/Quitiweb/radar-marca`

## Estado

Base conceptual creada. Siguiente paso lógico: decidir si vive como proyecto independiente o como módulo integrado del ecosistema RadarMarca.
