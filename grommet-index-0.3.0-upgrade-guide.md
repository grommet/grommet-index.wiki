grommet-index 0.3.0 fixed some long-standing issues that have needed to be cleaned up. Unfortunately, there are a few changes to the interface that they necessitated.

* Replace `Query.create(string)` with `new Query(string)`
* Replace Query `.fullText` and `.text` with Query `.toString()`
* Change `attributes[].filter` from an array of strings to an array of objects with `label:` and `value:` properties.
* Replace `<Aggregate attribute="" />` with `<Aggregate name="" />`.
* Replace `<Aggregate series="" />` with `<Aggregate values="" />`.

Filters are no longer managed via the Query object. Instead, you must pass a `filter` property to `Index` and `Header` and `Filters` now takes a `values` property, which is an object describing which values are active for which attribute.