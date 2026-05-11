# Logseq Plugin TODO Master

A simple plugin to render a progress bar to gather the overall progress of the TODO markers based on the rendering position.

![](./legend.png)

## Usage

Use slash command `[TODO Master] Add Progress Bar` to add a progress bar macro `{{renderer :todomaster}}` .
The progress will be calculated based on the position of the macro.

- If the macro has children blocks, it will show the progress of the children blocks
- If the macro is at the root of the page (without a parent block) and has no children blocks, it will show the progress of the current page
- If the macro is rendering in a block which has a query block, it will show the progress of the query block

### Tips

Since this macro `{{renderer :todomaster}}` will display progress based on the rendering block you can place it in the journal template. 

### Examples

#### Add TODO Master into the page's properties

```md
progress:: {{renderer :todomaster}}
```

#### Add TODO Master into a query block

To show all blocks with task markers (TODO/DOING/DONE etc.) and summarise their task status[^1].

```clojure
{{renderer :todomaster}}
  collapsed:: true
  {{query (task TODO DOING DONE)}}
```

To show all blocks with task markers (TODO/DOING/DONE etc.) which reference journal pages with dates in the next 7 days, and summarise their task status[^2].

```clojure
{{renderer :todomaster}}
#+BEGIN_QUERY
{:query [:find (pull ?h [*])
            :in $ ?start ?next
            :where
            [?h :block/marker ?marker]
            [?h :block/refs ?p]
            [?p :block/journal? true]
            [?p :block/journal-day ?d]
            [(> ?d ?start)]
            [(< ?d ?next)]]
    :inputs [:today :7d-after]
    :collapsed? false}
#+END_QUERY
```

[^1]: This example uses [the basic query syntax](https://docs.logseq.com/#/page/queries).
[^2]: This example uses [advanced query syntax](https://docs.logseq.com/#/page/advanced%20queries).
