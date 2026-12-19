---
title: Definitions
sidebar_position: 2
description: REST API endpoints for Definitions
---

# Definitions

## GET `/definitions/v1/actions`

**List action definitions**

Returns the actions that can be added to a button, of every connection, with their option fields. A connection only reports its actions while it is running.

**Required scope:** `read`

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
			"canLearnOptionValues": false,
			"returnsValue": false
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

| Field                  | Type             | Description                                                                            |
| ---------------------- | ---------------- | -------------------------------------------------------------------------------------- |
| `connectionId`         | `string`         | Id of the connection that provides the action, or "internal" for the built-in actions. |
| `id`                   | `string`         | Action definition id, used as `definitionId` when adding an action to a button.        |
| `label`                | `string`         | Display name of the action.                                                            |
| `description`          | `string \| null` | Longer description of the action.                                                      |
| `options`              | `object[]`       | Input fields of the action, in display order.                                          |
| `canLearnOptionValues` | `boolean`        | Whether the module can fill in the option values from the current state of the device. |
| `returnsValue`         | `boolean`        | Whether the action returns a value that can be stored in a variable.                   |

---

## GET `/definitions/v1/actions/{connectionId}`

**List the action definitions of a connection**

Returns the actions of one connection that can be added to a button, with their option fields. A connection only reports its actions while it is running, so the list is empty while it is not.

**Required scope:** `read`

**Parameters:**

| Parameter      | In   | Type     | Description                                                                                                                           |
| -------------- | ---- | -------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `connectionId` | path | `string` | Id of the connection. "internal" holds the definitions built into Companion, and "custom" the custom actions, feedbacks and elements. |

**Example:**

`GET /api/v2/definitions/v1/actions/KJA1isEECHRDBTFjx-7tf`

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
			"canLearnOptionValues": false,
			"returnsValue": false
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

| Field                  | Type             | Description                                                                            |
| ---------------------- | ---------------- | -------------------------------------------------------------------------------------- |
| `connectionId`         | `string`         | Id of the connection that provides the action, or "internal" for the built-in actions. |
| `id`                   | `string`         | Action definition id, used as `definitionId` when adding an action to a button.        |
| `label`                | `string`         | Display name of the action.                                                            |
| `description`          | `string \| null` | Longer description of the action.                                                      |
| `options`              | `object[]`       | Input fields of the action, in display order.                                          |
| `canLearnOptionValues` | `boolean`        | Whether the module can fill in the option values from the current state of the device. |
| `returnsValue`         | `boolean`        | Whether the action returns a value that can be stored in a variable.                   |

---

## GET `/definitions/v1/actions/{connectionId}/{definitionId}`

**Get an action definition**

Returns an action definition with its option fields. A connection only reports its actions while it is running, so this is not found while it is not.

**Required scope:** `read`

**Parameters:**

| Parameter      | In   | Type     | Description                                                                                                                           |
| -------------- | ---- | -------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `connectionId` | path | `string` | Id of the connection. "internal" holds the definitions built into Companion, and "custom" the custom actions, feedbacks and elements. |
| `definitionId` | path | `string` | Id of the definition within the connection.                                                                                           |

**Example:**

`GET /api/v2/definitions/v1/actions/KJA1isEECHRDBTFjx-7tf/program`

**Response body:**

```json
{
	"data": {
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
		"canLearnOptionValues": false,
		"returnsValue": false
	}
}
```

**Successful response** (`200`) — The action definition

Response body:

| Field                  | Type             | Description                                                                            |
| ---------------------- | ---------------- | -------------------------------------------------------------------------------------- |
| `connectionId`         | `string`         | Id of the connection that provides the action, or "internal" for the built-in actions. |
| `id`                   | `string`         | Action definition id, used as `definitionId` when adding an action to a button.        |
| `label`                | `string`         | Display name of the action.                                                            |
| `description`          | `string \| null` | Longer description of the action.                                                      |
| `options`              | `object[]`       | Input fields of the action, in display order.                                          |
| `canLearnOptionValues` | `boolean`        | Whether the module can fill in the option values from the current state of the device. |
| `returnsValue`         | `boolean`        | Whether the action returns a value that can be stored in a variable.                   |

---

## GET `/definitions/v1/feedbacks`

**List feedback definitions**

Returns the feedbacks that can be added to a button, of every connection, with their option fields. A connection only reports its feedbacks while it is running.

**Required scope:** `read`

**Example:**

`GET /api/v2/definitions/v1/feedbacks`

**Response body:**

```json
{
	"data": [
		{
			"connectionId": "KJA1isEECHRDBTFjx-7tf",
			"id": "tally_program",
			"label": "Input is on Program",
			"description": null,
			"options": [
				{
					"id": "input",
					"type": "dropdown",
					"label": "Input"
				}
			],
			"canLearnOptionValues": false,
			"feedbackType": "boolean",
			"supportsInvert": false,
			"supportsStyleOverride": false
		}
	],
	"meta": {
		"total": 1,
		"limit": 100,
		"offset": 0
	}
}
```

