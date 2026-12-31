---
title: Buttons
sidebar_position: 5
description: REST API endpoints for Buttons
---

# Buttons

## POST `/buttons/v1`

**Create a button**

Creates a new, empty button at a location of a page. A location that already has a button is refused, unless `replace=true` is given.

**Required scope:** `write`

**Parameters:**

| Parameter | In    | Type     | Description                                                                               |
| --------- | ----- | -------- | ----------------------------------------------------------------------------------------- |
| `replace` | query | `string` | Set true to replace a button already at the location. Otherwise that is refused with 409. |

**Request body** (`application/json`):

| Field                  | Type                                                  | Required | Description                                                                                      |
| ---------------------- | ----------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------ |
| `location`             | `object`                                              | Yes      | Where to place the button.                                                                       |
| &nbsp;&nbsp;↳ `pageId` | `string`                                              | Yes      | Unique page id.                                                                                  |
| &nbsp;&nbsp;↳ `row`    | `integer`                                             | Yes      | Row of the button on the page.                                                                   |
| &nbsp;&nbsp;↳ `column` | `integer`                                             | Yes      | Column of the button on the page.                                                                |
| `type`                 | `button` \| `page-up` \| `page-down` \| `page-number` | Yes      | Type of button to create. More of the button may be given with it in future, as its type allows. |

**Example:**

`POST /api/v2/buttons/v1`

**Request body:**

```json
{
	"location": {
		"pageId": "ggmHXCUQ0RRXUwEr8HHtQ",
		"row": 0,
		"column": 1
	},
	"type": "button"
}
```

**Response body:**

```json
{
	"data": {
		"id": "bank:4kZ3cS6pXyIb2xUuDqQvH",
		"type": "button",
		"location": null,
		"style": null,
		"steps": null
	},
	"meta": {
		"replacedControlId": null
	}
}
```

**Successful response** — Button created

Response body:

| Field                    | Type                                                                                                    | Description                                                                                           |
| ------------------------ | ------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `id`                     | `string`                                                                                                | Unique control id of the button.                                                                      |
| `type`                   | `button` \| `preset` \| `reference` \| `link` \| `page-up` \| `page-down` \| `page-number` \| `unknown` | Button type. More types may be added in future.                                                       |
| `location`               | `object \| null`                                                                                        | Where the button is placed, or null if it is not on a page.                                           |
| &nbsp;&nbsp;↳ `pageId`   | `string`                                                                                                | Unique page id.                                                                                       |
| &nbsp;&nbsp;↳ `row`      | `number`                                                                                                | Row of the button on the page.                                                                        |
| &nbsp;&nbsp;↳ `column`   | `number`                                                                                                | Column of the button on the page.                                                                     |
| `style`                  | `object \| null`                                                                                        | Style of the button, or null for a type of button whose style can not be edited.                      |
| &nbsp;&nbsp;↳ `elements` | `object[]`                                                                                              | Style elements, from the bottom layer up.                                                             |
| `steps`                  | `object[] \| null`                                                                                      | Steps of the button with their actions, or null for a type of button whose actions can not be edited. |

---

## GET `/buttons/v1/{controlId}`

**Get a button**

Returns a button with its type, location, style, and the actions of its steps.

**Required scope:** `read`

**Parameters:**

| Parameter   | In   | Type     | Description                                                            |
| ----------- | ---- | -------- | ---------------------------------------------------------------------- |
| `controlId` | path | `string` | Control id of the button, as returned by the page or button endpoints. |

**Example:**

`GET /api/v2/buttons/v1/bank:4kZ3cS6pXyIb2xUuDqQvH`

**Response body:**

```json
{
	"data": {
		"id": "bank:4kZ3cS6pXyIb2xUuDqQvH",
		"type": "button",
		"location": null,
		"style": null,
		"steps": null
	}
}
```

**Successful response** (`200`) — Button details

Response body:

| Field                    | Type                                                                                                    | Description                                                                                           |
| ------------------------ | ------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `id`                     | `string`                                                                                                | Unique control id of the button.                                                                      |
| `type`                   | `button` \| `preset` \| `reference` \| `link` \| `page-up` \| `page-down` \| `page-number` \| `unknown` | Button type. More types may be added in future.                                                       |
| `location`               | `object \| null`                                                                                        | Where the button is placed, or null if it is not on a page.                                           |
| &nbsp;&nbsp;↳ `pageId`   | `string`                                                                                                | Unique page id.                                                                                       |
| &nbsp;&nbsp;↳ `row`      | `number`                                                                                                | Row of the button on the page.                                                                        |
| &nbsp;&nbsp;↳ `column`   | `number`                                                                                                | Column of the button on the page.                                                                     |
| `style`                  | `object \| null`                                                                                        | Style of the button, or null for a type of button whose style can not be edited.                      |
| &nbsp;&nbsp;↳ `elements` | `object[]`                                                                                              | Style elements, from the bottom layer up.                                                             |
| `steps`                  | `object[] \| null`                                                                                      | Steps of the button with their actions, or null for a type of button whose actions can not be edited. |

---

