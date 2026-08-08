# `<board>` accepts documented per-side finish and assembly props but discards them

## Reproduce

```sh
bun install
bun run build
cat dist/index/circuit.json
```

## Expected

The documented `topSolderMaskColor`, `bottomSolderMaskColor`,
`topSilkscreenColor`, `bottomSilkscreenColor`, and `doubleSidedAssembly` props
should be retained in the compiled output so downstream PCB/manufacturing tools
can distinguish the requested finishes and assembly mode.

## Actual

The `pcb_board` in `dist/index/circuit.json` contains none of those requested
values. Core only maps the separate uniform `solderMaskColor` and
`silkscreenColor` props; it has no mapping for the four per-side props or
`doubleSidedAssembly`.