**Successful response** (`200`) — List of feedback definitions

Response body (collection):

| Field                   | Type                               | Description                                                                                           |
| ----------------------- | ---------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `connectionId`          | `string`                           | Id of the connection that provides the feedback, or "internal" for the built-in feedbacks.            |
| `id`                    | `string`                           | Feedback definition id, used as `definitionId` when adding a feedback to a button.                    |
| `label`                 | `string`                           | Display name of the feedback.                                                                         |
| `description`           | `string \| null`                   | Longer description of the feedback.                                                                   |
| `options`               | `object[]`                         | Input fields of the feedback, in display order.                                                       |
| `canLearnOptionValues`  | `boolean`                          | Whether the module can fill in the option values from the current state of the device.                |
| `feedbackType`          | `boolean` \| `advanced` \| `value` | What the feedback gives: "boolean" is true or false, "advanced" is a style, and "value" is any value. |
| `supportsInvert`        | `boolean`                          | Whether the result of the feedback can be inverted. Only a boolean feedback can be.                   |
| `supportsStyleOverride` | `boolean`                          | Whether the feedback can be added to a button to change the properties of its style elements.         |

---

## GET `/definitions/v1/feedbacks/{connectionId}`

**List the feedback definitions of a connection**

Returns the feedbacks of one connection that can be added to a button, with their option fields. A connection only reports its feedbacks while it is running, so the list is empty while it is not.

**Required scope:** `read`

**Parameters:**

| Parameter      | In   | Type     | Description                                                                                                                           |
| -------------- | ---- | -------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `connectionId` | path | `string` | Id of the connection. "internal" holds the definitions built into Companion, and "custom" the custom actions, feedbacks and elements. |

**Example:**

`GET /api/v2/definitions/v1/feedbacks/KJA1isEECHRDBTFjx-7tf`

**Response body:**

```json
{
	"data": [
		{
			"connectionId": "KJA1isEECHRDBTFjx-7tf",
			"id": "tally_program",
			"label": "Input is on Program",
			"description": null,
			"options": [
				{
					"id": "input",
					"type": "dropdown",
					"label": "Input"
				}
			],
			"canLearnOptionValues": false,
			"feedbackType": "boolean",
			"supportsInvert": false,
			"supportsStyleOverride": false
		}
	],
	"meta": {
		"total": 1,
		"limit": 100,
		"offset": 0
	}
}
```

**Successful response** (`200`) — List of feedback definitions

Response body (collection):

| Field                   | Type                               | Description                                                                                           |
| ----------------------- | ---------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `connectionId`          | `string`                           | Id of the connection that provides the feedback, or "internal" for the built-in feedbacks.            |
| `id`                    | `string`                           | Feedback definition id, used as `definitionId` when adding a feedback to a button.                    |
| `label`                 | `string`                           | Display name of the feedback.                                                                         |
| `description`           | `string \| null`                   | Longer description of the feedback.                                                                   |
| `options`               | `object[]`                         | Input fields of the feedback, in display order.                                                       |
| `canLearnOptionValues`  | `boolean`                          | Whether the module can fill in the option values from the current state of the device.                |
| `feedbackType`          | `boolean` \| `advanced` \| `value` | What the feedback gives: "boolean" is true or false, "advanced" is a style, and "value" is any value. |
| `supportsInvert`        | `boolean`                          | Whether the result of the feedback can be inverted. Only a boolean feedback can be.                   |
| `supportsStyleOverride` | `boolean`                          | Whether the feedback can be added to a button to change the properties of its style elements.         |

---

## GET `/definitions/v1/feedbacks/{connectionId}/{definitionId}`

**Get a feedback definition**

Returns a feedback definition with its option fields. A connection only reports its feedbacks while it is running, so this is not found while it is not.

**Required scope:** `read`

**Parameters:**

| Parameter      | In   | Type     | Description                                                                                                                           |
| -------------- | ---- | -------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `connectionId` | path | `string` | Id of the connection. "internal" holds the definitions built into Companion, and "custom" the custom actions, feedbacks and elements. |
| `definitionId` | path | `string` | Id of the definition within the connection.                                                                                           |

**Example:**

`GET /api/v2/definitions/v1/feedbacks/KJA1isEECHRDBTFjx-7tf/program`

**Response body:**

```json
{
	"data": {
		"connectionId": "KJA1isEECHRDBTFjx-7tf",
		"id": "tally_program",
		"label": "Input is on Program",
		"description": null,
		"options": [
			{
				"id": "input",
				"type": "dropdown",
				"label": "Input"
			}
		],
		"canLearnOptionValues": false,
		"feedbackType": "boolean",
		"supportsInvert": false,
		"supportsStyleOverride": false
	}
}
```

**Successful response** (`200`) — The feedback definition

Response body:

