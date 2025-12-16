# Dataset de Fraude Bancario para Neo4j - Caso Práctico Completo

## Descripción General
Este dataset ha sido generado específicamente para simular escenarios de detección de fraude en un entorno bancario utilizando una base de datos de grafos Neo4j para el caso práctico de **ZVCazaFraude S.L.**

Contiene información de 15 clientes con sus respectivas cuentas, dispositivos, tarjetas, transacciones y direcciones IP, diseñados para demostrar los 7 patrones de fraude identificados en el apartado 2 del caso de uso.

## Estructura de los Datos

### Nodos

#### 1. Clientes (clientes.csv)
- **id**: Identificador único del cliente (CLI001-CLI015)
- **nombre**: Nombre completo del cliente
- **dni**: DNI español
- **fechaAlta**: Fecha de alta del cliente en el sistema

#### 2. Dispositivos (dispositivos.csv)
- **imei**: Identificador único del dispositivo
- **tipo**: Móvil, Ordenador, Tablet
- **SO**: Sistema operativo (Android, iOS, Windows, MacOS, Linux)

#### 3. Tarjetas (tarjetas.csv)
- **numero**: Número de tarjeta tokenizado/anonimizado
- **tipo**: Débito, Crédito
- **marca**: VISA, Mastercard, American Express, Discover
- **fechaCaducidad**: Fecha de caducidad de la tarjeta

#### 4. Cuentas (cuentas.csv)
- **id**: Identificador único de la cuenta (CTA001-CTA018)
- **iban**: Número IBAN español válido
- **tipo**: Corriente, Ahorro, Empresa
- **fechaApertura**: Fecha de apertura de la cuenta

#### 5. Transacciones (transacciones.csv)
- **id**: Identificador único de la transacción (TXN00001-TXN00040)
- **importe**: Cantidad económica de la operación
- **fechaHora**: Fecha y hora exacta de la transacción
- **tipo**: Compra, Transferencia, Retirada
- **estado**: Aprobada, Fallida, Pendiente

#### 6. Direcciones IP (direcciones_ip.csv)
- **direccion**: Dirección IP
- **pais**: País de origen
- **ciudad**: Ciudad de origen
- **riesgo**: Bajo, Medio, Alto

### Relaciones

Los archivos de relaciones conectan los diferentes nodos:

1. **relaciones_posee.csv**: Cliente → Cuenta
2. **relaciones_usa_tarjeta.csv**: Cuenta → Tarjeta
3. **relaciones_realiza.csv**: Cuenta → Transacción
4. **relaciones_usa_dispositivo.csv**: Cliente → Dispositivo
5. **relaciones_usado_en.csv**: Dispositivo → Transacción
6. **relaciones_origen_de.csv**: IP → Transacción
7. **relaciones_destino_de.csv**: Cuenta destino ← Transacción

## Patrones de Fraude Simulados

### 1. Fraude por Dispositivo Compartido
**Clientes involucrados**: CLI006, CLI009, CLI010
- Los clientes CLI006 y CLI009 comparten el dispositivo 356789012345682
- CLI010 también usa este mismo dispositivo
- **Indicador de fraude**: Múltiples clientes usando el mismo dispositivo físico

### 2. Fraude por IP de Alto Riesgo
**Clientes involucrados**: CLI006, CLI009
- Transacciones desde IPs de Rumanía (46.183.219.90) y Rusia (185.220.101.23)
- Estas IPs están marcadas como "Alto" riesgo
- Transacciones realizadas en horarios inusuales (madrugada)
- **Indicador de fraude**: Operaciones desde países de alto riesgo con patrones inusuales

### 3. Transferencias Nocturnas Sospechosas
**Clientes involucrados**: CLI009, CLI012
- Múltiples transferencias de alto importe en horario nocturno (02:00-03:00)
- TXN00015 (5000€), TXN00024 (2100€), TXN00035 (2950€), TXN00036 (450€)
- **Indicador de fraude**: Transferencias inusuales en horarios no habituales

### 4. Múltiples Cuentas con Comportamiento Coordinado
**Clientes involucrados**: CLI006, CLI009, CLI012
- CLI006 tiene 2 cuentas (CTA006, CTA016)
- CLI009 tiene 2 cuentas (CTA009, CTA017)
- CLI012 tiene 2 cuentas (CTA012, CTA018)
- Estas cuentas muestran patrones de transferencia coordinados
- **Indicador de fraude**: Red de cuentas con actividad coordinada

### 5. Fraude por Transacción Fallida Seguida de Éxito
**Cliente involucrado**: CLI006
- TXN00008 (3200€) - Fallida
- TXN00009 (450€) - Aprobada inmediatamente después
- Ambas desde IP de alto riesgo (Rumanía)
- **Indicador de fraude**: Intentos repetidos tras fallos

### 6. IP Compartida entre Cuentas Fraudulentas
**Clientes involucrados**: CLI009, CLI012
- Ambos usan la IP 185.220.101.23 (Rusia - Alto riesgo)
- Múltiples transacciones desde la misma IP sospechosa
- **Indicador de fraude**: Conexión entre cuentas a través de IPs de alto riesgo

## Clientes Legítimos

Los siguientes clientes tienen comportamiento normal:
- **CLI001-CLI005**: Patrones de consumo normales, IPs nacionales, horarios regulares
- **CLI007-CLI008**: Actividad empresarial legítima
- **CLI010-CLI011**: Usuarios regulares con algunas transacciones
- **CLI013-CLI015**: Clientes con actividad normal

## Metodología de Generación

### 1. Datos Base
- Nombres y apellidos españoles comunes generados manualmente
- DNIs ficticios con formato español válido
- IBANs españoles con estructura válida
- Fechas distribuidas entre 2018-2023

