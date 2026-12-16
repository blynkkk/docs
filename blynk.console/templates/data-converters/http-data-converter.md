# HTTP Data Converter

HTTP Data Converter provides an endpoint that devices can use to send HTTP requests with any method, headers, and body. A user-defined script determines the authentication method (using either the device’s Blynk Auth Token or a [metadata value](../metadata/)). It can then update its datastreams and metadata, log events, and access existing datastream and metadata values. The script may also return a custom HTTP response that is passed back to the device.

<figure><img src="../../../.gitbook/assets/http-data-converter-editor.png" alt=""><figcaption></figcaption></figure>

Each HTTP Data Converter receives its own unique endpoint, identified by a token in the URL path. An example endpoint would look like:

```url
https://blynk.cloud/converter/ic1B-u8eoux39BLoKfIap1LTj62uqZQv
```

This token is used to identify which converter should handle the request. Devices can send requests to this endpoint using any HTTP method, include arbitrary query parameters or URL fragments, and may use either HTTPS or plain HTTP. The converter script will receive the request and can parse all parts of the URL, headers, and body as needed.

Request header names are case-insensitive: `headers['Authorization']`, `headers['authorization']` and `headers['AUTHORIZATION']` return the same value.

## Authentication

The `initialize` function selects how devices are authenticated:

* `handler.useBlynkAuthToken()` — the device sends its Blynk Auth Token. This is the default when the script has no `initialize` function.
* `handler.useAuthMetaField(name)` — the device sends the value of one of its metadata fields, for example a serial number or an IMEI. Only Text, Device Name, ICCID, IMEI, Device EUI and Number metadata can be used.

The script may call only one of them. `handleRequest` then passes the received value to `server.authenticateDevice()`, which returns the device or throws an `AuthenticationError`. A request can authenticate only one device: calling `authenticateDevice()` again with the same value returns the same device, with any other value it throws.

### Creating devices automatically

When the converter authenticates devices by metadata, it can also create them. Enable **Create devices automatically** in the **Endpoint setup** tab and choose the **Organization for new devices**. When `authenticateDevice()` receives a value that matches no existing device, Blynk creates a new device in that organization, with the authentication metadata set to the received value, and returns it. The new device has no owner. If the authentication metadata is a Device Name, the received value also becomes the device name. Enabling the option requires the permission to create devices.

Devices that were just created have `device.isNew` set to `true`, so the script can initialize them:

```javascript
function initialize(context) {
  const { handler } = context;
  handler.useAuthMetaField('Serial Number');
}

function handleRequest(context) {
  const { request, server } = context;
  const { headers, body } = request;

  let device;
  try {
    device = server.authenticateDevice(headers['Serial-Number']);
  } catch (e) {
    return { status: 403, body: e.message };
  }

  const { model, firmware, temp } = JSON.parse(new TextDecoder().decode(body));
  if (device.isNew) {
    device.setMetaFieldValue('Model', model);
    device.logEvent('device_registered', `Registered with firmware ${firmware}`);
  }
  device.setDataStreamValue('Temperature', temp);

  return { status: 200 };
}
```

## Examples

**Using Blynk Auth Token Authentication**

```javascript
// Initialization function
function initialize(context) {
  const { handler } = context;

  // Configure authentication to use Blynk Auth Token
  handler.useBlynkAuthToken();
}

// Handle incoming HTTP requests
function handleRequest(context) {
  const { request, server } = context;
  const { headers } = request;

  // Authenticate device using Blynk Auth Token
  let device;
  try {
    device = server.authenticateDevice(headers['Authorization']);
  } catch {
    return { status: 403, body: 'Invalid authentication token.' };
  }

  // Return a simple success response
  return { status: 200, body: 'Authenticated' };
}
```

**Using Metadata Authentication**

