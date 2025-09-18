```tsx
function DataTable<T>({
  mode,
  data,
  queryKey = [],
  queryFn,
  columns,
  expandable
}: DataTableProps<T>) {
  const [page, setPage] = useState(1);
  const [sortBy, setSortBy] = useState<string | null>(null);
  const [sortOrder, setSortOrder] = useState<'asc' | 'desc'>('asc');

  const {
    data: asyncData,
    isLoading,
    isError,
  } = useQuery({
    queryKey: [...queryKey, page, sortBy, sortOrder],
    queryFn: () => queryFn?.({ page, sortBy, sortOrder }),
    enabled: mode === 'async'
  });

  const rows = mode === 'static' ? data ?? [] : asyncData ?? [];

  const sortedRows = React.useMemo(() => {
    if (mode === 'async' || !sortBy) return rows;
    const col = columns.find(c => c.key === sortBy);
    if (!col?.sortFn) return rows;
    return [...rows].sort((a, b) => {
      const result = col.sortFn!(a, b);
      return sortOrder === 'asc' ? result : -result;
    });
  }, [rows, sortBy, sortOrder, mode, columns]);

  const [expanded, setExpanded] = useState<Set<number>>(
    new Set(expandable?.defaultExpanded ?? [])
  );

  const toggleExpand = (i: number) => {
    setExpanded(prev => {
      const copy = new Set(prev);
      if (copy.has(i)) copy.delete(i);
      else copy.add(i);
      return copy;
    });
  };

  return (
    <div>
      {isLoading && <div>Loading...</div>}
      {isError && <div>Error loading data</div>}

      {!isLoading && !isError && (
        <>
          <table>
            <thead>
              <tr>
                {expandable && <th />} {/* expand icon cell */}
                {columns.map(col => (
                  <th
                    key={col.key}
                    onClick={() => {
                      if (!col.sortable) return;
                      setSortBy(col.key);
                      setSortOrder(prev => prev === 'asc' ? 'desc' : 'asc');
                      setPage(1);
                    }}
                  >
                    {col.header ?? col.key}
                    {sortBy === col.key && (sortOrder === 'asc' ? ' 🔼' : ' 🔽')}
                  </th>
                ))}
              </tr>
            </thead>

            <tbody>
              {sortedRows.map((row, i) => (
                <React.Fragment key={i}>
                  <tr>
                    {expandable && (
                      <td>
                        <button onClick={() => toggleExpand(i)}>
                          {expanded.has(i) ? '−' : '+'}
                        </button>
                      </td>
                    )}
                    {columns.map(col => (
                      <td key={col.key} className={col.cellClassName}>
                        {col.render(row, i)}
                      </td>
                    ))}
                  </tr>

                  {expandable && expanded.has(i) && (
                    <tr>
                      <td colSpan={(columns.length + 1)}>
                        {expandable.render(row, i)}
                      </td>
                    </tr>
                  )}
                </React.Fragment>
              ))}
            </tbody>
          </table>

          {mode === 'async' && (
            <div>
              <button disabled={page === 1} onClick={() => setPage(p => p - 1)}>Prev</button>
              <span>Page {page}</span>
              <button onClick={() => setPage(p => p + 1)}>Next</button>
            </div>
          )}
        </>
      )}
    </div>
  );
}
```


```tsx
<DataTable
  mode="async"
  queryKey={['users']}
  queryFn={async ({ page, sortBy, sortOrder }) => {
    const res = await fetch(`/api/users?page=${page}&sortBy=${sortBy}&sortOrder=${sortOrder}`);
    return res.json();
  }}
  columns={[
    { key: 'id', header: 'ID', render: u => u.id },
    { key: 'name', header: 'Name', render: u => u.name },
  ]}
  expandable={{
    render: (row) => (
      <div style={{ background: '#f9f9f9', padding: '8px' }}>
        <strong>Details for {row.name}</strong>
        <p>Email: {row.email}</p>
      </div>
    ),
    defaultExpanded: [] // optional
  }}
/>


```
