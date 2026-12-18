---
layout: "doc"
origin: "auto-webclient"
language: "generator_annotations"
version: "athena.5rc2"
type: "grammar"
url: "/pages/docs/auto-webclient/athena.5rc2/generator_annotations/grammar.html"
toc: true
---

# Generator Contracts
## Default
The default generator.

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
			/// setting `y aggregate` switches the default `sum` function to handle multiple y
			/// values on the same x value.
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

	/// The properties of a query are its columns: they are shown in the table and can be
	/// sorted and filtered. Every property has a label, and 'number', 'text' and
	/// 'stategroup' properties also take a filter.
	'properties' component list stategroup @strategy (
		'stategroup' binding stategroup {
			'label': stategroup @default: 'auto' @strategy (
				'auto' { }
				'set' text
			)
			/// Filter on the state of this stategroup.
			'filter': stategroup @default: 'auto' (
				/// Let the generator decide: a filter on a query or a custom query, and no
				/// filter on the query of a 'node' feature, which is a detail view of a
				/// single node.
				'auto' { }
				/// Only show entries that are in one of the 'states to include'. The user
				/// cannot change this filter.
				'yes' {
					'states to include': list binding state { }
				}
				/// The user selects the states to include.
				'simple' { }
				/// Do not filter on this property.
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
	/// A number filter is added as a filter on the query column. Use 'simple' to let the
	/// user choose the operator and the value, or 'yes' to set a fixed criteria that the
	/// user cannot change.
	'number filter' component stategroup @default: 'simple' (
		/// A fixed criteria: an operator plus the value to compare against. That value is
		/// either a 'static' number, or 'now' (the current time) with an optional
		/// 'offset'. The offset is in the unit of the bound number property and can be
		/// negative to select a moment in the past.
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
		/// The user chooses the operator and the value.
		'simple' { }
	)

	/// A text filter is added as a filter on the query column. The default 'auto' lets the
	/// generator pick the most suitable filter for the property.
	'text filter' component stategroup @default: 'auto' (
		/// Let the generator pick the filter: a list of the referenced entries to select
		/// from when the text is a reference, a text search otherwise.
		'auto' { }
		/// A fixed search pattern that the user cannot change.
		'yes' {
			'criteria': text
			/// Use 'not in' to exclude the rows that match the criteria.
			'operator': stategroup @default: 'in' (
				'in' { }
				'not in' { }
			)
		}
		/// A text search that the user fills in.
		'simple' {
			/// Use 'not in' to exclude the rows that match what the user fills in.
			'operator': stategroup @default: 'in' (
				'in' { }
				'not in' { }
			)
		}
		/// A list of the referenced entries, to either include ('in') or exclude
		/// ('not in'). Only for texts that are references; other texts get no filter.
		'containment' {
			'operator': stategroup (
				'in' { }
				'not in' { }
			)
		}
	)

	// Optional variants of the filters above, adding the option of no filter at all. Only
	// 'properties' uses these, so they are not part of the common features.
	/// Filter on this number property, or use 'none' for a column without a filter.
	'optional number filter' component stategroup @default: 'auto' @strategy (
		/// Let the generator decide: a simple filter on a query or a custom query, and no
		/// filter on the query of a 'node' feature, which is a detail view of a single
		/// node. This is the default, so a property without a filter needs no
		/// configuration.
		'auto' { }
		'set' feature 'number filter'
		/// Do not filter on this property.
		'none' none
	)

	/// Filter on this text property, or use 'none' for a column without a filter.
	'optional text filter' component stategroup @default: 'auto' @strategy (
		/// Let the generator decide: the filter of the 'auto' state of 'text filter' on a
		/// query or a custom query, and no filter on the query of a 'node' feature, which
		/// is a detail view of a single node. This is the default, so a property without a
		/// filter needs no configuration.
		'auto' { }
		'set' feature 'text filter'
		/// Do not filter on this property.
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

	/// Custom filters are added as extra toggle filters on the collection. They are
	/// only added on the 'compact' and 'full' views. For custom query filters are
	/// specified separately.
	'custom filters' stategroup @default: 'not set' @strategy (
		'set' feature 'filters'
		'not set' none
	)

	'custom queries' list feature 'custom query'

	/// Shows the entries of a small collection as a list of labels, instead of a tree.
	/// Ignored on large collections. Hovering an entry shows its outline properties and
	/// its indicators.
	'list' {
		/// The text shown for an entry; the key when not set.
		'label': stategroup @default: 'key' @strategy (
			'key' none
			'property' binding text { }
		)
		/// A dot in front of the label for each listed state the entry is in.
		'indicators': stategroup @default: 'not set' @strategy (
			'set' list non-empty binding stategroup {
				'states': list non-empty binding state {
					/// The text next to the dot in the hover popup; "<state group>: <state>"
					/// when not set.
					'description': stategroup @default: 'auto' @strategy (
						'auto' none
						'set' text
					)
					/// The color of the dot: the tertiary color by default, the style of the
					/// state in the model ('state'), or a 'color' value or style name.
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
## Handheld
The handheld generator.

```js
global-features

node-features
	'text label' unbound text

	'string' component list non-empty stategroup @strategy (
		// 'icon' {
		// 	'name': text
		// }
		'static text' text
		'stategroup' binding stategroup { }
		'number' binding number { }
		'text' binding text { }
		'node' {
			'italic': stategroup @default: 'no' (
				'yes' { }
				'no' { }
			)
			'bold': stategroup @default: 'no' (
				'yes' { }
				'no' { }
			)
			'subtle': stategroup @default: 'no' (
				'yes' { }
				'no' { }
			)
			'underline': stategroup @default: 'no' (
				'yes' { }
				'no' { }
			)
			'font size': stategroup @default: 'normal' (
				'normal' { }
				'small' { }
				'large' { }
			)
			'value': feature 'string'
		}
	// 'file' binding file { }
	// 'command' binding command { }
	// 'action' binding action { }
	)

	'item list' {
		'collection': binding nodes {
			'layout': stategroup (
				'item list' {
					'properties': list non-empty feature 'string'
					'properties aside': list feature 'string'
				}
				'cards' {
					'sections': list non-empty feature 'string'
				}
			)
			'filters': feature 'optional filters'
			'sorting': feature 'optional sorting'
			'open view': stategroup @default: 'none' @strategy (
				'view' view
				'none' none
			)
		}
	}

	/// A month calendar of the entries of a collection. The start, and the optional end, are
	/// date or date and time numbers. Only the entries of the visible month are loaded.
	'calendar' {
		'collection': binding nodes {
			'title': binding text { }
			'start': binding number { }
			'end': stategroup @default: 'not set' @strategy (
				'set' binding number { }
				'not set' none
			)
			'open view': stategroup @default: 'none' @strategy (
				'view' view
				'none' none
			)
		}
	}

	'optional sorting' component stategroup @default: 'not set' @strategy (
		'set' feature 'sorting'
		'not set' none
	)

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

	'optional filters' component stategroup @default: 'not set' @strategy (
		'set' feature 'filters'
		'not set' none
	)

	// Common features
	'query property key' component stategroup @default: 'auto' @strategy (
		'auto' { }
		'set' text
	)

	/// A number filter is added as a filter on the query column. Use 'simple' to let the
	/// user choose the operator and the value, or 'yes' to set a fixed criteria that the
	/// user cannot change.
	'number filter' component stategroup @default: 'simple' (
		/// A fixed criteria: an operator plus the value to compare against. That value is
		/// either a 'static' number, or 'now' (the current time) with an optional
		/// 'offset'. The offset is in the unit of the bound number property and can be
		/// negative to select a moment in the past.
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
		/// The user chooses the operator and the value.
		'simple' { }
	)

	/// A text filter is added as a filter on the query column. The default 'auto' lets the
	/// generator pick the most suitable filter for the property.
	'text filter' component stategroup @default: 'auto' (
		/// Let the generator pick the filter: a list of the referenced entries to select
		/// from when the text is a reference, a text search otherwise.
		'auto' { }
		/// A fixed search pattern that the user cannot change.
		'yes' {
			'criteria': text
			/// Use 'not in' to exclude the rows that match the criteria.
			'operator': stategroup @default: 'in' (
				'in' { }
				'not in' { }
			)
		}
		/// A text search that the user fills in.
		'simple' {
			/// Use 'not in' to exclude the rows that match what the user fills in.
			'operator': stategroup @default: 'in' (
				'in' { }
				'not in' { }
			)
		}
		/// A list of the referenced entries, to either include ('in') or exclude
		/// ('not in'). Only for texts that are references; other texts get no filter.
		'containment' {
			'operator': stategroup (
				'in' { }
				'not in' { }
			)
		}
	)

	'filters' component list non-empty stategroup @strategy (
		'stategroup' binding stategroup {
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

	'open view' {
		'view': view
	}

collection-features
	'table layout' none

stategroup-features
	'switch' {
		'on': binding state { }
		'off': binding state { }
	}

number-features

text-features
	/// Indicates that this text can be on a bar or qr code.
	'barcode' none

file-features

reference-set-features

command-features

action-features
```
## Production
The production generator.

```js
global-features
	'full screen planning' {
		'plannings': list non-empty feature 'planning'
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

	// Common features
	'query property key' component stategroup @default: 'auto' @strategy (
		'auto' { }
		'set' text
	)

	/// A number filter is added as a filter on the query column. Use 'simple' to let the
	/// user choose the operator and the value, or 'yes' to set a fixed criteria that the
	/// user cannot change.
	'number filter' component stategroup @default: 'simple' (
		/// A fixed criteria: an operator plus the value to compare against. That value is
		/// either a 'static' number, or 'now' (the current time) with an optional
		/// 'offset'. The offset is in the unit of the bound number property and can be
		/// negative to select a moment in the past.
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
		/// The user chooses the operator and the value.
		'simple' { }
	)

	/// A text filter is added as a filter on the query column. The default 'auto' lets the
	/// generator pick the most suitable filter for the property.
	'text filter' component stategroup @default: 'auto' (
		/// Let the generator pick the filter: a list of the referenced entries to select
		/// from when the text is a reference, a text search otherwise.
		'auto' { }
		/// A fixed search pattern that the user cannot change.
		'yes' {
			'criteria': text
			/// Use 'not in' to exclude the rows that match the criteria.
			'operator': stategroup @default: 'in' (
				'in' { }
				'not in' { }
			)
		}
		/// A text search that the user fills in.
		'simple' {
			/// Use 'not in' to exclude the rows that match what the user fills in.
			'operator': stategroup @default: 'in' (
				'in' { }
				'not in' { }
			)
		}
		/// A list of the referenced entries, to either include ('in') or exclude
		/// ('not in'). Only for texts that are references; other texts get no filter.
		'containment' {
			'operator': stategroup (
				'in' { }
				'not in' { }
			)
		}
	)

	'filters' component list non-empty stategroup @strategy (
		'stategroup' binding stategroup {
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

	'node' component list non-empty stategroup (
		'number' binding number { }
		'text' binding text { }
		'stategroup' binding states {
			'node': feature 'optional node'
		}
		'file' binding file { }
		'command' binding command { }
		'query' { }
		'chart' { }
	)

	'optional node' component stategroup @default: 'not set' @strategy (
		'set' feature 'node'
		'not set' none
	)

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

	'simple query limit' component number

	'optional simple query limit' component stategroup @default: 'not set' @strategy (
		'set' feature 'simple query limit'
		'not set' none
	)

collection-features

stategroup-features

number-features

text-features

file-features

reference-set-features

command-features

action-features
```
# Annotations
## Sparse Annotation Tree
The root node of the annotations.

<div class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">annotations</span>': component <a href="#grammar-rule--extended-annotations">'extended annotations'</a>
</pre>
</div>
</div>

## Global Features
Configure global features provided by the selected generator.

<div class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">has global features</span>': stategroup (
	'<span class="token string">yes</span>' { [ <span class="token operator">global-features:</span> <span class="token operator">(</span>, <span class="token operator">)</span> ]
		'<span class="token string">configured features</span>': dictionary { [ <span class="token operator">feature</span> ]
			'<span class="token string">has more features</span>': stategroup = node-switch successor (
				| node = '<span class="token string">yes</span>' { '<span class="token string">next feature</span>' = successor }
				| none = '<span class="token string">no</span>'
			)
			'<span class="token string">feature</span>': [ <span class="token operator">=</span> ] component <a href="#grammar-rule--feature">'feature'</a>
		}
	}
	'<span class="token string">no</span>' { }
)
</pre>
</div>
</div>

## Handheld Menu

<div class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">handheld menu</span>': stategroup (
	'<span class="token string">yes</span>' { [ <span class="token operator">handheld-menu</span> <span class="token operator">(</span>, <span class="token operator">)</span> ]
		'<span class="token string">items</span>': dictionary {
			'<span class="token string">icon</span>': [ <span class="token operator">icon:</span> ] text
			'<span class="token string">view</span>': component <a href="#grammar-rule--handheld-view-selector">'handheld view selector'</a>
			'<span class="token string">has more items</span>': stategroup = node-switch successor (
				| node = '<span class="token string">yes</span>' { '<span class="token string">next item</span>' = successor }
				| none = '<span class="token string">no</span>'
			)
		}
	}
	'<span class="token string">no</span>' { }
)
</pre>
</div>
</div>

### Navigation expressions

<div id="grammar-rule--singular-path" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">singular path</span>' {
	'<span class="token string">has steps</span>': stategroup (
		'<span class="token string">yes</span>' {
			'<span class="token string">type</span>': stategroup (
				'<span class="token string">group</span>' {
					'<span class="token string">group</span>': [ <span class="token operator">.</span> ] reference
				}
			)
			'<span class="token string">tail</span>': component <a href="#grammar-rule--singular-path">'singular path'</a>
		}
		'<span class="token string">no</span>' { }
	)
}
</pre>
</div>
</div>

<div id="grammar-rule--conditional-path" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">conditional path</span>' {
	'<span class="token string">head</span>': component <a href="#grammar-rule--singular-path">'singular path'</a>
	'<span class="token string">has steps</span>': stategroup (
		'<span class="token string">yes</span>' {
			'<span class="token string">type</span>': stategroup (
				'<span class="token string">state</span>' {
					'<span class="token string">state group</span>': [ <span class="token operator">.</span> ] reference
					'<span class="token string">state</span>': [ <span class="token operator">?</span> ] reference
				}
			)
			'<span class="token string">tail</span>': component <a href="#grammar-rule--conditional-path">'conditional path'</a>
		}
		'<span class="token string">no</span>' { }
	)
}
</pre>
</div>
</div>

<div id="grammar-rule--collection-path" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">collection path</span>' {
	'<span class="token string">head</span>': component <a href="#grammar-rule--conditional-path">'conditional path'</a>
	'<span class="token string">collection</span>': [ <span class="token operator">.</span>, <span class="token operator">*</span> ] reference
	'<span class="token string">has more steps</span>': stategroup (
		'<span class="token string">yes</span>' {
			'<span class="token string">tail</span>': component <a href="#grammar-rule--collection-path">'collection path'</a>
		}
		'<span class="token string">no</span>' { }
	)
}
</pre>
</div>
</div>

<div id="grammar-rule--node-path" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">node path</span>' {
	'<span class="token string">has steps</span>': stategroup (
		'<span class="token string">yes</span>' {
			'<span class="token string">type</span>': stategroup (
				'<span class="token string">parent</span>' { [ <span class="token operator">^</span> ] }
				'<span class="token string">property</span>' {
					'<span class="token string">property</span>': [ <span class="token operator">.</span> ] reference
					'<span class="token string">type</span>': stategroup (
						'<span class="token string">group</span>' { }
						'<span class="token string">state</span>' {
							'<span class="token string">state</span>': [ <span class="token operator">?</span> ] reference
						}
						'<span class="token string">rule</span>' {
							'<span class="token string">rule</span>': [ <span class="token operator">&amp;</span> ] reference
						}
					)
				}
				'<span class="token string">reference</span>' {
					'<span class="token string">reference</span>': [ <span class="token operator">&gt;</span> ] reference
				}
			)
			'<span class="token string">tail</span>': component <a href="#grammar-rule--node-path">'node path'</a>
		}
		'<span class="token string">no</span>' { }
	)
}
</pre>
</div>
</div>

### Annotation Node

<div id="grammar-rule--extended-annotations" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">extended annotations</span>' { [ <span class="token operator">(</span>, <span class="token operator">)</span> ]
	'<span class="token string">properties</span>': dictionary {
		'<span class="token string">type</span>': [ <span class="token operator">:</span> ] stategroup (
			'<span class="token string">command</span>' { [ <span class="token operator">command</span> ]
				'<span class="token string">annotations</span>': component <a href="#grammar-rule--extended-annotations">'extended annotations'</a>
				'<span class="token string">has features</span>': stategroup (
					'<span class="token string">yes</span>' { [ <span class="token operator">@features:</span> ]
						'<span class="token string">command features</span>': [ <span class="token operator">(</span>, <span class="token operator">)</span> ] component <a href="#grammar-rule--features-matrix">'features matrix'</a>
					}
					'<span class="token string">no</span>' { }
				)
			}
			'<span class="token string">action</span>' { [ <span class="token operator">action</span> ]
				'<span class="token string">annotations</span>': component <a href="#grammar-rule--extended-annotations">'extended annotations'</a>
				'<span class="token string">has features</span>': stategroup (
					'<span class="token string">yes</span>' { [ <span class="token operator">@features:</span> ]
						'<span class="token string">action features</span>': [ <span class="token operator">(</span>, <span class="token operator">)</span> ] component <a href="#grammar-rule--features-matrix">'features matrix'</a>
					}
					'<span class="token string">no</span>' { }
				)
			}
			'<span class="token string">group</span>' { [ <span class="token operator">group</span> ]
				'<span class="token string">annotations</span>': component <a href="#grammar-rule--extended-annotations">'extended annotations'</a>
			}
			'<span class="token string">reference set</span>' { [ <span class="token operator">reference-set</span> ]
				'<span class="token string">has custom queries</span>': stategroup (
					'<span class="token string">yes</span>' {
						'<span class="token string">queries</span>': component <a href="#grammar-rule--custom-queries">'custom queries'</a>
					}
					'<span class="token string">no</span>' { }
				)
				'<span class="token string">has features</span>': stategroup (
					'<span class="token string">yes</span>' { [ <span class="token operator">@features:</span> ]
						'<span class="token string">collection features</span>': [ <span class="token operator">(</span>, <span class="token operator">)</span> ] component <a href="#grammar-rule--features-matrix">'features matrix'</a>
					}
					'<span class="token string">no</span>' { }
				)
			}
			'<span class="token string">collection</span>' { [ <span class="token operator">collection</span> ]
				'<span class="token string">entries are custom properties</span>': stategroup (
					'<span class="token string">yes</span>' { [ <span class="token operator">@properties</span> ]
						'<span class="token string">type</span>': stategroup (
							'<span class="token string">value</span>' {
								'<span class="token string">value attribute</span>': [ <span class="token operator">value:</span> ] reference
							}
							'<span class="token string">node</span>' { [ <span class="token operator">node</span> ] }
						)
					}
					'<span class="token string">no</span>' { }
				)
				'<span class="token string">show as list</span>': stategroup (
					'<span class="token string">yes</span>' { [ <span class="token operator">@list:</span> ]
						'<span class="token string">property</span>': [ <span class="token operator">.</span> ] reference
					}
					'<span class="token string">no</span>' { }
				)
				'<span class="token string">has custom queries</span>': stategroup (
					'<span class="token string">yes</span>' {
						'<span class="token string">queries</span>': component <a href="#grammar-rule--custom-queries">'custom queries'</a>
					}
					'<span class="token string">no</span>' { }
				)
				'<span class="token string">has features</span>': stategroup (
					'<span class="token string">yes</span>' { [ <span class="token operator">@features:</span> ]
						'<span class="token string">collection features</span>': [ <span class="token operator">(</span>, <span class="token operator">)</span> ] component <a href="#grammar-rule--features-matrix">'features matrix'</a>
					}
					'<span class="token string">no</span>' { }
				)
				'<span class="token string">annotations</span>': component <a href="#grammar-rule--extended-annotations">'extended annotations'</a>
			}
			'<span class="token string">stategroup</span>' { [ <span class="token operator">stategroup</span> ]
				'<span class="token string">has features</span>': stategroup (
					'<span class="token string">yes</span>' { [ <span class="token operator">@features:</span> ]
						'<span class="token string">stategroup features</span>': [ <span class="token operator">(</span>, <span class="token operator">)</span> ] component <a href="#grammar-rule--features-matrix">'features matrix'</a>
					}
					'<span class="token string">no</span>' { }
				)
				'<span class="token string">states</span>': [ <span class="token operator">(</span>, <span class="token operator">)</span> ] dictionary { [ <span class="token operator">|</span> ]
					'<span class="token string">annotations</span>': component <a href="#grammar-rule--extended-annotations">'extended annotations'</a>
				}
			}
			'<span class="token string">number</span>' { [ <span class="token operator">number</span> ]
				'<span class="token string">has features</span>': stategroup (
					'<span class="token string">yes</span>' { [ <span class="token operator">@features:</span> ]
						'<span class="token string">number features</span>': [ <span class="token operator">(</span>, <span class="token operator">)</span> ] component <a href="#grammar-rule--features-matrix">'features matrix'</a>
					}
					'<span class="token string">no</span>' { }
				)
			}
			'<span class="token string">text</span>' { [ <span class="token operator">text</span> ]
				'<span class="token string">has features</span>': stategroup (
					'<span class="token string">yes</span>' { [ <span class="token operator">@features:</span> ]
						'<span class="token string">text features</span>': [ <span class="token operator">(</span>, <span class="token operator">)</span> ] component <a href="#grammar-rule--features-matrix">'features matrix'</a>
					}
					'<span class="token string">no</span>' { }
				)
			}
			'<span class="token string">file</span>' { [ <span class="token operator">file</span> ]
				'<span class="token string">has features</span>': stategroup (
					'<span class="token string">yes</span>' { [ <span class="token operator">@features:</span> ]
						'<span class="token string">file features</span>': [ <span class="token operator">(</span>, <span class="token operator">)</span> ] component <a href="#grammar-rule--features-matrix">'features matrix'</a>
					}
					'<span class="token string">no</span>' { }
				)
			}
		)
	}
	'<span class="token string">has features</span>': stategroup (
		'<span class="token string">yes</span>' { [ <span class="token operator">features:</span> <span class="token operator">(</span>, <span class="token operator">)</span> ]
			'<span class="token string">feature library</span>': dictionary { [ <span class="token operator">component</span> ]
				'<span class="token string">contract</span>': [ <span class="token operator">:</span> <span class="token operator">feature</span> ] reference
				'<span class="token string">feature</span>': [ <span class="token operator">=</span> ] component <a href="#grammar-rule--feature">'feature'</a>
			}
			'<span class="token string">node features</span>': component <a href="#grammar-rule--features-matrix">'features matrix'</a>
		}
		'<span class="token string">no</span>' { }
	)
	'<span class="token string">has handheld frames</span>': stategroup (
		'<span class="token string">yes</span>' {
			'<span class="token string">handheld frames</span>': dictionary { [ <span class="token operator">view:</span> ]
				'<span class="token string">frame</span>': component <a href="#grammar-rule--handheld-view-frame">'handheld view frame'</a>
			}
			'<span class="token string">main frame</span>': reference = first
		}
		'<span class="token string">no</span>' { }
	)
}
</pre>
</div>
</div>

<div id="grammar-rule--custom-queries" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">custom queries</span>' {
	'<span class="token string">default custom query</span>': stategroup (
		'<span class="token string">none</span>' { }
		'<span class="token string">select</span>' {
			'<span class="token string">query</span>': [ <span class="token operator">default:</span> ] reference
		}
	)
	'<span class="token string">custom queries</span>': dictionary { [ <span class="token operator">query</span> ]
		'<span class="token string">has more queries</span>': stategroup = node-switch successor (
			| node = '<span class="token string">yes</span>' { '<span class="token string">next query</span>' = successor }
			| none = '<span class="token string">no</span>'
		)
		'<span class="token string">query</span>': component <a href="#grammar-rule--custom-query">'custom query'</a>
	}
}
</pre>
</div>
</div>

