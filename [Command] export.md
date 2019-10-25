Export workspace data.

# Syntax

`export [<exporter> [<param>...]]`

## Arguments

 - `<exporter>`: the [export extension]([Extensions]-export) to use.
 - `<param>`: Parameters to provide to the export extension.

If  no `<exporter>` is provided, list available export extensions.

If `<exporter>` is provided, run the corresponding export extension providing it given `<param>`.

# Examples

## List export extensions

```
export
```

## Export [compromission graph]([Export]-comprom-graph) into file /tmp/graph.dot

```
export comprom-graph /tmp/graph.dot
```