## DELETE `/buttons/v1/{controlId}`

**Delete a button**

Deletes a button, leaving its location empty.

**Required scope:** `write`

**Parameters:**

| Parameter   | In   | Type     | Description                                                            |
| ----------- | ---- | -------- | ---------------------------------------------------------------------- |
| `controlId` | path | `string` | Control id of the button, as returned by the page or button endpoints. |

**Example:**

`DELETE /api/v2/buttons/v1/bank:4kZ3cS6pXyIb2xUuDqQvH`

**Successful response** — Button deleted

---

## PATCH `/buttons/v1/{controlId}/style/elements/{elementId}`

**Update a style element**

Changes properties of one style element of a button, such as the text of a text element. Only send the properties to change.

**Required scope:** `write`

**Parameters:**

| Parameter   | In   | Type     | Description                                                            |
| ----------- | ---- | -------- | ---------------------------------------------------------------------- |
| `controlId` | path | `string` | Control id of the button, as returned by the page or button endpoints. |
| `elementId` | path | `string` | Id of the style element.                                               |

**Request body** (`application/json`):

| Field     | Type     | Required | Description                                                                                |
| --------- | -------- | -------- | ------------------------------------------------------------------------------------------ |
| `options` | `object` | Yes      | Properties to change, keyed by property id. Properties that are left out keep their value. |

**Example:**

`PATCH /api/v2/buttons/v1/bank:4kZ3cS6pXyIb2xUuDqQvH/style/elements/text0`

**Request body:**

```json
{
	"options": {
		"text": {
			"isExpression": false,
			"value": "CAM 2"
		}
	}
}
```

**Response body:**

```json
{
	"data": {
		"id": "text0",
		"type": "text",
		"name": "Text",
		"usage": "auto",
		"connectionId": null,
		"elementId": null,
		"options": {
			"text": {
				"isExpression": false,
				"value": "CAM 1"
			}
		},
		"children": null
	}
}
```

**Successful response** (`200`) — Updated element

Response body:

| Field          | Type                                                                                                             | Description                                                                                                                                                                                                                                                              |
| -------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `id`           | `string`                                                                                                         | Unique element id within the button.                                                                                                                                                                                                                                     |
| `type`         | `text` \| `image` \| `box` \| `line` \| `group` \| `circle` \| `composite` \| `canvas` \| `reference` \| `gauge` | Element type. More types may be added in future.                                                                                                                                                                                                                         |
| `name`         | `string`                                                                                                         | Display name of the element.                                                                                                                                                                                                                                             |
| `usage`        | `auto` \| `text` \| `color` \| `image` \| `leds`                                                                 | What the element is used for when a legacy style is applied.                                                                                                                                                                                                             |
| `connectionId` | `string \| null`                                                                                                 | For a composite element, the id of the connection that provides it. Null for the other types.                                                                                                                                                                            |
| `elementId`    | `string \| null`                                                                                                 | For a composite element, its id within the connection. Null for the other types.                                                                                                                                                                                         |
| `options`      | `object`                                                                                                         | Properties of the element, keyed by property id. Most are an ExpressionOrValue. The properties of each type are listed by `GET /definitions/v1/elements/internal/{type}`, and those of a composite element by `GET /definitions/v1/elements/{connectionId}/{elementId}`. |
| `children`     | `object[] \| null`                                                                                               | Elements inside this one, for a group.                                                                                                                                                                                                                                   |

---

## POST `/buttons/v1/{controlId}/steps/{stepId}/action-sets/{setId}/entities`

**Add an action**

Adds an action to an action set, or an action or condition to a group of an action which has them, with any children. Options that are not given get the default of the definition.

**Required scope:** `write`

**Parameters:**

| Parameter    | In    | Type     | Description                                                                                                                                                                                             |
| ------------ | ----- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `controlId`  | path  | `string` | Control id of the button, as returned by the page or button endpoints.                                                                                                                                  |
| `stepId`     | path  | `string` | Step id. A button starts with step "0".                                                                                                                                                                 |
| `setId`      | path  | `string` | Action set id: "down" for when the button is pressed, "up" for when it is released, "rotate-left" and "rotate-right" for when it is rotated, or a number of milliseconds for when it is held that long. |
| `parentId`   | query | `string` | To add it to a group of another entity: the id of that entity. Needs `childGroup`.                                                                                                                      |
| `childGroup` | query | `string` | The id of the group of `parentId` to add it to.                                                                                                                                                         |
| `afterId`    | query | `string` | Add it right after this entity, which must be in the same group. Not with `beforeId`.                                                                                                                   |
| `beforeId`   | query | `string` | Add it right before this entity, which must be in the same group, such as the first to add it at the start. Not with `afterId`. With neither, it is added at the end.                                   |

**Request body** (`application/json`):

**Example:**

`POST /api/v2/buttons/v1/bank:4kZ3cS6pXyIb2xUuDqQvH/steps/0/action-sets/down/entities`

**Request body:**

```json
null
```

**Response body:**

```json
{
	"data": null
}
```

**Successful response** — Added

---

## PUT `/buttons/v1/{controlId}/steps/{stepId}/action-sets/{setId}/entities`

