---
layout: "doc"
origin: "webclient"
language: "default features"
version: "athena.5rc1.1"
type: "features"
url: "/pages/docs/webclient/athena.5rc1.1/default features/features.html"
toc: true
---

```js
global-features
	'full screen planning' {
		'plannings': list non-empty feature 'planning'
	}
	'dashboard' {
		'dashboard': feature 'dashboard 2'
	}
	'layout' {
		'density': stategroup @default: 'compact' (
			'compact' { }
			'comfortable' { }
		)
		'group table columns': stategroup @default: 'no' (
			'no' { }
			'yes' { }
		)
		'show menu': stategroup @default: 'full' (
			'sparse' { }
			'full' { }
		)
		'custom colors': stategroup @default: 'no' (
			'no' { }
			'yes' {
				'primary color': text
				'secondary color': text
				'tertiary color': text
				'error color': text
				'neutral color': text
				'neutral variant color': text
			}
		)
		'advanced features': stategroup @default: 'no' (
			'no' { }
			'yes' { }
		)
		'show rules': stategroup @default: 'no' (
			'no' { }
			'yes' { }
		)
		'show hidden properties': stategroup @default: 'no' (
			'no' { }
			'yes' { }
		)
	}
node-features
	'permissions' component stategroup @default: 'not set' @strategy (
		'user' binding user {
			'stategroup': binding stategroup {
				'state': binding state { }
			}
		}
		'node' binding node { }
		'not set' none
	)
	'dimension' component unbound stategroup @default: 'default' @strategy (
		'custom' {
			'width': number
			'height': number
		}
		'default' none
	)
	'margin' component unbound stategroup @default: 'default' @strategy (
		'custom' {
			'top': number
			'right': number
			'bottom': number
			'left': number
		}
		'default' none
	)
	'color' component unbound stategroup @default: 'auto' (
		'auto' { }
		'blue' { }
		'orange' { }
		'green' { }
		'red' { }
		'black' { }
		'grey' { }
		'grey light' { }
		'grey dark' { }
		'teal' { }
		'purple' { }
		'hex' text
	)
	'range' {
		'dimension': feature 'dimension'
		'margin': feature 'margin'
		'range start': stategroup (
			'static' number
			'dynamic' binding number { }
		)
		'ranges': list {
			'type': stategroup (
				'green' { }
				'blue' { }
				'orange' { }
				'red' { }
			)
			'range size': stategroup (
				'static' number
				'dynamic' binding number { }
			)
		}
		'value': binding number { }
		'style': stategroup (
			'progress bar' { }
			'gauge' { }
		)
	}
	'pie chart' {
		'dimension': feature 'dimension'
		'margin': feature 'margin'
		'query': binding nodes {
			'label': binding text { }
			'property': binding number { }
			'merge small slices': stategroup (
				'below percentage' number
				'no' { }
			)
			'sorting': stategroup (
				'yes' stategroup (
					'ascending' { }
					'descending' { }
				)
				'no' { }
			)
		}
	}
	'bar chart' {
		'dimension': feature 'dimension'
		'margin': feature 'margin'
		'query': binding nodes {
			'label': binding text { }
			'style': stategroup (
				'grouped' list {
					'property': binding number { }
					'color': feature 'color'
				}
				'stacked' list {
					'property': binding number { }
					'color': feature 'color'
				}
				'bar' binding number { }
			)
			'sorting': stategroup (
				'yes' {
					'direction': stategroup (
						'ascending' { }
						'descending' { }
					)
					'axis': stategroup (
						'single' binding number { }
						'sum' { }
					)
				}
				'no' { }
			)
		}
	}
	'line chart query' component {
		'dimension': feature 'dimension'
		'margin': feature 'margin'
		'label': binding text { }
		'lines': list {
			'property': binding number { }
			'color': feature 'color'
		}
		'style': stategroup (
			'line' { }
			'area' { }
		)
		'sort': binding number {
			'direction': stategroup (
				'ascending' { }
				'descending' { }
			)
		}
	}
	'chart value' component {
		'type': stategroup (
			'text' binding text { }
			'number' binding number { }
		// TODO 'state group' {
		// 	'property': query stategroup binding { }
		// }
		)
	}
	'custom table properties' component list binding { }
	'2d chart query' component {
		'title': text
		'x': feature 'chart value'
		'x label': stategroup @default: 'auto' (
			'auto' { }
			'text' binding text { }
		)
		'x axis title': stategroup @default: 'none' (
			'none' { }
			'set' text
		)
		'y axis title': stategroup @default: 'none' (
			'none' { }
			'set' text
		)
		'format x': stategroup @default: 'auto' (
			'auto' { }
			'day' { }
			'month' { }
			'month and year' { }
			'week' { }
			'week and year' { }
			'custom' list non-empty stategroup (
				'abbreviated weekday name' { }
				'full weekday name' { }
				'abbreviated month name' { }
				'full month name' { }
				'the locale’s date and time' { }
				'zero-padded day of the month' { }
				'space-padded day of the month' { }
				'microseconds' { }
				'ISO 8601 week-based year without century' { }
				'ISO 8601 week-based year with century' { }
				'hour (24-hour clock)' { }
				'hour (12-hour clock)' { }
				'day of the year' { }
				'month' { }
				'minute' { }
				'milliseconds' { }
				'either AM or PM' { }
				'quarter of the year' { }
				'milliseconds since UNIX epoch' { }
				'seconds since UNIX epoch' { }
				'second' { }
				'Monday-based (ISO 8601) weekday' { }
				'Sunday-based week of the year' { }
				'ISO 8601 week of the year' { }
				'Sunday-based weekday' { }
				'Monday-based week of the year' { }
				'the locale’s date' { }
				'the locale’s time' { }
				'year without century' { }
				'year with century' { }
				'time zone offset' { }
				'percent sign' { }
				'text' text
			)
		)
		'group x value': stategroup @default: 'no' (
			'no' { }
			'yes' stategroup @default: 'none' (
				'none' { }
				'week' { }
				'month' { }
				'quarter' { }
				'year' { }
			)
		)
		'size': stategroup @default: 'small' (
			'small' { }
			'medium' { }
			'large' { }
		)
		'bar mode': stategroup @default: 'grouped' (
			'grouped' { }
			'stacked' { }
		)
		'lines': list {
			'name': text @default: ""
			'y': binding number { }
```
setting `y aggregate` switches the default `sum` function to handle multiple y
values on the same x value.
```js
			'y aggregate': stategroup @default: 'sum' (
				'sum' { }
				'minimum' { }
				'maximum' { }
				'average' { }
			)
			'cumulative': stategroup @default: 'no' (
				'no' { }
				'yes' { }
			)
			'color': stategroup @default: 'auto' (
				'auto' { }
				'custom' text
			)
			'style': stategroup @default: 'line' (
				'line' {
					'stack': stategroup @default: 'no' (
						'no' { }
						'yes' { }
					)
					'shape': stategroup @default: 'linear' (
						'linear' { }
						'horizontal vertical' { }
						'vertical horizontal' { }
						'horizontal vertical horizontal' { }
						'vertical horizontal vertical' { }
						'spline' { }
					)
					'dash': stategroup @default: 'solid' (
						'solid' { }
						'dot' { }
						'dash dot' { }
						'long dash dot' { }
					)
				}
				'area' { }
				'bar' { }
			)
			'partition': stategroup @default: 'no' (
				'no' { }
				'yes' {
					'value': binding text { }
					'color': stategroup @default: 'auto' (
						'auto' { }
						'custom' binding text { }
					)
				}
			)
			'show legend': stategroup @default: 'yes' (
				'yes' { }
				'no' { }
			)
		}
		'drill down properties': stategroup @default: 'auto' (
			'auto' { }
			'custom' feature 'custom table properties'
		)
	}
	'line chart' binding nodes {
		'chart': feature 'line chart query'
	}
	'scatter chart' {
		'dimension': feature 'dimension'
		'margin': feature 'margin'
		'query': binding nodes {
			'label': binding text { }
			'x label': text
			'x property': binding number { }
			'y label': text
			'y property': binding number { }
			'style': stategroup (
				'dot' { }
				'connected dot' binding number {
					'sort': stategroup (
						'ascending' { }
						'descending' { }
					)
				}
				'bubble' binding number { }
			)
		}
	}
	'radar chart' {
		'dimension': feature 'dimension'
		'margin': feature 'margin'
		'query': binding nodes {
			'label': binding text { }
			'values': list binding number { }
			'style': stategroup (
				'spider' { }
				'radar' { }
			)
		}
	}
	'dashboard' {
		'cell width': number
		'cell height': number
		'grid gap': stategroup @default: 'yes' (
			'yes' number @default: 20
			'no' { }
		)
		'widgets': list {
			'x': number
			'width': number
			'y': number
			'height': number
			'widget': stategroup (
				'number' {
					'value': binding number { }
					'number size': stategroup (
						'large' { }
						'fixed' number
					)
					'unit size': stategroup @default: 'auto' (
						'auto' { }
						'fixed' number
					)
				}
				'range' feature 'range'
				'pie chart' feature 'pie chart'
				'bar chart' feature 'bar chart'
				'line chart' feature 'line chart'
				'scatter chart' feature 'scatter chart'
				'radar chart' feature 'radar chart'
				'legend' stategroup (
					'static' list {
						'label': text
						'color': feature 'color'
					}
					'dynamic' binding nodes {
						'label': binding text { }
					}
				)
			)
		}
	}
	'dashboard 2' {
		'permissions': feature 'permissions'
		'widgets': list stategroup (
			'grouped charts' feature 'grouped charts'
			'tabs' list {
				'name': text
				'widget': feature 'dashboard 2'
			}
		)
	}
	'grouped charts' component binding nodes {
		'include filters': stategroup @default: 'yes' (
			'yes' { }
			'no' { }
		)
		'filters': feature 'optional filters'
		'custom limit': feature 'optional query limit'
		'custom sorting': feature 'optional sorting'
		'charts': list stategroup (
			'2d chart' feature '2d chart query'
			'filter' stategroup @strategy (
				'text' binding text { }
				'number' binding number { }
				'stategroup' binding stategroup { }
			)
			'table' {
				'title': text
				'size': stategroup @default: 'small' (
					'small' { }
					'medium' { }
					'large' { }
				)
				'properties': feature 'custom table properties'
			}
		)
	}
	'label' component list non-empty stategroup @strategy (
		'static text' text
		'dynamic text' binding text { }
		'dynamic number' binding number { }
	)
	'optional label' component stategroup @default: 'not set' @strategy (
		'set' feature 'label'
		'not set' none
	)
	'labels' component list non-empty {
		'label': feature 'label'
	}
	'optional labels' component stategroup @default: 'not set' @strategy (
		'set' feature 'labels'
		'not set' none
	)
	'label with tooltip' component {
		'label': feature 'label'
		'tooltip': feature 'optional label'
	}
	'optional label with tooltip' component stategroup @default: 'not set' @strategy (
		'set' feature 'label with tooltip'
		'not set' none
	)
	'query property key' component stategroup @default: 'auto' @strategy (
		'auto' { }
		'set' text
	)
```
The properties of a query are its columns: they are shown in the table and can be
sorted and filtered. Every property has a label, and ‘number’, ‘text’ and
‘stategroup’ properties also take a filter.
```js
	'properties' component list stategroup @strategy (
		'stategroup' binding stategroup {
			'label': stategroup @default: 'auto' @strategy (
				'auto' { }
				'set' text
			)
```
Filter on the state of this stategroup.
```js
			'filter': stategroup @default: 'auto' (
```
Let the generator decide: a filter on a query or a custom query, and no
filter on the query of a ‘node’ feature, which is a detail view of a
single node.
```js
				'auto' { }
```
Only show entries that are in one of the ‘states to include’. The user
cannot change this filter.
```js
				'yes' {
					'states to include': list binding state { }
				}
```
The user selects the states to include.
```js
				'simple' { }
```
Do not filter on this property.
```js
				'none' none
			)
		}
		'number' binding number {
			'label': feature 'query property key'
			'filter': feature 'optional number filter'
		}
		'text' binding text {
			'label': feature 'query property key'
			'filter': feature 'optional text filter'
		}
		'file' binding file {
			'label': feature 'query property key'
		}
		'collection' binding collection {
			'label': feature 'query property key'
		}
		'command' binding command {
			'label': feature 'query property key'
		}
		'action' binding action {
			'label': feature 'query property key'
		}
	)
	// Common features
```
A number filter is added as a filter on the query column. Use ‘simple’ to let the
user choose the operator and the value, or ‘yes’ to set a fixed criteria that the
user cannot change.
```js
	'number filter' component stategroup @default: 'simple' (
```
A fixed criteria: an operator plus the value to compare against. That value is
either a ‘static’ number, or ‘now’ (the current time) with an optional
‘offset’. The offset is in the unit of the bound number property and can be
negative to select a moment in the past.
```js
		'yes' {
			'operator': stategroup (
				'smaller' { }
				'smaller equal' { }
				'greater' { }
				'greater equal' { }
				'equal' { }
			)
			'criteria': stategroup (
				'now' stategroup @strategy (
					'no offset' { }
					'offset' number
				)
				'static' number
			)
		}
```
The user chooses the operator and the value.
```js
		'simple' { }
	)
```
A text filter is added as a filter on the query column. The default ‘auto’ lets the
generator pick the most suitable filter for the property.
```js
	'text filter' component stategroup @default: 'auto' (
```
Let the generator pick the filter: a list of the referenced entries to select
from when the text is a reference, a text search otherwise.
```js
		'auto' { }
```
A fixed search pattern that the user cannot change.
```js
		'yes' {
			'criteria': text
```
Use ‘not in’ to exclude the rows that match the criteria.
```js
			'operator': stategroup @default: 'in' (
				'in' { }
				'not in' { }
			)
		}
```
A text search that the user fills in.
```js
		'simple' {
```
Use ‘not in’ to exclude the rows that match what the user fills in.
```js
			'operator': stategroup @default: 'in' (
				'in' { }
				'not in' { }
			)
		}
```
A list of the referenced entries, to either include (‘in’) or exclude
(‘not in’). Only for texts that are references; other texts get no filter.
```js
		'containment' {
			'operator': stategroup (
				'in' { }
				'not in' { }
			)
		}
	)
	// Optional variants of the filters above, adding the option of no filter at all. Only
	// 'properties' uses these, so they are not part of the common features.
```
Filter on this number property, or use ‘none’ for a column without a filter.
```js
	'optional number filter' component stategroup @default: 'auto' @strategy (
```
Let the generator decide: a simple filter on a query or a custom query, and no
filter on the query of a ‘node’ feature, which is a detail view of a single
node. This is the default, so a property without a filter needs no
configuration.
```js
		'auto' { }
		'set' feature 'number filter'
```
Do not filter on this property.
```js
		'none' none
	)
```
Filter on this text property, or use ‘none’ for a column without a filter.
```js
	'optional text filter' component stategroup @default: 'auto' @strategy (
```
Let the generator decide: the filter of the ‘auto’ state of ‘text filter’ on a
query or a custom query, and no filter on the query of a ‘node’ feature, which
is a detail view of a single node. This is the default, so a property without a
filter needs no configuration.
```js
		'auto' { }
		'set' feature 'text filter'
```
Do not filter on this property.
```js
		'none' none
	)
	// Common feature
	'filters' component list non-empty stategroup @strategy (
		'stategroup' binding stategroup {
			// A component feature cannot be referenced from a stategroup context, so the label
			// and the filter are inlined here.
			'label': stategroup @default: 'auto' @strategy (
				'auto' { }
				'set' text
			)
			'filter': stategroup @default: 'simple' (
				'yes' {
					'states to include': list binding state { }
				}
				'simple' { }
			)
			'show': stategroup @default: 'yes' (
				'yes' { }
				'no' { }
			)
		}
		'number' binding number {
			'label': feature 'query property key'
			'filter': feature 'number filter'
			'show': stategroup @default: 'yes' (
				'yes' { }
				'no' { }
			)
		}
		'text' binding text {
			'label': feature 'query property key'
			'filter': feature 'text filter'
			'show': stategroup @default: 'yes' (
				'yes' { }
				'no' { }
			)
		}
	)
	'optional filters' component stategroup @default: 'not set' @strategy (
		'set' feature 'filters'
		'not set' none
	)
	'node' component list non-empty stategroup (
		'number' binding number { }
		'text' binding text { }
		'stategroup' binding states {
			'node': feature 'optional node'
		}
		'file' binding file { }
		'command' binding command { }
		'query' {
			'label': feature 'label'
			'query': feature 'query'
		}
		'chart' {
			'label': feature 'label'
			'type': stategroup (
				'range' feature 'range'
				'pie chart' feature 'pie chart'
				'bar chart' feature 'bar chart'
				'line chart' feature 'line chart'
				'scatter chart' feature 'scatter chart'
				'radar chart' feature 'radar chart'
			)
		}
	)
	'query' component binding nodes {
		'custom sorting': feature 'optional sorting'
		'custom limit': feature 'optional query limit'
		'filters': feature 'optional filters'
		'properties': feature 'properties'
	}
	// Common feature
	'sorting' component {
		'direction': stategroup (
			'ascending' { }
			'descending' { }
		)
		'type': stategroup (
			'number' binding number { }
			'text' binding text { }
			'stategroup' binding stategroup { }
		)
	}
	'optional sorting' component stategroup @default: 'not set' @strategy (
		'set' feature 'sorting'
		'not set' none
	)
	'query limit' component {
		'sample': stategroup @default: 'no' (
			'yes' {
				'sample size': number
				'sample limit': number
			}
			'no' { }
		)
		'absolute limit': number
	}
	'optional query limit' component stategroup @default: 'not set' @strategy (
		'set' feature 'query limit'
		'not set' none
	)
	'flowchart' {
		'orientation': stategroup (
			'horizontal' none
			'vertical' none
		)
		'collection': binding nodes {
			'label': binding text { } //todo: make label
			'background color': feature 'planning color'
			'predecessors': binding nodes {
				'reference': binding text reference { }
			}
		}
	}
	// Planning features
	'planning holidays' component binding nodes {
		'holiday': binding text { }
		'start and end': feature 'start and end'
		'highlight background': stategroup @default: 'yes' (
			'yes' { }
			'state dependent' binding stategroup {
				'state to highlight': binding state { }
			}
			'no' { }
		)
	}
	'optional planning holidays' component stategroup @default: 'not set' @strategy (
		'set' feature 'planning holidays'
		'not set' none
	)
	'global property' component stategroup @strategy (
		'number' binding number { }
		'text' binding text { }
		'command' binding command { }
		'label' feature 'label'
	)
	'planning' component {
		'label': text
		'permissions': feature 'permissions'
		'default zoom level': feature 'zoom level'
		'has more zoom levels': stategroup @default: 'no' (
			'yes' list non-empty feature 'zoom level'
			'no' { }
		)
		'type': stategroup @default: 'default' (
			'default' { }
			'specific start and end' feature 'start and end'
			'user start and end' binding user {
				'start': binding number { }
				'end': binding number { }
			}
		)
		'windows': list non-empty {
			'label': text
			'rows': feature 'rows list'
			'bottom rows': feature 'optional custom rows'
		}
		'global properties': list feature 'global property'
		'holidays': feature 'optional planning holidays'
	}
	'planning rows' component binding nodes {
		'is reference set': feature 'is reference set'
		'items': feature 'planning items'
		'background items': feature 'optional background items'
		'children': feature 'optional rows list'
		'filters': feature 'optional filters'
		'custom sorting': feature 'optional sorting'
		'custom query limit': feature 'optional simple query limit' // default: 1000
		'label': feature 'label'
		'right label': feature 'optional label with tooltip'
		'node filters': feature 'optional node filters'
		'color': feature 'planning color'
		'background color': feature 'planning color'
		'tooltip': feature 'optional label'
		'start and end filter': feature 'optional start and end'
		'popup': feature 'optional popup'
		'entry creation command': feature 'optional entry creation'
		'partitioning': feature 'optional partitioning'
		'filters dependent on children or items': feature 'filters dependent on children or items'
		'icon bar': feature 'optional icon bar'
	}
	'optional rows' component stategroup @default: 'not set' @strategy (
		'set' feature 'planning rows'
		'not set' none
	)
	'planning row group' component {
		'selected items commands': feature 'optional select items'
		'rows': feature 'planning rows'
	}
	'rows list' component stategroup @strategy (
		'multiple' list non-empty feature 'planning row group'
		'singular' feature 'planning row group'
	)
	'optional rows list' component stategroup @default: 'not set' @strategy (
		'multiple' list non-empty feature 'planning row group'
		'singular' feature 'planning row group'
		'not set' none
	)
	'planning items' component binding nodes {
		'is reference set': feature 'is reference set'
		'start and end': feature 'start and end'
		'label': feature 'optional label'
		'more labels': feature 'optional labels'
		'filters': feature 'optional filters'
		'node filters': feature 'optional node filters'
		'color': feature 'planning color'
		'tooltip': feature 'optional label'
		'context menu': feature 'optional context menu'
		'custom sorting': feature 'optional sorting'
		'custom query limit': feature 'optional simple query limit' // default: 1000
		'draggable': feature 'optional draggable'
		'resizable': feature 'optional resizable'
		'popup': feature 'optional popup'
		'icon bar': feature 'optional icon bar'
	}
	'planning background items' component binding nodes {
		'is reference set': feature 'is reference set'
		'start and end': feature 'start and end'
		'label': feature 'optional label'
		'filters': feature 'optional filters'
		'node filters': feature 'optional node filters'
		'color': feature 'planning color'
		'tooltip': feature 'optional label'
		'context menu': feature 'optional context menu'
		'custom query limit': feature 'optional simple query limit' // default: 1000
	}
	'optional background items' component stategroup @default: 'not set' @strategy (
		'set' feature 'planning background items'
		'not set' none
	)
	'planning custom rows' component list {
		'label': feature 'label'
		'tooltip': feature 'optional label'
		'items': feature 'planning items'
		'background items': feature 'optional background items'
	}
	'optional custom rows' component stategroup @default: 'not set' @strategy (
		'set' feature 'planning custom rows'
		'not set' none
	)
	'selected items command' component binding command {
		'items': binding collection {
			'row': binding text reference { } // TODO: implement multiple rows deep
			'item': binding text reference { }
		}
	}
	'optional select items' component stategroup @default: 'not set' @strategy (
		'set' feature 'selected items command'
		'not set' none
	)
	'start and end' component {
		'start': binding number { }
		'end': binding number { }
	}
	'optional start and end' component stategroup @default: 'not set' @strategy (
		'set' feature 'start and end'
		'not set' none
	)
	'optional entry creation' component stategroup @default: 'not set' @strategy (
		'set' {
			'create': feature 'create command'
			'alternative create command': feature 'optional create command'
			'draggable': stategroup (
				'yes' { }
				'no' { }
			)
		}
		'not set' none
	)
	'create command' component binding command {
		'start': binding number { }
		'end': binding number { }
		'snap': feature 'snap'
	}
	'optional create command' component stategroup @default: 'not set' @strategy (
		'set' feature 'create command'
		'not set' none
	)
	'partitioning' component stategroup (
		'static' stategroup (
			'text' binding text { }
			'stategroup' binding stategroup { }
		)
		'dynamic' list non-empty {
			'label': text
			'type': stategroup (
				'text' binding text { }
				'stategroup' binding stategroup { }
			)
		}
	)
	'optional partitioning' component stategroup @default: 'not set' @strategy (
		'set' feature 'partitioning'
		'not set' none
	)
	'node filters' component list non-empty binding node { }
	'optional node filters' component stategroup @default: 'not set' @strategy (
		'set' feature 'node filters'
		'not set' none
	)
	'planning color' component stategroup @default: 'auto' @strategy (
		'auto' none
		'property' binding text { }
		'custom' text
	)
	'filters dependent on children or items' component { // todo: universeel maken met een query die leeg kan zijn
		'hide row when it has no items': stategroup @default: 'no' (
			'yes' { }
			'no' { }
		)
		'show option to filter by items': stategroup @default: 'no' (
			'yes' {
				'hide row when it has no items label': text @default: "Hide rows without items"
			}
			'no' { }
		)
		'hide row when it has no background items': stategroup @default: 'no' (
			'yes' { }
			'no' { }
		)
		'show option to filter by background items': stategroup @default: 'no' (
			'yes' {
				'hide row when it has no background items label': text @default: "Hide rows without background items"
			}
			'no' { }
		)
		'hide row when it has no child rows': stategroup @default: 'no' (
			'yes' { }
			'no' { }
		)
		'show option to filter by children': stategroup @default: 'no' (
			'yes' {
				'hide row when it has no child rows label': text @default: "Hide rows without child rows"
			}
			'no' { }
		)
	}
	'zoom level' component unbound {
		'name': text
		'type': stategroup (
			'month' {
				'months before current month': number @default: 1
				'months after current month': number @default: 36
				'default width': number @default: 2500
				'go left button months': number @default: 4
				'go right button months': number @default: 4
			}
			'week' {
				'weeks before current week': number @default: 1
				'weeks after current week': number @default: 52
				'default width': number @default: 2500
				'go left button weeks': number @default: 4
				'go right button weeks': number @default: 4
			}
			'day' {
				'days before today': number @default: 7
				'days after today': number @default: 31
				'default width': number @default: 2000
				'go left button days': number @default: 30
				'go right button days': number @default: 30
				'show weekends': stategroup @default: 'yes' (
					'yes' { }
					'no' { }
				)
			}
			'hour' {
				'days before today': number @default: 7
				'days after today': number @default: 31
				'default width': number @default: 15000
				'go left button days': number @default: 7
				'go right button days': number @default: 7
				'show weekends': stategroup @default: 'yes' (
					'yes' { }
					'no' { }
				)
				'show nights': stategroup @default: 'yes' (
					'yes' { }
					'no' {
						'start of day': number @default: 6
						'end of day': number @default: 18
					}
				)
			}
		)
	}
	'snap' component unbound stategroup (
		'none' { }
		'minute' number
		'day' { }
		'week' { }
		'month' { }
		'year' { }
	)
	'popup' component {
		'columns': feature 'popup columns'
		'has open view button': stategroup (
			'yes' {
				'label': text
			}
			'no' { }
		)
	}
	'popup column' component {
		'header': feature 'optional label'
		'header color': stategroup @default: 'auto' @strategy (
			'auto' none
			'custom' text
		)
		'width': stategroup @default: 'auto' @strategy (
			'auto' none
			'minimum' number // in rem, the column grows with its content
		)
		'node': feature 'node'
	}
	'popup columns' component stategroup @strategy (
		'multiple' list non-empty feature 'popup column'
		'singular' feature 'popup column'
	)
	'optional popup' component stategroup @default: 'not set' @strategy (
		'set' feature 'popup'
		'not set' none
	)
	'context menu' component list non-empty {
		'icon': stategroup @default: 'not set' @strategy (
			'set' text
			'not set' none
		)
		'command': binding command { }
	}
	'optional context menu' component stategroup @default: 'not set' @strategy (
		'set' feature 'context menu'
		'not set' none
	)
	'is reference set' component stategroup @default: 'no' @strategy (
		'yes' binding text reference { }
		'no' none
	)
	'icon bar' component list non-empty binding states {
		'tooltip': stategroup @default: 'not set' @strategy (
			'set' feature 'label'
			'not set' none
		)
	}
	'optional icon bar' component stategroup @default: 'not set' @strategy (
		'set' feature 'icon bar'
		'not set' none
	)
	'drop on row command' component binding command {
		'start': binding number { }
		'row scope': stategroup @default: 'self' (
			'self' { }
			'reference' binding text reference { }
		)
		'snap': feature 'snap'
	}
	'drop on item command' component binding command {
		'row scope': stategroup @default: 'self' (
			'self' { }
			'reference' binding text reference {
				'item': binding text reference { }
			}
		)
		'item': binding text reference { }
	}
	'optional drop on row command' component stategroup @default: 'not set' @strategy (
		'set' feature 'drop on row command'
		'not set' none
	)
	'optional drop on item command' component stategroup @default: 'not set' @strategy (
		'set' feature 'drop on item command'
		'not set' none
	)
	'draggable' component {
		'drop on row': feature 'optional drop on row command'
		'alternative drop on row': feature 'optional drop on row command'
		'drop on item': feature 'optional drop on item command'
		'alternative drop on item': feature 'optional drop on item command'
	}
	'optional draggable' component stategroup @default: 'not set' @strategy (
		'set' feature 'draggable'
		'not set' none
	)
	'resize command' component binding command {
		'value': binding number { }
	}
	'optional resize command' component stategroup @default: 'not set' @strategy (
		'set' feature 'resize command'
		'not set' none
	)
	'resizable' component {
		'left': feature 'optional resize command'
		'right': feature 'optional resize command'
		'snap': feature 'snap'
	}
	'optional resizable' component stategroup @default: 'not set' @strategy (
		'set' feature 'resizable'
		'not set' none
	)
	'optional node' component stategroup @default: 'not set' @strategy (
		'set' feature 'node'
		'not set' none
	)
	'simple query limit' component number
	'optional simple query limit' component stategroup @default: 'not set' @strategy (
		'set' feature 'simple query limit'
		'not set' none
	)
	'custom query' component {
		'name': text
		'select by default': stategroup @default: 'no' (
			'no' { }
			'yes' { }
		)
		'include dormant filter': stategroup @default: 'no' (
			'no' { }
			'yes' { }
		)
		'custom sorting': feature 'optional sorting'
		'custom limit': feature 'optional query limit'
		'filters': feature 'optional filters'
		'properties': feature 'properties'
	}
collection-features
	'comments' {
		'author': binding text { }
		'timestamp': binding number { }
		'body': binding text { }
		'attachments': stategroup @default: 'not set' @strategy (
			'not set' none
			'set' binding collection {
				'file name': binding text { }
				'file': binding file { }
			}
		)
	}
```
Custom filters are added as extra toggle filters on the collection. They are
only added on the ‘compact’ and ‘full’ views. For custom query filters are
specified separately.
```js
	'custom filters' stategroup @default: 'not set' @strategy (
		'set' feature 'filters'
		'not set' none
	)
	'custom queries' list feature 'custom query'
```
Shows the entries of a small collection as a list of labels, instead of a tree.
Ignored on large collections. Hovering an entry shows its outline properties and
its indicators.
```js
	'list' {
```
The text shown for an entry; the key when not set.
```js
		'label': stategroup @default: 'key' @strategy (
			'key' none
			'property' binding text { }
		)
```
A dot in front of the label for each listed state the entry is in.
```js
		'indicators': stategroup @default: 'not set' @strategy (
			'set' list non-empty binding stategroup {
				'states': list non-empty binding state {
```
The text next to the dot in the hover popup; "<state group>: <state>"
when not set.
```js
					'description': stategroup @default: 'auto' @strategy (
						'auto' none
						'set' text
					)
```
The color of the dot: the tertiary color by default, the style of the
state in the model (‘state’), or a ‘color’ value or style name.
```js
					'style': stategroup @default: 'default' (
						'default' { }
						'state' { }
						'color' text
					)
				}
			}
			'not set' none
		)
	}
stategroup-features
number-features
text-features
file-features
reference-set-features
	'custom queries' list feature 'custom query'
command-features
	'include in grid' none
action-features
	'include in grid' none
```
