# Rick and Morty Character Queries

This task demonstrates how to use the [Rick and Morty GraphQL API](https://rickandmortyapi.com/graphql)
to fetch specific character information by ID.

## 🧠 Objective
Write GraphQL queries using the `character(id: ID!)` field to fetch the following fields:
- `id`
- `name`
- `status`
- `species`
- `type`
- `gender`

## 📂 Files Included

| File | Description |
|------|--------------|
| `character-id-1.graphql` | Query for character ID 1 |
| `character-id-1-output.json` | Response for character ID 1 |
| `character-id-2.graphql` | Query for character ID 2 |
| `character-id-2-output.json` | Response for character ID 2 |
| `character-id-3.graphql` | Query for character ID 3 |
| `character-id-3-output.json` | Response for character ID 3 |
| `character-id-4.graphql` | Query for character ID 4 |
| `character-id-4-output.json` | Response for character ID 4 |

## ✅ Example Query
```graphql
query {
  character(id: 1) {
    id
    name
    status
    species
    type
    gender
  }
}