**Replace the actions of a set**

Replaces every action of an action set in one change, such as to reorder them. Each action is created new, with a new id. If any action is invalid, nothing is changed.

**Required scope:** `write`

**Parameters:**

| Parameter   | In   | Type     | Description                                                                                                                                                                                             |
| ----------- | ---- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `controlId` | path | `string` | Control id of the button, as returned by the page or button endpoints.                                                                                                                                  |
| `stepId`    | path | `string` | Step id. A button starts with step "0".                                                                                                                                                                 |
| `setId`     | path | `string` | Action set id: "down" for when the button is pressed, "up" for when it is released, "rotate-left" and "rotate-right" for when it is rotated, or a number of milliseconds for when it is held that long. |

**Request body** (`application/json`):

| Field      | Type       | Required | Description                                                                            |
| ---------- | ---------- | -------- | -------------------------------------------------------------------------------------- |
| `entities` | `object[]` | Yes      | The new actions of the set, in the order they run. An empty list removes every action. |

**Example:**

`PUT /api/v2/buttons/v1/bank:4kZ3cS6pXyIb2xUuDqQvH/steps/0/action-sets/down/entities`

**Request body:**

```json
{
	"entities": [
		{
			"type": "action",
			"connectionId": "KJA1isEECHRDBTFjx-7tf",
			"definitionId": "program",
			"options": {
				"input": {
					"isExpression": false,
					"value": 2
				}
			},
			"enabled": false,
			"headline": "string",
			"children": {},
			"storeResult": null,
			"outputTargets": {}
		}
	]
}
```

**Response body:**

```json
{
	"data": [null]
}
```

**Successful response** (`200`) — The new actions of the set

---

## PATCH `/buttons/v1/{controlId}/steps/{stepId}/action-sets/{setId}/entities/{entityId}`

**Update an action**

Changes an action, or a condition inside one such as in the "When True" group of "Logic: If statement". Only send what changes.

**Required scope:** `write`

**Parameters:**

| Parameter   | In   | Type     | Description                                                                                                                                                                                             |
| ----------- | ---- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `controlId` | path | `string` | Control id of the button, as returned by the page or button endpoints.                                                                                                                                  |
| `stepId`    | path | `string` | Step id. A button starts with step "0".                                                                                                                                                                 |
| `setId`     | path | `string` | Action set id: "down" for when the button is pressed, "up" for when it is released, "rotate-left" and "rotate-right" for when it is rotated, or a number of milliseconds for when it is held that long. |
| `entityId`  | path | `string` | Id of the action, or of a condition inside an action.                                                                                                                                                   |

**Request body** (`application/json`):

| Field           | Type      | Required | Description                                                                                                                                              |
| --------------- | --------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `options`       | `object`  | No       | Option values to change. Options that are left out keep their value.                                                                                     |
| `enabled`       | `boolean` | No       | Set false to skip it.                                                                                                                                    |
| `headline`      | `string`  | No       | Custom name. An empty string removes it.                                                                                                                 |
| `storeResult`   | `object`  | No       | For an action which gives a result, where to write the result. Null to stop writing it.                                                                  |
| `outputTargets` | `object`  | No       | For an action which runs a custom action, where to write its outputs, by output id. Null to stop writing one. Outputs that are left out are not changed. |
| `isInverted`    | `object`  | No       | For a boolean feedback, whether to invert its value.                                                                                                     |

**Example:**

`PATCH /api/v2/buttons/v1/bank:4kZ3cS6pXyIb2xUuDqQvH/steps/0/action-sets/down/entities/Ys0bqVZ1kKUlH2hSmmT6m`

**Request body:**

```json
{
	"options": {
		"input": {
			"isExpression": false,
			"value": 3
		}
	},
	"enabled": false,
	"headline": "string",
	"storeResult": null,
	"outputTargets": {},
	"isInverted": null
}
```

**Response body:**

```json
{
	"data": null
}
```

**Successful response** (`200`) — Updated

---

## DELETE `/buttons/v1/{controlId}/steps/{stepId}/action-sets/{setId}/entities/{entityId}`

**Remove an action**

Removes an action, or a condition inside one, with any children.

**Required scope:** `write`

**Parameters:**

| Parameter   | In   | Type     | Description                                                                                                                                                                                             |
| ----------- | ---- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `controlId` | path | `string` | Control id of the button, as returned by the page or button endpoints.                                                                                                                                  |
| `stepId`    | path | `string` | Step id. A button starts with step "0".                                                                                                                                                                 |
| `setId`     | path | `string` | Action set id: "down" for when the button is pressed, "up" for when it is released, "rotate-left" and "rotate-right" for when it is rotated, or a number of milliseconds for when it is held that long. |
| `entityId`  | path | `string` | Id of the action, or of a condition inside an action.                                                                                                                                                   |

**Example:**

`DELETE /api/v2/buttons/v1/bank:4kZ3cS6pXyIb2xUuDqQvH/steps/0/action-sets/down/entities/Ys0bqVZ1kKUlH2hSmmT6m`

**Successful response** — Removed

---
