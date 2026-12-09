# 7. Formas de pago del cliente: por número y con TAG

> Complementa los docs [02 (PRD)](02-prd-mvp.md) y [03 (arquitectura)](03-arquitectura.md). Mismo principio: **el dinero nunca pasa por CargaCel**; todo llega directo a la cuenta de la estación.

## Resumen

El cliente puede pagar de dos formas:

1. **Pago por número:** el cliente paga desde la app de su banco (DiMo) al número celular de la gasolinera, con una referencia de la bomba.
2. **Pago con TAG:** un **TAG físico en formato llavero** con chip NFC (ISO/IEC 14443), ligado al celular del cliente. El despachador lo lee con su celular. Hasta **$300** se cobra sin pedir nada; arriba de $300 se pide un **PIN que llega por SMS**. Después de cada cobro, aprobado o rechazado, el cliente recibe un **SMS con los datos**.

| | Pago por número | Pago con TAG |
|---|---|---|
| Quién inicia | El cliente, desde la app de su banco | El despachador, acercando su celular al TAG |
| Qué hace el cliente | Teclea número de la gasolinera, monto y referencia (o escanea un QR) | Hasta $300: nada. Más de $300: dicta el PIN que le llegó por SMS |
| Riel | Transferencia DiMo/SPEI al número de la estación | Cargo autorizado una sola vez al dar de alta el TAG (ver 7.2 "Cómo se cobra") |
| Conciliación | Referencia corta de la bomba en el concepto (ej. `B4-7Q2K`) | El cobro nace ligado a la bomba |
| Alta previa | No | Sí, una vez |
| Aviso al cliente | El comprobante de su banco | SMS después de cada cobro aprobado o rechazado |

## 7.1 Pago por número

### Flujo

```mermaid
sequenceDiagram
  participant D as Despachador (App Bomba)
  participant API as CargaCel API
  participant BC as App banco cliente
  participant BE as Banco estación
  D->>API: POST /v1/cobros-numero {bombaId, monto}
  API-->>D: {numeroEstacion, referencia "B4-7Q2K", qrPayload}
  D->>BC: Cliente ve número + referencia (o escanea el QR)
  BC->>BC: DiMo: número de la gasolinera, monto, concepto = referencia
  BC->>BE: Transferencia SPEI
  BE-->>API: Webhook depósito {referencia, monto, claveRastreo}
  API-->>D: Estado PAGADO (SSE)
  API->>BC: Ticket por SMS/WhatsApp con enlace de factura
```

### Reglas

- La estación debe tener su número celular **ligado a DiMo** en su cuenta de cobro. Un número solo puede estar ligado a una cuenta a la vez.
- La referencia es corta, sin caracteres ambiguos (sin O/0 ni I/1), única por estación y **vence a los 10 minutos**.
- La API empata el depósito por **referencia + monto**. Si el monto no coincide, el cobro queda en `REVISION` y el gerente lo resuelve en el portal.
- El cliente ve el nombre del titular antes de confirmar (lo muestra DiMo), así confirma que paga a la gasolinera correcta.

## 7.2 Pago con TAG

### Qué es

Un dispositivo físico en **formato llavero** con chip NFC de proximidad (ISO/IEC 14443, lectura a pocos centímetros). Lo trae la persona, **no va pegado al vehículo**: un sticker en el parabrisas se queda en el coche y cualquiera que lo maneje (o al que se lo presten) puede cargar con él. El llavero se liga al **celular de su dueño**, y cada cobro le avisa por SMS.

- Identificador único por TAG (`tagUid`) y número corto impreso al reverso (ej. `•• 7Q2K`) para soporte.
- En producción: chip con **firma distinta en cada lectura** (por ejemplo, NTAG 424 DNA), para que copiarlo no sirva.

### Alta del TAG (una sola vez)

1. El cliente recibe el llavero (en la estación o por pedido) y entra a la página de alta.
2. Acerca su celular al TAG y se lee el `tagUid`.
3. Escribe su número celular y lo confirma con un código por SMS.
4. **Autoriza el cargo** con el que se pagarán sus cobros con TAG (ver "Cómo se cobra").
5. CargaCel guarda TAG ↔ número (el número como hash + últimos 4 dígitos, igual que el doc 03).

### Reglas de cobro

| Monto de la transacción | Qué pasa |
|---|---|
| **Hasta $300.00** | Se cobra sin PIN ni confirmación. |
| **Más de $300.00** | Se envía un **PIN de 6 dígitos por SMS** al celular ligado. El cliente se lo dicta al despachador (o lo teclea en la App Bomba). El PIN vence en **3 minutos** y permite **3 intentos**; después, el cobro se rechaza. |