### 2. Patrones de Fraude
Los patrones se diseñaron basándose en casos reales de fraude bancario:
- **Dispositivos compartidos**: Indicativo de suplantación de identidad
- **IPs de alto riesgo**: Operaciones desde países conocidos por cibercrimen
- **Horarios inusuales**: Transferencias nocturnas no habituales
- **Montos elevados**: Transferencias superiores a 2000€
- **Redes coordinadas**: Múltiples cuentas relacionadas

### 3. Distribución de Transacciones
- 40 transacciones totales
- Mezcla de compras (50%), transferencias (35%), retiradas (15%)
- Importes desde 35€ hasta 5000€
- Concentración de actividad fraudulenta en diciembre 2024

### 4. Direcciones IP
- IPs españolas marcadas como bajo riesgo
- IPs de Europa del Este y Asia marcadas como alto/medio riesgo
- Países seleccionados basándose en estadísticas reales de fraude

## Comandos Neo4j para Importar

```cypher
// Importar Clientes
LOAD CSV WITH HEADERS FROM 'file:///clientes.csv' AS row
CREATE (:Cliente {id: row.id, nombre: row.nombre, dni: row.dni, fechaAlta: date(row.fechaAlta)});

// Importar Dispositivos
LOAD CSV WITH HEADERS FROM 'file:///dispositivos.csv' AS row
CREATE (:Dispositivo {imei: row.imei, tipo: row.tipo, SO: row.SO});

// Importar Tarjetas
LOAD CSV WITH HEADERS FROM 'file:///tarjetas.csv' AS row
CREATE (:Tarjeta {numero: row.numero, tipo: row.tipo, marca: row.marca, fechaCaducidad: date(row.fechaCaducidad)});

// Importar Cuentas
LOAD CSV WITH HEADERS FROM 'file:///cuentas.csv' AS row
CREATE (:Cuenta {id: row.id, iban: row.iban, tipo: row.tipo, fechaApertura: date(row.fechaApertura)});

// Importar Transacciones
LOAD CSV WITH HEADERS FROM 'file:///transacciones.csv' AS row
CREATE (:Transaccion {
  id: row.id, 
  importe: toFloat(row.importe), 
  fechaHora: datetime(row.fechaHora), 
  tipo: row.tipo, 
  estado: row.estado
});

// Importar IPs
LOAD CSV WITH HEADERS FROM 'file:///direcciones_ip.csv' AS row
CREATE (:IP {direccion: row.direccion, pais: row.pais, ciudad: row.ciudad, riesgo: row.riesgo});

// Crear relaciones POSEE
LOAD CSV WITH HEADERS FROM 'file:///relaciones_posee.csv' AS row
MATCH (c:Cliente {id: row.cliente_id})
MATCH (cta:Cuenta {id: row.cuenta_id})
CREATE (c)-[:POSEE]->(cta);

// Crear relaciones USA_TARJETA
LOAD CSV WITH HEADERS FROM 'file:///relaciones_usa_tarjeta.csv' AS row
MATCH (cta:Cuenta {id: row.cuenta_id})
MATCH (t:Tarjeta {numero: row.tarjeta_numero})
CREATE (cta)-[:USA_TARJETA]->(t);

// Crear relaciones REALIZA
LOAD CSV WITH HEADERS FROM 'file:///relaciones_realiza.csv' AS row
MATCH (cta:Cuenta {id: row.cuenta_id})
MATCH (txn:Transaccion {id: row.transaccion_id})
CREATE (cta)-[:REALIZA]->(txn);

// Crear relaciones USA
LOAD CSV WITH HEADERS FROM 'file:///relaciones_usa_dispositivo.csv' AS row
MATCH (c:Cliente {id: row.cliente_id})
MATCH (d:Dispositivo {imei: row.dispositivo_imei})
CREATE (c)-[:USA]->(d);

// Crear relaciones USADO_EN
LOAD CSV WITH HEADERS FROM 'file:///relaciones_usado_en.csv' AS row
MATCH (d:Dispositivo {imei: row.dispositivo_imei})
MATCH (txn:Transaccion {id: row.transaccion_id})
CREATE (d)-[:USADO_EN]->(txn);

// Crear relaciones ORIGEN_DE
LOAD CSV WITH HEADERS FROM 'file:///relaciones_origen_de.csv' AS row
MATCH (ip:IP {direccion: row.ip_direccion})
MATCH (txn:Transaccion {id: row.transaccion_id})
CREATE (ip)-[:ORIGEN_DE]->(txn);

// Crear relaciones DESTINO_DE
LOAD CSV WITH HEADERS FROM 'file:///relaciones_destino_de.csv' AS row
MATCH (cta:Cuenta {id: row.cuenta_id})
MATCH (txn:Transaccion {id: row.transaccion_id})
CREATE (cta)-[:DESTINO_DE]->(txn);
```

## Consultas de Ejemplo para Detectar Fraude

### 1. Encontrar dispositivos compartidos entre múltiples clientes
```cypher
MATCH (c1:Cliente)-[:USA]->(d:Dispositivo)<-[:USA]-(c2:Cliente)
WHERE c1.id < c2.id
RETURN c1.nombre, c2.nombre, d.imei, d.tipo
```

### 2. Detectar transacciones desde IPs de alto riesgo
```cypher
MATCH (ip:IP)-[:ORIGEN_DE]->(txn:Transaccion)<-[:REALIZA]-(cta:Cuenta)<-[:POSEE]-(c:Cliente)
WHERE ip.riesgo = 'Alto'
RETURN c.nombre, txn.importe, txn.fechaHora, ip.direccion, ip.pais
ORDER BY txn.importe DESC
```

### 3. Identificar transferencias nocturnas de alto importe
```cypher
MATCH (cta:Cuenta)-[:REALIZA]->(txn:Transaccion)
WHERE txn.tipo = 'Transferencia' 
  AND txn.importe > 1000 
  AND txn.fechaHora.hour >= 22 OR txn.fechaHora.hour <= 5
RETURN cta.id, txn.id, txn.importe, txn.fechaHora
ORDER BY txn.fechaHora
```

