# Expression Cookbook

Common patterns for n8n expressions. Drop into any `{{ }}` field.

## Accessing data

```javascript
{{ $json.field }}                          // current item
{{ $node["Node Name"].json.field }}        // from a specific previous node
{{ $node["HTTP"].json.data[0].id }}        // nested access
{{ $items("Node Name", 0, 0).json.x }}     // first item of a specific node
{{ $input.all() }}                         // all items reaching this node
{{ $input.first() }}                       // first item
{{ $input.last() }}                        // last item
```

## Dates and times

```javascript
{{ $now }}                                  // ISO timestamp now
{{ $now.format('yyyy-MM-dd') }}             // 2026-05-12
{{ $now.minus({days: 1}).toISO() }}         // yesterday
{{ $now.startOf('day').toISO() }}           // today at 00:00
{{ $now.toMillis() }}                       // epoch ms
{{ DateTime.fromISO($json.date).diffNow('days').days }}  // age in days
```

n8n uses Luxon for date math. Full docs: [moment.github.io/luxon](https://moment.github.io/luxon/)

## String operations

```javascript
{{ $json.email.toLowerCase() }}
{{ $json.name.split(' ')[0] }}              // first name
{{ $json.url.replace('http://', 'https://') }}
{{ $json.text.substring(0, 100) }}          // first 100 chars
{{ $json.email.match(/@(.+)$/)?.[1] }}      // domain from email
```

## Number formatting

```javascript
{{ ($json.cost_micros / 1000000).toFixed(2) }}     // micros to dollars
{{ Math.round($json.value) }}
{{ ($json.spend / $json.purchases).toFixed(2) }}   // CAC
{{ ($json.purchase_value / $json.spend).toFixed(2) }} // ROAS
```

## Conditional values

```javascript
{{ $json.amount > 100 ? 'high' : 'low' }}
{{ $json.status || 'pending' }}             // default if null
{{ $json.email ?? 'unknown@example.com' }}  // default if undefined
```

## Working with arrays

```javascript
{{ $json.items.length }}
{{ $json.items.map(i => i.name).join(', ') }}
{{ $json.items.filter(i => i.active).length }}
{{ $json.items.reduce((sum, i) => sum + i.value, 0) }}
```

## Building objects (for Set node)

```javascript
// In a Set node "JSON" field:
{
  "email": "{{ $json.email.toLowerCase() }}",
  "date": "{{ $now.format('yyyy-MM-dd') }}",
  "score": "{{ $json.signals.length }}",
  "tags": {{ JSON.stringify($json.categories) }}
}
```

Note the `JSON.stringify()` when embedding an array or object inside another JSON literal.

## Constructing URLs

```javascript
{{ `https://api.example.com/v2/${$json.resource}/${$json.id}?key=${$credentials.apiKey}` }}
```

Backtick template literals work inside expressions.

## Common pitfalls

| Symptom | Cause | Fix |
|---|---|---|
| Expression returns `undefined` | Node name typo or field doesn't exist on previous item | Check the previous node's output schema; check exact node name including spaces |
| Expression returns `[object Object]` | You inserted an object/array directly into a string field | Wrap with `JSON.stringify()` |
| "Cannot read property of null" | Optional field missing on some items | Use `?.` (optional chaining): `$json.user?.name` |
| Date math returns the wrong day | Timezone confusion | Use `.setZone('America/New_York')` explicitly |
| Expressions evaluate at workflow design time, not run time | You're typing in the "Test" panel | Real expressions only run during execution |

## When to use a Code node instead

Expressions are great for short logic. When you find yourself nesting ternaries or building 5-line expressions, switch to a Code node.

A Code node gives you full JavaScript (or Python in newer n8n versions):

```javascript
// Inside a Code node
const items = $input.all();
const out = [];

for (const item of items) {
  const enriched = {
    ...item.json,
    domain: item.json.email.split('@')[1],
    is_corporate: !['gmail.com', 'yahoo.com', 'hotmail.com'].includes(
      item.json.email.split('@')[1]
    ),
  };
  out.push({ json: enriched });
}

return out;
```

Code nodes are easier to test, debug, and version-control than long expressions.