El límite de $300 es por transacción y queda configurable por TAG (el cliente puede bajarlo, nunca subirlo arriba del máximo de CargaCel).

### Flujo de cobro

```mermaid
sequenceDiagram
  participant D as Despachador (App Bomba)
  participant API as CargaCel API
  participant SMS as Proveedor SMS
  participant C as Celular del cliente
  participant P as Proveedor de cargo
  D->>D: Captura monto y acerca su celular al TAG (NFC)
  D->>API: POST /v1/cobros-tag {bombaId, tagUid, monto}
  alt monto <= $300
    API->>P: Cargo autorizado al alta
  else monto > $300
    API->>SMS: PIN de 6 dígitos
    SMS->>C: "Tu PIN CargaCel es 482913"
    API-->>D: PIN_REQUERIDO
    D->>API: POST /v1/cobros-tag/{id}/pin {pin}
    API->>P: Cargo autorizado al alta
  end
  P-->>API: Aprobado o rechazado
  API-->>D: AUTORIZADO o RECHAZADO (SSE)
  API->>SMS: Aviso de la transacción
  SMS->>C: Monto, comercio, fecha y hora, lugar (CP)
```

### SMS después de cada transacción

Se envía **siempre**, tanto si el cobro se aprueba como si se rechaza. Los datos del lugar salen del registro de la estación (municipio y código postal), así que no hace falta la ubicación del celular.

**Aprobado:**
```
CargaCel: Pago APROBADO $250.00 en Gasolinera Insurgentes, CP 03100 Benito Juárez. 09/12/26 14:52, bomba 4, TAG ••7Q2K. ¿No fuiste tú? Responde BLOQUEAR.
```

**Rechazado:**
```
CargaCel: Pago RECHAZADO $450.00 en Gasolinera Insurgentes, CP 03100 Benito Juárez. 09/12/26 14:55. Motivo: PIN incorrecto. ¿No fuiste tú? Responde BLOQUEAR.
```

- Campos: resultado, monto, nombre comercial de la estación, CP y municipio, fecha y hora, bomba, últimos 4 caracteres del TAG y, si se rechazó, el motivo.
- Si el cliente responde **BLOQUEAR**, el TAG se bloquea al instante y se le confirma por SMS.
- Un mensaje puede pasar de 160 caracteres y viajar en dos partes; el proveedor de SMS lo une.

### Cómo se cobra (riel del pago con TAG)

Para cobrar hasta $300 sin que el cliente apruebe en ese momento, el cliente tiene que **autorizar una sola vez**, al dar de alta el TAG, que se le cargue a su cuenta o tarjeta. El dinero va de su banco directo a la estación; CargaCel no lo guarda. Opciones a decidir con el proveedor:

| Opción | Ventaja | Cuidado |
|---|---|---|
| **Tarjeta tokenizada** (débito o crédito, vía un procesador certificado) | Aprobación en el momento | Requiere PCI-DSS a través del procesador y su comisión (doc 05 ya la contempla en fase 2) |
| **Domiciliación a la cuenta del cliente** | Comisión menor | Confirmar con el proveedor si el cargo se confirma en el momento; si no, alguien asume el riesgo de un cargo que falle después |

En el hackathon este proveedor se **simula**.

### TAG de flotilla

Es el mismo llavero, asignado a un **chofer** de la empresa en lugar de a un cliente. El cobro se valida contra las reglas de la flotilla (monto por carga, tope diario, combustibles permitidos) y el SMS llega al chofer y, si la empresa lo pide, al administrador. Ver el caso 2 del [doc 06](06-blockchain-fases-2-3.md).

### Seguridad

- **Llavero, no sticker:** el TAG va con la persona, no se queda en el coche.
- **Límite sin PIN de $300** por transacción; arriba de eso, PIN por SMS.
- **SMS en cada transacción**, aprobada o rechazada, para que el dueño detecte cualquier cobro que no reconozca.
- **Bloqueo inmediato** respondiendo BLOQUEAR, o desde la página de alta con código por SMS.
- Chip con firma dinámica en producción para que no se pueda copiar.
- El PIN nunca se guarda en claro: solo su hash, y caduca a los 3 minutos.

## 7.3 API

Se suman a la API v1 del doc 03.

