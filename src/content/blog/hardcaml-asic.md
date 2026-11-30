---
title: 'Application-Specific Integrated Camls'
description: 'An introduction to an OCaml-native toolkit for describing ASIC targets, preparing hardware for implementation, and managing the path from Hardcaml to silicon.'
pubDate: '2026-11-25'
---

<figure style="text-align: center; margin-inline: 0;">

![Chips](../../assets/chips.jpeg)

<figcaption>A bag of chips</figcaption>
</figure>

*This post was written entirely by my own hand.*
*All opinions are my own and do not represent any other entities mentioned here.*

In my [previous post](/blog/hardcaml/), I talked a bit about why I like Hardcaml, and why I find the idea of constructing hardware in a functional programming language so compelling.

Towards the end of that post I mentioned one of the less pleasant parts of working with Hardcaml: what happens *after* you've generated your Verilog?

Generating a glob of Verilog is one thing. Getting that glob onto a piece of silicon is what teams are meant to do. FPGAs are some code and a handful of **xdc** files; ASIC is an entire `nother camel.

I'd like to introduce a project I've been working on, **[hardcaml_asic](https://github.com/bopurtell/hardcaml_asic)**, an open-source OCaml library and command-line toolkit for taking Hardcaml designs into an ASIC implementation flow.

This has been my foray into the world of *[flow engineering](https://chipverify.com/verilog/asic-soc-chip-design-flow)*, where I've found a new rabbit hole to take my tooling
obsessions into. This is an independent project, and in no way affiliated with or sponsored by Jane Street.

<figure>

![ASIC design flow from requirements to production silicon](../../assets/asic-design-flow.svg)

<figcaption style="text-align: center;">ASIC design flow — source: <a href="https://chipverify.com/verilog/asic-soc-chip-design-flow">ChipVerify</a>.</figcaption>
</figure>

## I've got some Verilog; now what?

Suppose I've written a little circuit in Hardcaml, simulated it, and emitted its Verilog. At this point I have a description of digital hardware, but not yet a complete description of the chip I want to manufacture.

Not limited to the following I still need to specify:

- What fabrication technology I'm targeting - **process node**
- How my design connects to the outside world - **pinout**
- What clocks and timing constraints the implementation must satisfy - **timing**
- Which technology-specific hardware resources I intend to use - **macros**
- How I'm going to run the physical design tools, and keep track of their results - **flow**

An [ASIC](https://en.wikipedia.org/wiki/Application-specific_integrated_circuit) (*application-specific integrated circuit*) is different from an FPGA in that we aren't configuring an existing array of programmable logic. The implementation tools have to work out which cells to use, where to physically place them, and how to connect them on the chip.

None of that is a deficiency in Hardcaml. Describing a circuit and implementing it are different problems.

What I find interesting however, is that I've just spent all this time using OCaml to express my hardware, 
only to step out of that environment to describe much of the information necessary to implement it. 

*Can we camel-ize some of that information into the same program?*

## Timing
In FPGA land you might have an XDC file describing your clocks, pin assignments, and timing constraints. You might even have a handful of them.
Timing closure can still get quite involved, but you're working within the fixed physical architecture of an FPGA.

In ASICs, the design space *D* opens up considerably because you have more freedom over the physical implementation. You can change cell placement, cell sizing, floorplanning, and routing within the constraints of the process technology.
The flops are too far apart? Can we move them closer? In FPGA land you might try to coerce Vivado into placing the two cells closer on the chip, but in ASIC land you have much more control over where the hardware itself goes.

## A chip as an OCaml value

One of the joys of the OCaml language is the type system. The idea that I can represent some hardware as a `Circuit.t` is already quite amazing, but the idea I can have an `Asic.t` is even more interesting.

It's actually not called an `Asic.t`, but instead a **chip target**, which forms the central abstraction in `hardcaml_asic`.
Originally I had it named a "project", but the overlap with **[silver](https://github.com/bopurtell/silver)** caused a bit of clashing,
and the concept that you might have multiple chips in one place made "project" a bit vague.

A Hardcaml circuit `Circuit.t` describes how I want the hardware to behave. A `Chip_target.t` describes the circuit alongside the implementation intent needed to turn it into an ASIC. 

In particular, the library distinguishes three things:

- **Harness:** the interface and geometry within which my design must fit.
- **Technology:** the process technology, standard cells, and available hard macros.
- **Flow:** the collection of tools and associated methodology that will implement the design.

For the first release, these aren't arbitrary combinations. The supported stack is [Tiny Tapeout](https://tinytapeout.com/), the IHP SG13G2 CMOS5L technology variant, 
and [LibreLane](https://librelane.readthedocs.io/). The [Jane Street ASIC competition](https://blog.janestreet.com/protocol-emulator-asic-competition/) 
was what spurred this project on, and that competition is on the aforementioned node technology.

The anatomical overlaps are still important though. The meaning of a clock constraint, for example, doesn't belong exclusively to a particular physical design program.

## In Action;

Let's look at a deliberately uninteresting circuit: an eight-bit register that captures the Tiny Tapeout (**TT**) input bus. 
The standard TT interface has 24 general-purpose I/O pins composed of **8 input**, **8 output**, and **8 bidirectional** pins, alongside dedicated clock, reset, and enable signals.
When this particular design is enabled (via an enable line), we expose that registered value on the output bus.

Note that there's nothing particularly ASIC-specific about the register itself.

```ocaml
open! Core
open! Hardcaml
open! Hardcaml_asic