### 4. Buscar redes de clientes conectados por dispositivos e IPs
```cypher
MATCH path = (c1:Cliente)-[:USA]->(:Dispositivo)<-[:USA]-(c2:Cliente)
MATCH (c1)-[:POSEE]->(:Cuenta)-[:REALIZA]->(:Transaccion)<-[:ORIGEN_DE]-(ip:IP)
MATCH (c2)-[:POSEE]->(:Cuenta)-[:REALIZA]->(:Transaccion)<-[:ORIGEN_DE]-(ip)
WHERE ip.riesgo = 'Alto'
RETURN c1.nombre, c2.nombre, ip.direccion, ip.pais
```

### 5. Detectar clientes con múltiples cuentas y actividad sospechosa
```cypher
MATCH (c:Cliente)-[:POSEE]->(cta:Cuenta)
WITH c, count(cta) as numCuentas
WHERE numCuentas > 1
MATCH (c)-[:POSEE]->(cta)-[:REALIZA]->(txn:Transaccion)<-[:ORIGEN_DE]-(ip:IP)
WHERE ip.riesgo IN ['Alto', 'Medio']
RETURN c.nombre, numCuentas, collect(DISTINCT ip.pais) as paises
---

# PARTE 2: PRÁCTICA CON NEO4J

## Ejercicio 1: Generación de Datasets ✅

**Metodología utilizada**: Los datasets han sido generados manualmente siguiendo estas directrices:

### Datos Base
- **Nombres y apellidos**: Generados manualmente con nombres españoles comunes
- **DNIs**: Formato español válido (8 dígitos + letra)
- **IBANs**: Estructura válida española (ES + 22 dígitos)
- **Fechas**: Distribuidas entre 2018-2023 para dar realismo
- **IMEIs**: Formato válido de 15 dígitos
- **IPs**: Direcciones IPv4 reales asociadas a países específicos

### Patrones de Fraude Implementados

He simulado los 7 casos de uso del apartado 2:

#### A. Dispositivos Compartidos
- **Clientes**: CLI006, CLI009, CLI010
- **Dispositivo**: 356789012345682
- **Descripción**: Tres clientes diferentes usan el mismo dispositivo físico, indicativo de fraude organizado

#### B. IPs Compartidas y de Alto Riesgo
- **IP Rusa**: 185.220.101.23 (usada por CLI009 en TXN00015, TXN00016, TXN00024, TXN00035, TXN00036)
- **IP Rumana**: 46.183.219.90 (usada por CLI006 en TXN00008, TXN00009, TXN00031)
- **IP China**: 103.45.78.234 (usada por CLI012 en TXN00038)
- **IP Holandesa**: 37.15.89.123 (usada en múltiples transacciones - riesgo medio)

#### C. Tarjetas en Múltiples Cuentas
Simulado mediante cuentas asociadas al mismo cliente pero con patrones sospechosos de uso

#### D. Cuentas Mula (Money Mule)
- **Red de transferencias**: 
  - TXN00006: CTA006 → CTA001 (1500€)
  - TXN00011: CTA009 → CTA005 (2800€)
  - TXN00022: CTA006 → CTA012 (4200€)
  - Cadenas de transferencias entre cuentas relacionadas

#### E. Identidad Sintética
- CLI006, CLI009, CLI010 comparten el dispositivo 356789012345682
- Múltiples cuentas por cliente (CLI006: 2 cuentas, CLI009: 2 cuentas, CLI012: 2 cuentas)

#### F. Transacciones Rápidas/Encadenadas
- **TXN00008** (22:30:15) → **TXN00009** (23:05:40): 35 minutos entre transacciones desde IP rumana
- **TXN00015** (03:15:55) → **TXN00016** (03:25:10): 9 minutos entre transacciones desde IP rusa
- **TXN00035** (02:45:30) → **TXN00036** (03:10:45): 25 minutos entre transacciones desde IP rusa

#### G. Patrones Temporales Sospechosos
- Múltiples transacciones en horario nocturno (02:00-03:00, 22:00-23:59)
- Transferencias de alto importe fuera de horario laboral

### Herramientas Utilizadas
- **Generación manual**: Todos los datos han sido creados desde cero sin usar repositorios externos
- **Validación de formatos**: IBANs, DNIs e IMEIs con estructura correcta
- **Geolocalización**: IPs asociadas a países con diferentes niveles de riesgo según estadísticas reales de fraude

---

## Ejercicio 2: Importación de Nodos

### 2.1 Importación con la Herramienta Gráfica de Neo4j

#### Paso 1: Preparar los archivos CSV
1. Copia todos los archivos CSV a una carpeta accesible
2. Si usas **Neo4j Desktop**, colócalos en la carpeta `import` del proyecto:
   - Windows: `C:\Users\[TuUsuario]\.Neo4jDesktop\relate-data\dbmss\dbms-[id]\import\`
   - Mac: `~/Library/Application Support/Neo4j Desktop/Application/relate-data/dbmss/dbms-[id]/import/`

3. Si usas **Neo4j AuraDB**, prepáralos para subirlos desde la interfaz web

#### Paso 2: Usar la herramienta de importación

1. **Abrir Neo4j Browser** y conectarte a tu base de datos
2. **Opción A - Neo4j Desktop**:
   - En el menú superior, busca "Import" o "Data Importer"
   - Arrastra los archivos CSV o selecciónalos
   
3. **Opción B - Interfaz de importación visual**:
   - Haz clic en el botón de importación
   - Selecciona "Add Data Source"
   - Sube o selecciona cada CSV

4. **Configurar el mapeo**:
   - Para `clientes.csv`: 
     - Label: `Cliente`
     - ID Property: `id`
     - Properties: nombre, dni, fechaAlta
   - Para `dispositivos.csv`:
     - Label: `Dispositivo`
     - ID Property: `imei`
     - Properties: tipo, SO
   - Repite para todos los nodos

5. **Ejecutar la importación**

#### Notas sobre la herramienta gráfica:
- ✅ Ventajas: Interfaz visual, fácil de usar, no requiere código
- ⚠️ Limitaciones: No permite crear constraints automáticamente, menos control fino

### 2.2 Importación con Cypher (LOAD CSV) - RECOMENDADO

Esta es la forma profesional y recomendada para el caso práctico. Ver archivo `importar_nodos.cypher`

#### Script completo con Constraints e Índices

```cypher
// ============================================
// PASO 1: CREAR CONSTRAINTS (CLAVES PRIMARIAS)
// ============================================