| Método | Ruta | Uso | Body → respuesta |
|---|---|---|---|
| POST | `/v1/cobros-numero` | Crea la referencia de la bomba y devuelve el número DiMo de la estación | `{ bombaId, monto }` → `{ id, numeroEstacion, referencia, qrPayload, expiraEn }` |
| POST | `/v1/webhooks/spei` | Aviso de depósito en la cuenta de la estación (firma HMAC) | `{ referencia, monto, claveRastreo }` → `200` |
| POST | `/v1/tags/codigo` | Envía el código SMS para alta o baja de un TAG | `{ celular }` → `{ requestId }` |
| POST | `/v1/tags` | Liga un TAG a un número celular y registra la autorización de cargo | `{ tagUid, celular, requestId, codigo, autorizacionCargoId }` → `{ tagId, celularEnmascarado, limiteSinPin: "300.00" }` |
| DELETE | `/v1/tags/{tagUid}` | Da de baja un TAG | `{ requestId, codigo }` → `200` |
| POST | `/v1/cobros-tag` | La bomba leyó un TAG y pide cobrar | `{ bombaId, tagUid, monto }` → `{ id, estado: "AUTORIZADO" \| "RECHAZADO" \| "PIN_REQUERIDO", motivo, expiraEn }` |
| POST | `/v1/cobros-tag/{id}/pin` | Valida el PIN que dicta el cliente | `{ pin }` → `{ estado, intentosRestantes }` |
| POST | `/v1/cobros-tag/{id}/pin/reenviar` | Reenvía el PIN (máximo 1 vez) | → `{ expiraEn }` |
| POST | `/v1/webhooks/sms` | SMS entrante del cliente (ej. BLOQUEAR) | `{ de, texto }` → `200` |

## 7.4 Estados del cobro

```mermaid
stateDiagram-v2
  [*] --> CREADO
  CREADO --> ESPERANDO_PAGO: pago por número
  ESPERANDO_PAGO --> PAGADO: depósito con referencia y monto
  ESPERANDO_PAGO --> REVISION: monto distinto
  ESPERANDO_PAGO --> EXPIRADO: 10 min sin depósito
  CREADO --> CARGO_ENVIADO: TAG, monto hasta $300
  CREADO --> PIN_REQUERIDO: TAG, monto mayor a $300
  PIN_REQUERIDO --> CARGO_ENVIADO: PIN correcto
  PIN_REQUERIDO --> RECHAZADO: 3 intentos o 3 min
  CARGO_ENVIADO --> AUTORIZADO
  CARGO_ENVIADO --> RECHAZADO: fondos, TAG bloqueado, límite
  PAGADO --> CONCILIADO
  AUTORIZADO --> CONCILIADO
  REVISION --> CONCILIADO: gerente lo resuelve
  CONCILIADO --> [*]
  RECHAZADO --> [*]
```

Cada paso a `AUTORIZADO` o `RECHAZADO` de un cobro con TAG dispara el SMS de aviso.

## 7.5 Cambios al modelo de datos (doc 03)

| Tabla | Cambio |
|---|---|
| `cobro` | Nuevos campos `forma_pago` (`numero` \| `tag`), `referencia_bomba`, `tag_id`, `pin_requerido` (bool), `pin_intentos`, `motivo_rechazo`, `sms_aviso_enviado_en` |
| `estacion` | Nuevos `numero_dimo`, `codigo_postal` y `municipio` (para el SMS) |
| `tag` (nueva) | id, tag_uid, numero_impreso, tipo (`personal` \| `flotilla`), celular_hash, celular_ultimos4, limite_sin_pin (default 300.00), autorizacion_cargo_id, estado (`activo` \| `bloqueado` \| `baja`), empresa_id, chofer_id, creado_en |
| `pin_cobro` (nueva) | cobro_id, pin_hash, expira_en, intentos, reenviado (bool) |

## 7.6 Decisiones abiertas

- [ ] **Riel del pago con TAG:** tarjeta tokenizada o domiciliación (ver 7.2 "Cómo se cobra"). Define el proveedor, la comisión y quién asume el riesgo de un cargo fallido.
- [ ] **Límite diario sin PIN:** se recomienda, además de los $300 por transacción, un tope diario sin PIN (por ejemplo, 3 cobros o $600 al día) para que un llavero perdido no se use muchas veces antes del bloqueo.
- [ ] **Quién entrega el llavero:** la estación en la bomba, o se pide en línea.
- [ ] **Pago por número:** los docs 02 y 03 proponen que el despachador teclee el celular del cliente y le llegue una solicitud CoDi. ¿Se mantiene como respaldo?
- [ ] **Proveedor de SMS** que permita recibir respuestas (para BLOQUEAR).
