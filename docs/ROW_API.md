# Neo4rs Row API Documentation (v0.8)

This document provides a comprehensive overview of the Row API in neo4rs version 0.8, explaining how to work with query results returned from Neo4j.

## Overview

The `Row` is the fundamental type for accessing query results in neo4rs. It represents a single row returned from a Neo4j Cypher query execution, functioning similarly to a HashMap that maps column names to values.

```rust
pub struct Row {
    attributes: BoltMap,
}
```

Rows are obtained through executing queries via `Graph::execute()` or `Txn::execute()`, which return a `RowStream` or `DetachedRowStream` respectively.

## Core Row Methods

### `get<T>(key: &str) -> Result<T, DeError>`

Retrieves a single column value by name and deserializes it into the specified type `T`. This is the primary method for extracting individual values.

```rust
let mut result = graph.execute(query("RETURN 42 as value, 'hello' as greeting")).await?;
let row = result.next().await?.unwrap();

let value: i64 = row.get("value")?;
let greeting: String = row.get("greeting")?;
```

### `to<T>() -> Result<T, DeError>`

Attempts to deserialize the entire row into type `T`. This method first tries `to_strict()`, and if that fails, it falls back to deserializing a single value if the row contains exactly one column.

```rust
#[derive(serde::Deserialize)]
struct QueryResult {
    name: String,
    age: i32,
}

let row = result.next().await?.unwrap();
let data: QueryResult = row.to()?;
```

### `to_strict<T>() -> Result<T, DeError>`

Deserializes the row attributes directly into type `T` without the single-value fallback. Use this when you know exactly what structure to expect.

```rust
let data: QueryResult = row.to_strict()?;
```

### `keys() -> Vec<&BoltString>`

Returns references to all column names in the row. Useful for introspection.

```rust
let keys = row.keys();
for key in keys {
    println!("Column: {}", key);
}
```

## Row Streams

Results are delivered through stream abstractions that support batched fetching from the server.

### `RowStream`

Used with transactions (`Txn::execute()`). Requires a transaction handle for most operations.

```rust
let txn = graph.start_txn().await?;
let mut stream = txn.execute(query("MATCH (n:Person) RETURN n")).await?;

while let Some(row) = stream.next(&txn).await? {
    let person: Node = row.get("n")?;
    println!("{:?}", person);
}

txn.commit().await?;
```

### `DetachedRowStream`

Used with `Graph::execute()`. Owns its connection from the pool and releases it when dropped.

```rust
let mut result = graph.execute(query("MATCH (n:Person) RETURN n")).await?;

while let Some(row) = result.next().await? {
    let person: Node = row.get("n")?;
    println!("{:?}", person);
}
```

### Stream Methods

| Method | Description |
|--------|-------------|
| `next()` | Returns the next row, fetching from server if buffer is empty |
| `next_as<T>()` | Returns next row deserialized into `T`, errors if no more rows |
| `single()` | Returns exactly one row, errors if 0 or 2+ results |
| `single_as<T>()` | Like `single()` but deserializes to `T` |
| `peek()` | Preview buffered row without consuming (non-async) |
| `pop()` | Remove and return buffered row (non-async) |
| `finish()` | Stop consuming and return summary |
| `into_stream()` | Convert to `TryStream` of `Row` |
| `into_stream_as<T>()` | Convert to `TryStream` of `T` |
| `column_into_stream<T>(column)` | Convert single column to `TryStream` of `T` |

## Graph Types

Neo4rs provides wrapper types for Neo4j graph structures, all supporting the `get()` and `to()` patterns.

### Node

Represents a node (vertex) in the graph.

```rust
let node: Node = row.get("n")?;

// Access properties
let name: String = node.get("name")?;

// Access metadata
let id: i64 = node.id();
let labels: Vec<&str> = node.labels();
let keys: Vec<&str> = node.keys();

// Deserialize to custom type
#[derive(serde::Deserialize)]
struct Person {
    name: String,
    age: i32,
}
let person: Person = node.to()?;
```

### Relation

Represents a bounded relationship between two nodes.

```rust
let rel: Relation = row.get("r")?;

let id: i64 = rel.id();
let start_id: i64 = rel.start_node_id();
let end_id: i64 = rel.end_node_id();
let rel_type: &str = rel.typ();
let keys: Vec<&str> = rel.keys();

// Access properties
let since: i32 = rel.get("since")?;
```

### UnboundedRelation

Relationship without start/end node information (used in paths).

```rust
let urel: UnboundedRelation = row.get("r")?;

let id: i64 = urel.id();
let rel_type: &str = urel.typ();
let weight: f64 = urel.get("weight")?;
```

### Path

Represents an alternating sequence of nodes and relationships.

```rust
let path: Path = row.get("p")?;

let nodes: Vec<Node> = path.nodes();
let rels: Vec<UnboundedRelation> = path.rels();
let indices: Vec<i64> = path.indices();

// Or deserialize to custom types
let custom_nodes: Vec<MyNode> = path.nodes_as()?;
let custom_rels: Vec<MyRel> = path.relationships_as()?;
```

### Point2D / Point3D

Spatial point types.

```rust
let point: Point2D = row.get("p")?;
let sr_id: i64 = point.sr_id();  // Spatial reference system ID
let x: f64 = point.x();
let y: f64 = point.y();

let point3d: Point3D = row.get("p3")?;
let z: f64 = point3d.z();
```

## Serde Extractors

Neo4rs provides newtype wrappers for extracting metadata during deserialization. These allow you to capture node/relationship IDs, labels, types, and other metadata in your custom structs.

### Available Extractors