module Observable = struct
  (* Alias in the I/O shapes from the target tech*)
  module I = Tt_cmos5l.I
  module O = Tt_cmos5l.O

  let name = "tt_um_asic_observable"

  let create _ (i : _ I.t) =
    let spec = 
      Signal.Reg_spec.create 
        ~clock:i.clk
        ~clear:(Signal.(~:) i.rst_n) 
        (* on the spot negation of rst_n *)
    () in
    
    (* registered input pin values *)
    let observed =
      Signal.reg
        spec
        i.ui_in
    in
    
    (* joyous cramped record construction *)
    { O.uo_out = 
        Signal.mux2 
            (* enable? *)
            i.ena 
            (* then reg stored values *)
            observed 
            (* else zero *)
            (Signal.zero 8)
    ; uio_out = Signal.zero 8
    ; uio_oe  = Signal.zero 8
    }
  ;;
end
```

The library supplies the Tiny Tapeout input and output interfaces, but the logic inside `create` is still ordinary Hardcaml. 
I decide what my logic does, how the registers (in this case) behave, how they reset, and what the output enable means.

The more interesting part is the declaration surrounding it. Here is an excerpt from 
the [observable example](https://github.com/bopurtell/hardcaml_asic/blob/oxcaml/examples/tt_bundle_example.ml) shipped with the library:


```ocaml
let chip_target =
  Chip_target.create
    ~name:"asic_observable"
    ~metadata
    ~design:(module Observable)
    ~target:
      { harness     = Tiny_tapeout { tiles = T6x4 }
      ; technology  = Technology.ihp_sg13cmos5l
      }
    ~flow:(Flow.librelane
             ~overrides:(Tt_cmos5l.overrides ()) Hardening
          )
    ~clocks: (* for timing guts related things; *)
      [ { Clock.port  = "clk"
        ; period      = Time_float.Span.of_sec (1. /. 48e6)
        }
      ]
    ~timing
    ~pinout
    ~policy:(Resource_policy.create ~default:Flops []
             |> Or_error.ok_exn) (* Resource macros! *)
    ()
  |> Or_error.ok_exn
;;
```

I've left out the definitions of `metadata`, `timing`, and `pinout` for brevity. The complete example provides them.

What we've expressed here is a circuit targeting a 6-by-4 Tiny Tapeout tile allocation, a particular IHP technology, a LibreLane hardening flow, and a requested clock frequency of 48 MHz. 
In addition, we've declared how memory resources should be implemented, even though this particular circuit doesn't use any.

All of these are inputs to implementation. Declaring a 48 MHz clock does not, of course, mean my resulting design will actually meet timing at 48 MHz.

## Au sujet de la mémoire;

One part of the library I particularly designed to be interesting is the hardware resources. 
But what is a resource? 

Let's say I have some block of memory in my design. In software land I might say I have some array sitting somewhere I need to be able to write into.
There are several ways I might want to represent it:

- A behavioral model for simulation.
- An implementation constructed from flip-flops.
- A technology-specific SRAM macro.

An SRAM macro is a predesigned physical memory block. Unlike constructing a large array of registers from standard cells, 
using one means incorporating an already characterized piece of hardware into the design.
These are kind of like *libraries* in the hardware world, though *IP* is probably a better equivalent, with a macro being a particular class the library supplies.

I don't necessarily want to rewrite the rest of my circuit whenever I change how its memory is realized.

`hardcaml_asic` provides `Single_port_ram` as a common memory abstraction and a `Resource_policy` to specify how resources may be implemented.

For instance, these two policies express different physical intentions:

```ocaml
let flops =
  Resource_policy.create ~default:Flops []
  |> Or_error.ok_exn
;;

let exact =
  Resource_policy.create ~default:Exact []
  |> Or_error.ok_exn