<div id="grammar-rule--features-matrix" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">features matrix</span>' {
	'<span class="token string">configured features</span>': dictionary { [ <span class="token operator">feature</span> ]
		'<span class="token string">has more features</span>': stategroup = node-switch successor (
			| node = '<span class="token string">yes</span>' { '<span class="token string">next feature</span>' = successor }
			| none = '<span class="token string">no</span>'
		)
		'<span class="token string">feature</span>': [ <span class="token operator">=</span> ] component <a href="#grammar-rule--feature">'feature'</a>
	}
}
</pre>
</div>
</div>

<div id="grammar-rule--feature" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">feature</span>' {
	'<span class="token string">type</span>': stategroup (
		'<span class="token string">model binding</span>' {
			'<span class="token string">type</span>': stategroup (
				'<span class="token string">user</span>' { [ <span class="token operator">user</span> ] }
				'<span class="token string">node</span>' { [ <span class="token operator">on</span> ]
					'<span class="token string">path</span>': component <a href="#grammar-rule--node-path">'node path'</a>
				}
				'<span class="token string">nodes</span>' {
					'<span class="token string">context</span>': component <a href="#grammar-rule--node-path">'node path'</a>
					'<span class="token string">path</span>': [ <span class="token operator">on</span> ] component <a href="#grammar-rule--collection-path">'collection path'</a>
				}
				'<span class="token string">property</span>' {
					'<span class="token string">path</span>': component <a href="#grammar-rule--node-path">'node path'</a>
					'<span class="token string">property</span>': [ <span class="token operator">.</span> ] reference
				}
				'<span class="token string">state</span>' { [ <span class="token operator">state</span> ]
					'<span class="token string">state</span>': reference
				}
			)
			'<span class="token string">feature</span>': component <a href="#grammar-rule--feature-node">'feature node'</a>
		}
		'<span class="token string">states binding</span>' { [ <span class="token operator">stategroup</span> ]
			'<span class="token string">path</span>': component <a href="#grammar-rule--node-path">'node path'</a>
			'<span class="token string">property</span>': [ <span class="token operator">.</span> ] reference
			'<span class="token string">states</span>': [ <span class="token operator">(</span>, <span class="token operator">)</span> ] dictionary {
				'<span class="token string">feature</span>': component <a href="#grammar-rule--feature-node">'feature node'</a>
			}
		}
		'<span class="token string">node</span>' {
			'<span class="token string">feature</span>': component <a href="#grammar-rule--feature-node">'feature node'</a>
		}
		'<span class="token string">list</span>' {
			'<span class="token string">has entries</span>': stategroup (
				'<span class="token string">yes</span>' {
					'<span class="token string">list</span>': [ <span class="token operator">[</span>, <span class="token operator">]</span> ] component <a href="#grammar-rule--feature-list">'feature list'</a>
				}
				'<span class="token string">no</span>' { [ <span class="token operator">empty</span> ] }
			)
		}
		'<span class="token string">stategroup</span>' {
			'<span class="token string">state</span>': reference
			'<span class="token string">feature</span>': component <a href="#grammar-rule--feature-reference">'feature reference'</a>
		}
		'<span class="token string">number</span>' {
			'<span class="token string">value</span>': integer
		}
		'<span class="token string">text</span>' {
			'<span class="token string">type</span>': stategroup (
				'<span class="token string">static</span>' {
					'<span class="token string">value</span>': text
				}
				'<span class="token string">phrase</span>' {
					'<span class="token string">text</span>': [ <span class="token operator">@</span> ] reference
				}
			)
		}
		'<span class="token string">view</span>' {
			'<span class="token string">context</span>': component <a href="#grammar-rule--node-path">'node path'</a>
			'<span class="token string">type</span>': stategroup (
				'<span class="token string">frame</span>' {
					'<span class="token string">frame</span>': [ <span class="token operator">view:</span> ] reference
				}
				'<span class="token string">command</span>' {
					'<span class="token string">command</span>': [ <span class="token operator">(</span>, <span class="token operator">)</span> ] component <a href="#grammar-rule--handheld-view-command-selector">'handheld view command selector'</a>
				}
			)
		}
		'<span class="token string">none</span>' { }
	)
}
</pre>
</div>
</div>