| Extractor | Purpose | Default Type |
|-----------|---------|--------------|
| `Id(u64)` | Node or relationship ID | `u64` |
| `StartNodeId(u64)` | Relationship start node ID | `u64` |
| `EndNodeId(u64)` | Relationship end node ID | `u64` |
| `Labels<Coll>` | Node labels | `Vec<String>` |
| `Type<T>` | Relationship type | `String` |
| `Keys<Coll>` | Property key names | `HashSet<String>` |
| `Properties<Coll>` | Full properties map | `HashMap<String, BoltType>` |
| `Nodes<T>` | Path nodes | `Vec<T>` |
| `Relationships<T>` | Path relationships | `Vec<T>` |
| `Indices<T>` | Path indices | `Vec<i64>` |
| `Timezone<T>` | DateTime timezone | `String` |
| `Offset<T>` | Time offset | `FixedOffset` |

### Example Usage

```rust
use neo4rs::{Id, Labels, Keys, Type, StartNodeId, EndNodeId};

#[derive(serde::Deserialize)]
struct PersonNode {
    #[serde(rename = "id")]
    node_id: Id,
    labels: Labels<Vec<String>>,
    keys: Keys<Vec<String>>,
    name: String,
    age: i32,
}

#[derive(serde::Deserialize)]
struct FriendRelation {
    id: Id,
    start_node_id: StartNodeId,
    end_node_id: EndNodeId,
    #[serde(rename = "type")]
    rel_type: Type<String>,
    since: i32,
}

// Extract from row
let person: PersonNode = row.get("person")?;
println!("Node ID: {}", person.node_id.0);
println!("Labels: {:?}", person.labels.0);

let friendship: FriendRelation = row.get("r")?;
println!("Relationship type: {}", friendship.rel_type.0);
```

## Type Conversions

Neo4rs supports converting between Neo4j's Bolt types and Rust types.

### Supported Rust Types

| Rust Type | Neo4j Type |
|-----------|------------|
| `i64` | Integer |
| `f64` | Float |
| `bool` | Boolean |
| `String` / `&str` | String |
| `Vec<u8>` | Bytes |
| `Vec<T>` | List |
| `HashMap<K, V>` | Map |
| `Option<T>` | Null or T |
| `chrono::NaiveDate` | Date |
| `chrono::NaiveTime` | LocalTime |
| `chrono::NaiveDateTime` | LocalDateTime |
| `chrono::DateTime<FixedOffset>` | DateTime |
| `(NaiveTime, Option<FixedOffset>)` | Time with offset |
| `std::time::Duration` | Duration |

### Example: Temporal Types

```rust
use chrono::{NaiveDate, NaiveDateTime, DateTime, FixedOffset};

// Date
let date: NaiveDate = row.get("birth_date")?;

// DateTime with offset
let created: DateTime<FixedOffset> = row.get("created_at")?;

// Time with optional offset
let (time, offset): (chrono::NaiveTime, Option<neo4rs::Offset<FixedOffset>>) =
    row.get("meeting_time")?;
```

## Error Handling

Row operations return `Result<T, DeError>` where `DeError` covers deserialization failures:

| Error | Cause |
|-------|-------|
| `DeError::NoSuchProperty` | Requested column/property doesn't exist |
| `DeError::PropertyMissingButRequired` | Required struct field missing in data |
| Other serde errors | Type mismatch or deserialization failure |

Stream operations return `Result<T, Error>` with additional variants:

| Error | Cause |
|-------|-------|
| `Error::NoMoreRows` | No more rows available |
| `Error::NotSingleResult` | Expected 1 row, got 0 or 2+ |
| `Error::DeserializationError(DeError)` | Wrapped deserialization error |

## Configuration

### Fetch Size

Control how many rows are fetched per server round-trip:

```rust
let config = ConfigBuilder::default()
    .uri("127.0.0.1:7687")
    .user("neo4j")
    .password("password")
    .fetch_size(500)  // Default is 200
    .build()?;
```

## Complete Example

```rust
use neo4rs::*;

#[derive(serde::Deserialize)]
struct Person {
    name: String,
    labels: Labels<Vec<String>>,
    keys: Keys<Vec<String>>,
}

#[tokio::main]
async fn main() -> Result<()> {
    let graph = Graph::new("127.0.0.1:7687", "neo4j", "password")?;

    // Create a node
    graph.run(
        query("CREATE (p:Person {name: $name})")
            .param("name", "Alice")
    ).await?;

    // Query and process results
    let mut result = graph.execute(
        query("MATCH (p:Person {name: $name}) RETURN p")
            .param("name", "Alice")
    ).await?;

    while let Some(row) = result.next().await? {
        // Method 1: Extract with serde
        let person: Person = row.get("p")?;
        println!("Name: {}", person.name);
        println!("Labels: {:?}", person.labels.0);

        // Method 2: Use Node type
        let node: Node = row.get("p")?;
        let name: String = node.get("name")?;
        println!("ID: {}, Name: {}", node.id(), name);
    }

    Ok(())
}
```

## Version 0.8.0 Changes

Version 0.8.0 (released August 7, 2024) includes:

- **Server errors as Neo4jError**: Server errors are now returned as `Neo4jError` instead of unexpected errors, providing better error categorization ([#187](https://github.com/neo4j-labs/neo4rs/pull/187))
- **Retry on managed transactions**: Certain query failures are now automatically retried for managed transactions ([#186](https://github.com/neo4j-labs/neo4rs/pull/186))

Notable features available in 0.8 (from 0.7.x releases):
- Full serde support for packstream serialization/deserialization
- Simplified extractor deserializers
- Optional JSON feature for `TryInto<serde_json::Value>`
- Refactored stream API
- System-installed certificates by default

## See Also

- [neo4rs crate documentation](https://docs.rs/neo4rs)
- [Neo4j Cypher Manual](https://neo4j.com/docs/cypher-manual/)
- [Bolt Protocol Specification](https://7687.org/)