```javascript
function initialize(context) {
  const { handler } = context;

  // Authenticate device using a metadata field called "Serial Number"
  handler.useAuthMetaField("Serial Number");
}

function handleRequest(context) {
  const { request, server } = context;
  const { headers } = request;

  let device;
  try {
    // Authenticate device using the metadata field
    device = server.authenticateDevice(headers['Serial-Number']);
  } catch {
    return { status: 403, body: 'Invalid authentication token.' };
  }

  return { status: 200, body: 'Authenticated via metadata' };
}
```

**Parsing JSON body and updating DataStream values**

```javascript
function initialize(context) {
  const { handler } = context;
  handler.useBlynkAuthToken();
}

function handleRequest(context) {
  const { request, server } = context;
  const { headers, body } = request;

  // Authenticate the device
  const device = server.authenticateDevice(headers['Authorization']);

  // Parse incoming JSON payload
  const data = JSON.parse(new TextDecoder().decode(body));
  const { temp, humid } = data;

  // Update datastreams with new values
  device.setDataStreamValue('Temperature', temp);
  device.setDataStreamValue('Humidity', humid);

  return { status: 200, body: 'Datastreams updated' };
}
```

**Logging an Event**

```javascript
function initialize(context) {
  const { handler } = context;
  handler.useBlynkAuthToken();
}

function handleRequest(context) {
  const { request, server } = context;
  const { headers, body } = request;

  const device = server.authenticateDevice(headers['Authorization']);

  // Parse payload
  const { humid } = JSON.parse(new TextDecoder().decode(body));

  // Log an event if humidity exceeds threshold
  if (humid > 80 && device.getDataStreamValue('Humidity') <= 80) {
    device.logEvent('high_humidity', `Humidity reached ${humid}%`);
  }

  device.setDataStreamValue('Humidity', humid);

  return { status: 200, body: 'Success' };
}
```

**Handling Authentication and Incorrect Method Errors**

```javascript
function initialize(context) {
  const { handler } = context;
  handler.useBlynkAuthToken();
}

function handleRequest(context) {
  const { request, server } = context;
  const { method, headers } = request;

  // Ensure only POST requests are allowed
  if (method !== 'POST') {
    return { status: 405, body: 'Method Not Allowed' };
  }

  // Attempt device authentication
  let device;
  try {
    device = server.authenticateDevice(headers['Authorization']);
  } catch {
    return { status: 403, body: 'Invalid authentication token.' };
  }

  // If authentication succeeds, return success
  return { status: 200, body: 'Authenticated successfully' };
}
```

**Return a binary body**

```javascript
function initialize(context) {
  const { handler } = context;
  handler.useBlynkAuthToken();
}

function handleRequest(context) {
  // Create a custom binary payload
  const buffer = new ArrayBuffer(4);
  const dataView = new DataView(buffer);
  dataView.setInt8(0, 1);
  dataView.setInt8(1, 2);
  dataView.setInt8(2, 3);
  dataView.setInt8(3, 4);

  // Return response with headers and raw bytes
  return {
    status: 200,
    headers: {
      'Content-Type': 'application/octet-stream',
      'X-Custom-Header': 'SensorData'
    },
    body: buffer
  };
}
```

**Writing values with timestamps**

Devices that buffer readings can send them in one request. Pass a timestamp as the third argument of `setDataStreamValue` to store each reading at the time it was taken: a Unix time in milliseconds, or an ISO-8601 string such as `'2025-06-07T22:01:20+03:00'`. The timestamp must be within the last month and not in the future. The latest of the values becomes the datastream's current value.

```javascript
function initialize(context) {
  const { handler } = context;
  handler.useBlynkAuthToken();
}

function handleRequest(context) {
  const { request, server } = context;
  const { headers, body } = request;

  const device = server.authenticateDevice(headers['Authorization']);

  // [{ "ts": 1718000000000, "temp": 21.5 }, { "ts": 1718000060000, "temp": 21.7 }]
  const readings = JSON.parse(new TextDecoder().decode(body));
  for (const { ts, temp } of readings) {
    device.setDataStreamValue('Temperature', temp, ts);
  }

  return { status: 200, body: `Stored ${readings.length} readings` };
}
```

