# Data Converters

Data Converter lets IoT devices send arbitrary HTTP requests (to a provided endpoint) or MQTT messages with any body, topic, or method, and use a user-written script to handle them — parsing payloads and headers, authenticating the device, transforming and writing values to Blynk datastreams and metadata, logging events, and returning acknowledgements or replies — enabling easy integration of legacy or non-standard devices without changing firmware.

The Data Converter is configured within a [Device Template](../../../concepts/device-template.md) and can be accessed from the Blynk Console under: Developer Zone → Template your devices will use → Data Converters.

{% content-ref url="http-data-converter.md" %}
[http-data-converter.md](http-data-converter.md)
{% endcontent-ref %}

{% content-ref url="mqtt-data-converter.md" %}
[mqtt-data-converter.md](mqtt-data-converter.md)
{% endcontent-ref %}

## Script Runtime

Converter scripts run in a sandboxed JavaScript engine. Standard built-ins such as `JSON`, `Date`, `Math`, `Map`, `Set`, `Promise`, typed arrays, `DataView`, `TextEncoder` and `TextDecoder` are available. Network, file system and timer APIs are not.

Message bodies and payloads are passed to the script as an `ArrayBuffer`. Read them with `new TextDecoder().decode(body)` for text, or `new DataView(body)` for binary data. When a script returns or publishes binary data, it must pass an `ArrayBuffer` (for a `Uint8Array`, pass its `.buffer`).

Besides the objects passed to the handler functions, every script can use the following globals:

