---
title: Pages
sidebar_position: 4
description: REST API endpoints for Pages
---

# Pages

## GET `/pages/v1`

**List pages**

Returns all pages in page order, and the bounds of the button grid.

**Required scope:** `read`

**Example:**

`GET /api/v2/pages/v1`

**Response body:**

```json
{
	"data": [
		{
			"id": "ggmHXCUQ0RRXUwEr8HHtQ",
			"number": 1,
			"name": "Main"
		}
	],
	"meta": {
		"total": 1,
		"limit": 1,
		"offset": 0,
		"grid": {
			"minRow": 0,
			"maxRow": 3,
			"minColumn": 0,
			"maxColumn": 7
		}
	}
}
```

**Successful response** (`200`) — List of pages

Response body (collection):

| Field    | Type     | Description                                                  |
| -------- | -------- | ------------------------------------------------------------ |
| `id`     | `string` | Unique page id. It does not change when pages are reordered. |
| `number` | `number` | Position of the page in the page list.                       |
| `name`   | `string` | Display name of the page.                                    |

---

## GET `/pages/v1/{pageId}`

**Get a page**

Returns a page with the buttons placed on it.

**Required scope:** `read`

**Parameters:**

| Parameter | In   | Type     | Description                                             |
| --------- | ---- | -------- | ------------------------------------------------------- |
| `pageId`  | path | `string` | Unique page id, as returned by the list pages endpoint. |

**Example:**

`GET /api/v2/pages/v1/ggmHXCUQ0RRXUwEr8HHtQ`

**Response body:**

```json
{
	"data": {
		"id": "ggmHXCUQ0RRXUwEr8HHtQ",
		"number": 1,
		"name": "Main",
		"grid": {
			"minRow": 0,
			"maxRow": 3,
			"minColumn": 0,
			"maxColumn": 7
		},
		"controls": [
			{
				"row": 0,
				"column": 1,
				"controlId": "bank:4kZ3cS6pXyIb2xUuDqQvH",
				"type": "button"
			}
		]
	}
}
```

**Successful response** (`200`) — Page details

Response body:

| Field                     | Type       | Description                                                  |
| ------------------------- | ---------- | ------------------------------------------------------------ |
| `id`                      | `string`   | Unique page id. It does not change when pages are reordered. |
| `number`                  | `number`   | Position of the page in the page list.                       |
| `name`                    | `string`   | Display name of the page.                                    |
| `grid`                    | `object`   | Bounds of the button grid.                                   |
| &nbsp;&nbsp;↳ `minRow`    | `number`   | First row of the grid.                                       |
| &nbsp;&nbsp;↳ `maxRow`    | `number`   | Last row of the grid.                                        |
| &nbsp;&nbsp;↳ `minColumn` | `number`   | First column of the grid.                                    |
| &nbsp;&nbsp;↳ `maxColumn` | `number`   | Last column of the grid.                                     |
| `controls`                | `object[]` | Buttons on the page, by row then column.                     |

---

## PATCH `/pages/v1/{pageId}`

**Update a page**

Update a page. Currently only the name can be changed.

**Required scope:** `write`

**Parameters:**

| Parameter | In   | Type     | Description                                             |
| --------- | ---- | -------- | ------------------------------------------------------- |
| `pageId`  | path | `string` | Unique page id, as returned by the list pages endpoint. |

**Request body** (`application/json`):

| Field  | Type     | Required | Description                   |
| ------ | -------- | -------- | ----------------------------- |
| `name` | `string` | No       | New display name of the page. |

**Example:**

`PATCH /api/v2/pages/v1/ggmHXCUQ0RRXUwEr8HHtQ`

**Request body:**

```json
{
	"name": "Main"
}
```

**Response body:**

```json
{
	"data": {
		"id": "ggmHXCUQ0RRXUwEr8HHtQ",
		"number": 1,
		"name": "Main",
		"grid": {
			"minRow": 0,
			"maxRow": 3,
			"minColumn": 0,
			"maxColumn": 7
		},
		"controls": [
			{
				"row": 0,
				"column": 1,
				"controlId": "bank:4kZ3cS6pXyIb2xUuDqQvH",
				"type": "button"
			}
		]
	}
}
```

**Successful response** (`200`) — Updated page

Response body:

| Field                     | Type       | Description                                                  |
| ------------------------- | ---------- | ------------------------------------------------------------ |
| `id`                      | `string`   | Unique page id. It does not change when pages are reordered. |
| `number`                  | `number`   | Position of the page in the page list.                       |
| `name`                    | `string`   | Display name of the page.                                    |
| `grid`                    | `object`   | Bounds of the button grid.                                   |
| &nbsp;&nbsp;↳ `minRow`    | `number`   | First row of the grid.                                       |
| &nbsp;&nbsp;↳ `maxRow`    | `number`   | Last row of the grid.                                        |
| &nbsp;&nbsp;↳ `minColumn` | `number`   | First column of the grid.                                    |
| &nbsp;&nbsp;↳ `maxColumn` | `number`   | Last column of the grid.                                     |
| `controls`                | `object[]` | Buttons on the page, by row then column.                     |

---

## GET `/pages/v1/{pageId}/controls/{row}/{column}`

**Get the button at a location**

Returns the button placed at a location of a page.

**Required scope:** `read`

**Parameters:**

| Parameter | In   | Type      | Description                                             |
| --------- | ---- | --------- | ------------------------------------------------------- |
| `pageId`  | path | `string`  | Unique page id, as returned by the list pages endpoint. |
| `row`     | path | `integer` | Row of the button.                                      |
| `column`  | path | `integer` | Column of the button.                                   |

**Example:**

`GET /api/v2/pages/v1/ggmHXCUQ0RRXUwEr8HHtQ/controls/0/1`

**Response body:**

```json
{
	"data": {
		"row": 0,
		"column": 1,
		"controlId": "bank:4kZ3cS6pXyIb2xUuDqQvH",
		"type": "button"
	}
}
```

**Successful response** (`200`) — Button at the location

Response body:

| Field       | Type                                                                                                    | Description                                                                  |
| ----------- | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `row`       | `number`                                                                                                | Row of the button.                                                           |
| `column`    | `number`                                                                                                | Column of the button.                                                        |
| `controlId` | `string`                                                                                                | Unique control id of the button. It stays the same when the button is moved. |
| `type`      | `button` \| `preset` \| `reference` \| `link` \| `page-up` \| `page-down` \| `page-number` \| `unknown` | Button type. More types may be added in future.                              |

---
