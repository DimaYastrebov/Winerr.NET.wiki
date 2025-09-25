The `Winerr.NET.WebServer` provides a RESTful API for generating images and retrieving information about assets. This page describes all available endpoints, their parameters, and response formats.

All successful API responses are wrapped in a standard JSON structure:

```json
{
  "id": "resp_...",
  "object": "object.type",
  "created_at": 1758302400,
  "status": "completed",
  "data": { ... },
  "error": null,
  "usage": {
    "total_request_time_ms": 5
  }
}
```

In case of an error, the `data` field will be `null`, and the `error` field will contain error details.

---

## Authentication

If authentication is enabled in the `config.yml` file, the API uses keys to authorize requests.

**Important: Your API key is a secret!** Do not share it with others or expose it in any client-side code.

The key must be provided in the `Authorization` header using the `Bearer` scheme or via the `api_key` query parameter.

```http
Authorization: Bearer YOUR_API_KEY
```

**Example (cURL):**
```bash
curl http://localhost:5000/v1/styles \
  -H "Authorization: Bearer YOUR_API_KEY"
```

---

## Debugging and Headers

When generating images (`POST /v1/images/generate`), the response includes an `X-Usage-Details` header with metadata about the generation process:

```json
X-Usage-Details: {"totalRequestTimeMs":530,"generationTimeMs":525,"imageWidth":320,"imageHeight":150,"imageSizeBytes":12345}
```

*   `totalRequestTimeMs`: Total request processing time.
*   `generationTimeMs`: Net time spent rendering the image.
*   `imageWidth` / `imageHeight`: Dimensions of the image.
*   `imageSizeBytes`: Size of the image in bytes.

---

## Images

Endpoints for creating error window images.

### Create image
<span style="background-color: #333; color: #a9d18e; padding: 2px 6px; border-radius: 4px; font-family: monospace;">POST</span> <span style="font-family: monospace;">/v1/images/generate</span>

Generates a single error window image based on the provided configuration.

#### Request Body

| Parameter | Type | Status | Description |
| :--- | :--- | :--- | :--- |
| `style_id` | string | **Required** | The identifier of the style (e.g., `"Win7_Aero"`). |
| `content` | string | **Required** | The main text of the window. Use `\n` for line breaks. |
| `icon_id` | integer | **Required** | The numeric ID of the icon. |
| `title` | string | Optional | The text for the window's title bar. |
| `max_width` | integer | Optional | The maximum width of the content area in pixels. |
| `is_cross_enabled`| boolean | Optional | The state of the cross button (`true` for active, `false` for inactive). Defaults to `true`. |
| `button_alignment`| string | Optional | The alignment of the buttons: `"Left"`, `"Center"`, `"Right"`. If omitted, the default alignment from the style is used. |
| `sort_buttons` | boolean | Optional | If `true`, buttons are automatically sorted based on the style's predefined order. Defaults to `true`. |
| `buttons` | array | Optional | An array of button objects. Each object can contain `text` (string), `type` (string: `"Default"`, `"Recommended"`, `"Disabled"`), and `mnemonic` (boolean). |

#### Returns
Returns the raw `image/png` data with an HTTP status of `200 OK`.

---
*Example Request (cURL)*
```bash
curl http://localhost:5000/v1/images/generate \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "style_id": "Win7_Aero",
    "title": "Example",
    "content": "This is a test window.\nIt was generated via API.",
    "icon_id": 64,
    "buttons": [
      { "text": "OK", "type": "Recommended" }
    ]
  }' \
  --output example.png
```

### Create image batch
<span style="background-color: #333; color: #a9d18e; padding: 2px 6px; border-radius: 4px; font-family: monospace;">POST</span> <span style="font-family: monospace;">/v1/images/generate/batch</span>

Generates multiple images in a single request and returns them as an archive.

#### Request Body

| Parameter | Type | Status | Description |
| :--- | :--- | :--- | :--- |
| `requests` | array | **Required** | An array of request objects, where each object has the same structure as the body of the `/v1/images/generate` endpoint. |
| `archive_format` | string | Optional | The archive format: `"zip"` or `"tar"`. Defaults to `"zip"`. |
| `compression_level`| integer | Optional | The compression level for zip archives (0-9). Defaults to `6`. |

#### Returns
Returns an archive file (`application/zip` or `application/x-tar`).

---
*Example Request (cURL)*
```bash
curl http://localhost:5000/v1/images/generate/batch \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "archive_format": "zip",
    "requests": [
      { "style_id": "Win7_Aero", "content": "First image", "icon_id": 16 },
      { "style_id": "Win7_Basic", "content": "Second image", "icon_id": 32 }
    ]
  }' \
  --output batch.zip
```

---
## Styles

Endpoints for retrieving information about available styles.

### List styles
<span style="background-color: #333; color: #61affe; padding: 2px 6px; border-radius: 4px; font-family: monospace;">GET</span> <span style="font-family: monospace;">/v1/styles</span>

Returns a list of all available styles.

#### Returns
Returns a JSON object containing a list of styles.

*Example Response*
```json
{
  "id": "resp_...",
  "object": "style.list",
  "status": "completed",
  "data": [
    {
      "id": "Win7_Aero",
      "display_name": "Windows 7 (Aero)"
    },
    {
      "id": "Win7_Basic",
      "display_name": "Windows 7 (Basic)"
    }
  ]
}
```

