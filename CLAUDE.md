# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Reorderex is an Elixir library for database list reordering functionality. It uses base-62 encoded timestamps as lexicographically sortable scores, allowing efficient reordering of database records without renumbering all items.

## Common Commands

### Testing
```bash
mix test                    # Run all tests
mix test test/path_test.exs # Run specific test file
mix test --stale            # Run only tests affected by recent changes
mix test.watch              # Auto-run tests on file changes (requires mix_test_watch)
```

### Coverage
```bash
mix coveralls              # Generate coverage report
mix coveralls.html         # Generate HTML coverage report
mix coveralls.detail       # Detailed coverage report
```

### Code Quality
```bash
mix format                 # Format all Elixir code
mix format --check-formatted # Check if code is formatted
mix credo                  # Run static code analysis
```

### Documentation
```bash
mix docs                   # Generate documentation (creates doc/ directory)
```

### Compilation
```bash
mix compile                # Compile the project
mix clean                  # Clean compiled artifacts
```

## Architecture

### Core Components

**Reorderex.Helper** (`lib/reorderex/helper.ex`)
- Contains the core algorithm for score manipulation
- `between/2`: Generates a score between two existing scores (or nil for beginning/end)
- `next_score/0`: Generates new base-62 encoded timestamp scores
- Uses base-62 encoding (0-9, A-Z, a-z) for lexicographic ordering
- Implements efficient string interpolation to find midpoints

**Reorderex.Ecto** (`lib/reorderex/ecto.ex`)
- Ecto integration for database operations
- `insert_after/4`: Moves an entity to a specific position in the ordering
- Supports both table-wise ordering and shared-table ordering (with scoping query)
- Returns an Ecto.Changeset ready for `Repo.update/1`

**Reorderex.Clock** (`lib/reorderex/clock.ex`)
- Optional GenServer providing strictly monotonic timestamps
- Ensures each timestamp is greater than the previous, even under high concurrency
- Can be added to supervision tree for production use
- Falls back to `System.os_time(:microsecond)` if not running

**Reorderex** (`lib/reorderex.ex`)
- Main public API module
- Delegates `next_score/0` to Helper

### How Reordering Works

1. Each record has a binary score field (base-62 encoded timestamp)
2. Records are naturally ordered by this score field lexicographically
3. To move a record, calculate a new score between its neighbors using `Helper.between/2`
4. The algorithm ensures the new score is lexicographically between the two bounds
5. Only the moved record needs updating - no mass renumbering required

### Algorithm Details

The `between/2` function:
- Takes two scores (or nil) and returns a score between them
- Compares character by character from the base-62 alphabet
- If adjacent characters (e.g., 'a' and 'b'), appends middle character ('V') to first string
- If non-adjacent, returns the middle character
- Grows string length slowly (approximately 1 character per 30 insertions at same position)

## Testing Approach

- **Property-based testing**: Uses StreamData for generative testing of `between/2`
- **Doctests**: Many functions include doctests that double as documentation
- **Test database**: Uses Postgres via TestRepo (configured in test environment only)
- **Test coverage**: Monitored via ExCoveralls

## Key Design Patterns

1. **Ecto Integration**: Returns changesets rather than directly modifying database
2. **Optional Clock**: Clock GenServer is optional - system falls back gracefully
3. **Nil handling**: `insert_after/4` accepts nil for after_id to insert at beginning
4. **Query scoping**: Supports shared-table ordering via optional query parameter

## Development Notes

- The library is designed to work with Ecto 3.0+
- Postgres is required for running tests (optional for library usage)
- Test helpers are in `test/support/` (compiled only in test environment via `elixirc_paths`)
- The base-62 alphabet ordering is: `0-9`, `A-Z`, `a-z`