// Constraint para Clientes
CREATE CONSTRAINT cliente_id_unique IF NOT EXISTS
FOR (c:Cliente) REQUIRE c.id IS UNIQUE;

// Constraint para Dispositivos
CREATE CONSTRAINT dispositivo_imei_unique IF NOT EXISTS
FOR (d:Dispositivo) REQUIRE d.imei IS UNIQUE;

// Constraint para Tarjetas
CREATE CONSTRAINT tarjeta_numero_unique IF NOT EXISTS
FOR (t:Tarjeta) REQUIRE t.numero IS UNIQUE;

// Constraint para Cuentas
CREATE CONSTRAINT cuenta_id_unique IF NOT EXISTS
FOR (c:Cuenta) REQUIRE c.id IS UNIQUE;

// Constraint para Transacciones
CREATE CONSTRAINT transaccion_id_unique IF NOT EXISTS
FOR (t:Transaccion) REQUIRE t.id IS UNIQUE;

// Constraint para IPs
CREATE CONSTRAINT ip_direccion_unique IF NOT EXISTS
FOR (i:IP) REQUIRE i.direccion IS UNIQUE;

// ============================================
// PASO 2: CREAR ÍNDICES ADICIONALES
// ============================================

// Índice para DNI de clientes (búsquedas frecuentes)
CREATE INDEX cliente_dni_index IF NOT EXISTS
FOR (c:Cliente) ON (c.dni);

// Índice para IBAN de cuentas
CREATE INDEX cuenta_iban_index IF NOT EXISTS
FOR (c:Cuenta) ON (c.iban);

// Índice compuesto para transacciones por fecha y estado
CREATE INDEX transaccion_fecha_estado_index IF NOT EXISTS
FOR (t:Transaccion) ON (t.estado, t.fechaHora);

// Índice para IPs de alto riesgo
CREATE INDEX ip_riesgo_index IF NOT EXISTS
FOR (i:IP) ON (i.riesgo);

// Índice para tipo de dispositivo
CREATE INDEX dispositivo_tipo_index IF NOT EXISTS
FOR (d:Dispositivo) ON (d.tipo);

// ============================================
// PASO 3: IMPORTAR NODOS - CLIENTES
// ============================================

LOAD CSV WITH HEADERS FROM 'file:///clientes.csv' AS row
CREATE (:Cliente {
  id: row.id,
  nombre: row.nombre,
  dni: row.dni,
  fechaAlta: date(row.fechaAlta)
});

// Verificar importación
MATCH (c:Cliente) RETURN count(c) as totalClientes;

// ============================================
// PASO 4: IMPORTAR NODOS - DISPOSITIVOS
// ============================================

LOAD CSV WITH HEADERS FROM 'file:///dispositivos.csv' AS row
CREATE (:Dispositivo {
  imei: row.imei,
  tipo: row.tipo,
  SO: row.SO
});

// Verificar
MATCH (d:Dispositivo) RETURN count(d) as totalDispositivos;

// ============================================
// PASO 5: IMPORTAR NODOS - TARJETAS
// ============================================

LOAD CSV WITH HEADERS FROM 'file:///tarjetas.csv' AS row
CREATE (:Tarjeta {
  numero: row.numero,
  tipo: row.tipo,
  marca: row.marca,
  fechaCaducidad: date(row.fechaCaducidad)
});

// Verificar
MATCH (t:Tarjeta) RETURN count(t) as totalTarjetas;

// ============================================
// PASO 6: IMPORTAR NODOS - CUENTAS
// ============================================

LOAD CSV WITH HEADERS FROM 'file:///cuentas.csv' AS row
CREATE (:Cuenta {
  id: row.id,
  iban: row.iban,
  tipo: row.tipo,
  fechaApertura: date(row.fechaApertura)
});

// Verificar
MATCH (c:Cuenta) RETURN count(c) as totalCuentas;

// ============================================
// PASO 7: IMPORTAR NODOS - TRANSACCIONES
// ============================================

LOAD CSV WITH HEADERS FROM 'file:///transacciones.csv' AS row
CREATE (:Transaccion {
  id: row.id,
  importe: toFloat(row.importe),
  fechaHora: datetime(row.fechaHora),
  tipo: row.tipo,
  estado: row.estado
});

// Verificar
MATCH (t:Transaccion) RETURN count(t) as totalTransacciones;

// ============================================
// PASO 8: IMPORTAR NODOS - DIRECCIONES IP
// ============================================

LOAD CSV WITH HEADERS FROM 'file:///direcciones_ip.csv' AS row
CREATE (:IP {
  direccion: row.direccion,
  pais: row.pais,
  ciudad: row.ciudad,
  riesgo: row.riesgo
});

// Verificar
MATCH (i:IP) RETURN count(i) as totalIPs;

// ============================================
// VERIFICACIÓN FINAL DE NODOS
// ============================================

MATCH (n)
RETURN labels(n)[0] as TipoNodo, count(n) as Cantidad
ORDER BY TipoNodo;
```

### Justificación de Constraints e Índices

#### Constraints (Claves Primarias)
- **Por qué son necesarios**: Garantizan unicidad e integridad referencial
- **Beneficio**: Evitan duplicados y mejoran rendimiento en búsquedas por ID
- **Para Lucía**: Asegura que cada cliente, dispositivo y cuenta sea único

#### Índices Adicionales
1. **cliente_dni_index**: Búsquedas por DNI para verificación de identidad
2. **cuenta_iban_index**: Consultas frecuentes por IBAN en transferencias
3. **transaccion_fecha_estado_index**: Filtrado rápido de transacciones sospechosas
4. **ip_riesgo_index**: Detección rápida de operaciones desde IPs de alto riesgo
5. **dispositivo_tipo_index**: Análisis por tipo de dispositivo

---

## Ejercicio 3: Importación de Relaciones

```cypher
// ============================================
// IMPORTAR RELACIÓN: Cliente POSEE Cuenta
// ============================================

