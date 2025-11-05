# Sistema de Control Financiero y Gestión de Préstamos/Inversiones

## 1. DESCRIPCIÓN GENERAL

Sistema web desarrollado en Symfony para gestionar ingresos mensuales provenientes de cuotas de venta de propiedad, controlar préstamos internos con intereses capitalizables, gestionar inversiones externas (Mercado Pago, fondos mutuos, depósitos a plazo), y comparar rentabilidad entre diferentes opciones.

**Objetivo:** Maximizar el rendimiento del capital mediante préstamos internos con intereses o inversiones externas, manteniendo control detallado, proyecciones financieras y comparativas de rentabilidad.

**Contexto:** Los ingresos mensuales se pueden:
1. Prestar a personas con interés (genera intereses como ingreso)
2. Invertir en instrumentos financieros (genera rendimientos reales)
3. Mantener disponible (sin rendimiento)

El sistema debe permitir gestionar ambas opciones y compararlas.

---

## 2. STACK TECNOLÓGICO

- **Framework:** Symfony 7.x
- **ORM:** Doctrine
- **Base de datos:** PostgreSQL (o MySQL)
- **Frontend:** Twig + Bootstrap 5
- **Autenticación:** Symfony Security Component
- **Idioma:** Español (interfaz, mensajes, validaciones)
- **Moneda:** Peso chileno (CLP) con formato: $1.234.567
- **Timezone:** America/Santiago

---

## 3. ENTIDADES Y MODELO DE DATOS

### 3.1 Usuario (User)
```
- id
- email (unique)
- password (hashed)
- nombre
- rol: ROLE_ADMIN, ROLE_USER (para futura implementación de permisos)
- activo (boolean)
- created_at
- updated_at
```

### 3.2 Categoría (Category)
```
- id
- nombre
- descripción
- tipo: INGRESO, EGRESO, AMBOS
- activa (boolean)
- created_at
- updated_at
```

### 3.3 Persona (Person)
```
- id
- nombre_completo
- rut (opcional)
- email (opcional)
- teléfono (opcional)
- notas
- activa (boolean)
- created_at
- updated_at
```

### 3.4 Movimiento (Transaction)
```
- id
- fecha
- tipo: INGRESO, EGRESO
- monto
- glosa
- category_id (FK)
- person_id (FK, nullable)
- es_prestamo (boolean) - si es egreso tipo préstamo
- es_inversion (boolean) - si es egreso tipo inversión externa
- loan_id (FK, nullable) - referencia al préstamo si aplica
- investment_position_id (FK, nullable) - referencia a la inversión si aplica
- adjuntos (relación a archivos)
- notas
- created_by (FK User)
- created_at
- updated_at
```

### 3.5 Préstamo (Loan)
```
- id
- person_id (FK)
- monto_inicial
- saldo_actual (calculado)
- fecha_inicio
- fecha_cierre (nullable)
- estado: ACTIVO, PAGADO, PARCIALMENTE_PAGADO
- glosa
- category_id (FK)
- notas
- created_by (FK User)
- created_at
- updated_at
```

### 3.6 Tasa de Interés de Préstamo (LoanInterestRate)
```
- id
- loan_id (FK, nullable) - si es específica del préstamo
- person_id (FK, nullable) - si es específica de la persona
- es_global (boolean) - si es tasa por defecto
- porcentaje_mensual (decimal)
- fecha_vigencia_desde
- fecha_vigencia_hasta (nullable)
- activa (boolean)
- notas
- created_by (FK User)
- created_at
- updated_at
```

### 3.7 Historial de Tasas de Préstamo (LoanInterestRateHistory)
```
- id
- loan_interest_rate_id (FK)
- porcentaje_anterior
- porcentaje_nuevo
- fecha_cambio
- motivo
- changed_by (FK User)
- created_at
```

### 3.8 Abono/Devolución de Préstamo (LoanPayment)
```
- id
- loan_id (FK)
- fecha_abono
- monto_abonado
- interes_acumulado (calculado al momento del abono)
- capital_amortizado (calculado)
- saldo_restante (calculado)
- notas
- created_by (FK User)
- created_at
- updated_at
```

### 3.9 Cálculo de Intereses de Préstamo (LoanInterestCalculation)
```
- id
- loan_id (FK)
- fecha_calculo
- fecha_desde
- fecha_hasta
- saldo_base
- tasa_aplicada (porcentaje)
- dias_transcurridos
- interes_calculado
- capitalizado (boolean) - si se sumó al capital
- notas
- created_by (FK User)
- created_at
```

### 3.10 Tipo de Inversión (AlternativeInvestment)
**Catálogo de instrumentos de inversión disponibles**
```
- id
- nombre (ej: "Mercado Pago", "Fondo Mutuo Santander", "Depósito a Plazo Banco Chile")
- tipo: CUENTA_AHORRO, FONDO_MUTUO, DEPOSITO_PLAZO, ACCION, OTRO
- descripción
- tasa_referencia_anual (porcentaje) - tasa aproximada para referencia
- activa (boolean)
- notas
- created_at
- updated_at
```

### 3.11 Posición de Inversión (InvestmentPosition)
**Dinero real invertido en un instrumento financiero**
```
- id
- alternative_investment_id (FK) - tipo de inversión
- monto_inicial
- saldo_actual (monto actual invertido, puede cambiar con aportes/retiros)
- fecha_inicio
- fecha_cierre (nullable)
- estado: ACTIVA, CERRADA, PARCIALMENTE_LIQUIDADA
- glosa
- category_id (FK)
- notas
- created_by (FK User)
- created_at
- updated_at
```

### 3.12 Tasa de Rendimiento de Inversión (InvestmentRate)
**Tasa real de rendimiento para una posición de inversión**
```
- id
- investment_position_id (FK)
- tasa_anual (porcentaje) - puede diferir de la tasa referencia
- fecha_vigencia_desde
- fecha_vigencia_hasta (nullable)
- activa (boolean)
- notas
- created_by (FK User)
- created_at
- updated_at
```

### 3.13 Historial de Tasas de Inversión (InvestmentRateHistory)
```
- id
- investment_rate_id (FK)
- tasa_anterior
- tasa_nueva
- fecha_cambio
- motivo
- changed_by (FK User)
- created_at
```

### 3.14 Rendimiento de Inversión (InvestmentReturn)
**Registro de rendimientos calculados y aplicados**
```
- id
- investment_position_id (FK)
- fecha_calculo
- fecha_desde
- fecha_hasta
- saldo_base
- tasa_aplicada (porcentaje anual)
- dias_transcurridos
- rendimiento_calculado
- capitalizado (boolean) - si se sumó al saldo_actual
- notas
- created_by (FK User)
- created_at
```

### 3.15 Movimiento de Inversión (InvestmentMovement)
**Aportes adicionales o retiros parciales de una inversión**
```
- id
- investment_position_id (FK)
- fecha_movimiento
- tipo: APORTE, RETIRO
- monto
- saldo_resultante
- notas
- created_by (FK User)
- created_at
- updated_at
```

### 3.16 Plantilla de Movimiento (TransactionTemplate)
```
- id
- nombre
- tipo: INGRESO, EGRESO
- monto_sugerido
- glosa
- category_id (FK)
- person_id (FK, nullable)
- es_prestamo (boolean)
- es_inversion (boolean)
- alternative_investment_id (FK, nullable) - si es plantilla de inversión
- activa (boolean)
- created_by (FK User)
- created_at
- updated_at
```

### 3.17 Recordatorio (Reminder)
```
- id
- tipo: PRESTAMO_SIN_MOVIMIENTO, INTERESES_ALTOS, INGRESO_ESPERADO, INVERSION_SIN_RENDIMIENTO
- referencia_id (id de la entidad relacionada)
- referencia_tipo (clase de la entidad: Loan, InvestmentPosition, etc.)
- mensaje
- fecha_recordatorio
- leido (boolean)
- created_at
```

### 3.18 Adjunto (Attachment)
```
- id
- transaction_id (FK, nullable)
- loan_id (FK, nullable)
- investment_position_id (FK, nullable)
- nombre_archivo
- ruta_archivo
- mime_type
- tamaño
- uploaded_by (FK User)
- created_at
```

### 3.19 Configuración (Configuration)
```
- id
- clave (unique)
- valor
- tipo: STRING, INTEGER, DECIMAL, BOOLEAN
- descripción
- updated_at
- updated_by (FK User)
```

---

## 4. FUNCIONALIDADES PRINCIPALES

### 4.1 AUTENTICACIÓN Y USUARIOS

**Login/Logout:**
- Sistema de login con email y password
- Sesiones seguras
- "Recordarme" opcional
- Recuperación de contraseña (opcional para v1)

**Gestión de usuarios:**
- CRUD de usuarios (solo ADMIN)
- Cambio de contraseña propio
- Perfil de usuario editable

**Roles (preparado para futuro):**
- ROLE_ADMIN: acceso total
- ROLE_USER: acceso de solo lectura (para padres en futuro)

### 4.2 DASHBOARD PRINCIPAL

