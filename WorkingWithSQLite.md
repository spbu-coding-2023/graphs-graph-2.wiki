### General

The connection and all the operations are handled using **JDBC**.

For example purpose, we added a test DB in this repository. By default **WUDU** is connected with it.

You can easily change the path of the DB in the provided code. (#TODO: make file selection ;) )

### SQLite DB structure:

![alt text][db_structure_ss]

### Foreign Keys:
- `vertices.graph_id -> graphs.id`
- `edges.graph_id -> graphs.id`

**Operations** - are described in [queries.txt][queries_link]

[db_structure_ss]: https://github.com/spbu-coding-2023/graphs-graph-2/assets/64466788/295f4ecc-26c9-43c0-8d82-55fe2be69431
[queries_link]: https://github.com/spbu-coding-2023/graphs-graph-2/blob/main/app/src/main/kotlin/model/io/sql/queries.txt