* `log` — writes a message to the converter's **Error Logs** tab
* `crypto.hmacSha256()` — computes an HMAC-SHA256 signature
* `btoa()` / `atob()` — Base64 encoding and decoding
* `protobuf.decode()` / `protobuf.encode()` — Protocol Buffers support, available when the converter has a [Protobuf schema](./#protobuf-schema)

### Logging

Use `log.info()`, `log.warn()` and `log.error()` inside a handler function to record diagnostic messages. They appear in the converter's **Error Logs** tab together with the device they relate to.

```javascript
function handleUplink(context) {
  const { device, payload } = context;
  const text = new TextDecoder().decode(payload);

  log.info(`Received ${text.length} characters`);

  const data = JSON.parse(text);
  if (data.temp === undefined) {
    log.warn('Message has no temperature reading');
    return;
  }
  device.setDataStreamValue('Temperature', data.temp);
}
```

### Signatures and Base64

`crypto.hmacSha256(key, data)` returns the HMAC-SHA256 signature as an `ArrayBuffer`. Both arguments can be a string (encoded as UTF-8), an `ArrayBuffer` or a typed array. Together with `btoa()` it can verify signed webhooks:

```javascript
const SECRET = 'my-shared-secret';

function toHex(buffer) {
  return Array.from(new Uint8Array(buffer), (b) => b.toString(16).padStart(2, '0')).join('');
}

function handleRequest(context) {
  const { request, server } = context;
  const { headers, body } = request;

  const signature = toHex(crypto.hmacSha256(SECRET, body));
  if (signature !== headers['X-Signature']) {
    return { status: 401, body: 'Invalid signature' };
  }

  const device = server.authenticateDevice(headers['Authorization']);
  const { temp } = JSON.parse(new TextDecoder().decode(body));
  device.setDataStreamValue('Temperature', temp);

  return { status: 200 };
}
```

`btoa(data)` encodes a string or binary data to Base64. A string passed to `btoa()` may only contain characters in the `0`–`255` range, as in browsers. `atob(base64)` decodes a Base64 string into an `ArrayBuffer`.

### Protobuf Schema

Devices that send [Protocol Buffers](https://protobuf.dev/) messages can be decoded without writing a parser by hand. Open **Converter Editor → Protobuf Schema** and paste the `.proto` definition your devices use. `proto2` and `proto3` syntax is supported; imports are not, so put all definitions in one file.

Once the schema is saved, the script can decode and encode messages by their fully-qualified type name (`package.Message`):

```javascript
// syntax = "proto3";
// package sensors;
//
// message Telemetry {
//   double temperature = 1;
//   double humidity = 2;
// }
//
// message Command {
//   string mode = 1;
// }

function handleUplink(context) {
  const { device, payload } = context;

  const telemetry = protobuf.decode('sensors.Telemetry', payload);
  device.setDataStreamValue('Temperature', telemetry.temperature);
  device.setDataStreamValue('Humidity', telemetry.humidity);
}

function handleDownlink(context) {
  const { mqtt, update } = context;

  const command = protobuf.encode('sensors.Command', { mode: String(update.value) });
  mqtt.publishMessage('device/command', command);
}
```

Values are converted as follows:

| Protobuf type                                     | JavaScript type                                                                       |
| ------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `double`, `float`, 32-bit integers                 | `number`                                                                              |
| 64-bit integers                                   | `number`, or a `string` when the value is beyond ±2^53. `encode` accepts both         |
| `bool`                                            | `boolean`                                                                             |
| `string`                                          | `string`                                                                              |
| `bytes`                                           | `ArrayBuffer`. `encode` also accepts a string or a typed array                        |
| `enum`                                            | value name as a `string` (a `number` for unknown values). `encode` accepts both       |
| `message`                                         | `object`                                                                              |
| `repeated`                                        | `Array`                                                                               |
| `map`                                             | `object`                                                                              |

Fields with explicit presence (`optional` fields and nested messages) are omitted from the decoded object when they are not set. Fields without presence are always present with their default value. `encode` rejects properties that are not declared in the message type, and skips properties set to `null` or `undefined`.

Errors raised by `protobuf.decode()` and `protobuf.encode()` have the name `ProtobufError`.

## Limitations

**HTTP Data Converter**

* Maximum request content length: 1 MB
* Maximum total headers size: 8 KB
* Maximum initial line length (method + URI + HTTP version): 4 KB
* The following HTTP request methods are supported: `GET`, `POST`, `PUT`, `HEAD`, `OPTIONS`, `PATCH`, `DELETE`, `CONNECT`, and `TRACE`
* When using authentication via metadata field, only the following metadata types are supported: Text, Device Name, ICCID, IMEI, Device EUI, Number. If multiple devices share the same metafield value, only one of them will be matched during authentication; the server’s behavior in this case is undefined.
* The `handleRequest` function must be declared
* Response: up to 100 headers (header names up to 1024 characters, values up to 10 KB) and a body up to 1 MB. Headers and bodies over these limits are dropped.
* Only 2 HTTP decoders are allowed per template

**MQTT Data Converter**

* Maximum uplink message size: 1 MB
* At least one of the functions `handleUplink`, `handleDownlink` or `handleRebootCommand` must be declared
* Up to 256 datastreams can be registered for downlink updates
* Only 1 MQTT decoder is allowed per template
* During a single script execution:
  * Maximum of 5 MQTT messages can be published, further messages are ignored

**Common**

* Maximum script length: 10,000 characters on Blynk.Cloud, 100,000 characters on private servers
* Maximum heap memory: 5 MB
* Maximum stack size: 128 KB
* During a single script execution:
  * Maximum of 256 datastreams can be updated with `setDataStreamValue(name, value)`; further updates are ignored
  * If a datastream is updated multiple times, only the last value will be applied
  * Maximum of 100 timestamped values can be written with `setDataStreamValue(name, value, timestamp)`. They also count toward the device's data import limit
  * Maximum of 5 events can be logged, further events are ignored
  * Maximum of 10 messages can be written with `log`, further messages are ignored
  * Maximum of 5 signatures can be computed with `crypto.hmacSha256()`
* Protobuf schema: the `.proto` definition can be up to 64 KB. A single `protobuf.decode()` or `protobuf.encode()` call handles up to 100,000 values and up to 64 levels of nested messages
* Error names are truncated to 100 characters, while error messages and stack traces are truncated to 1024 characters

These limits apply per script execution and are enforced to ensure reliability and performance of the Blynk backend. Also, see the TypeScript declarations for additional limits.
