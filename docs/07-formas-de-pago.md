# 7. Formas de pago del cliente: por número y con TAG

> Complementa los docs [02 (PRD)](02-prd-mvp.md) y [03 (arquitectura)](03-arquitectura.md). Mismo principio: **el dinero nunca pasa por CargaCel**; todo llega por SPEI directo a la CLABE de la estación.

## Resumen

El cliente puede pagar de dos formas:

1. **Pago por número:** el cliente paga desde la app de su banco (DiMo) al número celular de la gasolinera, con una referencia de la bomba.
2. **Pago con TAG:** un sticker en el parabrisas, ligado al celular del cliente. El despachador lo lee y al cliente le llega una solicitud de cobro CoDi que autoriza en su banco.

| | Pago por número | Pago con TAG |
|---|---|---|
| Quién inicia | El cliente, desde la app de su banco | El despachador, acercando su celular al TAG |
| Qué teclea el cliente | Número de la gasolinera, monto y referencia (o escanea un QR con todo) | Nada: solo autoriza la solicitud en su banco |
| Riel | Transferencia DiMo/SPEI al número de la estación | Solicitud de cobro CoDi a su número celular |
| Conciliación | Referencia corta de la bomba en el concepto (ej. `B4-7Q2K`) | El cobro nace ligado a la bomba |
| Alta previa | No | Sí, una vez: ligar el TAG a su número |
| Para quién | Cualquier cliente con app bancaria | Clientes frecuentes y flotillas |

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

Un sticker con chip NFC en el parabrisas, con un identificador único (`tagUid`). En producción puede llevar también RFID, como los TAG de casetas, para que una antena en la isla lo lea sin que el despachador se acerque. Algunas cadenas (G500, Hidrosina) ya usan TAG propios, sobre todo para flotillas.

### Alta del TAG (una sola vez)

1. El cliente entra a la página de alta y acerca su celular al TAG; se lee el `tagUid`.
2. Escribe su número celular y lo confirma con un código por SMS. Opcional: su placa.
3. CargaCel guarda la relación TAG ↔ número (el número como hash + últimos 4 dígitos, igual que el doc 03).

### Flujo de cobro

```mermaid
sequenceDiagram
  participant D as Despachador (App Bomba)
  participant API as CargaCel API
  participant K as Proveedor CoDi
  participant BC as App banco cliente
  participant BE as Banco estación
  D->>D: Captura monto y acerca el celular al TAG (NFC)
  D->>API: POST /v1/cobros-tag {bombaId, tagUid, monto}
  API->>API: Busca el celular ligado al TAG
  API->>K: Crear mensaje de cobro CoDi (notificación)
  K->>BC: "Gasolinera X te cobra $500 — bomba 4"
  BC->>BC: Cliente autoriza con contraseña/biometría
  BC->>BE: Transferencia SPEI
  K-->>API: Webhook: cobro liquidado (referencia SPEI)
  API-->>D: Estado AUTORIZADO (SSE)
```

### TAG de flotilla

Es el mismo sticker, pero ligado a una **empresa y un vehículo** en lugar de a un celular. No se manda solicitud a nadie: la carga se autoriza o se rechaza contra las reglas de la flotilla (monto por carga, tope diario, combustibles permitidos). Ver el caso 2 del [doc 06](06-blockchain-fases-2-3.md).

### Seguridad

- **El TAG solo identifica; no paga solo.** En el TAG personal, el cliente siempre autoriza en su banco. En el de flotilla, las reglas limitan cada carga.
- Un chip NFC simple se puede copiar. En producción conviene usar chips que generan una firma distinta en cada lectura (por ejemplo, NTAG 424 DNA).
- Se mantiene el límite de monto por cobro configurable por estación (doc 03).
- El dueño puede **dar de baja** un TAG robado o perdido con código por SMS.

### Fase 2

- Cobrar con TAG sin confirmar cada vez (domiciliación con convenio bancario).
- Lectura RFID con antena en la isla.

## 7.3 API

Se suman a la API v1 del doc 03. `POST /v1/cobros` (CoDi por notificación) se sigue usando por dentro en el pago con TAG.

| Método | Ruta | Uso | Body → respuesta |
|---|---|---|---|
| POST | `/v1/cobros-numero` | Crea la referencia de la bomba y devuelve el número DiMo de la estación | `{ bombaId, monto }` → `{ id, numeroEstacion, referencia, qrPayload, expiraEn }` |
| POST | `/v1/webhooks/spei` | Aviso de depósito en la cuenta de la estación (firma HMAC) | `{ referencia, monto, claveRastreo }` → `200` |
| POST | `/v1/tags/codigo` | Envía el código SMS para alta o baja de un TAG | `{ celular }` → `{ requestId }` |
| POST | `/v1/tags` | Liga un TAG a un número celular | `{ tagUid, celular, requestId, codigo, placa? }` → `{ tagId, celularEnmascarado }` |
| DELETE | `/v1/tags/{tagUid}` | Da de baja un TAG | `{ requestId, codigo }` → `200` |
| POST | `/v1/cobros-tag` | La bomba leyó un TAG. Personal → solicitud CoDi al número ligado; flotilla → valida las reglas | `{ bombaId, tagUid, monto, combustible }` → `{ tipo: "personal" \| "flotilla", id, estado, motivo }` |

## 7.4 Estados del cobro

```mermaid
stateDiagram-v2
  [*] --> CREADO
  CREADO --> ESPERANDO_PAGO: pago por número
  ESPERANDO_PAGO --> PAGADO: depósito con referencia y monto
  ESPERANDO_PAGO --> REVISION: monto distinto
  ESPERANDO_PAGO --> EXPIRADO: 10 min sin depósito
  CREADO --> ENVIADO: pago con TAG
  ENVIADO --> AUTORIZADO
  ENVIADO --> RECHAZADO
  ENVIADO --> EXPIRADO
  PAGADO --> CONCILIADO
  AUTORIZADO --> CONCILIADO
  REVISION --> CONCILIADO: gerente lo resuelve
  CONCILIADO --> [*]
```

## 7.5 Cambios al modelo de datos (doc 03)

| Tabla | Cambio |
|---|---|
| `cobro` | Nuevo campo `forma_pago` (`numero` \| `tag`); `canal` se mantiene; nuevo `referencia_bomba` (pago por número) y `tag_id` (pago con TAG) |
| `estacion` | Nuevo `numero_dimo` (número ligado a su cuenta de cobro) |
| `tag` (nueva) | id, tag_uid, tipo (`personal` \| `flotilla`), celular_hash, celular_ultimos4, placa, empresa_id, vehiculo_id, activo, creado_en, baja_en |

## 7.6 Decisiones abiertas

- [ ] Los docs 02 y 03 proponen que el despachador teclee el celular del cliente y le llegue una solicitud CoDi. ¿Se mantiene como respaldo si el TAG no se puede leer, o se reemplaza por el pago por número?
- [ ] Hardware del TAG para el piloto: stickers NFC comunes (NTAG213/215) o chips con firma dinámica desde el inicio.
- [ ] Quién entrega el TAG al cliente: la estación en la bomba, o se pide en línea.
- [ ] Proveedor que avise los depósitos SPEI a la cuenta de la estación (necesario para el pago por número).
