# Architectural foundation

uTiempo uses four projects—Domain, Application, Infrastructure, and the MAUI/Blazor UI—to enforce Onion Architecture through project references. Training programs are stored as individual, versioned JSON documents in the platform application-data directory, behind an application-layer repository and written using atomic replacement. JSON was chosen over SQLite because the initial scope needs durable aggregate storage and simple portability rather than queries or cross-program transactions; the repository boundary permits later replacement without changing business logic.

## Consequences

Domain and Application remain independent of MAUI, Blazor, JSON, and the filesystem. Each damaged program file is isolated from other programs and preserved for diagnosis. Advanced querying, cross-program transactions, and synchronization are deferred rather than provided by the initial storage design.