;;
```

The former requests a flop implementation. The latter requires an exact supported macro match for requested resources, rather than silently falling back to flops.

The key distinction is that the memory's architectural behavior remains a contract. Changing its implementation is not permission to change its width, depth, or read latency to fit whatever happens to be available in the technology.

For this release, the supported physical SRAM macro is the stock IHP 256-by-16 single-port macro, under a restricted physical profile. This isn't a general-purpose memory compiler.

Brief demonstration of what the resource mapping might look like in **[silver](https://github.com/bopurtell/silver)**.
![Example hardware resource map in Silver](../../assets/example_resource_map.png)

## Where OCaml stops and the tools begin

An important design decision in `hardcaml_asic` is to separate the generation of implementation inputs from the execution of the implementation tools.

<p>
<strong>
Hardcaml circuit + chip target →<br />
<span style="display: inline-block; padding-left: 2em;">
elaboration and target resolution →<br />
immutable implementation bundle →<br />
synthesis and physical implementation →<br />
reports and retained results
</span>
</strong>
</p>

The **bundle** is the handoff between those two environments. It contains generated RTL, timing constraints (SDC), LibreLane configuration, 
Tiny Tapeout metadata, and the declared source inputs, together with a manifest identifying the build.

It took me a bit to understand the idea of a **bundle**, but drawing equivalencies with the world of [DevOps](https://en.wikipedia.org/wiki/DevOps)
(generally the build-tool team guys), one can understand a series of *artifacts*
being handed from one stage to the next.

You don't need a PDK (process design kit), Docker, or a running EDA tool to generate that bundle.

If you have the library's OCaml dependencies installed, the observable example can be run from the repository with:

```sh
DEMO=$(mktemp -d)
dune exec examples/tt_bundle_example.exe -- observable "$DEMO/bundle"
cat "$DEMO/bundle/manifest.json"
```

There is now a concrete set of implementation inputs that can be inspected before asking any physical design tool to do work.
You may notice that this is a bunch of json. I am generally not the biggest fan of JSON wherever it lies, and that is one of the main things that 
**[silver](https://github.com/bopurtell/silver)** is built to solve. More on that later.

<!-- TODO: Insert a screenshot of the bundle elaboration artifacts in Silver once the artifact rendering changes are ready. -->

The bundle has an identity derived from its **contents** and **recorded inputs**. If I change my design or its declared configuration, 
I should generate another bundle rather than edit the old one. There are some fun caching things you can do here, but that's another story.

This also separates a *build* from a *run*. I can execute the same set of implementation inputs more than once and retain the results of 
each attempt independently. That distinction becomes quite useful when investigating timing failures or comparing implementation choices.

The other half of the project is the installed command-line tooling. It **manages the external flow, exposes physical stage boundaries and 
supported checkpoints, and provides reports from retained results**.

It doesn't replace Yosys, OpenROAD, or LibreLane. Those tools are still responsible for doing the actual implementation work.
It would be cool if we could have some of those re-written in OCaml, but that in itself is a thesis project perhaps. *"How can algebraic type systems
be leveraged for EDA tooling"* or something. 

I'm sure Ron Minsky would get a kick out of that.

## What can I actually do with it?

As of the first release, the supported scope is intentionally narrow:

| | Support |
| --- | --- |
| Harness | Tiny Tapeout 6×4 |
| Technology | IHP `ihp-sg13cmos5l` |
| Physical flow | LibreLane Classic |
| Memory | Behavioral, explicit flops, exact stock 256×16 SRAM |
| Workflow | Bundle generation, implementation, supported checkpoints, reporting |

The hardware library and command-line toolkit can be used independently of any hardware workbench. The tested OCaml environment uses 
[OxCaml](https://oxcaml.org/), and actual physical execution requires additional tools and technology collateral.

There are limitations, particularly around macro implementation profiles and restarting physical stages. Other process technologies and commercial flow adapters aren't supported in this release.

And perhaps most importantly: a completed implementation is not, by itself, a signoff verdict. There is still quite a bit of electrical and 
functional verification to do before one ought to manufacture a chip. There's a reason that FPGA projects are scoped the way they are and why ASICs require 
teams of engineers on them - even in the age of AI.

## Proxime

This post has been about expressing the intent of an ASIC project and where that fits into the Hardcaml ecosystem.

The next thing I want to explore is the hardware itself. In a separate **Hardcaml to Silicon** series, 
I'd like to walk through the process of writing and simulating a circuit, implementing it with open-source tools, 
looking at the resulting layout, and working through some of the architectural decisions that actually affect silicon area and timing.

For those interested in trying the library in the meantime:

- [hardcaml_asic source and quick start](https://github.com/bopurtell/hardcaml_asic)
- [Documentation](https://github.com/bopurtell/hardcaml_asic/tree/oxcaml/docs)
- [Standalone FIFO and SRAM examples](https://github.com/bopurtell/hardcaml_asic_example/tree/oxcaml)

Feel free to reach out to me at [bohdanpurtell@gmail.com](mailto:bohdanpurtell@gmail.com) if you have any questions, or on my [LinkedIn](https://www.linkedin.com/in/bohdan-purtell/)!
I love arguing against Haskell devs.

**Release:** [hardcaml_asic v0.1.0](https://github.com/bopurtell/hardcaml_asic/releases/tag/v0.1.0)