<div id="grammar-rule--feature-list" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">feature list</span>' {
	'<span class="token string">entry</span>': component <a href="#grammar-rule--feature-reference">'feature reference'</a>
	'<span class="token string">has tail</span>': stategroup (
		'<span class="token string">yes</span>' { [ <span class="token operator">,</span> ]
			'<span class="token string">tail</span>': component <a href="#grammar-rule--feature-list">'feature list'</a>
		}
		'<span class="token string">no</span>' { }
	)
}
</pre>
</div>
</div>

<div id="grammar-rule--feature-reference" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">feature reference</span>' {
	'<span class="token string">type</span>': stategroup (
		'<span class="token string">reference</span>' {
			'<span class="token string">feature</span>': [ <span class="token operator">!</span> ] reference
		}
		'<span class="token string">inline</span>' {
			'<span class="token string">feature</span>': component <a href="#grammar-rule--feature">'feature'</a>
		}
	)
}
</pre>
</div>
</div>

<div id="grammar-rule--feature-node" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">feature node</span>' {
	'<span class="token string">properties</span>': [ <span class="token operator">(</span>, <span class="token operator">)</span> ] dictionary {
		'<span class="token string">feature</span>': [ <span class="token operator">=</span> ] component <a href="#grammar-rule--feature-reference">'feature reference'</a>
	}
}
</pre>
</div>
</div>