**Indicadores principales (cards grandes):**
- **Saldo total actual**: Dinero disponible + En préstamos + En inversiones
- **Dinero disponible**: No comprometido en préstamos ni inversiones
- **Dinero en préstamos activos**: Total prestado actualmente
- **Dinero en inversiones activas**: Total invertido actualmente
- **Rendimiento total este mes**: Intereses de préstamos + Rendimientos de inversiones
- **Rendimiento total acumulado**: Histórico completo

**Comparativas:**
- "Si todo estuviera en [Mercado Pago] habrías generado $X este mes"
- "Diferencia: $Y más/menos que la mejor alternativa"

**Gráficos:**
- **Evolución del capital total** (línea temporal con zoom)
- **Distribución del capital**: Disponible vs Préstamos vs Inversiones (pie chart)
- **Rendimiento mensual**: Comparativa préstamos vs inversiones (barras)
- **Proyección a 12 meses**: Tres escenarios (conservador, moderado, optimista)

**Tablas resumen:**
- **Últimos 10 movimientos** con opción de ver todos
- **Préstamos activos**: persona, saldo, intereses acumulados, acción rápida
- **Inversiones activas**: instrumento, saldo, rendimiento proyectado, acción rápida

**Recordatorios/Alertas:**
- Panel visible con notificaciones importantes
- Badge con contador de no leídos en navbar
- Click para ver detalle y marcar como leído

### 4.3 GESTIÓN DE MOVIMIENTOS

**Listado de movimientos:**
- Tabla paginada y ordenable por cualquier columna
- Filtros avanzados:
  - Rango de fechas (desde/hasta)
  - Tipo (ingreso/egreso/ambos)
  - Categoría (multi-select)
  - Persona
  - Solo préstamos / Solo inversiones
- Búsqueda por glosa (busca en tiempo real)
- Indicadores visuales: íconos para préstamos e inversiones
- Export a Excel con filtros aplicados

**Crear movimiento:**
- Formulario con validaciones en tiempo real
- Campos:
  - Fecha (datepicker)
  - Tipo (ingreso/egreso)
  - Monto (formato moneda automático)
  - Glosa (textarea)
  - Categoría (select con opción "Crear nueva")
  - Persona (solo si aplica)
- Opciones especiales para EGRESOS:
  - Checkbox "Es préstamo"
    - Si activo: crear Loan asociado automáticamente
  - Checkbox "Es inversión"
    - Si activo: mostrar selector de AlternativeInvestment
    - Crear InvestmentPosition asociada automáticamente
- Opción de adjuntar archivos (drag & drop)
- Botón "Usar plantilla" que abre modal con plantillas disponibles

**Editar/Eliminar movimiento:**
- Edición completa (con auditoría de cambios)
- Si es préstamo: mostrar advertencia del impacto y permitir actualizar Loan
- Si es inversión: mostrar advertencia y permitir actualizar InvestmentPosition
- Eliminación lógica con confirmación doble
- Mostrar historial de cambios si existe

**Creación inline de categorías:**
- Al seleccionar "Crear nueva" en el select de categorías
- Abre modal pequeño con formulario de categoría
- Guarda, cierra modal y pre-selecciona la nueva categoría
- Validación en tiempo real

### 4.4 GESTIÓN DE CATEGORÍAS

**CRUD completo:**
- Listado con búsqueda instantánea
- Ordenar por nombre, tipo, número de usos
- Filtrar por tipo (ingreso/egreso/ambos)
- Crear, editar, desactivar
- No eliminar si hay movimientos asociados (validación)
- Al desactivar: mostrar cuántos movimientos quedarán "huérfanos"

**Formulario:**
- Nombre (obligatorio, único)
- Descripción (opcional)
- Tipo (select: ingreso/egreso/ambos)

**Vista de categoría:**
- Estadísticas: total de movimientos, monto total
- Últimos 10 movimientos de esta categoría
- Gráfico de uso en el tiempo

### 4.5 GESTIÓN DE PERSONAS

**CRUD completo:**
- Listado con búsqueda y ordenamiento
- Filtrar por: tiene préstamos activos / sin préstamos
- Crear, editar, desactivar
- No eliminar si hay préstamos o movimientos asociados

**Formulario:**
- Nombre completo (obligatorio)
- RUT (opcional, con validación de formato)
- Email (opcional, con validación)
- Teléfono (opcional)
- Notas (textarea)

**Vista detalle de persona:**
- Datos generales (editable inline)
- **Resumen financiero:**
  - Total adeudado actual (todos los préstamos activos)
  - Total de intereses generados (histórico)
  - Número de préstamos (activos/históricos)
- **Préstamos:**
  - Lista de préstamos activos con saldos
  - Lista de préstamos históricos (colapsable)
  - Gráfico de evolución de deuda
- **Movimientos relacionados:**
  - Todos los movimientos donde aparece esta persona
- **Acciones rápidas:**
  - Nuevo préstamo a esta persona
  - Registrar abono
  - Ver estado de cuenta completo
  - Enviar recordatorio (futuro)

**Estado de cuenta:**
- Reporte detallado por persona
- Rango de fechas seleccionable
- Secciones:
  - Resumen ejecutivo
  - Detalle de préstamos con intereses calculados
  - Historial de abonos
  - Proyección si no paga
- Export a PDF profesional

### 4.6 GESTIÓN DE PRÉSTAMOS

**Listado de préstamos:**
- Tabla completa con todos los préstamos
- Columnas: persona, monto inicial, saldo actual, intereses acumulados, días activo, estado
- Filtros:
  - Estado (activo/pagado/parcialmente pagado)
  - Persona (multi-select)
  - Rango de fechas de inicio
  - Monto mayor/menor a
- Ordenamiento por cualquier columna
- Indicadores visuales:
  - Verde: al día
  - Amarillo: más de 30 días sin movimiento
  - Rojo: más de 60 días sin movimiento
- Export a Excel

**Detalle de préstamo:**
- **Información general:**
  - Persona
  - Monto inicial y saldo actual (destacado)
  - Fecha de inicio y días activo
  - Estado (con badge de color)
  - Glosa y notas
  - Categoría

- **Sección de tasas de interés:**
  - Tasa actual aplicable (destacada)
  - Tabla con historial de tasas
  - Botón "Cambiar tasa" (abre modal)
  - Línea de tiempo visual con cambios de tasa

- **Sección de intereses:**
  - Total de intereses generados (histórico)
  - Intereses capitalizados pendientes de pago
  - Último cálculo realizado (fecha y monto)
  - **Botón grande "Calcular Intereses"** (explicado abajo)
  - Tabla con historial de cálculos de intereses

- **Sección de abonos:**
  - Total abonado (histórico)
  - Último abono (fecha y monto)
  - **Botón "Registrar Abono"** (abre modal)
  - Tabla con historial de abonos detallado

- **Adjuntos y documentos:**
  - Lista de archivos adjuntos
  - Subir nuevo archivo (drag & drop)
  - Preview de imágenes, download de otros

- **Acciones:**
  - Editar préstamo
  - Cerrar préstamo (si saldo = 0)
  - Eliminar (solo si no tiene movimientos)
  - Ver movimiento original que creó este préstamo

**Botón "Calcular Intereses" (FUNCIONALIDAD CLAVE):**

Este botón abre un **modal** con el siguiente flujo:

1. **Paso 1: Configuración del cálculo**
   - Muestra fecha del último cálculo (o fecha inicio si es el primero)
   - Campo "Fecha de cálculo" (por defecto: hoy, pero editable con datepicker)
   - Muestra días transcurridos automáticamente
   - Botón "Calcular"

2. **Paso 2: Resultado del cálculo**
   - Muestra:
     - Saldo base: $X
     - Días transcurridos: Y días
     - Tasa aplicada: Z% mensual
     - **Interés calculado: $XXXX** (en campo EDITABLE)
   - Nota: "Puedes editar el monto si es necesario"
   - Botón "Aplicar" y "Cancelar"

3. **Paso 3: Aplicación**
   - Al presionar "Aplicar":
     - Guarda registro en LoanInterestCalculation
     - Capitaliza: suma interés al saldo_actual del Loan
     - Actualiza fecha último cálculo
     - Muestra mensaje de éxito con nuevo saldo
     - Cierra modal
     - Recarga vista del préstamo con datos actualizados

**Casos especiales:**
- Si hubo cambio de tasa en el período:
  - El sistema divide automáticamente en sub-períodos
  - Calcula interés para cada sub-período con su tasa
  - Muestra desglose en el modal
  - Suma total editable

- Si es Mercado Pago u otra inversión que abona diariamente:
  - El usuario puede calcular por períodos cortos (días)
  - Editar el monto según lo que realmente abonó la plataforma
  - Capitalizar frecuentemente

**Registrar abono/devolución:**

Botón que abre **modal** con:

1. **Formulario de abono:**
   - Fecha de abono (por defecto hoy, editable)
   - Monto a abonar (campo numérico)
   - Notas (opcional)
   - Botón "Calcular distribución"

2. **Vista previa de distribución:**
   - Calcula automáticamente intereses hasta la fecha
   - Muestra:
     - Saldo actual: $X
     - Intereses acumulados: $Y
     - Total adeudado: $X + $Y
     - **Distribución del abono de $Z:**
       - A intereses: $A
       - A capital: $B
     - Nuevo saldo: $C
   - Advertencias si aplica (ej: "El abono no cubre todos los intereses")
   - Botones "Confirmar" y "Cancelar"

