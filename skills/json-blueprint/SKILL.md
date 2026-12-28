---
name: json-blueprint
description: Define JSON codecs and schema contracts with JSON Blueprint. Use for bidirectional encoding, strict decoding, optional fields, exact numbers, runtime schema validation, generated or combinator codecs, codecs sent between processes, and wire-format migration.
metadata:
  library: gleam-dream/json_blueprint
  library-ref: 7dbcbd09956490dd05f6f8712c3abb5b6a8d1a1a
  not-in-library: context.source
---

# JSON Blueprint

Modern codecs align typed JSON encoding, decoding and schema; `gleam/json` suffices for one-way input. Add the latest `json_blueprint` release (`gleam add json_blueprint`).

## Abstraction decision tree

```text
What JSON boundary does the application need?
├─ Known input without schema/encoding → gleam/json decoder
├─ Typed values ↔ JSON and schema
│  ├─ Fixed shape the generator supports; codec hot, long-lived
│  │  or held by other processes → json/blueprint/codegen
│  └─ Otherwise (run-time labels, unions, recursion, a generator gap,
│     one-off) → json/blueprint/codec combinators
├─ Exact JSON numbers → number API
└─ Runtime schema within the supported profile → contract API
```

## Establish the API and wire contract

- Codecs write unions as `tag`, plus `value` for a payload variant, and enums as bare strings. Read legacy envelopes (`type`/`data`, `{"enum": …}`) from stored data or peers with an application reader, or migrate both before switching writers.
- Open a record with `use <- codec.record`, add `field` and `optional_field` with getters passed as `get:`, and end in `codec.build(fn(row) { User(name: name(row)) })`: a field binds a reader, never a decoded value. Check one field against another with `codec.verify`. Keep callbacks synchronous and pure.
- Wrap a type that contains itself in `codec.recursive`, given a named function. Its codec converts values and has no schema (`UnknownSchema`).
- `codec.try_map` runs its `decode` on writes too and refuses a value it would not read back; use `codec.custom` for a costly check the type already proves.
- Distinguish omission, null and a value: `optional_field` over `nullable` yields `None`, `Some(None)` and `Some(Some(value))`.
- A wrong definition panics where the codec is made. For labels or bounds loaded as data, call `codec.try_string_enum`, `codec.try_integer_between` or `codec.try_number_between` where they arrive. A record's block runs at first use, so call `codec.schema` on source-authored codecs in a test.
- Return only the tagged values a union's own variants make from its `match`; a value tagged by another union panics when encoded.

## Codecs and processes

The `gleam-otp` skill owns the general rule: a process copy loses sharing, so bound what crosses. For codecs:

- Each combinator holds its inputs once, so a codec copies at about its in-heap size. A child codec bound with `let` before a `use … <- codec.field` chain, or passed in as a parameter, is fine.
- Build a run-time enum or a `codec.formats` set once, before `use <- codec.record`; one built inside the record is rebuilt on every conversion.
- A value used in several places of your own terms is copied once per place. Bound the `erts_debug:flat_size/1` of codec-holding terms sent between processes in an Erlang test, as a ratio to their in-heap size.
- Generated codecs, module functions and literals, copy smaller and convert faster.
- The typed generator lacks `float`, exact `Number` and `number_between`, run-time enums, unions, shared or recursive definitions, aliases, `custom`, `value`, arbitrary `try_map` and `String`-valued enums (use a custom type with `imap`). Its object codecs cannot finish a record continuation.
- Generated modules import `gleam/json`, so declare `gleam_json` directly. Their `decode_<name>_json` uses the strict parser and its limits.

## Bounds, numbers, and schemas

- Parse untrusted text within `value.default_limits()`: 1 MiB and 128 nesting levels. Change one bound with `value.with_max_bytes` or `value.with_max_depth`; handle `DepthLimitExceeded`. The application owns count policy.
- `codec.decode_json` parses and decodes under those limits. `codec.decode` takes a `Value` already parsed; its producer owns duplicate keys, precision and limits.
- Use `number` for exact values; JavaScript `codec.int()` rejects unsafe integers.
- Treat `contract` as a finite Draft 2020-12 profile: annotation keywords load and are ignored; `$ref`, `$defs`, `format`, `pattern` and untagged unions are refused. Decode a validated value with `codec.decode` over `contract.value`.
- Read schemas with `codec.view`, handling `OtherSchema`.
- Run the generator from an explicit build task; regenerate, format and compile output on each target.

## Red flags

- Changing union envelopes while claiming wire compatibility.
- Effectful codec construction.
- Codecs kept across a hot code upgrade or stored with `term_to_binary`: rebuild them.
- Strict parsing without native parser hooks: JavaScript `JSON.parse` `context.source`, or Erlang's `json` module.

## Sources

[Codec practice guide](https://github.com/gleam-dream/json_blueprint/blob/main/docs/CODEC-PRACTICE.md) · [HexDocs](https://hexdocs.pm/json_blueprint/) · [Source](https://github.com/gleam-dream/json_blueprint), [wire-format migration](https://github.com/gleam-dream/json_blueprint/blob/main/docs/MIGRATION.md).