<div id="grammar-rule--custom-query" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">custom query</span>' {
	'<span class="token string">custom limit</span>': stategroup (
		'<span class="token string">yes</span>' { [ <span class="token operator">limit:</span> ]
			'<span class="token string">sample</span>': stategroup (
				'<span class="token string">yes</span>' {
					'<span class="token string">sample size</span>': integer
					'<span class="token string">sample limit</span>': [ <span class="token operator">/</span>, <span class="token operator">/</span> ] integer
				}
				'<span class="token string">no</span>' { }
			)
			'<span class="token string">absolute limit</span>': integer
		}
		'<span class="token string">no</span>' { }
	)
	'<span class="token string">properties</span>': [ <span class="token operator">[</span>, <span class="token operator">]</span> ] dictionary {
		'<span class="token string">has more properties</span>': stategroup = node-switch successor (
			| node = '<span class="token string">yes</span>' { '<span class="token string">next property</span>' = successor }
			| none = '<span class="token string">no</span>'
		)
		'<span class="token string">context path</span>': [ <span class="token operator">-&gt;</span> ] component <a href="#grammar-rule--node-path">'node path'</a>
		'<span class="token string">type</span>': [ <span class="token operator">:</span> ] stategroup (
			'<span class="token string">stategroup</span>' { [ <span class="token operator">stategroup</span> ]
				'<span class="token string">property</span>': reference
				'<span class="token string">filter</span>': stategroup (
					'<span class="token string">yes</span>' { [ <span class="token operator">filter</span> ]
						'<span class="token string">states</span>': [ <span class="token operator">?</span> ] dictionary { [ <span class="token operator">|</span> ]
							'<span class="token string">is selected</span>': stategroup (
								'<span class="token string">yes</span>' { [ <span class="token operator">selected</span> ] }
								'<span class="token string">no</span>' { }
							)
						}
					}
					'<span class="token string">simple</span>' { [ <span class="token operator">filter</span> <span class="token operator">simple</span> ] }
					'<span class="token string">no</span>' { }
				)
			}
			'<span class="token string">number</span>' { [ <span class="token operator">number</span> ]
				'<span class="token string">property</span>': reference
				'<span class="token string">filter</span>': stategroup (
					'<span class="token string">yes</span>' { [ <span class="token operator">filter</span> ]
						'<span class="token string">operator</span>': stategroup (
							'<span class="token string">smaller</span>' { [ <span class="token operator">&lt;</span> ] }
							'<span class="token string">smaller equal</span>' { [ <span class="token operator">&lt;=</span> ] }
							'<span class="token string">greater</span>' { [ <span class="token operator">&gt;</span> ] }
							'<span class="token string">greater equal</span>' { [ <span class="token operator">&gt;=</span> ] }
							'<span class="token string">equal</span>' { [ <span class="token operator">==</span> ] }
						)
						'<span class="token string">criteria</span>': stategroup (
							'<span class="token string">now</span>' { [ <span class="token operator">now</span> ]
								'<span class="token string">offset</span>': [ <span class="token operator">+</span> ] integer
							}
							'<span class="token string">static</span>' {
								'<span class="token string">value</span>': integer
							}
						)
					}
					'<span class="token string">simple</span>' { [ <span class="token operator">filter</span> <span class="token operator">simple</span> ] }
					'<span class="token string">no</span>' { }
				)
			}
			'<span class="token string">text</span>' { [ <span class="token operator">text</span> ]
				'<span class="token string">property</span>': reference
				'<span class="token string">filter</span>': stategroup (
					'<span class="token string">yes</span>' { [ <span class="token operator">filter</span> ]
						'<span class="token string">criteria</span>': text
					}
					'<span class="token string">simple</span>' { [ <span class="token operator">filter</span> <span class="token operator">simple</span> ] }
					'<span class="token string">containment</span>' { [ <span class="token operator">filter</span>, <span class="token operator">selection</span> ]
						'<span class="token string">operator</span>': stategroup (
							'<span class="token string">in</span>' { [ <span class="token operator">in</span> ] }
							'<span class="token string">not in</span>' { [ <span class="token operator">not</span> <span class="token operator">in</span> ] }
						)
					}
					'<span class="token string">no</span>' { }
				)
			}
			'<span class="token string">file</span>' { [ <span class="token operator">file</span> ]
				'<span class="token string">property</span>': reference
			}
			'<span class="token string">action</span>' { [ <span class="token operator">action</span> ]
				'<span class="token string">attribute</span>': reference
			}
			'<span class="token string">command</span>' { [ <span class="token operator">command</span> ]
				'<span class="token string">attribute</span>': reference
			}
		)
	}
	'<span class="token string">custom sorting</span>': stategroup (
		'<span class="token string">yes</span>' {
			'<span class="token string">direction</span>': stategroup (
				'<span class="token string">ascending</span>' { [ <span class="token operator">@ascending:</span> ] }
				'<span class="token string">descending</span>' { [ <span class="token operator">@descending:</span> ] }
			)
			'<span class="token string">type</span>': stategroup (
				'<span class="token string">number</span>' {
					'<span class="token string">number</span>': [ <span class="token operator">#</span> ] reference
				}
				'<span class="token string">text</span>' {
					'<span class="token string">text</span>': [ <span class="token operator">.</span> ] reference
				}
			)
		}
		'<span class="token string">no</span>' { }
	)
}
</pre>
</div>
</div>

