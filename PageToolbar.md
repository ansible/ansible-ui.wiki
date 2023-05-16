The PageToolbar contains pagination, sorting, filtering and view switch.

```tsx
      <PageTableToolbar
        {...props}
        openColumnModal={openColumnModal}
        showSelect={showSelect}
        viewType={viewType}
        setViewType={setViewType}
        bottomBorder
        sortOptions={sortOptions}
      />
```
| Prop           | Type           | Description                       
| -------------- | -------------- | --------------------------------- 
|  openColumnModal?| () => void|
|  keyFn| (item: T) => string &verbar; number|
|  itemCount?| number|
|  toolbarActions?| IPageAction<T>[]|
|  toolbarFilters?| IToolbarFilter[]|
|  filters?| Record<string, string[]>|
|  setFilters?| Dispatch<SetStateAction<Record<string, string[]>>>|
|  clearAllFilters?| () => void|
|  page| number|
|  perPage| number|
|  setPage| (page: number) => void|
|  setPerPage| (perPage: number) => void|
|  isSelected?| (item: T) => boolean|
|  selectedItems?| T[]|
|  selectItem?| (item: T) => void|
|  unselectItem?| (item: T) => void|
|  selectItems?| (items: T[]) => void|
|  unselectAll?| () => void|
|  onSelect?| (item: T) => void|
|  showSelect?| boolean|
|  sort?| string|
|  setSort?| (sort: string) => void|
|  sortDirection?| 'asc' &verbar; 'desc'|
|  setSortDirection?| (sortDirection: 'asc' &verbar; 'desc') => void|
|  viewType| PageTableViewType|
|  setViewType| (viewType: PageTableViewType) => void|
|  disableTableView?| boolean |
|  disableListView?| boolean |
|  disableCardView?| boolean |
|  disableColumnManagement?| boolean|
|  bottomBorder?| boolean|
|  sortOptions?| PageTableSortOption[]|