3. **Confirmación:**
   - Guarda LoanPayment
   - Actualiza saldo_actual del Loan
   - Crea movimiento de ingreso automático
   - Si saldo llega a 0: marca préstamo como PAGADO
   - Muestra mensaje de éxito
   - Cierra modal y recarga vista

**Cambiar tasa de interés:**

Modal con:
- Fecha de vigencia desde (por defecto hoy)
- Nueva tasa mensual (%)
- Motivo del cambio (opcional)
- Botón "Guardar"

Al guardar:
- Desactiva tasa anterior (pone fecha_vigencia_hasta)
- Crea nueva tasa activa
- Guarda en historial
- Muestra confirmación

**Cerrar préstamo:**
- Solo disponible si saldo_actual = 0
- Confirmación
- Marca estado como PAGADO
- Pone fecha_cierre = hoy

### 4.7 GESTIÓN DE INVERSIONES EXTERNAS

**Catálogo de tipos de inversión (AlternativeInvestment):**

- **Listado:**
  - Tabla con todos los tipos disponibles
  - Columnas: nombre, tipo, tasa referencia, activa
  - Filtrar por tipo y estado
  - Búsqueda por nombre

- **Crear/Editar tipo:**
  - Nombre (ej: "Mercado Pago", "Fondo Mutuo Santander")
  - Tipo (select: cuenta ahorro, fondo mutuo, depósito, acción, otro)
  - Descripción
  - Tasa referencia anual (solo informativa)
  - Notas

**Posiciones de inversión (InvestmentPosition):**

**Listado de inversiones:**
- Tabla con todas las posiciones
- Columnas: instrumento, monto inicial, saldo actual, rendimiento acumulado, días activa, estado
- Filtros:
  - Estado (activa/cerrada/parcialmente liquidada)
  - Tipo de instrumento
  - Rango de fechas de inicio
  - Monto mayor/menor a
- Indicadores de rendimiento:
  - Verde: generando según lo esperado
  - Amarillo: más de 30 días sin calcular rendimiento
- Export a Excel

**Crear nueva inversión:**
- Desde "Crear movimiento" con checkbox "Es inversión"
- O desde botón directo "Nueva inversión"
- Formulario:
  - Tipo de inversión (select de AlternativeInvestment)
  - Monto inicial
  - Fecha de inicio
  - Tasa de rendimiento anual inicial (%)
  - Fecha vigencia de la tasa
  - Glosa
  - Categoría
  - Notas
- Al guardar:
  - Crea InvestmentPosition
  - Crea InvestmentRate inicial
  - Crea movimiento de egreso automático
  - Redirige a detalle de la inversión

**Detalle de inversión:**

- **Información general:**
  - Tipo de instrumento
  - Monto inicial y saldo actual (destacado)
  - Fecha de inicio y días activa
  - Estado (badge)
  - Glosa y notas

- **Sección de tasas de rendimiento:**
  - Tasa actual (destacada)
  - Historial de tasas
  - Botón "Cambiar tasa"
  - Línea de tiempo de cambios

- **Sección de rendimientos:**
  - Total de rendimientos generados (histórico)
  - Último cálculo (fecha y monto)
  - **Botón grande "Calcular Rendimiento"** (similar a préstamos)
  - Tabla con historial de cálculos

- **Sección de movimientos:**
  - Historial de aportes adicionales
  - Historial de retiros parciales
  - **Botón "Registrar Aporte"**
  - **Botón "Registrar Retiro"**
  - Tabla completa de movimientos

- **Comparativa:**
  - "En préstamos al X% habrías generado $Y"
  - Diferencia vs otras inversiones

- **Adjuntos:**
  - Similar a préstamos

- **Acciones:**
  - Editar inversión
  - Liquidar inversión (cerrar completamente)
  - Eliminar (solo si no tiene movimientos)

**Botón "Calcular Rendimiento" (similar a préstamos):**

Modal con flujo idéntico al de préstamos:

1. Configuración: fecha último cálculo, fecha actual (editable), días
2. Cálculo automático: saldo base × (tasa anual / 100) × (días / 365)
3. **Resultado editable** (clave para Mercado Pago que abona importes variables)
4. Aplicar: capitaliza (suma al saldo_actual), guarda en InvestmentReturn

**Registrar aporte adicional:**

Modal con:
- Fecha del aporte
- Monto
- Notas
- Confirmación

Al guardar:
- Crea InvestmentMovement tipo APORTE
- Suma al saldo_actual
- Crea movimiento de egreso automático
- Actualiza vista

**Registrar retiro parcial:**

Modal similar con:
- Fecha del retiro
- Monto (validar que no sea mayor al saldo)
- Notas
- Confirmación

Al guardar:
- Crea InvestmentMovement tipo RETIRO
- Resta del saldo_actual
- Crea movimiento de ingreso automático
- Si saldo llega a 0: marca como CERRADA

**Liquidar inversión:**
- Solo si saldo_actual > 0
- Modal de confirmación mostrando:
  - Saldo a recuperar
  - Rendimientos totales generados
  - Rentabilidad %
- Al confirmar:
  - Marca estado como CERRADA
  - Pone fecha_cierre
  - Crea movimiento de ingreso por saldo_actual
  - Muestra resumen de la inversión

### 4.8 GESTIÓN DE TASAS

**Panel unificado de tasas:**

Vista que muestra:
- Tasas de préstamos (LoanInterestRate)
- Tasas de inversiones (InvestmentRate)
- Separadas en pestañas o secciones

**Para tasas de préstamos:**

- **Tasa global por defecto:**
  - Destacada al inicio
  - Se aplica automáticamente a nuevos préstamos
  - Botón "Editar tasa global"

- **Tasas específicas:**
  - Por préstamo individual
  - Por persona (aplica a todos sus préstamos)
  - Tabla con: a qué aplica, tasa, vigencia, estado

- **Crear/Editar tasa:**
  - Tipo: global / por persona / por préstamo
  - Si es por persona: selector de persona
  - Si es por préstamo: selector de préstamo
  - Porcentaje mensual
  - Fecha vigencia desde
  - Notas
  - Al guardar: actualiza historial automáticamente

**Para tasas de inversiones:**

Similar pero con porcentaje anual

**Historial de cambios:**
- Vista cronológica de todos los cambios
- Filtrable por entidad
- Muestra: fecha, entidad afectada, tasa anterior, tasa nueva, usuario

### 4.9 PLANTILLAS DE MOVIMIENTOS

**CRUD de plantillas:**

- **Listado:**
  - Todas las plantillas activas
  - Filtrar por tipo (ingreso/egreso)
  - Indicar cuántas veces se ha usado cada una

- **Crear plantilla:**
  - Desde cero (formulario normal)
  - Desde movimiento existente:
    - En detalle de movimiento, botón "Guardar como plantilla"
    - Pre-llena con datos del movimiento

- **Formulario de plantilla:**
  - Nombre de la plantilla (ej: "Cuota mensual casa")
  - Todos los campos de movimiento
  - Opción de marcar campos como "variables" (que se deben completar al usar)

- **Editar/Desactivar:**
  - Edición normal
  - Desactivar (no eliminar)

**Usar plantilla:**

- En "Crear movimiento": botón "Usar plantilla"
- Abre modal con lista de plantillas
- Al seleccionar: cierra modal y pre-llena formulario
- Usuario puede editar cualquier campo antes de guardar

### 4.10 REPORTES Y PROYECCIONES

**Balance mensual:**

- Seleccionar mes y año
- Muestra:
  - **Resumen:**
    - Total ingresos
    - Total egresos
    - Balance (ingresos - egresos)
    - Rendimientos generados (préstamos + inversiones)
  - **Detalle por categoría:**
    - Tabla con cada categoría y sus totales
    - % del total
  - **Gráficos:**
    - Barras comparativas ingresos vs egresos
    - Pie chart de categorías
  - **Comparativa mes anterior:**
    - Variación % en ingresos, egresos, rendimientos
- Export a PDF y Excel

**Rentabilidad comparativa:**

- Seleccionar período (desde/hasta)
- Seleccionar una inversión alternativa como base de comparación
- Muestra:
  - **Tu realidad:**
    - Rendimientos de préstamos: $X
    - Rendimientos de inversiones: $Y
    - Total: $Z
  - **Si hubieras invertido todo en [alternativa]:**
    - Rendimiento proyectado: $A
  - **Diferencia:**
    - $ y % más/menos
    - Recomendación visual (emoji o badge)
  - **Gráfico de barras** comparativo
  - **Tabla detallada** mes a mes
- Export a PDF

**Estado de cuenta por persona:**

(Ya descrito en sección 4.5)

**Flujo de caja proyectado:**

- Selector: 3, 6 o 12 meses
- Considera:
  - Ingresos recurrentes (detectados automáticamente o basados en plantillas)
  - Préstamos activos y sus intereses proyectados (capitalizados)
  - Inversiones activas y sus rendimientos proyectados (capitalizados)
  - Abonos esperados (se pueden agregar manualmente)
