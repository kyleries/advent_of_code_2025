# Advent of Code 2025

A Malloy + DuckDB project for solving Advent of Code 2025 challenges.

## Overview

This project uses [Malloy](https://www.malloydata.dev/) as a data modeling language and [DuckDB](https://duckdb.org/) as the analytical database to solve Advent of Code puzzles.

## Prerequisites

- **Node.js** (v18 or higher) - Required for Malloy dependencies
- **VS Code** with the [Malloy extension](https://marketplace.visualstudio.com/items?itemName=malloydata.malloy-vscode) installed

## Setup

1. **Install Node.js dependencies** (if Node.js is installed):
   ```bash
   npm install
   ```

   This installs:
   - `@malloydata/malloy` - Malloy language runtime
   - `@malloydata/db-duckdb` - DuckDB connector for Malloy

2. **Malloy VS Code Extension**: Already installed and ready to use

## Project Structure

```
advent_of_code_2025/
├── data/          # Input data files for each day's challenge
├── models/        # Malloy model files (.malloy)
├── queries/       # Query files for solving challenges
├── .github/       # GitHub configuration
└── README.md      # This file
```

## Usage

1. **Add challenge input**: Save your Advent of Code input data in the `data/` directory (e.g., `data/day01.txt`)

2. **Create a Malloy model**: Create a new `.malloy` file in the `models/` directory for each day's challenge

3. **Run queries**: Use the Malloy VS Code extension to run queries interactively:
   - Open a `.malloy` file
   - Click on a query to execute it
   - View results in the Malloy results panel

## Example

See `models/example.malloy` for a basic template showing how to:
- Define a data source from a CSV file
- Create dimensions and measures
- Write and run queries

## Resources

- [Malloy Documentation](https://docs.malloydata.dev/)
- [DuckDB Documentation](https://duckdb.org/docs/)
- [Advent of Code 2025](https://adventofcode.com/2025)

## Notes

- DuckDB runs embedded in the Malloy extension - no separate database installation needed
- Each day's challenge should have its own Malloy model file for organization
- Use DuckDB's powerful SQL capabilities through Malloy's data modeling layer

## License

MIT
