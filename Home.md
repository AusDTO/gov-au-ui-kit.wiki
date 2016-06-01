# Wiki usage

The wiki is currently going to be used to document some early development discussions.

# Development

## Item naming

Goals:

 - consistency
 - semantic
 - human-friendly

This applies in particular to classes.

## Structure

The structure is related to both *item naming* and the information architecture of the forthcoming Design Guide (which documents this `ui-core`).

Pascal proposes:

1. `/html`: everything defined by HTML itself
2. `/components`: single, modular items that can have states (e.g. `.button` and `.button--disabled`, or `&:hover`) but have no parent–child relationships (they are independent)
3. `/patterns`: objects that have multiple items (e.g. children they affect) and can contain and extend `components`, as well as modifier states
4. `/example-layouts`: pre-made generic templates, and should not include anything else (can extend patterns that are template-specific, e.g. `$pattern--homepage`).

## Documenting the UI framework

The *Design Guide* will document this framework. Currently proposes breakdown of the core things to be documented:

1. Foundations
2. Components
3. Patterns
4. Templates

***

Pascal suggests we try keep the naming here aligned as best as possible, and would like to see a discussion around this topic ASAP.