- Muestra:
  - Saldo inicial
  - Movimientos proyectados mes a mes
  - Saldo final proyectado
  - **Gráfico de línea** con evolución
  - **Tabla** con valores mes a mes
- Escenarios: conservador (tasa mínima), moderado (tasa actual), optimista (tasa máxima histórica)
- Export a Excel y PDF

**Proyección de capital:**

- Más avanzado que flujo de caja
- Variables de entrada (editables):
  - Ingreso mensual promedio esperado
  - % de ese ingreso que se prestará
  - % que se invertirá
  - Tasa promedio de préstamos
  - Tasa promedio de inversiones
  - Plazo de proyección (hasta 10 años)
- Muestra:
  - Capital proyectado mes a mes
  - Desglose: disponible, en préstamos, en inversiones
  - Rendimientos acumulados proyectados
  - **Gráfico apilado** mostrando composición del capital
  - Tabla con valores
- Permite guardar escenarios para comparar

**Dashboard de reportes:**

- Página central con acceso rápido a todos los reportes
- Cards con últimos reportes generados
- Favoritos

### 4.11 RECORDATORIOS Y ALERTAS

**Tipos de recordatorios:**

1. **Préstamo sin movimiento:**
   - Si un préstamo activo no tiene cálculo de intereses ni abonos en X días (configurable)
   - Mensaje: "El préstamo de [persona] no tiene movimientos desde hace X días"

2. **Intereses acumulados altos:**
   - Si intereses capitalizados superan X% del capital original (configurable)
   - Mensaje: "Los intereses del préstamo de [persona] ya son el X% del capital inicial"

3. **Ingreso esperado:**
   - Basado en patrón de ingresos recurrentes
   - Si no se registra un ingreso en la fecha esperada
   - Mensaje: "¿Ya registraste el ingreso mensual?"

4. **Inversión sin rendimiento:**
   - Si una inversión activa no tiene cálculo de rendimiento en X días
   - Mensaje: "La inversión en [instrumento] no tiene rendimientos calculados desde hace X días"

5. **Recordatorio manual:**
   - El usuario puede crear recordatorios personalizados
   - Con fecha específica

**Visualización:**

- **Badge en navbar:** contador de recordatorios no leídos
- **Página de recordatorios:**
  - Lista completa
  - Filtros: tipo, leído/no leído, fecha
  - Marcar como leído (individual o masivo)
  - Eliminar
- **En dashboard:**
  - Panel con últimos 5 recordatorios no leídos
  - Link directo a la entidad relacionada

**Configuración de umbrales:**

- En panel de administración
- Configurar días para cada tipo de alerta
- Activar/desactivar tipos de recordatorio
- Frecuencia de chequeo (se ejecuta con un comando de Symfony)

### 4.12 ADJUNTOS Y NOTAS

**Subir archivos:**

- Desde: movimientos, préstamos, inversiones
- Drag & drop o botón "Adjuntar archivo"
- Formatos permitidos: PDF, JPG, JPEG, PNG, Excel (.xlsx, .xls), Word (.docx, .doc)
- Máximo 5MB por archivo
- Validación de tipo MIME en servidor
- Múltiples archivos a la vez

**Gestión de adjuntos:**

- Lista de adjuntos en cada entidad
- Tabla con: nombre, tipo, tamaño, fecha subida, usuario
- Acciones:
  - Ver/Preview (para imágenes y PDFs)
  - Descargar
  - Eliminar (con confirmación)

**Notas:**

- Campo de texto largo (textarea) en todas las entidades principales
- Editable en cualquier momento
- Muestra fecha de última modificación
- Opcional: historial de versiones de notas (para v2)

### 4.13 CONFIGURACIÓN GLOBAL

**Panel de administración:**

Acceso solo para ROLE_ADMIN

**Secciones:**

1. **Tasas y cálculos:**
   - Tasa de interés global por defecto (%)
   - Tasa de inversión por defecto (%)
   - Base de cálculo: 360 o 365 días/año
   - Decimales para cálculos de interés

2. **Recordatorios:**
   - Días sin movimiento préstamo (default: 30)
   - % intereses sobre capital (default: 50)
   - Días sin calcular rendimiento inversión (default: 30)
   - Activar/desactivar cada tipo

3. **Formato y visualización:**
   - Símbolo de moneda (default: $)
   - Formato de número (. o , para decimales)
   - Formato de fecha (DD-MM-YYYY, MM-DD-YYYY, etc.)
   - Timezone (default: America/Santiago)
   - Idioma (default: Español - preparado para i18n futuro)

4. **Exportaciones:**
   - Logo para PDFs (subir imagen)
   - Nombre de la empresa/sistema para reportes
   - Pie de página para PDFs

5. **Sistema:**
   - Versión actual (solo lectura)
   - Fecha última actualización
   - Logs de sistema (opcional)

**Todas las configuraciones se guardan en tabla Configuration**

---

## 5. CÁLCULOS ESPECÍFICOS

### 5.1 Cálculo de Intereses de Préstamos

**Fórmula base (interés simple mensual):**

```
Interés = Saldo × (Tasa mensual / 100) × (Días / 30)
```

**Proceso detallado:**

1. Usuario presiona "Calcular Intereses" en préstamo
2. Sistema determina:
   - Fecha desde: última fecha de cálculo O fecha inicio préstamo
   - Fecha hasta: fecha ingresada por usuario (default: hoy)
   - Saldo base: saldo_actual del préstamo
3. Obtiene tasa(s) vigente(s) en el período
4. Calcula días transcurridos
5. Si hubo UN solo cambio de tasa:
   - Aplica fórmula directa
6. Si hubo MÚLTIPLES cambios de tasa:
   - Divide período en sub-períodos por cada cambio de tasa
   - Calcula interés para cada sub-período: `interés_parcial = saldo × (tasa_período / 100) × (días_período / 30)`
   - Suma todos los intereses parciales
7. Muestra resultado (editable por usuario)
8. Al "Aplicar":
   - Guarda en LoanInterestCalculation con flag capitalizado=true
   - Actualiza: `saldo_actual = saldo_actual + interés_calculado`
   - Actualiza fecha de último cálculo

**Capitalización:**

- Los intereses NO pagados se suman automáticamente al capital
- Esto significa que el próximo cálculo generará "interés sobre interés"
- Se registra en cada LoanInterestCalculation

**Ejemplo práctico:**

```
Préstamo inicial: $1.000.000
Fecha inicio: 01-01-2025
Tasa: 1% mensual

Cálculo 1 (31-01-2025):
- Días: 30
- Interés = 1.000.000 × (1/100) × (30/30) = $10.000
- Nuevo saldo: $1.010.000 (capitalizado)

Cálculo 2 (28-02-2025):
- Días: 28
- Interés = 1.010.000 × (1/100) × (28/30) = $9.427
- Nuevo saldo: $1.019.427

Abono el 15-03-2025 de $20.000:
- Días desde último cálculo: 15
- Interés acumulado = 1.019.427 × (1/100) × (15/30) = $5.097
- Total adeudado = 1.019.427 + 5.097 = $1.024.524
- Distribución abono:
  - A intereses: $5.097
  - A capital: $14.903
- Nuevo saldo: $1.004.524
```

### 5.2 Cálculo de Abonos a Préstamos

**Proceso:**

1. Usuario ingresa monto de abono y fecha
2. Sistema verifica si hay intereses sin calcular:
   - Si la fecha del abono es posterior al último cálculo de intereses
   - Calcula intereses automáticamente hasta la fecha del abono
3. Determina distribución:
   - Total adeudado = saldo_actual + intereses_acumulados_no_pagados
   - Si monto_abono >= total_adeudado:
     - Paga todo
     - Marca préstamo como PAGADO
     - Si sobra dinero: lo devuelve o registra como prepago (definir)
   - Si monto_abono < total_adeudado:
     - Primero se pagan intereses: `pago_intereses = MIN(intereses_acumulados, monto_abono)`
     - Luego capital: `pago_capital = monto_abono - pago_intereses`
     - Nuevo saldo: `saldo_actual = saldo_actual - pago_capital`
4. Crea registro en LoanPayment
5. Actualiza Loan
6. Crea Transaction de tipo INGRESO automáticamente

**Casos especiales:**

- **Abono solo cubre intereses:**
  - Saldo_actual no cambia
  - Estado pasa a PARCIALMENTE_PAGADO si estaba ACTIVO

- **Abono cubre más que intereses pero no todo el capital:**
  - Se reduce saldo_actual proporcionalmente
  - Estado: PARCIALMENTE_PAGADO

- **Abono paga todo:**
  - Saldo_actual = 0
  - Estado = PAGADO
  - Fecha_cierre = fecha del abono

### 5.3 Cálculo de Rendimientos de Inversiones

**Fórmula base (rendimiento anual simple):**

```
Rendimiento = Saldo × (Tasa anual / 100) × (Días / 365)
```

**Proceso (idéntico a préstamos pero con tasa anual):**

