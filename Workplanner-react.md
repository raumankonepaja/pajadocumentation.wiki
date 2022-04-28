# Workplanner react
You should [react table](https://react-table.tanstack.com/) documentation and understand it.
Same goes for Redux and redux-saga.


## Component explanations

### Tyonohjaus
This contains table definition
Table cell definitions are in external files. EditableCell.js and TableFilters.js

Filtering is defined in table construction but setting filter value is done in TableFilters.js

## Data updating

We fetch backend api every 15 seconds.
This happens in a redux saga function.
We manipulate redux store in this saga.


