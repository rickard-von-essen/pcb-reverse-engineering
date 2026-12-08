# Repository guidance

## Project organization

This repository reverse engineers commercially available PCB modules into
KiCad designs. Each top-level module directory is an independent hardware
project, with its own product description and reference material.

The root `README.md` identifies the modules. Each module's `README.md` records
the purchased product and an AliExpress `Source` URL; its `images/` directory
contains close-up board photographs and, where available, supplier diagrams.
Keep board-specific design files and analysis in the corresponding module
directory rather than mixing evidence from different modules.

## PCB evidence and conventions

- Read the module's README and inspect its photographs before reconstructing
  components, pin assignments, or connections. Treat supplier descriptions and
  diagrams as references, not proof of the photographed board's circuitry.
- Distinguish visible markings, measured connections, and inferred circuitry.
  Record uncertain component identities, values, and nets explicitly rather
  than presenting guesses as confirmed design information.
- Preserve the original reference images and product source URLs. Put derived
  annotations in separate files so the original evidence remains available.
- Image filenames include spaces and capture timestamps. Quote filesystem paths
  in commands and use valid relative links when referencing them in Markdown.
- Module directory names are descriptive, lowercase, and hyphen-separated;
  follow that pattern when adding another board.