1. Usuario presiona "Calcular Rendimiento"
2. Sistema determina período y saldo base
3. Obtiene tasa(s) vigente(s)
4. Calcula días transcurridos
5. Aplica fórmula (o divide en sub-períodos si hubo cambios de tasa)
6. Muestra resultado **editable**
7. Al "Aplicar":
   - Guarda en InvestmentReturn con capitalizado=true
   - Actualiza: `saldo_actual = saldo_actual + rendimiento_calculado`

**Capitalización:**

- Igual que préstamos: rendimientos se suman al saldo
- Próximo cálculo genera "rendimiento sobre rendimiento"

**Caso Mercado Pago:**

- Mercado Pago abona interés casi diariamente
- Usuario puede:
  - Calcular cada día con fecha específica
  - Editar monto según lo que realmente abonó MP (puede variar ligeramente)
  - Capitalizar frecuentemente
- Ejemplo:
  - 01-oct: calcula para 1 día, MP abonó $327, usuario edita a $327, aplica
  - 02-oct: calcula para 1 día sobre nuevo saldo, MP abonó $328, aplica
  - Y así sucesivamente

### 5.4 Aportes y Retiros de Inversiones

**Aporte adicional:**
- Aumenta el saldo_actual
- No es rendimiento, es capital nuevo
- Se registra en InvestmentMovement tipo APORTE
- El próximo cálculo de rendimiento usará el nuevo saldo

**Retiro parcial:**
- Disminuye el saldo_actual
- Se registra en InvestmentMovement tipo RETIRO
- Si se retira todo: estado = CERRADA

**Ejemplo:**

```
Inversión inicial: $500.000 el 01-01-2025
Tasa: 4.8% anual

Rendimiento al 31-01 (30 días):
= 500.000 × (4.8/100) × (30/365) = $1.973
Saldo: $501.973

Aporte adicional 15-02: $200.000
Saldo: $701.973

Rendimiento al 28-02 (28 días desde último cálculo):
= 701.973 × (4.8/100) × (28/365) = $2.584
Saldo: $704.557

Retiro 15-03: $100.000
Saldo: $604.557
```

### 5.5 Comparativa con Inversiones Alternativas

**Objetivo:**
- Saber cuánto habrías ganado si TODO tu capital hubiera estado en la mejor inversión alternativa

**Cálculo:**

1. Determinar período (ej: este mes)
2. Calcular **saldo promedio diario** de capital disponible en el período:
   ```
   Para cada día del período:
     saldo_dia = saldo_inicial + ingresos_hasta_dia - egresos_hasta_dia
   
   saldo_promedio = SUMA(saldos_dia) / número_de_días
   ```

3. Obtener mejor tasa de inversión alternativa del período
4. Calcular rendimiento proyectado:
   ```
   rendimiento_alternativo = saldo_promedio × (tasa_anual/100) × (días_período/365)
   ```

5. Obtener rendimiento REAL del período:
   ```
   rendimiento_real = intereses_préstamos + rendimientos_inversiones
   ```

6. Comparar:
   ```
   diferencia = rendimiento_real - rendimiento_alternativo
   porcentaje = (diferencia / rendimiento_alternativo) × 100
   ```

**Visualización:**
- Si diferencia > 0: mensaje positivo "Ganaste $X más que en Mercado Pago! (+Y%)"
- Si diferencia < 0: mensaje informativo "Habrías ganado $X más en Mercado Pago (-Y%)"
- Gráfico comparativo de barras

**Casos especiales:**
- Si tienes dinero en préstamos AL 1% y en MP AL 0.4% mensual:
  - El préstamo rinde más → diferencia positiva
- Si tienes dinero disponible sin usar:
  - Es "costo de oportunidad" → se incluye en el cálculo

### 5.6 Proyecciones

**Flujo de caja proyectado:**

Para cada mes futuro:
```
saldo_mes_siguiente = saldo_mes_actual 
                     + ingresos_esperados
                     - egresos_esperados
                     + intereses_préstamos_proyectados
                     + rendimientos_inversiones_proyectados
```

Intereses préstamos proyectados:
```
Para cada préstamo activo:
  días_mes_siguiente = días del mes
  interés = saldo_actual_préstamo × (tasa/100) × (días/30)
  Se capitaliza para el siguiente mes
```

Rendimientos inversiones proyectados:
```
Para cada inversión activa:
  días_mes_siguiente = días del mes
  rendimiento = saldo_actual_inversión × (tasa_anual/100) × (días/365)
  Se capitaliza para el siguiente mes
```

**Escenarios:**

- **Conservador:** Usa tasas mínimas históricas, sin nuevos ingresos extraordinarios
- **Moderado:** Usa tasas actuales, ingresos recurrentes detectados
- **Optimista:** Usa tasas máximas históricas, asume ingresos extras estimados

---

## 6. INTERFAZ Y UX

### 6.1 Layout General

**Navbar (fixed-top):**
- Logo/nombre del sistema (clickeable → dashboard)
- Menú principal (horizontal en desktop, hamburger en mobile):
  - Dashboard
  - Movimientos (con submenu: Ver todos, Nuevo)
  - Préstamos (con submenu: Ver todos, Nuevo)
  - Inversiones (con submenu: Ver todos, Nueva)
  - Personas (con submenu: Ver todas, Nueva)
  - Reportes (con submenu: Balance, Comparativa, Estado de cuenta, Proyección)
  - Configuración (solo ADMIN)
- Lado derecho:
  - Badge de recordatorios (con contador)
  - Usuario logueado con dropdown:
    - Mi perfil
    - Cambiar contraseña
    - Cerrar sesión

**Breadcrumbs:**
- En todas las páginas debajo del navbar
- Navegación jerárquica
- Último elemento no clickeable

**Contenido principal:**
- Máximo width: 1400px centrado
- Padding responsive
- Background blanco sobre fondo gris claro

**Footer:**
- Fijo al fondo si contenido es corto
- Copyright
- Versión del sistema
- Link a documentación (futuro)

### 6.2 Dashboard

**Layout:**
- Cards grandes en grid responsive
- Gráficos ocupan ancho completo
- Tablas con scroll horizontal en mobile

**Cards de indicadores:**
- Fondo con color suave según tipo
- Ícono grande a la izquierda
- Valor principal muy destacado (tamaño grande)
- Texto descriptivo pequeño
- Comparativa vs mes anterior (con flecha ↑ o ↓)

**Gráficos:**
- Librería: Chart.js o similar
- Responsive
- Tooltips informativos
- Colores consistentes con el tema

**Acciones rápidas:**
- Botones flotantes (FAB) en mobile
- Botones destacados en desktop
- "Nuevo movimiento", "Calcular intereses", etc.

### 6.3 Formularios

**Diseño:**
- Labels claros y descriptivos
- Campos con placeholder informativos
- Validación en tiempo real (JS)
- Mensajes de error debajo del campo afectado
- Campos obligatorios marcados con *
- Ayudas contextuales (tooltips con ?)

**Componentes especiales:**
- Datepicker con calendario visual
- Select con búsqueda (Select2 o similar)
- Input de moneda con formato automático
- Textarea con contador de caracteres
- Drag & drop para archivos

**Botones:**
- Primario: acción principal (azul)
- Secundario: acciones alternativas (gris)
- Peligro: acciones destructivas (rojo)
- Siempre con ícono + texto
- Loading state al procesar

### 6.4 Tablas

**Características:**
- Cabecera sticky al hacer scroll
- Ordenamiento por columnas (click en header)
- Paginación (10, 25, 50, 100 items)
- Búsqueda global
- Filtros avanzados (colapsables)
- Acciones por fila (iconos)
- Selección múltiple (checkbox) para acciones en lote
- Export (botón destacado)
- Responsive: en mobile se muestra en cards verticales

**Indicadores visuales:**
- Badges de estado con colores
- Iconos informativos
- Resaltado de filas importantes
- Tooltips en hover

### 6.5 Modales

**Uso:**
- Confirmaciones
- Formularios rápidos (calcular intereses, registrar abono)
- Vistas de detalle rápidas
- Selección de opciones

**Diseño:**
- Header con título y botón cerrar
- Body con contenido
- Footer con botones de acción
- Fondo oscuro semi-transparente
- Animación de entrada/salida
- Tamaño adaptable (sm, md, lg, xl)
- No cerrar al click fuera (solo con botón)

### 6.6 Mensajes y Notificaciones

**Flash messages:**
- Aparecen arriba del contenido
- Auto-dismiss después de 5 segundos (excepto errores)
- Botón cerrar manual
- Tipos: success, error, warning, info
- Con ícono correspondiente

**Recordatorios:**
- Badge en navbar con contador
- Panel desplegable con lista
- Links directos a entidad relacionada
- Marcar como leído
- Color según urgencia

### 6.7 Responsive Design

**Breakpoints:**
- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

**Adaptaciones mobile:**
- Menú hamburguesa
- Tablas como cards
- Gráficos ajustados
- FAB para acciones principales
- Formularios en vertical
- Modales full-screen si necesario

### 6.8 Colores y Tema

