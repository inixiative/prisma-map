# @inixiative/prisma-map

Reads an already-generated Prisma client and produces a plain `PrismaMap` object containing models, fields, relations, foreign keys, database identifier mappings, field defaults, indexes, and `///` doc-comment annotations. Supports both Prisma v7 (`internal/class.ts`) and Prisma v6 (`schema.prisma`) client layouts.

## Entry Points & Build

Configured in `tsup.config.ts` (`platform: 'node'`, `minify: true`, `treeshake: true`) with three entry points:

- `src/index.ts` (`@inixiative/prisma-map`) — re-exports builders (`buildPrismaMapV6`, `buildPrismaMapV7`), runtime helpers (`getColumns`, `pickColumns`, `getRelations`, `relationForeignKey`, `tableName`, `columnName`, `storedValue`, `hasColumn`, `isScalarField`, `isEnumField`, `parseTagClasses`), and public types.
- `src/v7/index.ts` (`@inixiative/prisma-map/v7`) — exports `buildPrismaMapV7`, `parseRuntimeDataModel`, `parseInlineSchema`, `parseRelationFks`, `parseEnumValues`, `parseSchemaStructure`, and type `ModelStructure`.
- `src/v6/index.ts` (`@inixiative/prisma-map/v6`) — exports `buildPrismaMapV6`, `buildFromSchemaFile`, and `parseSchemaText`.

## Core Data Model (`src/types.ts`, `src/schemaText.ts`)

`PrismaMap` is `Record<string, ModelEntry>`, keyed by Prisma model name. Each `ModelEntry` has:

- `dbName: string | null` — table name from `@@map`, or `null` when unmapped.
- `fields: Record<string, ModelField>` — keyed by Prisma field name, discriminated by `kind`:
  - `ScalarField` (`kind: 'scalar'`): `type`, `isRequired`, `isList`, `isId`, plus optional `dbName`, `default`, and `annotations`.
  - `EnumField` (`kind: 'enum'`): `type`, `isRequired`, `isList`, `values`, plus optional `dbName` (column `@map`), `valueDbNames` (member `@map`, sparse), `default`, and `annotations`.
  - `RelationField` (`kind: 'object'`): `type`, `isList`, `isRequired`, `fromFields`, `toFields`, plus optional `relationName` and `annotations`. Back-relations have empty `fromFields`/`toFields` arrays.
- `indexes?: IndexEntry[]` — `@@index`, `@@unique`, `@@id`, and `@@fulltext` declarations (`kind`, `fields`, optional `name` from `name:`/`map:`, optional `annotations`).
- `annotations?: Annotations` — parsed `///` doc-comment tag classes (`Record<string, Record<string, AnnoValue>>`).

`FieldDefault` (in `src/schemaText.ts`) is either `{ kind: 'literal', value: FieldDefaultValue }` or `{ kind: 'generated', expression: string }`.

## Parsing Pipelines

### Auto-Detection (`src/autoDetect.ts`)

When no client path is passed to `buildPrismaMapV7` or `buildPrismaMapV6`, `autoDetectV7Path` / `autoDetectV6Path` walk upward from `process.cwd()` checking:

- `node_modules/.prisma/client`
- `node_modules/@prisma/client`
- `prisma/generated/client`
- `src/generated/client`
- `src/generated/prisma`
- `generated/client`

v7 detection checks for `internal/class.ts`. v6 detection checks for `schema.prisma` in directories without `internal/class.ts`.

### Prisma v7 (`src/v7/`)

- `readClient.ts` (`readGeneratedClient`) reads `<generatedClientPath>/internal/class.ts`.
- `runtimeDataModel.ts` (`parseRuntimeDataModel`) extracts and parses the JSON string in `config.runtimeDataModel = JSON.parse(...)`.
- `inlineSchema.ts` (`parseInlineSchema`) extracts and decodes `"inlineSchema": "..."` via `JSON.parse`.
- `fieldModifiers.ts` (`parseFieldModifiers`) parses `isList`, `isRequired`, `isId` (including `@@id([...])`), `@map`, and `@default` from the inline schema, since v7's `runtimeDataModel` omits them.
- `relationFks.ts` (`parseRelationFks`) extracts `@relation(fields: [...], references: [...])` mappings.
- `parseEnumValues.ts` (`parseEnumValues`) extracts enum member names in declared order and member-level `@map` values.
- `schemaStructure.ts` (`parseSchemaStructure`) extracts `///` doc-comment annotations bound to models, fields, and index attributes (`@@index`, `@@unique`, `@@id`, `@@fulltext`). Blank lines and plain `//` comments break binding.
- `build.ts` (`buildPrismaMapV7`) combines these parsers into a `PrismaMap`.

### Prisma v6 (`src/v6/`)

- `parseSchemaFile.ts` (`buildFromSchemaFile`) reads `<generatedClientPath>/schema.prisma` and delegates to `parseSchemaText`.
- `parseSchemaText.ts` (`parseSchemaText`) scans `model` and `enum` declarations, parses fields, composite `@@id([...])`, `@@map`, `@map`, `@default`, and relation names (falling back to `[modelName, typeName].sort().join('To')` when unnamed), and reuses `parseRelationFks`, `parseEnumValues`, and `parseSchemaStructure` from `src/v7/`.
- `build.ts` (`buildPrismaMapV6`) resolves the path via `autoDetectV6Path` if omitted and calls `buildFromSchemaFile`.

### Shared Text & Annotation Parsers (`src/schemaText.ts`, `src/annotations.ts`)

- `stripLineComment` strips `//` (and `///`) outside double-quoted strings and trims trailing `\r`.
- `matchMapAttribute` / `matchModelMapAttribute` match `@map(...)` and `@@map(...)` (with optional `name:` and escape decoding).
- `matchDefaultAttribute` classifies `@default(...)` as `literal` (strings, booleans, numbers, identifiers, lists of literals, parsed `Json` strings, and exact-text `BigInt`/`Decimal` numeric literals) or `generated` (functions/expressions, `Bytes` defaults, or unparseable `Json`).
- `parseTagClasses` parses `@tagClass(key: value, ...)` from doc-comment text, coercing booleans, numbers, quoted/bare strings, and `[...]` arrays. Later keys within the same tag class overwrite earlier ones.

## Runtime Helpers

- `src/identifiers.ts`: `tableName`, `columnName`, and `storedValue` resolve physical DB names from `dbName`/`valueDbNames` with fallback to Prisma names, returning branded `DbIdentifier` / `DbValue` types. `isScalarField`, `isEnumField`, and `hasColumn` narrow `ModelField`.
- `src/columns.ts`: `getColumns` lists a model's scalar and enum field names in schema order; `pickColumns` filters a row object to only those column keys. Both throw if the model is not in the map.
- `src/relations.ts`: `relationForeignKey` collapses a `RelationField`'s `fromFields`/`toFields` into `null` (empty or mismatched), a bare field name (single same-named pair), or a `{ referencedField: localField }` map. `getRelations` returns `RelationInfo[]` for a model's `object` fields and throws if the model is not in the map.
