# Character Queries

This folder contains GraphQL queries and their corresponding JSON responses for character data.

## File Structure

Each character has two associated files:

- `character-id-*.graphql` - GraphQL query file that requests character information
- `character-id-*-output.json` - JSON response file containing the query results

## Files

- **character-id-1** - Rick Sanchez
- **character-id-2** - Morty Smith
- **character-id-3** - Summer Smith
- **character-id-4** - Jerry Smith

## Query Format

The GraphQL queries retrieve the following character attributes:
- `id` - Character ID
- `name` - Character name
- `status` - Character status (Alive, Dead, Unknown)
- `species` - Character species
- `type` - Character type/subspecies
- `gender` - Character gender

## Usage

Each `.graphql` file contains a query that can be executed against a GraphQL API. The corresponding `-output.json` file shows the expected response format.