### Handheld

<div id="grammar-rule--annotated-collection-selector" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">annotated collection selector</span>' {
	'<span class="token string">has step</span>': stategroup (
		'<span class="token string">yes</span>' {
			'<span class="token string">property</span>': [ <span class="token operator">.</span> ] reference
			'<span class="token string">type</span>': stategroup (
				'<span class="token string">group</span>' { }
				'<span class="token string">collection</span>' { [ <span class="token operator">[]</span> ] }
				'<span class="token string">state</span>' {
					'<span class="token string">state</span>': [ <span class="token operator">?</span> ] reference
				}
			)
			'<span class="token string">tail</span>': component <a href="#grammar-rule--annotated-collection-selector">'annotated collection selector'</a>
		}
		'<span class="token string">no</span>' {
			'<span class="token string">property</span>': [ <span class="token operator">.</span>, <span class="token operator">[]</span> ] reference
		}
	)
}
</pre>
</div>
</div>

<div id="grammar-rule--handheld-frame-selector" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">handheld frame selector</span>' {
	'<span class="token string">type</span>': stategroup (
		'<span class="token string">inline</span>' {
			'<span class="token string">frame</span>': component <a href="#grammar-rule--handheld-view-frame">'handheld view frame'</a>
		}
		'<span class="token string">annotated</span>' {
			'<span class="token string">frame</span>': reference
		}
	)
}
</pre>
</div>
</div>

<div id="grammar-rule--handheld-view-details" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">handheld view details</span>' {
	'<span class="token string">title</span>': stategroup (
		'<span class="token string">yes</span>' {
			'<span class="token string">property</span>': [ <span class="token operator">title:</span> ] component <a href="#grammar-rule--handheld-view-descriptor">'handheld view descriptor'</a>
		}
		'<span class="token string">no</span>' { }
	)
	'<span class="token string">fields</span>': dictionary {
		'<span class="token string">has more fields</span>': stategroup = node-switch successor (
			| node = '<span class="token string">yes</span>' { '<span class="token string">next field</span>' = successor }
			| none = '<span class="token string">no</span>'
		)
		'<span class="token string">emphasis</span>': [ <span class="token operator">:</span> ] stategroup (
			'<span class="token string">yes</span>' { [ <span class="token operator">@emphasis</span> ] }
			'<span class="token string">no</span>' { }
		)
		'<span class="token string">property</span>': component <a href="#grammar-rule--handheld-view-descriptor">'handheld view descriptor'</a>
	}
}
</pre>
</div>
</div>

<div id="grammar-rule--handheld-view-elements" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">handheld view elements</span>' {
	'<span class="token string">has element</span>': stategroup (
		'<span class="token string">yes</span>' {
			'<span class="token string">type</span>': [ <span class="token operator">-&gt;</span> ] stategroup (
				'<span class="token string">label</span>' { [ <span class="token operator">label:</span> ]
					'<span class="token string">text</span>': reference
				}
				'<span class="token string">inline view</span>' { [ <span class="token operator">inline</span> <span class="token operator">view:</span> ]
					'<span class="token string">frame</span>': component <a href="#grammar-rule--handheld-frame-selector">'handheld frame selector'</a>
				}
				'<span class="token string">view</span>' {
					'<span class="token string">view</span>': component <a href="#grammar-rule--handheld-view-selector">'handheld view selector'</a>
				}
			)
			'<span class="token string">tail</span>': component <a href="#grammar-rule--handheld-view-elements">'handheld view elements'</a>
		}
		'<span class="token string">no</span>' { }
	)
}
</pre>
</div>
</div>