LOAD CSV WITH HEADERS FROM 'file:///relaciones_posee.csv' AS row
MATCH (c:Cliente {id: row.cliente_id})
MATCH (cta:Cuenta {id: row.cuenta_id})
CREATE (c)-[:POSEE]->(cta);

// Verificar
MATCH (:Cliente)-[r:POSEE]->(:Cuenta) RETURN count(r) as relaciones_posee;

// ============================================
// IMPORTAR RELACIÓN: Cuenta USA_TARJETA Tarjeta
// ============================================

LOAD CSV WITH HEADERS FROM 'file:///relaciones_usa_tarjeta.csv' AS row
MATCH (cta:Cuenta {id: row.cuenta_id})
MATCH (t:Tarjeta {numero: row.tarjeta_numero})
CREATE (cta)-[:USA_TARJETA]->(t);

// Verificar
MATCH (:Cuenta)-[r:USA_TARJETA]->(:Tarjeta) RETURN count(r);

// ============================================
// IMPORTAR RELACIÓN: Cuenta REALIZA Transaccion
// ============================================

LOAD CSV WITH HEADERS FROM 'file:///relaciones_realiza.csv' AS row
MATCH (cta:Cuenta {id: row.cuenta_id})
MATCH (txn:Transaccion {id: row.transaccion_id})
CREATE (cta)-[:REALIZA]->(txn);

// Verificar
MATCH (:Cuenta)-[r:REALIZA]->(:Transaccion) RETURN count(r);

// ============================================
// IMPORTAR RELACIÓN: Cliente USA Dispositivo
// ============================================

LOAD CSV WITH HEADERS FROM 'file:///relaciones_usa_dispositivo.csv' AS row
MATCH (c:Cliente {id: row.cliente_id})
MATCH (d:Dispositivo {imei: row.dispositivo_imei})
CREATE (c)-[:USA]->(d);

// Verificar
MATCH (:Cliente)-[r:USA]->(:Dispositivo) RETURN count(r);

// ============================================
// IMPORTAR RELACIÓN: Dispositivo USADO_EN Transaccion
// ============================================

LOAD CSV WITH HEADERS FROM 'file:///relaciones_usado_en.csv' AS row
MATCH (d:Dispositivo {imei: row.dispositivo_imei})
MATCH (txn:Transaccion {id: row.transaccion_id})
CREATE (d)-[:USADO_EN]->(txn);

// Verificar
MATCH (:Dispositivo)-[r:USADO_EN]->(:Transaccion) RETURN count(r);

// ============================================
// IMPORTAR RELACIÓN: IP ORIGEN_DE Transaccion
// ============================================

LOAD CSV WITH HEADERS FROM 'file:///relaciones_origen_de.csv' AS row
MATCH (ip:IP {direccion: row.ip_direccion})
MATCH (txn:Transaccion {id: row.transaccion_id})
CREATE (ip)-[:ORIGEN_DE]->(txn);

// Verificar
MATCH (:IP)-[r:ORIGEN_DE]->(:Transaccion) RETURN count(r);

// ============================================
// IMPORTAR RELACIÓN: Cuenta DESTINO_DE Transaccion
// ============================================

LOAD CSV WITH HEADERS FROM 'file:///relaciones_destino_de.csv' AS row
MATCH (cta:Cuenta {id: row.cuenta_id})
MATCH (txn:Transaccion {id: row.transaccion_id})
CREATE (cta)-[:DESTINO_DE]->(txn);

// Verificar
MATCH (:Cuenta)-[r:DESTINO_DE]->(:Transaccion) RETURN count(r);

// ============================================
// VERIFICACIÓN FINAL DE RELACIONES
// ============================================

MATCH ()-[r]->()
RETURN type(r) as TipoRelacion, count(r) as Cantidad
ORDER BY Cantidad DESC;

// Estadísticas completas del grafo
CALL db.stats.retrieve('GRAPH COUNTS');
```

---

## Ejercicio 4: Consultas Cypher para Detectar Fraude

### A. Detectar Dispositivos Compartidos (Patrón de Fraude Organizado)

```cypher
// Encontrar dispositivos usados por múltiples clientes
MATCH (c1:Cliente)-[:USA]->(d:Dispositivo)<-[:USA]-(c2:Cliente)
WHERE c1.id < c2.id
RETURN 
  c1.nombre as Cliente1,
  c2.nombre as Cliente2,
  d.imei as DispositivoCompartido,
  d.tipo as TipoDispositivo,
  d.SO as SistemaOperativo
ORDER BY DispositivoCompartido;

// Análisis detallado: ver todas las transacciones desde dispositivos compartidos
MATCH (c1:Cliente)-[:USA]->(d:Dispositivo)<-[:USA]-(c2:Cliente)
WHERE c1.id < c2.id
MATCH (d)-[:USADO_EN]->(txn:Transaccion)
MATCH (cta:Cuenta)-[:REALIZA]->(txn)
RETURN 
  d.imei as Dispositivo,
  collect(DISTINCT c1.nombre + ', ' + c2.nombre) as ClientesSospechosos,
  count(txn) as NumeroTransacciones,
  sum(txn.importe) as ImporteTotal,
  collect(txn.id) as TransaccionesIds
