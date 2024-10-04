Decomp Glossary WIP list:

(section for explaining common things you'll see decompiling a Melee object file)

- Compiler behavior
    - int/float conversions
    - in general on GPRs: how to know when something is a pointer, checking whether function arguments are correct
    - how to read sdata offsets, array accesses
    - struct copies, why Vec3 is sometimes in GPRs
    - etc.
- Melee-specific behavior (some/all of this may also link to/be a part of the modding doxygen)
    - section on GObjs and the GET_ inlines
    - section on JObjs and the JObj inlines
    - how to set up state tables for i.e. items and stages
    - etc.
- ANSI C behavior
    - declaration before initialization rule
    - assumed int return on undeclared functions