**Updating device metadata**

```javascript
function initialize(context) {
  const { handler } = context;
  handler.useBlynkAuthToken();
}

function handleRequest(context) {
  const { request, server } = context;
  const { headers, body } = request;

  const device = server.authenticateDevice(headers['Authorization']);
  const { firmware, lat, lon } = JSON.parse(new TextDecoder().decode(body));

  if (device.getMetaFieldValue('Firmware Version') !== firmware) {
    device.setMetaFieldValue('Firmware Version', firmware);
  }
  device.setMetaFieldValue('Installation Point', { lat, lon });

  return { status: 200 };
}
```

## TypeScript declaration

```typescript
/**
 * Provides helper methods for initialization (authentication setup, etc.)
 */
interface Handler {
  /**
   * Use a device metadata field for authentication.
   * Supported metadata types: Text, Device Name, ICCID, IMEI, Device EUI, Number.
   * @param metaFieldName Name of the metadata field
   * @throws Error if the metafield name is not provided, not a string or contains more than 1000 symbols
   */
  useAuthMetaField(metaFieldName: string): void;

  /**
   * Use Blynk Auth Token for authentication. This is the default when `initialize` is not declared.
   */
  useBlynkAuthToken(): void;
}

interface InitializeContext {
  handler: Handler;
}

/**
 * Initialize function: configure authentication.
 * Note: Implementing this function is optional.
 * @param context Script context
 */
declare function initialize(context: InitializeContext): void;

/**
 * Represents the incoming HTTP request.
 */
interface Request {
  method: string; // HTTP method ('GET', 'POST', etc.)
  uri: string;    // Request URI (e.g. '/converter/token?someRequestParam=abc')
  headers: Record<string, string>; // Header names are case-insensitive
  body: ArrayBuffer;
  isSecure: boolean; // true if HTTPS
}

/**
 * Represents the allowed value types for a datastream.
 * - number: for integer, double and enum datastreams
 * - string: for string datastreams
 * - { lon: number, lat: number }: for location datastreams
 */
type DataStreamValue = number | string | { lon: number; lat: number };

/**
 * Current state of a device datastream.
 */
interface DataStreamState {
  value: DataStreamValue | null; // Current device datastream value
  lastUpdatedAt: number | null; // Unix timestamp (ms) when the value was last updated, null if no value exists
}

/**
 * Timestamp of a datastream value: Unix time in milliseconds,
 * or an ISO-8601 string (e.g. '2025-06-07T22:01:20+03:00').
 */
type Timestamp = number | string;

/**
 * Values accepted by setMetaFieldValue, by metadata type:
 * - string: Text, Email, Device Name, Hotspot Name, IMEI, List (one of the list options)
 * - number: Number
 * - Coordinates, Address, Contact: the objects below
 */
type MetaFieldValue = string | number | Coordinates | Address | Contact;

interface Coordinates {
  lat: number; // -90 .. 90
  lon: number; // -180 .. 180
}

interface Address {
  streetAddress?: string;
  city?: string;
  state?: string;
  zip?: string;
  country?: string;
}

interface Contact {
  firstName?: string;
  lastName?: string;
  email?: string;
  phone?: string;
  streetAddress?: string;
  streetAddress2?: string;
  country?: string;
  city?: string;
  state?: string;
  zip?: string;
}

/**
 * DataStream property names.
 */
type DataStreamPropertyName = 'label' | 'color' | 'onBackColor' | 'offBackColor' |
  'onColor' | 'offColor' | 'onLabel' | 'offLabel' | 'labels' |
  'min' | 'max' | 'isOnPlay' | 'url' | 'urls' | 'step' | 'valueFormatting' |
  'suffix' | 'maximumFractionDigits' | 'opacity' | 'scale' | 'rotation' |
  'sortType' | 'isDisabled' | 'isHidden' | 'icons' | 'onImageUrl' | 'offImageUrl' |
  'page' | 'sound' | 'isMuted' | 'loop' | 'autoplay' | 'contentDesign' | 'backColor' |
  'darkUrl' | 'darkUrls' | 'darkOnImageUrl' | 'darkOffImageUrl';

/**
 * DataStream property names that accept boolean values.
 */
type DataStreamBooleanPropertyName = 'isOnPlay' | 'isDisabled' | 'isHidden' | 'isMuted' | 'loop' | 'autoplay';

/**
 * Represents a Blynk device.
 */
interface Device {
  /**
   * Device's assigned Blynk Auth Token.
   */
  blynkAuthToken: string;

  /**
   * true if the device was created by this request (see "Creating devices automatically").
   */
  isNew: boolean;

  /**
   * Gets the current value of a datastream.
   * @param dataStreamName Datastream name (required)
   * @returns the datastream value or `null`, if the datastream is missing or has no value
   * @throws Error if datastream name is not provided or contains more than 1000 symbols
   */
  getDataStreamValue(dataStreamName: string): DataStreamValue | null;

  /**
   * Gets the current value of a datastream and the time it was last updated.
   * @param dataStreamName Datastream name (required)
   * @returns the datastream state or `null`, if the datastream is missing
   * @throws Error if datastream name is not provided or contains more than 1000 symbols
   */
  getDataStream(dataStreamName: string): DataStreamState | null;

  /**
   * Updates the value of a device datastream.
   * Without a timestamp, the value is stored at the current time. Up to 256 datastreams can be updated,
   * further updates are ignored. If a datastream is updated several times, only the last value is applied.
   * With a timestamp, every call stores a separate value. The timestamp must be within the last month
   * and not in the future. Up to 100 timestamped values can be written per execution.
   * Note: For string values, the maximum length is 1024 characters.
   *
   * @param dataStreamName Datastream name
   * @param value New value for the datastream
   * @param timestamp Optional time of the value
   * @throws Error if the datastream name is not provided, empty, or contains more than 1000 symbols
   * @throws Error if datastream value is invalid or too long
   * @throws Error if the timestamp is invalid, older than 1 month or in the future
   * @throws Error if 100 timestamped values were already written
   */
  setDataStreamValue(dataStreamName: string, value: DataStreamValue, timestamp?: Timestamp): void;

  /**
   * Updates the datastream property value.
   * Note: You can provide up to 100 values. Each value should be up to 1000 characters in length.
   *
   * @param dataStreamName Datastream name
   * @param propertyName Property name to update
   * @param values New property values
   * @throws Error if the datastream name is not provided, empty, or contains more than 1000 symbols
   * @throws Error if the datastream property name is not provided, empty, contains more than 100 symbols or unknown
   * @throws Error if property value is invalid or too long
   */
  setProperty(dataStreamName: string, propertyName: DataStreamPropertyName, ...values: (string | number | boolean)[]): void;

  /**
   * Updates the datastream property value.
   *
   * @param dataStreamName Datastream name
   * @param propertyName Property name to update
   * @param value New property value
   * @throws Error if the datastream name is not provided, empty, or contains more than 1000 symbols
   * @throws Error if the datastream property name is not provided, empty, contains more than 100 symbols or unknown
   */
  setProperty(dataStreamName: string, propertyName: DataStreamBooleanPropertyName, value: boolean): void;

  /**
   * Logs an event for the device. Up to 5 events can be logged, further events are ignored.
   * @param code Event code (required)
   * @param description Event description (optional, up to 500 characters)
   * @throws Error if code is not provided, empty, or contains more than 1000 symbols
   * @throws Error if the description contains more than 500 symbols
   */
  logEvent(code: string, description?: string): void;

  /**
   * Gets the device metafield value, formatted as a string.
   * @param metaFieldName Metafield name (required)
   * @returns the metafield value or `null`, if the metafield is missing or has no value
   * @throws Error if the metafield name is not provided or contains more than 1000 symbols
   */
  getMetaFieldValue(metaFieldName: string): string | null;

  /**
   * Updates the device metafield value.
   * Supported metadata types: Text, Email, Device Name, Hotspot Name, IMEI, List, Number,
   * Coordinates, Address, Contact. Text values can be up to 1000 characters.
   * The metafield used for authentication can't be changed.
   *
   * @param metaFieldName Metafield name (required)
   * @param value New metafield value
   * @throws Error if the metafield name is not provided, contains more than 1000 symbols or is not found
   * @throws Error if the metafield is used for authentication or its type is not supported
   * @throws Error if the value is not provided or invalid
   */
  setMetaFieldValue(metaFieldName: string, value: MetaFieldValue): void;
}

/**
 * Represents the server context provided to the script.
 */
interface Server {
  /**
   * Authenticates a device using a token or a metadata field.
   * Only one device can be authenticated per request: calling it again with the same value
   * returns the same device.
   * @param token Auth token or metadata value
   * @returns the authenticated device
   * @throws AuthenticationError if token contains more than 1000 symbols
   * @throws AuthenticationError if another device was already authenticated in this request
   * @throws AuthenticationError if authentication fails
   */
  authenticateDevice(token: string): Device;
}

interface RequestContext {
  request: Request;
  server: Server;
}

/**
 * Represents the HTTP response returned by handleRequest.
 */
interface Response {
  status?: number; // 200 by default
  headers?: Record<string, string>; // Up to 100 headers, names up to 1024 characters, values up to 10 KB
  body?: string | ArrayBuffer; // Up to 1 MB
}

/**
 * HandleRequest function: process incoming request, update datastreams, log events, and return response.
 * Note: Implementing this function is required.
 *
 * @param context Script context
 * @returns HTTP response object
 */
declare function handleRequest(context: RequestContext): Response | void;

/**
 * Writes messages to the converter's Error Logs tab.
 * Up to 10 messages per execution, further messages are ignored.
 */
declare const log: {
  /**
   * @param message Log message, up to 1024 characters
   * @throws Error if the message is not a string or is too long
   */
  info(message: string): void;
  warn(message: string): void;
  error(message: string): void;
};

declare const crypto: {
  /**
   * Computes an HMAC-SHA256 signature. Up to 5 signatures can be computed per execution.
   * Strings are encoded as UTF-8.
   * @param key Secret key
   * @param data Data to sign
   * @returns the signature bytes
   * @throws Error if the key is empty, an argument has an invalid type or is longer than 1 MB
   */
  hmacSha256(key: string | ArrayBuffer | ArrayBufferView, data: string | ArrayBuffer | ArrayBufferView): ArrayBuffer;
};

/**
 * Encodes data to Base64. A string may only contain characters in the 0-255 range.
 */
declare function btoa(data: string | ArrayBuffer | ArrayBufferView): string;

/**
 * Decodes a Base64 string.
 * @throws Error if the string is not valid Base64 or decodes to no data
 */
declare function atob(base64: string): ArrayBuffer;

/**
 * Protocol Buffers support. Available when the converter has a Protobuf schema.
 */
declare const protobuf: {
  /**
   * Decodes a message.
   * @param messageType Fully-qualified message type name, e.g. 'package.Message'
   * @param payload Encoded message
   * @throws ProtobufError if the converter has no schema, the type is not defined or the payload is invalid
   */
  decode(messageType: string, payload: string | ArrayBuffer | ArrayBufferView): Record<string, any>;

  /**
   * Encodes a message.
   * @param messageType Fully-qualified message type name, e.g. 'package.Message'
   * @param message Message fields
   * @returns the encoded message, up to 1 MB
   * @throws ProtobufError if the converter has no schema, the type is not defined or a field is invalid
   */
  encode(messageType: string, message: Record<string, any>): ArrayBuffer;
};
```
