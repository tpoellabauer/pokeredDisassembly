# Modding this disassembly

This is a fork of [pret/pokered](https://github.com/pret/pokered), the disassembly
of Pokémon Red and Blue. It is consumed as a **git submodule** by the meta-repository
[`tpoellabauer/pokered`](https://github.com/tpoellabauer/pokered), which holds the
modding plan, tooling, and workflow.

- **Full modding plan & effort estimates:** see `MODDING_PLAN.md` in the parent
  meta-repository.
- **Scaffolding / tooling:** see `tools/` in the parent meta-repository
  (e.g. `tools/new_map.py`, `tools/setup.sh`).
- **Upstream build instructions:** see [`INSTALL.md`](INSTALL.md).

Keep edits that are specific to *this* ROM (maps, scripts, text, Pokémon data, etc.)
inside this repository, and keep generic tooling / documentation in the parent repo.
That separation keeps it cheap to pull in upstream `pret/pokered` improvements.