ORDER BY ImporteTotal DESC;
```

**Resultado esperado**: CLI006, CLI009, CLI010 compartiendo dispositivo 356789012345682

---

### B. Detectar IPs Compartidas y de Alto Riesgo

```cypher
// Transacciones desde IPs de alto riesgo
MATCH (ip:IP)-[:ORIGEN_DE]->(txn:Transaccion)<-[:REALIZA]-(cta:Cuenta)<-[:POSEE]-(c:Cliente)
WHERE ip.riesgo = 'Alto'
RETURN 
  ip.direccion as IP,
  ip.pais as Pais,
  ip.ciudad as Ciudad,
  c.nombre as Cliente,
  cta.id as Cuenta,
  txn.id as Transaccion,
  txn.importe as Importe,
  txn.fechaHora as FechaHora,
  txn.estado as Estado
ORDER BY txn.importe DESC;

// IPs usadas por múltiples clientes (posible VPN/bot)
MATCH (ip:IP)-[:ORIGEN_DE]->(txn:Transaccion)<-[:REALIZA]-(cta:Cuenta)<-[:POSEE]-(c:Cliente)
WITH ip, collect(DISTINCT c) as clientes, count(txn) as numTransacciones
WHERE size(clientes) > 1
RETURN 
  ip.direccion as IP,
  ip.pais as Pais,
  ip.riesgo as NivelRiesgo,
  [cliente IN clientes | cliente.nombre] as ClientesAfectados,
  numTransacciones as TotalTransacciones
ORDER BY numTransacciones DESC;
```

**Resultado esperado**: IPs de Rumanía, Rusia y China con múltiples transacciones sospechosas

---

### C. Detectar Cuentas Mula (Money Mule) - Transferencias Encadenadas

```cypher
// Buscar cadenas de transferencias entre cuentas
MATCH path = (origen:Cuenta)-[:REALIZA]->(t1:Transaccion)-[:DESTINO_DE]->(intermedia:Cuenta)
             -[:REALIZA]->(t2:Transaccion)-[:DESTINO_DE]->(destino:Cuenta)
WHERE t1.tipo = 'Transferencia' AND t2.tipo = 'Transferencia'
  AND duration.between(t1.fechaHora, t2.fechaHora).hours < 24
RETURN 
  origen.id as CuentaOrigen,
  intermedia.id as CuentaMula,
  destino.id as CuentaDestino,
  t1.importe as PrimerImporte,
  t2.importe as SegundoImporte,
  t1.fechaHora as FechaPrimera,
  t2.fechaHora as FechaSegunda;

// Cuentas que reciben muchas transferencias pero no hacen operaciones propias
MATCH (cta:Cuenta)-[:DESTINO_DE]->(txn:Transaccion)
WHERE txn.tipo = 'Transferencia'
WITH cta, count(txn) as transferenciasRecibidas
WHERE transferenciasRecibidas >= 2
MATCH (cta)-[:REALIZA]->(txnSalida:Transaccion)
WHERE txnSalida.tipo IN ['Compra', 'Retirada']
WITH cta, transferenciasRecibidas, count(txnSalida) as operacionesLegitimas
WHERE operacionesLegitimas = 0 OR transferenciasRecibidas > operacionesLegitimas * 3
RETURN 
  cta.id as CuentaSospechosa,
  cta.iban as IBAN,
  transferenciasRecibidas as TransferenciasEntrada,
  operacionesLegitimas as OperacionesSalida
ORDER BY transferenciasRecibidas DESC;
```

---

### D. Detectar Identidad Sintética (Datos Compartidos)

```cypher
// Clientes que comparten dispositivos (identidad sintética)
MATCH (c:Cliente)-[:USA]->(d:Dispositivo)
WITH d, collect(c) as clientes
WHERE size(clientes) > 1
MATCH (cliente:Cliente)-[:USA]->(d)
MATCH (cliente)-[:POSEE]->(cta:Cuenta)
RETURN 
  d.imei as DispositivoCompartido,
  d.tipo as Tipo,
  collect(DISTINCT cliente.nombre) as ClientesSospechosos,
  collect(DISTINCT cliente.dni) as DNIs,
  collect(DISTINCT cta.id) as CuentasRelacionadas,
  size(collect(DISTINCT cliente)) as NumeroClientes
ORDER BY NumeroClientes DESC;
```

---

### E. Detectar Transacciones Rápidas/Encadenadas

```cypher
// Transacciones en horario nocturno (22:00 - 05:00)
MATCH (cta:Cuenta)-[:REALIZA]->(txn:Transaccion)<-[:ORIGEN_DE]-(ip:IP)
WHERE (txn.fechaHora.hour >= 22 OR txn.fechaHora.hour <= 5)
  AND txn.tipo = 'Transferencia'
  AND txn.importe > 1000
MATCH (cta)<-[:POSEE]-(c:Cliente)
RETURN 
  c.nombre as Cliente,
  cta.id as Cuenta,
  txn.id as Transaccion,
  txn.importe as Importe,
  txn.fechaHora as Hora,
  ip.direccion as IP,
  ip.pais as Pais,
  ip.riesgo as RiesgoIP
ORDER BY txn.fechaHora;

// Transacciones consecutivas desde la misma IP en menos de 30 minutos
MATCH (ip:IP)-[:ORIGEN_DE]->(t1:Transaccion)
MATCH (ip)-[:ORIGEN_DE]->(t2:Transaccion)
WHERE t1.id < t2.id
  AND duration.between(t1.fechaHora, t2.fechaHora).minutes < 30
  AND t1.tipo = 'Transferencia' AND t2.tipo = 'Transferencia'
RETURN 
  ip.direccion as IP,
  ip.pais as Pais,
  t1.id as Transaccion1,
  t2.id as Transaccion2,
  t1.importe as Importe1,
  t2.importe as Importe2,
  t1.fechaHora as Hora1,
  t2.fechaHora as Hora2,
  duration.between(t1.fechaHora, t2.fechaHora).minutes as MinutosEntre