<div id="grammar-rule--handheld-view-frame" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">handheld view frame</span>' {
	'<span class="token string">type</span>': stategroup (
		'<span class="token string">decision</span>' { [ <span class="token operator">(</span>, <span class="token operator">)</span> ]
			'<span class="token string">options</span>': dictionary {
				'<span class="token string">has more options</span>': stategroup = node-switch successor (
					| node = '<span class="token string">yes</span>' { '<span class="token string">next option</span>' = successor }
					| none = '<span class="token string">no</span>'
				)
				'<span class="token string">emphasis</span>': [ <span class="token operator">:</span> ] stategroup (
					'<span class="token string">low</span>' { }
					'<span class="token string">medium</span>' { [ <span class="token operator">@emphasis:</span> <span class="token operator">medium</span> ] }
					'<span class="token string">high</span>' { [ <span class="token operator">@emphasis:</span> <span class="token operator">high</span> ] }
				)
				'<span class="token string">frame</span>': component <a href="#grammar-rule--handheld-frame-selector">'handheld frame selector'</a>
			}
		}
		'<span class="token string">collection navigation</span>' { [ <span class="token operator">collection</span> <span class="token operator">(</span>, <span class="token operator">)</span> ]
			'<span class="token string">collection context</span>': [ <span class="token operator">path:</span> ] stategroup (
				'<span class="token string">this</span>' { }
				'<span class="token string">root</span>' { [ <span class="token operator">root</span> ] }
			)
			'<span class="token string">path</span>': component <a href="#grammar-rule--annotated-collection-selector">'annotated collection selector'</a>
			'<span class="token string">annotations</span>': group {
				'<span class="token string">header</span>': stategroup (
					'<span class="token string">yes</span>' { }
					'<span class="token string">no</span>' { [ <span class="token operator">@no-header</span> ] }
				)
				'<span class="token string">layout</span>': stategroup (
					'<span class="token string">set</span>' { [ <span class="token operator">@layout:</span> ]
						'<span class="token string">type</span>': stategroup (
							'<span class="token string">tabular</span>' { [ <span class="token operator">tabular</span> ] }
							'<span class="token string">cards</span>' { [ <span class="token operator">cards</span> ] }
							'<span class="token string">buttons</span>' { [ <span class="token operator">buttons</span> ] }
							'<span class="token string">partition</span>' { [ <span class="token operator">partition</span> ]
								'<span class="token string">path</span>': [ <span class="token operator">on</span> ] component <a href="#grammar-rule--node-path">'node path'</a>
								'<span class="token string">property</span>': [ <span class="token operator">.</span> ] reference
								'<span class="token string">type</span>': stategroup (
									'<span class="token string">simple</span>' { }
									'<span class="token string">year</span>' { [ <span class="token operator">by</span>, <span class="token operator">year</span> ] }
									'<span class="token string">month</span>' { [ <span class="token operator">by</span>, <span class="token operator">month</span> ] }
									'<span class="token string">week</span>' { [ <span class="token operator">by</span>, <span class="token operator">week</span> ] }
									'<span class="token string">day</span>' { [ <span class="token operator">by</span>, <span class="token operator">day</span> ] }
									'<span class="token string">hour</span>' { [ <span class="token operator">by</span>, <span class="token operator">hour</span> ] }
								)
							}
						)
					}
					'<span class="token string">default</span>' { }
				)
			}
			'<span class="token string">details</span>': stategroup (
				'<span class="token string">yes</span>' {
					'<span class="token string">details</span>': component <a href="#grammar-rule--handheld-view-details">'handheld view details'</a>
				}
				'<span class="token string">no</span>' {
					'<span class="token string">property</span>': [ <span class="token operator">label:</span> ] component <a href="#grammar-rule--handheld-view-descriptor">'handheld view descriptor'</a>
				}
			)
			'<span class="token string">filters</span>': stategroup (
				'<span class="token string">yes</span>' { [ <span class="token operator">filters:</span> ]
					'<span class="token string">fields</span>': dictionary {
						'<span class="token string">has more fields</span>': stategroup = node-switch successor (
							| node = '<span class="token string">yes</span>' { '<span class="token string">next field</span>' = successor }
							| none = '<span class="token string">no</span>'
						)
						'<span class="token string">path</span>': [ <span class="token operator">:</span> ] component <a href="#grammar-rule--node-path">'node path'</a>
						'<span class="token string">property</span>': [ <span class="token operator">.</span> ] reference
						'<span class="token string">type</span>': stategroup (
							'<span class="token string">stategroup</span>' {
								'<span class="token string">filter</span>': stategroup (
									'<span class="token string">state</span>' {
										'<span class="token string">state</span>': [ <span class="token operator">is</span> ] reference
									}
									'<span class="token string">not state</span>' {
										'<span class="token string">state</span>': [ <span class="token operator">is</span> <span class="token operator">not</span> ] reference
									}
									'<span class="token string">states</span>' {
										'<span class="token string">states</span>': [ <span class="token operator">is</span> <span class="token operator">(</span>, <span class="token operator">)</span> ] dictionary { }
									}
									'<span class="token string">simple</span>' { [ <span class="token operator">stategroup</span> ] }
								)
							}
							'<span class="token string">number</span>' {
								'<span class="token string">filter</span>': stategroup (
									'<span class="token string">match</span>' {
										'<span class="token string">operator</span>': stategroup (
											'<span class="token string">smaller</span>' { [ <span class="token operator">smaller</span> ] }
											'<span class="token string">smaller equal</span>' { [ <span class="token operator">smaller</span> <span class="token operator">or</span> <span class="token operator">equal</span> ] }
											'<span class="token string">greater</span>' { [ <span class="token operator">greater</span> ] }
											'<span class="token string">greater equal</span>' { [ <span class="token operator">greater</span> <span class="token operator">or</span> <span class="token operator">equal</span> ] }
											'<span class="token string">equal</span>' { [ <span class="token operator">equal</span> ] }
										)
										'<span class="token string">type</span>': [ <span class="token operator">than</span> ] stategroup (
											'<span class="token string">now</span>' { [ <span class="token operator">now</span> <span class="token operator">+</span> ] }
											'<span class="token string">static</span>' { }
										)
										'<span class="token string">offset</span>': integer
									}
									'<span class="token string">simple</span>' { [ <span class="token operator">number</span> ] }
								)
							}
							'<span class="token string">text</span>' {
								'<span class="token string">filter</span>': stategroup (
									'<span class="token string">pattern</span>' {
										'<span class="token string">criteria</span>': [ <span class="token operator">match</span> ] text
									}
									'<span class="token string">simple</span>' { [ <span class="token operator">text</span> ] }
									'<span class="token string">current node</span>' { [ <span class="token operator">this</span> ] }
									'<span class="token string">containment</span>' { [ <span class="token operator">filter</span>, <span class="token operator">selection</span> ]
										'<span class="token string">operator</span>': stategroup (
											'<span class="token string">in</span>' { [ <span class="token operator">in</span> ] }
											'<span class="token string">not in</span>' { [ <span class="token operator">not</span> <span class="token operator">in</span> ] }
										)
									}
								)
							}
						)
					}
				}
				'<span class="token string">no</span>' { }
			)
			'<span class="token string">sort</span>': stategroup (
				'<span class="token string">yes</span>' { [ <span class="token operator">sort:</span> ]
					'<span class="token string">path</span>': component <a href="#grammar-rule--node-path">'node path'</a>
					'<span class="token string">property</span>': component <a href="#grammar-rule--handheld-view-property">'handheld view property'</a>
					'<span class="token string">direction</span>': stategroup (
						'<span class="token string">ascending</span>' { [ <span class="token operator">ascending</span> ] }
						'<span class="token string">descending</span>' { [ <span class="token operator">descending</span> ] }
					)
				}
				'<span class="token string">no</span>' { }
			)
			'<span class="token string">action</span>': stategroup (
				'<span class="token string">yes</span>' { [ <span class="token operator">view:</span> ]
					'<span class="token string">emphasis</span>': stategroup (
						'<span class="token string">low</span>' { }
						'<span class="token string">medium</span>' { [ <span class="token operator">@emphasis:</span> <span class="token operator">medium</span> ] }
						'<span class="token string">high</span>' { [ <span class="token operator">@emphasis:</span> <span class="token operator">high</span> ] }
					)
					'<span class="token string">view</span>': component <a href="#grammar-rule--handheld-view-selector">'handheld view selector'</a>
				}
				'<span class="token string">no</span>' { }
			)
		}
		'<span class="token string">group navigation</span>' {
			'<span class="token string">property</span>': [ <span class="token operator">.</span> ] reference
			'<span class="token string">frame</span>': component <a href="#grammar-rule--handheld-frame-selector">'handheld frame selector'</a>
		}
		'<span class="token string">state navigation</span>' {
			'<span class="token string">property</span>': [ <span class="token operator">.</span> ] reference
			'<span class="token string">state</span>': [ <span class="token operator">?</span> ] reference
			'<span class="token string">frame</span>': component <a href="#grammar-rule--handheld-frame-selector">'handheld frame selector'</a>
		}
		'<span class="token string">reference navigation</span>' {
			'<span class="token string">text</span>': [ <span class="token operator">&gt;</span> ] reference
			'<span class="token string">frame</span>': component <a href="#grammar-rule--handheld-frame-selector">'handheld frame selector'</a>
		}
		'<span class="token string">pivot view</span>' { [ <span class="token operator">pivot</span> <span class="token operator">(</span>, <span class="token operator">)</span> ]
			'<span class="token string">options</span>': group { dynamic-order
				'<span class="token string">show crosshair</span>': stategroup (
					'<span class="token string">yes</span>' { [ <span class="token operator">@crosshair</span> ] }
					'<span class="token string">no</span>' { }
				)
				'<span class="token string">show grid</span>': stategroup (
					'<span class="token string">yes</span>' { [ <span class="token operator">@grid</span> ] }
					'<span class="token string">no</span>' { }
				)
			}
			'<span class="token string">columns</span>': [ <span class="token operator">columns:</span> <span class="token operator">.</span> ] reference
			'<span class="token string">column grouping</span>': [ <span class="token operator">:</span> ] reference
			'<span class="token string">column label</span>': [ <span class="token operator">label:</span> ] component <a href="#grammar-rule--handheld-view-descriptor">'handheld view descriptor'</a>
			'<span class="token string">cells</span>': [ <span class="token operator">cells:</span> <span class="token operator">.</span> ] reference
			'<span class="token string">row grouping</span>': [ <span class="token operator">:</span> ] reference
			'<span class="token string">row label</span>': [ <span class="token operator">label:</span> ] component <a href="#grammar-rule--handheld-view-descriptor">'handheld view descriptor'</a>
			'<span class="token string">content</span>': stategroup (
				'<span class="token string">inline view</span>' { [ <span class="token operator">inline</span> <span class="token operator">view:</span> ]
					'<span class="token string">frame</span>': component <a href="#grammar-rule--handheld-frame-selector">'handheld frame selector'</a>
				}
				'<span class="token string">label</span>' { [ <span class="token operator">label:</span> ]
					'<span class="token string">property</span>': component <a href="#grammar-rule--handheld-view-descriptor">'handheld view descriptor'</a>
				}
			)
		}
		'<span class="token string">detail view</span>' { [ <span class="token operator">details</span> <span class="token operator">(</span>, <span class="token operator">)</span> ]
			'<span class="token string">details</span>': component <a href="#grammar-rule--handheld-view-details">'handheld view details'</a>
			'<span class="token string">elements</span>': component <a href="#grammar-rule--handheld-view-elements">'handheld view elements'</a>
		}
		'<span class="token string">command view</span>' { [ <span class="token operator">command</span> <span class="token operator">(</span>, <span class="token operator">)</span> ]
			'<span class="token string">details</span>': component <a href="#grammar-rule--handheld-view-details">'handheld view details'</a>
			'<span class="token string">selection</span>': [ <span class="token operator">view:</span> ] stategroup (
				'<span class="token string">button</span>' {
					'<span class="token string">emphasis</span>': stategroup (
						'<span class="token string">low</span>' { }
						'<span class="token string">medium</span>' { [ <span class="token operator">@emphasis:</span> <span class="token operator">medium</span> ] }
						'<span class="token string">high</span>' { [ <span class="token operator">@emphasis:</span> <span class="token operator">high</span> ] }
					)
				}
				'<span class="token string">scan</span>' { [ <span class="token operator">@scan</span> <span class="token operator">(</span>, <span class="token operator">)</span> ]
					'<span class="token string">referencer</span>': group {
						'<span class="token string">path</span>': component <a href="#grammar-rule--conditional-path">'conditional path'</a>
						'<span class="token string">collection</span>': [ <span class="token operator">.</span>, <span class="token operator">[]</span> ] reference
					}
					'<span class="token string">path</span>': [ <span class="token operator">using:</span> ] component <a href="#grammar-rule--conditional-path">'conditional path'</a>
					'<span class="token string">search property</span>': [ <span class="token operator">.</span> ] reference
				}
			)
			'<span class="token string">view</span>': component <a href="#grammar-rule--handheld-view-selector">'handheld view selector'</a>
		}
		'<span class="token string">feature</span>' {
			'<span class="token string">definition</span>': [ <span class="token operator">feature</span> ] reference
			'<span class="token string">feature</span>': component <a href="#grammar-rule--feature">'feature'</a>
		}
	)
}
</pre>
</div>
</div>