| Field                   | Type                               | Description                                                                                           |
| ----------------------- | ---------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `connectionId`          | `string`                           | Id of the connection that provides the feedback, or "internal" for the built-in feedbacks.            |
| `id`                    | `string`                           | Feedback definition id, used as `definitionId` when adding a feedback to a button.                    |
| `label`                 | `string`                           | Display name of the feedback.                                                                         |
| `description`           | `string \| null`                   | Longer description of the feedback.                                                                   |
| `options`               | `object[]`                         | Input fields of the feedback, in display order.                                                       |
| `canLearnOptionValues`  | `boolean`                          | Whether the module can fill in the option values from the current state of the device.                |
| `feedbackType`          | `boolean` \| `advanced` \| `value` | What the feedback gives: "boolean" is true or false, "advanced" is a style, and "value" is any value. |
| `supportsInvert`        | `boolean`                          | Whether the result of the feedback can be inverted. Only a boolean feedback can be.                   |
| `supportsStyleOverride` | `boolean`                          | Whether the feedback can be added to a button to change the properties of its style elements.         |

---

## GET `/definitions/v1/elements`

**List style element definitions**

Returns the element types a button style can contain, of every connection, with the fields of their properties. The built-in types are those of the "internal" connection. Composite elements are listed per connection, and only while the connection is running.

**Required scope:** `read`

**Example:**

`GET /api/v2/definitions/v1/elements`

**Response body:**

```json
{
	"data": [
		{
			"type": "text",
			"connectionId": "internal",
			"elementId": "text",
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
| `connectionId` | `string`         | Id of the connection that provides the element: "internal" for the built-in types, or the connection of a composite element.       |
| `elementId`    | `string`         | Id of the element within the connection. For a built-in type, the type itself.                                                     |
| `name`         | `string`         | Display name of the element.                                                                                                       |
| `description`  | `string \| null` | Longer description of the element.                                                                                                 |
| `sections`     | `object[]`       | Properties of the element, in the sections the web UI shows them in. The field ids are the keys of the options of a style element. |

---

## GET `/definitions/v1/elements/{connectionId}`

**List the style element definitions of a connection**

Returns the element types of one connection, with the fields of their properties. Use "internal" for the built-in types. A connection only reports its composite elements while it is running, so the list is empty while it is not.

**Required scope:** `read`

**Parameters:**

| Parameter      | In   | Type     | Description                                                                                                                           |
| -------------- | ---- | -------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `connectionId` | path | `string` | Id of the connection. "internal" holds the definitions built into Companion, and "custom" the custom actions, feedbacks and elements. |

**Example:**

`GET /api/v2/definitions/v1/elements/KJA1isEECHRDBTFjx-7tf`

**Response body:**

```json
{
	"data": [
		{
			"type": "text",
			"connectionId": "internal",
			"elementId": "text",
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
| `connectionId` | `string`         | Id of the connection that provides the element: "internal" for the built-in types, or the connection of a composite element.       |
| `elementId`    | `string`         | Id of the element within the connection. For a built-in type, the type itself.                                                     |
| `name`         | `string`         | Display name of the element.                                                                                                       |
| `description`  | `string \| null` | Longer description of the element.                                                                                                 |
| `sections`     | `object[]`       | Properties of the element, in the sections the web UI shows them in. The field ids are the keys of the options of a style element. |

---

## GET `/definitions/v1/elements/{connectionId}/{elementId}`

**Get a style element definition**

Returns one element type with the fields of its properties. A built-in type is `internal/<type>`. A connection only reports its composite elements while it is running, so they are not found while it is not.

**Required scope:** `read`

**Parameters:**

| Parameter      | In   | Type     | Description                                                                                                                           |
| -------------- | ---- | -------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `connectionId` | path | `string` | Id of the connection. "internal" holds the definitions built into Companion, and "custom" the custom actions, feedbacks and elements. |
| `elementId`    | path | `string` | Id of the element within the connection. For a built-in type, the type itself.                                                        |

**Example:**

`GET /api/v2/definitions/v1/elements/KJA1isEECHRDBTFjx-7tf/text`

**Response body:**

```json
{
	"data": {
		"type": "text",
		"connectionId": "internal",
		"elementId": "text",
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
}
```

**Successful response** (`200`) — The element definition

Response body:

| Field          | Type             | Description                                                                                                                        |
| -------------- | ---------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `type`         | `string`         | Element type, such as "text", "image", "box" or "composite".                                                                       |
| `connectionId` | `string`         | Id of the connection that provides the element: "internal" for the built-in types, or the connection of a composite element.       |
| `elementId`    | `string`         | Id of the element within the connection. For a built-in type, the type itself.                                                     |
| `name`         | `string`         | Display name of the element.                                                                                                       |
| `description`  | `string \| null` | Longer description of the element.                                                                                                 |
| `sections`     | `object[]`       | Properties of the element, in the sections the web UI shows them in. The field ids are the keys of the options of a style element. |

---
