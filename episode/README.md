# Episode Queries – Rick and Morty GraphQL API

This task demonstrates how to fetch specific episode details using the `episode(id: ID!)` field from the [Rick and Morty GraphQL API](https://rickandmortyapi.com/graphql).

## 🧠 Objective
Write GraphQL queries to retrieve details about specific episodes by ID, including the following fields:
- `id`
- `name`
- `air_date`
- `episode`

## 📂 Files Included

| File | Description |
|------|--------------|
| `episode-id-1.graphql` | Query for episode ID 1 |
| `episode-id-1-output.json` | Response for episode ID 1 |
| `episode-id-2.graphql` | Query for episode ID 2 |
| `episode-id-2-output.json` | Response for episode ID 2 |
| `episode-id-3.graphql` | Query for episode ID 3 |
| `episode-id-3-output.json` | Response for episode ID 3 |
| `episode-id-4.graphql` | Query for episode ID 4 |
| `episode-id-4-output.json` | Response for episode ID 4 |

## ✅ Example Query
```graphql
query {
  episode(id: 1) {
    id
    name
    air_date
    episode
  }
}