**Paleta principal:**
- Primario: Azul (#007bff o similar)
- Secundario: Gris (#6c757d)
- Éxito: Verde (#28a745)
- Advertencia: Amarillo/Naranja (#ffc107)
- Peligro: Rojo (#dc3545)
- Info: Cyan (#17a2b8)

**Fondos:**
- Blanco para cards y contenido
- Gris muy claro para body
- Gris claro para elementos deshabilitados

**Textos:**
- Principal: Gris muy oscuro (casi negro)
- Secundario: Gris medio
- Muted: Gris claro

### 6.9 Iconografía

**Librería:** Font Awesome 6 (free)

**Íconos sugeridos:**
- Dashboard: fa-chart-line
- Movimientos: fa-exchange-alt
- Préstamos: fa-hand-holding-usd
- Inversiones: fa-chart-pie
- Personas: fa-users
- Calcular: fa-calculator
- Guardar: fa-save
- Editar: fa-edit
- Eliminar: fa-trash
- Ver: fa-eye
- Descargar: fa-download
- Upload: fa-upload
- Recordatorios: fa-bell
- Configuración: fa-cog
- Cerrar sesión: fa-sign-out-alt

### 6.10 Accesibilidad

- Contraste suficiente en textos
- Labels asociados a inputs
- Navegación por teclado (tab order lógico)
- Mensajes de error descriptivos
- Alt text en imágenes
- ARIA labels donde corresponda

---

## 7. VALIDACIONES

### 7.1 Movimientos

**Campo: Fecha**
- No puede ser futura (excepto si es proyección)
- Formato válido (DD-MM-YYYY)
- Mensaje: "La fecha no puede ser futura"

**Campo: Tipo**
- Obligatorio
- Solo: INGRESO o EGRESO

**Campo: Monto**
- Obligatorio
- Mayor que 0
- Máximo 15 dígitos (incluyendo decimales)
- Formato numérico válido
- Mensaje: "El monto debe ser mayor que cero"

**Campo: Glosa**
- Obligatoria
- Mínimo 5 caracteres
- Máximo 500 caracteres
- Mensaje: "La glosa debe tener al menos 5 caracteres"

**Campo: Categoría**
- Obligatoria
- Debe existir y estar activa
- Mensaje: "Debes seleccionar una categoría"

**Campo: Persona**
- Obligatoria si es_prestamo = true
- Debe existir y estar activa
- Mensaje: "Debes seleccionar una persona para el préstamo"

**Lógica: Es préstamo + Es inversión**
- No pueden estar ambos en true simultáneamente
- Si tipo = INGRESO, ambos deben ser false
- Mensaje: "Un movimiento no puede ser préstamo e inversión a la vez"

### 7.2 Préstamos

**Campo: Persona**
- Obligatoria
- Debe existir y estar activa

**Campo: Monto inicial**
- Obligatorio
- Mayor que 0
- Máximo 15 dígitos

**Campo: Fecha inicio**
- Obligatoria
- No puede ser futura
- No puede haber otro préstamo ACTIVO para la misma persona en la misma fecha
- Mensaje: "Ya existe un préstamo activo para esta persona en esta fecha"

**Campo: Glosa**
- Obligatoria
- Mínimo 10 caracteres (más descriptivo que movimientos)

**Lógica: Cerrar préstamo**
- Solo si saldo_actual = 0
- Mensaje: "No puedes cerrar un préstamo con saldo pendiente"

### 7.3 Abonos

**Campo: Fecha abono**
- Obligatoria
- No puede ser anterior a fecha_inicio del préstamo
- No puede ser futura
- Mensaje: "La fecha del abono no puede ser anterior al inicio del préstamo"

**Campo: Monto**
- Obligatorio
- Mayor que 0
- No puede ser mayor que (saldo_actual + intereses_acumulados) * 1.1 (tolerancia 10%)
- Mensaje: "El monto del abono no puede ser mayor que la deuda total"

### 7.4 Inversiones

**Campo: Tipo de inversión**
- Obligatorio
- Debe existir y estar activa

**Campo: Monto inicial**
- Obligatorio
- Mayor que 0

**Campo: Fecha inicio**
- Obligatoria
- No puede ser futura

**Campo: Tasa de rendimiento**
- Obligatoria
- Mayor o igual a 0
- Menor que 100 (validar que sea razonable)
- Mensaje: "La tasa debe estar entre 0% y 100%"

**Lógica: Retiro**
- Monto no puede ser mayor que saldo_actual
- Mensaje: "No puedes retirar más que el saldo disponible"

### 7.5 Tasas de Interés/Rendimiento

**Campo: Porcentaje**
- Obligatorio
- Mayor o igual a 0
- Formato: hasta 2 decimales (ej: 1.25)
- Mensaje: "El porcentaje debe ser mayor o igual a cero"

**Campo: Fecha vigencia desde**
- Obligatoria
- No puede ser futura (opcional: permitir para programar cambios)
- Si es tasa específica de préstamo/inversión: no puede ser anterior a fecha inicio

**Lógica: Conflicto de tasas**
- No puede haber dos tasas activas del mismo tipo para la misma entidad en fechas superpuestas
- Mensaje: "Ya existe una tasa activa para este período"

### 7.6 Categorías

**Campo: Nombre**
- Obligatorio
- Único (case-insensitive)
- Mínimo 3 caracteres
- Máximo 100 caracteres
- Mensaje: "Ya existe una categoría con este nombre"

**Campo: Tipo**
- Obligatorio
- Solo: INGRESO, EGRESO, AMBOS

**Lógica: Eliminar**
- No se puede eliminar si tiene movimientos asociados
- Mensaje: "No puedes eliminar una categoría con movimientos asociados. Desactívala en su lugar."

### 7.7 Personas

**Campo: Nombre completo**
- Obligatorio
- Mínimo 3 caracteres
- Máximo 200 caracteres

**Campo: RUT**
- Opcional
- Si se ingresa: validar formato chileno (XX.XXX.XXX-X)
- Validar dígito verificador
- Único si se ingresa
- Mensaje: "El RUT ingresado no es válido"

**Campo: Email**
- Opcional
- Si se ingresa: validar formato email
- Mensaje: "El email ingresado no es válido"

**Lógica: Eliminar**
- No se puede eliminar si tiene préstamos o movimientos asociados
- Mensaje: "No puedes eliminar una persona con préstamos o movimientos asociados"

### 7.8 Usuarios

**Campo: Email**
- Obligatorio
- Formato email válido
- Único en el sistema
- Mensaje: "Este email ya está registrado"

**Campo: Password**
- Obligatorio al crear
- Mínimo 8 caracteres
- Debe contener: mayúscula, minúscula, número (opcional: símbolo)
- Mensaje: "La contraseña debe tener al menos 8 caracteres, una mayúscula, una minúscula y un número"

**Campo: Nombre**
- Obligatorio
- Mínimo 3 caracteres

### 7.9 Archivos Adjuntos

**Validaciones:**
- Formato: solo PDF, JPG, JPEG, PNG, XLSX, XLS, DOCX, DOC
- Tamaño: máximo 5MB por archivo
- Validar MIME type en servidor (no confiar en extensión)
- Mensaje: "El archivo debe ser menor a 5MB y de un formato permitido"

**Seguridad:**
- Renombrar archivo en servidor (evitar nombres maliciosos)
- Guardar fuera del webroot o con protección
- Sanitizar nombre original antes de guardar

---

## 8. SEGURIDAD

### 8.1 Autenticación

- **Passwords:** Hasheados con bcrypt (Symfony default)
- **Sesiones:** 
  - Secure cookies en producción
  - Timeout: 2 horas de inactividad
  - Regenerar session ID al login
- **"Recordarme":** Token seguro con expiración de 30 días

### 8.2 Autorización

- **Roles:**
  - ROLE_ADMIN: acceso total
  - ROLE_USER: solo lectura (preparado para futuro)
- **Voters:** Implementar voters de Symfony para acciones sensibles
- **Ownership:** Usuario solo puede ver/editar sus propios datos

### 8.3 Validaciones

- **Formularios:** CSRF token en todos los formularios
- **Server-side:** SIEMPRE validar en servidor (no confiar en JS)
- **SQL Injection:** Prevenido por Doctrine ORM (usar query builder o DQL)
- **XSS:** Escapado automático en Twig (|e)

### 8.4 Archivos

- **Upload:**
  - Validar MIME type real (no solo extensión)
  - Limitar tamaño
  - Sanitizar nombre
  - Guardar fuera del webroot
- **Download:**
  - Verificar propiedad del archivo
  - No exponer path real
  - Headers correctos para forzar descarga

### 8.5 Rate Limiting

- Login: máximo 5 intentos por IP en 15 minutos
- API (futuro): límites por usuario
- Usar bundle de Symfony o implementación custom

### 8.6 HTTPS

- Obligatorio en producción
- Redirect automático HTTP → HTTPS
- Secure cookies

### 8.7 Logs y Auditoría

- Loggear acciones sensibles:
  - Login exitoso/fallido
  - Cambios en configuración
  - Eliminación de datos
  - Cambios de tasas
- Usar Monolog de Symfony
- Logs con rotación diaria
- Nivel: INFO en producción, DEBUG en desarrollo

### 8.8 Datos Sensibles

- No loggear passwords ni tokens
- Enmascarar RUT en logs si existe
- Variables de entorno para credenciales (.env.local no versionado)

---

## 9. ESTRUCTURA DEL PROYECTO

### 9.1 Directorios Principales

```
proyecto/
├── config/             # Configuración de Symfony
├── public/             # Webroot (index.php, assets)
├── src/
│   ├── Command/        # Comandos de consola (recordatorios, etc.)
│   ├── Controller/     # Controladores por módulo
│   ├── Entity/         # Entidades Doctrine
│   ├── Form/           # Form types
│   ├── Repository/     # Repositorios Doctrine
│   ├── Service/        # Lógica de negocio
│   │   ├── CalculatorService.php      # Cálculos de intereses/rendimientos
│   │   ├── LoanService.php            # Lógica de préstamos
│   │   ├── InvestmentService.php      # Lógica de inversiones
│   │   └── ReportService.php          # Generación de reportes
│   ├── Security/       # Voters, autenticación custom
│   └── Twig/           # Extensions de Twig (filtros custom)
├── templates/          # Vistas Twig
│   ├── base.html.twig
│   ├── dashboard/
│   ├── transaction/
│   ├── loan/
│   ├── investment/
│   ├── person/
│   ├── report/
│   └── admin/
├── translations/       # Archivos de traducción (futuro)
├── var/                # Cache, logs, sessions
├── vendor/             # Dependencias Composer
└── .env                # Variables de entorno
```

### 9.2 Controladores Sugeridos

- `DashboardController`: Dashboard principal
- `TransactionController`: CRUD de movimientos
- `LoanController`: Gestión de préstamos
- `InvestmentController`: Gestión de inversiones
- `PersonController`: CRUD de personas
- `CategoryController`: CRUD de categorías
- `ReportController`: Generación de reportes
- `AdminController`: Configuración del sistema
- `SecurityController`: Login/logout

### 9.3 Servicios Clave

**CalculatorService:**
- `calculateLoanInterest(Loan $loan, \DateTime $until, ?float $editedAmount = null): array`
- `calculateInvestmentReturn(InvestmentPosition $investment, \DateTime $until, ?float $editedAmount = null): array`
- `distributeLoanPayment(Loan $loan, float $amount, \DateTime $date): array`
- `projectCashFlow(int $months, array $options): array`

**LoanService:**
- `createLoanFromTransaction(Transaction $transaction): Loan`
- `applyInterestCalculation(Loan $loan, array $calculationData): void`
- `registerPayment(Loan $loan, array $paymentData): LoanPayment`
- `changeLoanRate(Loan $loan, float $newRate, \DateTime $since): LoanInterestRate`

**InvestmentService:**
- `createInvestmentFromTransaction(Transaction $transaction, AlternativeInvestment $type): InvestmentPosition`
- `applyReturnCalculation(InvestmentPosition $investment, array $calculationData): void`
- `registerMovement(InvestmentPosition $investment, string $type, float $amount, \DateTime $date): InvestmentMovement`
- `changeInvestmentRate(InvestmentPosition $investment, float $newRate, \DateTime $since): InvestmentRate`

**ReportService:**
- `generateMonthlyBalance(int $month, int $year): array`
- `generateComparative(\DateTime $from, \DateTime $to, AlternativeInvestment $alternative): array`
- `generatePersonStatement(Person $person, \DateTime $from, \DateTime $to): array`
- `exportToPdf(string $reportType, array $data): string`
- `exportToExcel(string $reportType, array $data): string`

### 9.4 Comandos de Consola

```bash
# Comando para chequear recordatorios y crearlos
php bin/console app:check-reminders

# Comando para calcular intereses automáticamente (opcional)
php bin/console app:calculate-interests

# Comando para generar datos de prueba
php bin/console app:generate-test-data
```

Configurar en cron para ejecución diaria:
```
0 9 * * * cd /path/to/project && php bin/console app:check-reminders
```

---

## 10. TESTING (Opcional para v1, Recomendado)

### 10.1 Tests Unitarios

**Prioridad: Servicios de cálculo**

```php
// tests/Service/CalculatorServiceTest.php
class CalculatorServiceTest extends TestCase
{
    public function testCalculateLoanInterestSimple()
    {
        // Test: préstamo de $1.000.000 al 1% por 30 días = $10.000
    }

    public function testCalculateLoanInterestWithRateChange()
    {
        // Test: préstamo con cambio de tasa a mitad de período
    }

    public function testDistributeLoanPayment()
    {
        // Test: distribución correcta entre intereses y capital
    }

    public function testCalculateInvestmentReturn()
    {
        // Test: rendimiento anual de inversión
    }
}
```

### 10.2 Tests Funcionales

**Prioridad: Flujos críticos**

```php
// tests/Controller/LoanControllerTest.php
class LoanControllerTest extends WebTestCase
{
    public function testCreateLoanFromTransaction()
    {
        // Test: crear movimiento tipo préstamo crea Loan
    }

    public function testCalculateInterestFlow()
    {
        // Test: flujo completo de cálculo de interés
    }

    public function testRegisterPaymentFlow()
    {
        // Test: registrar abono actualiza saldo correctamente
    }
}
```

### 10.3 Fixtures

Crear datos de prueba para desarrollo:

```php
// src/DataFixtures/AppFixtures.php
class AppFixtures extends Fixture
{
    public function load(ObjectManager $manager): void
    {
        // Usuario admin
        // Categorías básicas
        // Personas de ejemplo
        // Movimientos de ejemplo
        // Préstamos de ejemplo
        // Inversiones de ejemplo
    }
}
```

Comando: `php bin/console doctrine:fixtures:load`

---

## 11. DEPLOYMENT Y PRODUCCIÓN

### 11.1 Requisitos del Servidor

- **PHP:** 8.2 o superior
- **Base de datos:** PostgreSQL 14+ o MySQL 8.0+
- **Composer:** 2.x
- **Node.js:** 18+ (para assets)
- **Espacio:** 1GB inicial (crecerá con archivos adjuntos)
- **Memoria:** 512MB mínimo para PHP

### 11.2 Variables de Entorno Productivas

```env
# .env.local (no versionado)
APP_ENV=prod
APP_DEBUG=0
APP_SECRET=random_secret_here

DATABASE_URL="postgresql://user:pass@host:5432/dbname?serverVersion=14&charset=utf8"

MAILER_DSN=smtp://user:pass@smtp.example.com:587
# (futuro para notificaciones)
```

### 11.3 Optimizaciones

- **Cache:** 
  - `php bin/console cache:clear --env=prod`
  - Usar APCu para OPcache
- **Assets:**
  - `php bin/console asset-map:compile` (Symfony AssetMapper)
  - O `npm run build` si usas Webpack Encore
- **Doctrine:**
  - `php bin/console doctrine:migrations:migrate --no-interaction`
- **Permisos:**
  - `var/` y `public/uploads/` escribibles por web server

### 11.4 Backup

- **Base de datos:** Backup diario automático
- **Archivos adjuntos:** Backup semanal del directorio `public/uploads/` o donde se guarden

### 11.5 Monitoreo

- Logs en `var/log/prod.log`
- Monitorear errores 500
- Alertas si disco lleno (por archivos adjuntos)

---

## 12. MEJORAS FUTURAS (No incluir en v1)

### Fase 2
- **Multi-moneda:** Soporte para USD, EUR, etc.
- **Roles y permisos granulares:** Definir qué puede ver cada usuario
- **Notificaciones por email:** Alertas automáticas
- **Dashboard configurable:** Usuario elige qué widgets ver
- **Importación de movimientos:** CSV/Excel para carga masiva
- **Integración con bancos:** APIs bancarias (Open Banking)

### Fase 3
- **API REST:** Para app móvil o integraciones
- **App móvil:** React Native o Flutter
- **Multi-tenant:** Varios usuarios independientes en misma instalación
- **Gráficos avanzados:** D3.js para visualizaciones complejas
- **Machine Learning:** Predicción de ingresos y gastos
- **Blockchain:** Registro inmutable de transacciones (explorar)

### Mejoras UX
- **Atajos de teclado:** Para acciones frecuentes
- **Modo oscuro:** Dark theme
- **Tour guiado:** Primera vez que ingresa al sistema
- **Búsqueda global:** Buscar en todas las entidades
- **Favoritos:** Marcar préstamos/inversiones como favoritos

---

## 13. DOCUMENTACIÓN A ENTREGAR

### 13.1 README.md

Debe incluir:
- Descripción del proyecto
- Requisitos de sistema
- Instrucciones de instalación paso a paso
- Configuración de base de datos
- Credenciales de usuario admin inicial
- Comandos útiles
- Troubleshooting común

### 13.2 Credenciales Iniciales

Usuario admin:
- Email: `admin@sistema.local`
- Password: `Admin123!` (cambiar en primer login)

### 13.3 Datos de Ejemplo

Fixtures con:
- 3-5 categorías de ejemplo
- 2-3 personas de ejemplo
- 10-15 movimientos variados
- 2-3 préstamos con diferentes estados
- 2 inversiones en diferentes instrumentos
- Configuración global básica

### 13.4 Comandos Disponibles

```bash
# Instalación
composer install
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
php bin/console doctrine:fixtures:load

# Desarrollo
symfony server:start
php bin/console cache:clear

# Producción
php bin/console cache:clear --env=prod
php bin/console asset-map:compile

# Utilidades
php bin/console app:check-reminders
php bin/console app:calculate-interests
```

---

## 14. CRITERIOS DE ACEPTACIÓN

El sistema estará completo cuando:

### Funcionalidad Core
- ✅ Usuario puede registrar ingresos y egresos
- ✅ Egresos pueden convertirse en préstamos o inversiones
- ✅ Préstamos calculan intereses capitalizables editables
- ✅ Inversiones calculan rendimientos capitalizables editables
- ✅ Abonos a préstamos distribuyen correctamente entre intereses y capital
- ✅ Aportes y retiros de inversiones actualizan saldo correctamente

### Gestión de Tasas
- ✅ Tasas de interés tienen historial y vigencias
- ✅ Cambios de tasa se aplican correctamente en cálculos
- ✅ Tasas pueden ser globales, por persona o por préstamo/inversión específico

### Reportes y Dashboard
- ✅ Dashboard muestra indicadores clave actualizados
- ✅ Comparativa con inversiones alternativas funciona correctamente
- ✅ Reportes se generan y exportan (PDF/Excel)
- ✅ Proyecciones calculan correctamente escenarios

### UX y UI
- ✅ Interfaz responsive funciona en mobile y desktop
- ✅ Formularios tienen validaciones claras
- ✅ Mensajes de éxito/error son informativos
- ✅ Navegación es intuitiva

### Seguridad
- ✅ Autenticación funciona correctamente
- ✅ CSRF protection está activo
- ✅ Passwords están hasheados
- ✅ Archivos adjuntos están validados

### Datos
- ✅ Migrations ejecutan sin errores
- ✅ Fixtures cargan datos de ejemplo
- ✅ No hay datos hardcodeados en código

---

## 15. NOTAS FINALES

### Idioma
- **Código:** Puede estar en inglés (clases, métodos, variables)
- **Interfaz:** 100% en español
- **Base de datos:** Nombres de tablas y columnas en inglés (convención)
- **Comentarios:** Español

### Estándares de Código
- Seguir PSR-12 coding standards
- Usar type hints en PHP 8.2
- Documentar métodos complejos con PHPDoc
- Evitar código duplicado (DRY)
- Mantener métodos cortos y con responsabilidad única (SOLID)

### Formato de Datos
- **Fecha:** DD-MM-YYYY para mostrar, YYYY-MM-DD para DB
- **Hora:** HH:mm (24 horas)
- **Moneda:** $1.234.567 (sin decimales para CLP)
- **Decimales:** Punto como separador decimal en DB, coma en interfaz si corresponde
- **Porcentajes:** 1.25% (con 2 decimales máximo)

### Timezone
- `America/Santiago` en toda la aplicación
- Configurar en `config/packages/doctrine.yaml`

### Performance
- Usar eager loading para relaciones frecuentes
- Indexar campos de búsqueda y FK
- Cachear configuraciones globales
- Paginar todas las listas grandes

### Logging
- Nivel INFO en producción
- Nivel DEBUG en desarrollo
- Rotar logs diariamente
- No loggear datos sensibles

---

## 16. PREGUNTAS FRECUENTES (Para Claude Code)

**P: ¿Cómo manejar la capitalización de intereses?**
R: Al "Aplicar" un cálculo de interés, simplemente suma el interés calculado al `saldo_actual` del préstamo/inversión. El próximo cálculo usará este nuevo saldo como base.

**P: ¿Qué pasa si el usuario edita el monto calculado?**
R: Permitir edición es CLAVE para casos como Mercado Pago. Usa el monto editado tal cual, sin recalcular. Guárdalo en el registro de cálculo.

**P: ¿Cómo dividir un período con cambio de tasa?**
R: Si hubo cambio de tasa el 15-ene y calculas del 1 al 31-ene:
- Sub-período 1: 1-ene al 14-ene con tasa A
- Sub-período 2: 15-ene al 31-ene con tasa B
- Suma ambos intereses

**P: ¿Qué pasa si se elimina un movimiento que creó un préstamo?**
R: No permitir eliminación. Mostrar error: "No puedes eliminar este movimiento porque está asociado a un préstamo activo."

**P: ¿Cómo comparar con inversión alternativa si tengo múltiples?**
R: Usuario elige cuál usar como base en cada reporte. En dashboard, usar la de mayor tasa como referencia.

**P: ¿Los recordatorios se crean automáticamente?**
R: Sí, mediante un comando que se ejecuta diariamente (cron). El comando revisa todas las condiciones y crea recordatorios si aplica.

**P: ¿Puedo tener un préstamo y una inversión a la misma persona?**
R: Sí, son entidades independientes. Persona puede deber dinero (préstamo) y al mismo tiempo puedes tener inversión (no relacionada con la persona).

**P: ¿Qué es "InvestmentPosition" vs "AlternativeInvestment"?**
R: `AlternativeInvestment` es el catálogo (tipo "Mercado Pago"). `InvestmentPosition` es dinero real que tienes invertido en ese tipo (instancia "Tengo $500k en Mercado Pago").

**P: ¿Cómo manejar días del mes (28, 30, 31)?**
R: Usar días reales (date diff). No asumir 30 días. Fórmula: `(días_reales / 30)` para mensual, `(días_reales / 365)` para anual.

**P: ¿Se pueden tener decimales en montos?**
R: Sí, CLP no usa decimales en la vida real, pero en DB guardar con 2 decimales por precisión en cálculos. En interfaz, mostrar sin decimales.

---

## 17. CHECKLIST DE IMPLEMENTACIÓN

### Setup Inicial
- [ ] Crear proyecto Symfony 7.x
- [ ] Configurar base de datos (PostgreSQL/MySQL)
- [ ] Instalar dependencias (Bootstrap, Font Awesome)
- [ ] Configurar timezone America/Santiago
- [ ] Configurar locale español

### Entidades
- [ ] Crear todas las entidades listadas
- [ ] Definir relaciones (OneToMany, ManyToOne, etc.)
- [ ] Agregar validaciones Doctrine (Assert)
- [ ] Crear migrations
- [ ] Crear fixtures con datos de ejemplo

### Autenticación
- [ ] Configurar Security (authenticator)
- [ ] Crear entidad User
- [ ] Login/Logout funcional
- [ ] Hasheo de passwords

### Controladores Base
- [ ] DashboardController
- [ ] TransactionController (CRUD)
- [ ] LoanController (CRUD + acciones especiales)
- [ ] InvestmentController (CRUD + acciones especiales)
- [ ] PersonController (CRUD)
- [ ] CategoryController (CRUD)

### Servicios Core
- [ ] CalculatorService (todos los cálculos)
- [ ] LoanService (lógica de préstamos)
- [ ] InvestmentService (lógica de inversiones)
- [ ] ReportService (generación de reportes)

### Vistas Base
- [ ] base.html.twig (layout)
- [ ] Dashboard con cards e indicadores
- [ ] Formularios de creación/edición
- [ ] Listados con tablas
- [ ] Modales para acciones rápidas

### Funcionalidad Préstamos
- [ ] Crear préstamo desde movimiento
- [ ] Modal "Calcular Intereses"
- [ ] Modal "Registrar Abono"
- [ ] Historial de cálculos e intereses
- [ ] Cambio de tasa con historial

### Funcionalidad Inversiones
- [ ] Crear inversión desde movimiento
- [ ] Modal "Calcular Rendimiento"
- [ ] Registrar aportes y retiros
- [ ] Liquidar inversión
- [ ] Cambio de tasa con historial

### Reportes
- [ ] Balance mensual
- [ ] Rentabilidad comparativa
- [ ] Estado de cuenta por persona
- [ ] Flujo de caja proyectado
- [ ] Export a PDF
- [ ] Export a Excel

### Recordatorios
- [ ] Comando app:check-reminders
- [ ] Crear recordatorios según condiciones
- [ ] Visualización en navbar
- [ ] Página de recordatorios
- [ ] Marcar como leído

### Administración
- [ ] Panel de configuración
- [ ] CRUD de usuarios
- [ ] Gestión de categorías
- [ ] Configuraciones globales

### Archivos Adjuntos
- [ ] Upload de archivos
- [ ] Validaciones (tipo, tamaño)
- [ ] Almacenamiento seguro
- [ ] Download/preview

### UX/UI
- [ ] Responsive design
- [ ] Validaciones JavaScript
- [ ] Mensajes flash
- [ ] Loading states en botones
- [ ] Confirmaciones en acciones destructivas

### Testing (Opcional)
- [ ] Tests unitarios de cálculos
- [ ] Tests funcionales de flujos críticos
- [ ] Tests de seguridad

### Documentación
- [ ] README.md completo
- [ ] Comentarios en código complejo
- [ ] Credenciales iniciales
- [ ] Comandos útiles

### Deployment
- [ ] Configurar .env para producción
- [ ] Instrucciones de deployment
- [ ] Scripts de backup
- [ ] Configurar cron para comandos

---

¡Buena suerte con el desarrollo! 🚀