### Retrieve style
<span style="background-color: #333; color: #61affe; padding: 2px 6px; border-radius: 4px; font-family: monospace;">GET</span> <span style="font-family: monospace;">/v1/styles/{styleId}</span>

Returns detailed information about a specific style, including its metrics.

#### Path Parameters

| Parameter | Type | Status | Description |
| :--- | :--- | :--- | :--- |
| `styleId` | string | **Required** | The ID of the style. |

#### Returns
Returns a JSON object with the full style details.

*Example Response*
```json
{
  "id": "resp_...",
  "object": "style.details",
  "status": "completed",
  "data": {
    "id": "Win7_Aero",
    "display_name": "Windows 7 (Aero)",
    "max_icon_id": 230,
    "metrics": {
      "expected_icon_size": { "width": 32, "height": 32 },
      "min_button_width": 66,
      "button_height": 21,
      "button_spacing": 8,
      "button_sort_order": ["Default", "Recommended", "Disabled"],
      "supported_button_types": ["Default", "Recommended", "Disabled"],
      "buttons_padding_left": 11,
      "buttons_padding_right": 11,
      "line_spacing": 0.0
    }
  }
}
```

### Retrieve style assets
<span style="background-color: #333; color: #61affe; padding: 2px 6px; border-radius: 4px; font-family: monospace;">GET</span> <span style="font-family: monospace;">/v1/styles/{styleId}/assets</span>

Returns URLs for all graphical assets (frame parts, buttons) used in the specified style.

#### Path Parameters

| Parameter | Type | Status | Description |
| :--- | :--- | :--- | :--- |
| `styleId` | string | **Required** | The ID of the style. |

#### Returns
Returns a JSON object mapping asset names to their URLs.

*Example Response*
```json
{
  "id": "resp_...",
  "object": "style.assets",
  "status": "completed",
  "data": {
    "frame_parts": {
      "top_left": "/v1/assets?path=Winerr.NET.Assets...",
      "top_center": "/v1/assets?path=..."
    },
    "buttons": {
      "default_left": "/v1/assets?path=...",
      "recommended_center": "/v1/assets?path=..."
    }
  }
}
```

---
## Icons

Endpoints for retrieving icon assets.

### Retrieve icon
<span style="background-color: #333; color: #61affe; padding: 2px 6px; border-radius: 4px; font-family: monospace;">GET</span> <span style="font-family: monospace;">/v1/styles/{styleId}/icons/{iconId}</span>

Returns a single icon image in `image/png` format.

#### Path Parameters

| Parameter | Type | Status | Description |
| :--- | :--- | :--- | :--- |
| `styleId` | string | **Required** | The ID of the style. |
| `iconId` | integer | **Required** | The numeric ID of the icon. |

### Retrieve icon spritesheet
<span style="background-color: #333; color: #61affe; padding: 2px 6px; border-radius: 4px; font-family: monospace;">GET</span> <span style="font-family: monospace;">/v1/styles/{styleId}/icons/spritesheet</span>

Returns a PNG spritesheet containing all icons for the specified style. The image is cached on the server.

### Retrieve icon map
<span style="background-color: #333; color: #61affe; padding: 2px 6px; border-radius: 4px; font-family: monospace;">GET</span> <span style="font-family: monospace;">/v1/styles/{styleId}/icons/map</span>

Returns a JSON object with a coordinate map for each icon on the spritesheet. The response is cached on the server.

#### Returns
*Example Response*
```json
{
  "id": "resp_...",
  "object": "icon.map",
  "status": "completed",
  "data": {
    "spritesheet_url": "/v1/styles/Win7_Aero/icons/spritesheet",
    "icon_size": { "width": 32, "height": 32 },
    "map": {
      "0": { "x": 0, "y": 0 },
      "1": { "x": 32, "y": 0 }
    }
  }
}
```

---
## Fonts

Endpoints for retrieving font information.

### List fonts
<span style="background-color: #333; color: #61affe; padding: 2px 6px; border-radius: 4px; font-family: monospace;">GET</span> <span style="font-family: monospace;">/v1/fonts</span>

Returns information about all available fonts, their sizes, and variations.

#### Returns
*Example Response*
```json
{
  "id": "resp_...",
  "object": "font.list",
  "status": "completed",
  "data": [
    {
      "name": "Segoe_UI",
      "sizes": {
        "8pt": {
          "variations": [
            "Black",
            "Black.Win7_Button.Default"
          ]
        },
        "9pt": {
          "variations": [ "Black.Win7Aero_title" ]
        }
      }
    }
  ]
}
```

---
## Utility

Utility endpoints.

### Retrieve asset by path
<span style="background-color: #333; color: #61affe; padding: 2px 6px; border-radius: 4px; font-family: monospace;">GET</span> <span style="font-family: monospace;">/v1/assets</span>

Allows fetching any asset by its full resource path. This is used by the URLs returned from the `/v1/styles/{styleId}/assets` endpoint.

#### Query Parameters

| Parameter | Type | Status | Description |
| :--- | :--- | :--- | :--- |
| `path` | string | **Required** | The full resource path of the asset. |

### Health check
<span style="background-color: #333; color: #61affe; padding: 2px 6px; border-radius: 4px; font-family: monospace;">GET</span> <span style="font-family: monospace;">/v1/health</span>

A simple endpoint to check if the server is running. Always returns a `200 OK` status if the server is operational.