<div id="grammar-rule--handheld-view-descriptor" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">handheld view descriptor</span>' {
	'<span class="token string">type</span>': stategroup (
		'<span class="token string">dynamic</span>' {
			'<span class="token string">property</span>': component <a href="#grammar-rule--handheld-view-property-selector">'handheld view property selector'</a>
		}
		'<span class="token string">static text</span>' {
			'<span class="token string">text</span>': reference
		}
		'<span class="token string">icon</span>' {
			'<span class="token string">icon name</span>': [ <span class="token operator">icon:</span> ] text
		}
	)
	'<span class="token string">has tail</span>': stategroup (
		'<span class="token string">yes</span>' { [ <span class="token operator">,</span> ]
			'<span class="token string">tail</span>': component <a href="#grammar-rule--handheld-view-descriptor">'handheld view descriptor'</a>
		}
		'<span class="token string">no</span>' { }
	)
}
</pre>
</div>
</div>

<div id="grammar-rule--handheld-view-property" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">handheld view property</span>' {
	'<span class="token string">property</span>': [ <span class="token operator">.</span> ] reference
	'<span class="token string">style</span>': stategroup (
		'<span class="token string">default</span>' { }
		'<span class="token string">barcode</span>' { [ <span class="token operator">@barcode:</span> ]
			'<span class="token string">barcode type</span>': stategroup (
				'<span class="token string">CODE128</span>' { [ <span class="token operator">CODE128</span> ] }
				'<span class="token string">CODE128A</span>' { [ <span class="token operator">CODE128A</span> ] }
				'<span class="token string">CODE128B</span>' { [ <span class="token operator">CODE128B</span> ] }
				'<span class="token string">CODE128C</span>' { [ <span class="token operator">CODE128C</span> ] }
				'<span class="token string">EAN13</span>' { [ <span class="token operator">EAN13</span> ] }
				'<span class="token string">EAN8</span>' { [ <span class="token operator">EAN8</span> ] }
				'<span class="token string">EAN5</span>' { [ <span class="token operator">EAN5</span> ] }
				'<span class="token string">EAN2</span>' { [ <span class="token operator">EAN2</span> ] }
				'<span class="token string">UPCA</span>' { [ <span class="token operator">UPCA</span> ] }
				'<span class="token string">UPCE</span>' { [ <span class="token operator">UPCE</span> ] }
				'<span class="token string">CODE39</span>' { [ <span class="token operator">CODE39</span> ] }
				'<span class="token string">ITF</span>' { [ <span class="token operator">ITF</span> ] }
				'<span class="token string">ITF14</span>' { [ <span class="token operator">ITF14</span> ] }
				'<span class="token string">MSI10</span>' { [ <span class="token operator">MSI10</span> ] }
				'<span class="token string">MSI11</span>' { [ <span class="token operator">MSI11</span> ] }
				'<span class="token string">MSI1010</span>' { [ <span class="token operator">MSI1010</span> ] }
				'<span class="token string">MSI1110</span>' { [ <span class="token operator">MSI1110</span> ] }
				'<span class="token string">Pharmacode</span>' { [ <span class="token operator">Pharmacode</span> ] }
				'<span class="token string">Codabar</span>' { [ <span class="token operator">Codabar</span> ] }
			)
		}
		'<span class="token string">qrcode</span>' { [ <span class="token operator">@qrcode</span> ] }
	)
}
</pre>
</div>
</div>