ORDER BY MinutosEntre;
```

---

### F. Detectar Intentos Fallidos Seguidos de Éxito (Patrón de Prueba-Error)

```cypher
// Transacciones fallidas seguidas de éxito desde la misma IP
MATCH (ip:IP)-[:ORIGEN_DE]->(t1:Transaccion)
MATCH (ip)-[:ORIGEN_DE]->(t2:Transaccion)
WHERE t1.estado = 'Fallida' 
  AND t2.estado = 'Aprobada'
  AND t1.fechaHora < t2.fechaHora
  AND duration.between(t1.fechaHora, t2.fechaHora).hours < 2
MATCH (cta1:Cuenta)-[:REALIZA]->(t1)
MATCH (cta2:Cuenta)-[:REALIZA]->(t2)
RETURN 
  ip.direccion as IP,
  ip.pais as Pais,
  t1.id as TransaccionFallida,
  t2.id as TransaccionExitosa,
  t1.importe as ImporteFallido,
  t2.importe as ImporteExitoso,
  cta1.id as CuentaInvolucrada1,
  cta2.id as CuentaInvolucrada2;
```

---

### G. Dashboard de Riesgo - Vista Completa de Red Fraudulenta

```cypher
// Análisis completo de la red de fraude
MATCH (c:Cliente)-[:USA]->(d:Dispositivo)-[:USADO_EN]->(txn:Transaccion)
        <-[:ORIGEN_DE]-(ip:IP)
WHERE ip.riesgo IN ['Alto', 'Medio']
   OR d.imei IN ['356789012345682'] // Dispositivo conocido como compartido
MATCH (c)-[:POSEE]->(cta:Cuenta)-[:REALIZA]->(txn)
OPTIONAL MATCH (txn)-[:DESTINO_DE]->(ctaDestino:Cuenta)
RETURN 
  c.nombre as Cliente,
  c.dni as DNI,
  collect(DISTINCT d.imei) as Dispositivos,
  collect(DISTINCT cta.id) as Cuentas,
  collect(DISTINCT ip.direccion + ' (' + ip.pais + ')') as IPsUsadas,
  count(DISTINCT txn) as NumTransacciones,
  sum(txn.importe) as ImporteTotal,
  collect(DISTINCT txn.estado) as EstadosTransacciones,
  max(ip.riesgo) as RiesgoMaximo
ORDER BY ImporteTotal DESC;
```

---

## Ejercicio 5: Añadir Nuevos Datos con Cypher

```cypher
// ============================================
// AÑADIR NUEVOS CLIENTES
// ============================================

CREATE (c1:Cliente {
  id: 'CLI016',
  nombre: 'Roberto Vázquez Luna',
  dni: '66789012P',
  fechaAlta: date('2023-09-15')
});

CREATE (c2:Cliente {
  id: 'CLI017',
  nombre: 'Patricia Domínguez Ramos',
  dni: '77890123Q',
  fechaAlta: date('2023-10-20')
});

// ============================================
// AÑADIR NUEVOS DISPOSITIVOS
// ============================================

CREATE (d1:Dispositivo {
  imei: '356789012345690',
  tipo: 'Móvil',
  SO: 'Android'
});

CREATE (d2:Dispositivo {
  imei: '356789012345691',
  tipo: 'Tablet',
  SO: 'iOS'
});

// ============================================
// AÑADIR NUEVAS CUENTAS
// ============================================

CREATE (cta1:Cuenta {
  id: 'CTA019',
  iban: 'ES5620809876543210987654',
  tipo: 'Corriente',
  fechaApertura: date('2023-09-15')
});

CREATE (cta2:Cuenta {
  id: 'CTA020',
  iban: 'ES7721001234567890123456',
  tipo: 'Ahorro',
  fechaApertura: date('2023-10-20')
});

// ============================================
// AÑADIR NUEVAS TARJETAS
// ============================================

CREATE (t1:Tarjeta {
  numero: '4024********2345',
  tipo: 'Débito',
  marca: 'VISA',
  fechaCaducidad: date('2027-11-30')
});

CREATE (t2:Tarjeta {
  numero: '5167********6789',
  tipo: 'Crédito',
  marca: 'Mastercard',
  fechaCaducidad: date('2028-08-31')
});

// ============================================
// AÑADIR NUEVAS IPS
// ============================================

CREATE (ip1:IP {
  direccion: '198.51.100.89',
  pais: 'Nigeria',
  ciudad: 'Lagos',
  riesgo: 'Alto'
});

CREATE (ip2:IP {
  direccion: '89.45.123.67',
  pais: 'España',
  ciudad: 'Valencia',
  riesgo: 'Bajo'
});

// ============================================
// AÑADIR NUEVAS TRANSACCIONES
// ============================================

CREATE (txn1:Transaccion {
  id: 'TXN00041',
  importe: 3500.00,
  fechaHora: datetime('2024-12-17T02:15:30'),
  tipo: 'Transferencia',
  estado: 'Aprobada'
});

CREATE (txn2:Transaccion {
  id: 'TXN00042',
  importe: 156.75,
  fechaHora: datetime('2024-12-17T10:30:45'),
  tipo: 'Compra',
  estado: 'Aprobada'
});

CREATE (txn3:Transaccion {
  id: 'TXN00043',
  importe: 8500.00,
  fechaHora: datetime('2024-12-17T03:45:20'),
  tipo: 'Transferencia',
  estado: 'Pendiente'
});

// ============================================
// CREAR RELACIONES PARA LOS NUEVOS NODOS
// ============================================

// CLI016 posee CTA019
MATCH (c:Cliente {id: 'CLI016'})
MATCH (cta:Cuenta {id: 'CTA019'})
CREATE (c)-[:POSEE]->(cta);

// CLI017 posee CTA020
MATCH (c:Cliente {id: 'CLI017'})
MATCH (cta:Cuenta {id: 'CTA020'})
CREATE (c)-[:POSEE]->(cta);

// CTA019 usa tarjeta
MATCH (cta:Cuenta {id: 'CTA019'})
MATCH (t:Tarjeta {numero: '4024********2345'})
CREATE (cta)-[:USA_TARJETA]->(t);

