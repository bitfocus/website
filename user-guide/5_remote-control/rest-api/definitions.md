---
title: Definitions
sidebar_position: 2
description: REST API endpoints for Definitions
---

# Definitions

## GET `/definitions/v1/actions`

**List action definitions**

Returns the actions that can be added to a button, with their option fields. A connection only reports its actions while it is running.

**Required scope:** `read`

**Parameters:**

| Parameter      | In    | Type     | Description                                                                          |
| -------------- | ----- | -------- | ------------------------------------------------------------------------------------ |
| `connectionId` | query | `string` | Only return the actions of this connection. Use "internal" for the built-in actions. |

**Example:**

`GET /api/v2/definitions/v1/actions`

**Response body:**

```json
{
	"data": [
		{
			"connectionId": "KJA1isEECHRDBTFjx-7tf",
			"id": "program",
			"label": "Set input on Program",
			"description": null,
			"options": [
				{
					"id": "input",
					"type": "dropdown",
					"label": "Input"
				}
			],
			"hasLearn": false,
			"hasResult": false
		}
	],
	"meta": {
		"total": 1,
		"limit": 100,
		"offset": 0
	}
}
```

**Successful response** (`200`) — List of action definitions

Response body (collection):

| Field          | Type             | Description                                                                            |
| -------------- | ---------------- | -------------------------------------------------------------------------------------- |
| `connectionId` | `string`         | Id of the connection that provides the action, or "internal" for the built-in actions. |
| `id`           | `string`         | Action definition id, used as `definitionId` when adding an action to a button.        |
| `label`        | `string`         | Display name of the action.                                                            |
| `description`  | `string \| null` | Longer description of the action.                                                      |
| `options`      | `object[]`       | Input fields of the action, in display order.                                          |
| `hasLearn`     | `boolean`        | Whether the module can fill in the options from the current device state.              |
| `hasResult`    | `boolean`        | Whether the action returns a value that can be stored in a variable.                   |

---

## GET `/definitions/v1/elements`

**List style element definitions**

Returns the element types a button style can contain, with the fields of their properties. Composite elements are listed per connection, and only while the connection is running.

**Required scope:** `read`

**Example:**

`GET /api/v2/definitions/v1/elements`

**Response body:**

```json
{
	"data": [
		{
			"type": "text",
			"connectionId": null,
			"elementId": null,
			"name": "Text",
			"description": null,
			"sections": [
				{
					"id": "content",
					"label": "Content",
					"fields": [
						{
							"id": "input",
							"type": "dropdown",
							"label": "Input"
						}
					]
				}
			]
		}
	],
	"meta": {
		"total": 1,
		"limit": 100,
		"offset": 0
	}
}
```

**Successful response** (`200`) — List of element definitions

Response body (collection):

| Field          | Type             | Description                                                                                                                        |
| -------------- | ---------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `type`         | `string`         | Element type, such as "text", "image", "box" or "composite".                                                                       |
| `connectionId` | `string \| null` | For a composite element, the id of the connection that provides it. Null for the other types.                                      |
| `elementId`    | `string \| null` | For a composite element, its id within the connection. Null for the other types.                                                   |
| `name`         | `string`         | Display name of the element.                                                                                                       |
| `description`  | `string \| null` | Longer description of the element.                                                                                                 |
| `sections`     | `object[]`       | Properties of the element, in the sections the web UI shows them in. The field ids are the keys of the options of a style element. |

---
