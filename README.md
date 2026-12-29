# RelWire: one program plays every side of a protocol

RelWire is a protocol-emulator chip for Tiny Tapeout (IHP CMOS5L, 8x4 tiles),
entered in the Jane Street protocol-emulator ASIC competition. You describe a
protocol once and say who owns each bit and clock edge. The same program then
runs as the controller, the target or a passive sniffer. A 4-bit register per
core picks which.

| read | |
|---|---|
| [How it works and how it was checked](relwire/docs/design.md) | architecture, instruction set, verification, limits, use of AI |
| [Put a new protocol on the chip](relwire/docs/new-protocol.md) | edit, build and load, with no RTL change |
| [Datasheet](docs/info.md) | pins, loader commands, first test on a board |
| [Rerun the tests](relwire/verification/REPRODUCE.md) | every suite, proof and netlist check |

## Try it without a board

Needs OCaml, dune, Icarus Verilog and Python 3
(`apt install ocaml ocaml-dune iverilog python3`).

```
cd relwire
python3 host/try.py examples/tutorial.rw \
  --core controller ask=1010 --core device answer=0110 --core none
```

This compiles a protocol, loads it into the chip's RTL through the pins, and
prints the bus and what each core saw.

## Where things are

| path | |
|---|---|
| `src/` | the chip: `tt_um_relwire.v` (top, loader, memory) and `rpm_core.v` (one core) |
| `test/` | cocotb tests, and `gl_pins/`, the netlist-against-RTL comparison |
| `relwire/` | compiler, reference model, example protocols, host library, proofs, all tests |

`relwire/` is a copy of [lblommesteyn/relwire](https://github.com/lblommesteyn/relwire)
at `c860c21fec1f` (`SOURCE_REV`), and `src/` is generated from it. CI checks that
the two match. Licensed under [Apache 2.0](LICENSE), documentation included.
