# MQTT Data Converter

MQTT Data Converter lets you handle messages on any topic with a custom payload. Devices must connect using `"device"` as the username and their Blynk Auth Token as the password. A user-defined script can parse incoming messages, update datastreams and metadata, log events, access existing values, or publish messages back to the device. For downlink, the script subscribes to specific datastream updates, and whenever a value changes, Blynk executes the converter to send the new value to the device. The script can also translate the Blynk reboot command into a message the device understands.

The script must declare at least one of the handler functions:

* `handleUplink` — runs for every message the device publishes
* `handleDownlink` — runs when a datastream registered in `initialize` gets a new value
* `handleRebootCommand` — runs when a reboot command is sent to the device

<figure><img src="../../../.gitbook/assets/mqtt-data-converter-editor.png" alt=""><figcaption></figcaption></figure>

## Examples

**Handle uplink MQTT message and update datastream value**

```javascript
function handleUplink(context) {
  const { mqtt, device, topic, payload } = context;

  // Check the message topic
  if (topic === 'data/sensors') {
      // Parse the message content
      const { temp, humid } = JSON.parse(new TextDecoder().decode(payload));

      // Update datastream values      
      device.setDataStreamValue('Temperature', temp);
      device.setDataStreamValue('Humidity', humid);
  }
}
```

**Handle datastream update and send MQTT message to the device**

```javascript
function initialize(context) {
  const { handler } = context;
  // Subscribe to all datastream "Mode" updates
  handler.registerDataStreamUpdates(["Mode"]);
}

function handleDownlink(context) {
  const { mqtt, device, update } = context;
  const { dataStream, value, ts } = update;

  // Check the datastream, which was updated
  if (dataStream.name === 'Mode') {
    // Send the new datastream value to the device on topic 'device/mode'
    mqtt.publishMessage("device/mode", String(value));
  }
}
```

**Send a reboot command to the device**

When the converter declares `handleRebootCommand`, Blynk runs it instead of publishing to the default reboot topic whenever a reboot is requested for the device.

```javascript
function handleRebootCommand(context) {
  const { mqtt } = context;
  mqtt.publishMessage('device/command', JSON.stringify({ action: 'reboot' }));
}
```

**Handle uplink with timestamped readings**

Pass a timestamp as the third argument of `setDataStreamValue` to store a reading at the time it was taken: a Unix time in milliseconds, or an ISO-8601 string. The timestamp must be within the last month and not in the future.

```javascript
function handleUplink(context) {
  const { device, topic, payload } = context;

  if (topic === 'data/history') {
    // [{ "ts": "2025-06-07T22:01:20Z", "temp": 21.5 }, ...]
    const readings = JSON.parse(new TextDecoder().decode(payload));
    for (const { ts, temp } of readings) {
      device.setDataStreamValue('Temperature', temp, ts);
    }
    log.info(`Stored ${readings.length} readings`);
  }
}
```

**Decode a binary payload**

```javascript
function handleUplink(context) {
  const { device, payload } = context;

  // 2 bytes: temperature * 100 (signed, big-endian), 1 byte: battery %
  const view = new DataView(payload);
  device.setDataStreamValue('Temperature', view.getInt16(0) / 100);
  device.setDataStreamValue('Battery', view.getUint8(2));
}
```

See [Protobuf Schema](./#protobuf-schema) for decoding Protocol Buffers messages.

## TypeScript declaration

```typescript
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
   * A metafield used for HTTP Data Converter authentication can't be changed.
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
 * Provides methods to interact with MQTT.
 */
interface MQTT {
  /**
   * Publishes a message to a topic. Up to 5 messages can be published, further messages are ignored.
   *
   * Note: The target device must be subscribed to the topic to receive the message.
   * Wildcard subscriptions using `+` are not supported.
   *
   * @param topic MQTT topic (must be up to 1000 characters)
   * @param payload Message payload (must be up to 1 MB). Strings are encoded as UTF-8.
   * @throws Error if topic is empty or contains more than 1000 symbols
   * @throws Error if payload is not a string or an ArrayBuffer, or is too long
   */
  publishMessage(topic: string, payload?: string | ArrayBuffer): void;
}

/**
 * Represents a Blynk datastream.
 */
interface DataStream {
  id: number;
  name: string;
  pin: string;
}

/**
 * Represents a datastream update for downlink.
 */
interface DataStreamUpdate {
  dataStream: DataStream;
  value: DataStreamValue;
  ts: number; // Unix epoch timestamp in milliseconds
}

/**
 * Handler object for initialization.
 */
interface Handler {
  /**
   * Registers datastreams for downlink updates. Requires `handleDownlink` to be declared.
   * @param dataStreamNames List of datastream names to subscribe
   * @throws Error if datastream names are not an array of strings, contain more than 1000 symbols,
   *   or contain more than 256 values
   */
  registerDataStreamUpdates(dataStreamNames: string[]): void;
}

/**
 * Context object for initialization.
 */
interface InitializeContext {
  handler: Handler;
}

/**
 * Called once when the script is saved.
 * Note: Implementing this function is optional.
 * @param context Initialization context
 */
declare function initialize(context: InitializeContext): void;

/**
 * Context object for uplink handling.
 */
interface UplinkContext {
  mqtt: MQTT;
  device: Device;
  topic: string;
  payload: ArrayBuffer;
}

/**
 * Handles incoming uplink messages from devices.
 * Note: Implementing this function is optional.
 * @param context Uplink context
 */
declare function handleUplink(context: UplinkContext): void;

/**
 * Context object for downlink handling.
 */
interface DownlinkContext {
  mqtt: MQTT;
  device: Device;
  update: DataStreamUpdate;
}

/**
 * Handles downlink messages triggered by datastream updates.
 * Note: Implementing this function is optional.
 * @param context Downlink context
 */
declare function handleDownlink(context: DownlinkContext): void;

/**
 * Context object for reboot command handling.
 */
interface RebootCommandContext {
  mqtt: MQTT;
  device: Device;
}

/**
 * Handles the reboot command sent to the device.
 * Note: Implementing this function is optional.
 * @param context Reboot command context
 */
declare function handleRebootCommand(context: RebootCommandContext): void;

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