<div id="grammar-rule--handheld-view-property-selector" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">handheld view property selector</span>' {
	'<span class="token string">type</span>': stategroup (
		'<span class="token string">switch</span>' {
			'<span class="token string">stategroup</span>': [ <span class="token operator">.</span> ] reference
			'<span class="token string">states</span>': [ <span class="token operator">(</span>, <span class="token operator">)</span> ] dictionary { [ <span class="token operator">|</span> ]
				'<span class="token string">tail</span>': component <a href="#grammar-rule--handheld-view-property-selector">'handheld view property selector'</a>
			}
		}
		'<span class="token string">step</span>' {
			'<span class="token string">type</span>': stategroup (
				'<span class="token string">group</span>' {
					'<span class="token string">group</span>': [ <span class="token operator">.</span> ] reference
				}
				'<span class="token string">state</span>' {
					'<span class="token string">stategroup</span>': [ <span class="token operator">.</span> ] reference
					'<span class="token string">state</span>': [ <span class="token operator">?</span> ] reference
				}
				'<span class="token string">reference</span>' {
					'<span class="token string">text</span>': [ <span class="token operator">&gt;</span> ] reference
				}
				'<span class="token string">parent</span>' { [ <span class="token operator">^</span> ] }
			)
			'<span class="token string">tail</span>': component <a href="#grammar-rule--handheld-view-property-selector">'handheld view property selector'</a>
		}
		'<span class="token string">property</span>' {
			'<span class="token string">property</span>': component <a href="#grammar-rule--handheld-view-property">'handheld view property'</a>
		}
	)
}
</pre>
</div>
</div>

<div id="grammar-rule--handheld-command-annotations" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">handheld command annotations</span>' { [ <span class="token operator">(</span>, <span class="token operator">)</span> ]
	'<span class="token string">properties</span>': dictionary {
		'<span class="token string">type</span>': [ <span class="token operator">:</span> ] stategroup (
			'<span class="token string">group</span>' { [ <span class="token operator">group</span> ]
				'<span class="token string">parameters</span>': component <a href="#grammar-rule--handheld-command-annotations">'handheld command annotations'</a>
			}
			'<span class="token string">collection</span>' { [ <span class="token operator">collection</span> ]
				'<span class="token string">parameters</span>': component <a href="#grammar-rule--handheld-command-annotations">'handheld command annotations'</a>
			}
			'<span class="token string">stategroup</span>' { [ <span class="token operator">stategroup</span> <span class="token operator">(</span>, <span class="token operator">)</span> ]
				'<span class="token string">states</span>': dictionary {
					'<span class="token string">parameters</span>': component <a href="#grammar-rule--handheld-command-annotations">'handheld command annotations'</a>
				}
			}
			'<span class="token string">text</span>' { [ <span class="token operator">text</span> ]
				'<span class="token string">style</span>': stategroup (
					'<span class="token string">buttons</span>' { [ <span class="token operator">@button</span> ] }
					'<span class="token string">keyboard</span>' { [ <span class="token operator">@keyboard</span> ] }
					'<span class="token string">default</span>' { }
					'<span class="token string">scan</span>' { [ <span class="token operator">@scan</span> <span class="token operator">using:</span> ]
						'<span class="token string">path</span>': component <a href="#grammar-rule--conditional-path">'conditional path'</a>
						'<span class="token string">search property</span>': [ <span class="token operator">.</span> ] reference
					}
				)
			}
		)
	}
}
</pre>
</div>
</div>

<div id="grammar-rule--handheld-view-context" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">handheld view context</span>' {
	'<span class="token string">has step</span>': stategroup (
		'<span class="token string">yes</span>' { [ <span class="token operator">^</span> ]
			'<span class="token string">tail</span>': component <a href="#grammar-rule--handheld-view-context">'handheld view context'</a>
		}
		'<span class="token string">no</span>' { }
	)
}
</pre>
</div>
</div>

<div id="grammar-rule--handheld-view-selector" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">handheld view selector</span>' {
	'<span class="token string">type</span>': stategroup (
		'<span class="token string">switch</span>' {
			'<span class="token string">property</span>': [ <span class="token operator">.</span> ] reference
			'<span class="token string">states</span>': [ <span class="token operator">(</span>, <span class="token operator">)</span> ] dictionary { [ <span class="token operator">|</span> ]
				'<span class="token string">tail</span>': component <a href="#grammar-rule--handheld-view-selector">'handheld view selector'</a>
			}
		}
		'<span class="token string">step</span>' {
			'<span class="token string">type</span>': stategroup (
				'<span class="token string">group</span>' {
					'<span class="token string">property</span>': [ <span class="token operator">.</span> ] reference
				}
				'<span class="token string">state</span>' {
					'<span class="token string">property</span>': [ <span class="token operator">.</span> ] reference
					'<span class="token string">state</span>': [ <span class="token operator">?</span> ] reference
				}
				'<span class="token string">reference</span>' {
					'<span class="token string">text</span>': [ <span class="token operator">&gt;</span> ] reference
				}
			)
			'<span class="token string">tail</span>': component <a href="#grammar-rule--handheld-view-selector">'handheld view selector'</a>
		}
		'<span class="token string">command</span>' {
			'<span class="token string">annotation</span>': component <a href="#grammar-rule--handheld-view-command-selector">'handheld view command selector'</a>
		}
		'<span class="token string">view</span>' {
			'<span class="token string">emphasis</span>': [ <span class="token operator">:</span> ] stategroup (
				'<span class="token string">low</span>' { }
				'<span class="token string">medium</span>' { [ <span class="token operator">@emphasis:</span> <span class="token operator">medium</span> ] }
				'<span class="token string">high</span>' { [ <span class="token operator">@emphasis:</span> <span class="token operator">high</span> ] }
			)
			'<span class="token string">context</span>': component <a href="#grammar-rule--handheld-view-context">'handheld view context'</a>
			'<span class="token string">frame</span>': component <a href="#grammar-rule--handheld-frame-selector">'handheld frame selector'</a>
			'<span class="token string">title</span>': stategroup (
				'<span class="token string">custom</span>' { [ <span class="token operator">title:</span> ]
					'<span class="token string">property</span>': component <a href="#grammar-rule--handheld-view-descriptor">'handheld view descriptor'</a>
				}
				'<span class="token string">default</span>' { }
			)
		}
	)
}
</pre>
</div>
</div>

<div id="grammar-rule--handheld-view-command-selector" class="language-js highlighter-rouge">
<div class="highlight">
<pre class="highlight language-js code-custom">
'<span class="token string">handheld view command selector</span>' {
	'<span class="token string">command</span>': [ <span class="token operator">command:</span> ] reference
	'<span class="token string">annotations</span>': group { dynamic-order
		'<span class="token string">auto execute</span>': stategroup (
			'<span class="token string">yes</span>' { [ <span class="token operator">@auto-execute</span> ] }
			'<span class="token string">no</span>' { }
		)
		'<span class="token string">close after execute</span>': stategroup (
			'<span class="token string">yes</span>' { }
			'<span class="token string">no</span>' { [ <span class="token operator">@keep-open</span> ] }
		)
		'<span class="token string">emphasis</span>': stategroup (
			'<span class="token string">low</span>' { }
			'<span class="token string">medium</span>' { [ <span class="token operator">@emphasis:</span> <span class="token operator">medium</span> ] }
			'<span class="token string">high</span>' { [ <span class="token operator">@emphasis:</span> <span class="token operator">high</span> ] }
		)
	}
	'<span class="token string">parameter annotations</span>': stategroup (
		'<span class="token string">yes</span>' {
			'<span class="token string">parameters</span>': component <a href="#grammar-rule--handheld-command-annotations">'handheld command annotations'</a>
		}
		'<span class="token string">no</span>' { }
	)
	'<span class="token string">open view</span>': stategroup (
		'<span class="token string">yes</span>' { [ <span class="token operator">and</span> ]
			'<span class="token string">context</span>': component <a href="#grammar-rule--handheld-view-context">'handheld view context'</a>
			'<span class="token string">frame</span>': component <a href="#grammar-rule--handheld-frame-selector">'handheld frame selector'</a>
		}
		'<span class="token string">no</span>' { }
	)
	'<span class="token string">has details</span>': stategroup (
		'<span class="token string">no</span>' { }
		'<span class="token string">yes</span>' { [ <span class="token operator">details</span> <span class="token operator">(</span>, <span class="token operator">)</span> ]
			'<span class="token string">details</span>': component <a href="#grammar-rule--handheld-view-details">'handheld view details'</a>
			'<span class="token string">elements</span>': component <a href="#grammar-rule--handheld-view-elements">'handheld view elements'</a>
		}
	)
}
</pre>
</div>
</div>

