---
title: GraphQL
description: Search the VerseDB catalog, page through results and check how many points a GraphQL query costs.
order: 10
---

Every [VerseDB Developers plan](https://developers.versedb.com/#plans) includes read-only GraphQL access. Use an organization key with `read:public`. A personal access token, including one from a PRO account, gets `403`.

## Find a series and its issues

Send a JSON body to `POST https://versedb.com/api/v1/graphql`. Set `VERSEDB_KEY` on your server to your organization's API key. This query searches for up to three series named Saga and asks for the first two issue IDs in each series.

```bash
curl https://versedb.com/api/v1/graphql \
  -H "Authorization: Bearer $VERSEDB_KEY" \
  -H "Content-Type: application/json" \
  --data-binary @- <<'JSON'
{
  "query": "query FindSeries($term: String!, $page: Int!) { seriesList(q: $term, limit: 3, page: $page) { nodes { id name issues(limit: 2) { nodes { id } meta { lastPage } } } meta { currentPage lastPage total } } }",
  "variables": { "term": "Saga", "page": 1 }
}
JSON
```

Read the matches from `data.seriesList.nodes`. Increase the `page` variable by one until `meta.currentPage` reaches `meta.lastPage`. Each series has its own page of issues. To continue just one series, pass its ID and the next issue page to a separate query.

```graphql
query MoreIssues($id: ID!, $page: Int!) {
  series(id: $id) {
    issues(limit: 2, page: $page) {
      nodes {
        id
        issueNumber
      }
      meta {
        currentPage
        lastPage
      }
    }
  }
}
```

## Count the points

REST and GraphQL share your organization's hourly and daily allowances. A REST request costs one point. For GraphQL, check `extensions.cost.points` in the response, along with `remainingHour` and `remainingDay`.

The search costs five points. The query costs one, the series page costs one and the nested issue lists cost three, one for each possible series. VerseDB uses the page limits before it runs the query, so you pay five points even if only one series matches.

Omit the nested `issues` field to search for series alone for two points. The second query costs three points for one series and one page of its issues, including the point for the query itself.

Asking for details that a list omits can add a read for every record on the page. Market figures also cost one point per possible issue or variant. Start with small limits and check the [GraphQL reference](https://developers.versedb.com/docs/graphql) for the full cost rules and downloadable schema.

## Handle errors

Keep each query within 500 points, a depth of 8 and 2,000 tokens. The entire JSON body, including variables, must fit in 20 KB (20,000 bytes). You can request the same field at most 10 times in one selection.

- `200` can include both `data` and `errors`. Check each error's `path` and `extensions.code` before using a null field.
- `400` with `COST_EXCEEDED` costs nothing. Reduce the outer list limits or split the query. An unreadable body or invalid query costs one point.
- For `401`, check the key and its IP allowlist. For `403`, check the plan and key scopes. Barcode lookups require `lookup:barcode` and can return a field error with code `FORBIDDEN`.
- `429` means the hourly or daily allowance cannot cover the query. Wait for `Retry-After` before trying again. VerseDB charges no points for that refusal.