// CTA020 usa tarjeta
MATCH (cta:Cuenta {id: 'CTA020'})
MATCH (t:Tarjeta {numero: '5167********6789'})
CREATE (cta)-[:USA_TARJETA]->(t);

// CLI016 usa dispositivo nuevo
MATCH (c:Cliente {id: 'CLI016'})
MATCH (d:Dispositivo {imei: '356789012345690'})
CREATE (c)-[:USA]->(d);

// CLI017 usa dispositivo nuevo
MATCH (c:Cliente {id: 'CLI017'})
MATCH (d:Dispositivo {imei: '356789012345691'})
CREATE (c)-[:USA]->(d);

// PATRÓN DE FRAUDE: CLI016 también usa el dispositivo compartido sospechoso
MATCH (c:Cliente {id: 'CLI016'})
MATCH (d:Dispositivo {imei: '356789012345682'}) // Dispositivo compartido conocido
CREATE (c)-[:USA]->(d);

// CTA019 realiza transacción sospechosa nocturna
MATCH (cta:Cuenta {id: 'CTA019'})
MATCH (txn:Transaccion {id: 'TXN00041'})
CREATE (cta)-[:REALIZA]->(txn);

// CTA020 realiza compra normal
MATCH (cta:Cuenta {id: 'CTA020'})
MATCH (txn:Transaccion {id: 'TXN00042'})
CREATE (cta)-[:REALIZA]->(txn);

// CTA019 realiza otra transferencia sospechosa
MATCH (cta:Cuenta {id: 'CTA019'})
MATCH (txn:Transaccion {id: 'TXN00043'})
CREATE (cta)-[:REALIZA]->(txn);

// Dispositivos usados en transacciones
MATCH (d:Dispositivo {imei: '356789012345682'})
MATCH (txn:Transaccion {id: 'TXN00041'})
CREATE (d)-[:USADO_EN]->(txn);

MATCH (d:Dispositivo {imei: '356789012345691'})
MATCH (txn:Transaccion {id: 'TXN00042'})
CREATE (d)-[:USADO_EN]->(txn);

MATCH (d:Dispositivo {imei: '356789012345682'})
MATCH (txn:Transaccion {id: 'TXN00043'})
CREATE (d)-[:USADO_EN]->(txn);

// IPs de origen
MATCH (ip:IP {direccion: '198.51.100.89'})
MATCH (txn:Transaccion {id: 'TXN00041'})
CREATE (ip)-[:ORIGEN_DE]->(txn);

MATCH (ip:IP {direccion: '89.45.123.67'})
MATCH (txn:Transaccion {id: 'TXN00042'})
CREATE (ip)-[:ORIGEN_DE]->(txn);

MATCH (ip:IP {direccion: '198.51.100.89'})
MATCH (txn:Transaccion {id: 'TXN00043'})
CREATE (ip)-[:ORIGEN_DE]->(txn);

// Cuenta destino para transferencias
MATCH (cta:Cuenta {id: 'CTA001'}) // Transferencia a cuenta existente
MATCH (txn:Transaccion {id: 'TXN00041'})
CREATE (cta)-[:DESTINO_DE]->(txn);

MATCH (cta:Cuenta {id: 'CTA006'}) // Otra transferencia sospechosa
MATCH (txn:Transaccion {id: 'TXN00043'})
CREATE (cta)-[:DESTINO_DE]->(txn);

// ============================================
// VERIFICAR LOS NUEVOS DATOS
// ============================================

// Verificar que CLI016 está conectado a la red de fraude
MATCH (c:Cliente {id: 'CLI016'})-[:USA]->(d:Dispositivo)<-[:USA]-(otros:Cliente)
RETURN c.nombre as NuevoCliente, 
       collect(otros.nombre) as ClientesRelacionados,
       d.imei as DispositivoCompartido;

// Ver todas las transacciones del nuevo cliente
MATCH (c:Cliente {id: 'CLI016'})-[:POSEE]->(cta:Cuenta)-[:REALIZA]->(txn:Transaccion)
MATCH (ip:IP)-[:ORIGEN_DE]->(txn)
RETURN c.nombre, cta.id, txn.id, txn.importe, txn.fechaHora, 
       ip.direccion, ip.pais, ip.riesgo;
```

### Explicación de los Nuevos Datos

**Patrón añadido**: 
- CLI016 (Roberto Vázquez Luna) es un **nuevo cliente fraudulento** que se une a la red existente
- Usa el dispositivo compartido conocido (356789012345682) junto con CLI006, CLI009 y CLI010
- Realiza transacciones desde IP de Nigeria (alto riesgo) en horario nocturno
- Sus transferencias van hacia cuentas ya identificadas como sospechosas (CTA001, CTA006)
- CLI017 (Patricia Domínguez Ramos) es un cliente legítimo para contraste

---

## Resumen de Archivos Generados

### Archivos CSV (ya creados):
1. ✅ clientes.csv
2. ✅ dispositivos.csv
3. ✅ tarjetas.csv
4. ✅ cuentas.csv
5. ✅ transacciones.csv
6. ✅ direcciones_ip.csv
7. ✅ relaciones_posee.csv
8. ✅ relaciones_usa_tarjeta.csv
9. ✅ relaciones_realiza.csv
10. ✅ relaciones_usa_dispositivo.csv
11. ✅ relaciones_usado_en.csv
12. ✅ relaciones_origen_de.csv
13. ✅ relaciones_destino_de.csv

### Scripts Cypher adicionales:
Ver archivos `importar_nodos.cypher`, `importar_relaciones.cypher`, `consultas_fraude.cypher` y `nuevos_datos.cypher`

---
4. Experimenta creando tus propias consultas de detección
5. Visualiza el grafo completo para entender las relaciones

## Notas Importantes

- Todos los datos son ficticios y generados específicamente para este ejercicio
- Los patrones de fraude están simplificados para facilitar el aprendizaje
- En un entorno real, los patrones serían más complejos y sutiles
- Las IPs, IBANs y números de tarjeta son ficticios pero siguen formatos válidos