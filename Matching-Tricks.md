General matching tips that are broadly applicable:

## Repeated code is usually a for loop
e.g.
```c
do_stuff(arg)
if(bla){
    do_thing2[i]
}
i++
do_stuff(arg)
if(bla){
    do_thing2[i]
}
i++
do_stuff(arg)
if(bla){
    do_thing2[i]
}
```
is probably
```c
for(i=0;i<3;i++){
    do_stuff(arg)
    if(bla){
        do_thing2[i]
    }
}
```

## Avoid pointer math
Even if it matches, stuff like
`((u8*) obj) + offset` should likely be rewritten into `obj->xOffset` where xOffset is a struct member at offset and
`((u8*) obj) + offset + offset2 * index` should likely be rewritten into `obj->xOffset[index]` where xOffset is a struct member and an array of elements of size offset2

## Jobj.h
anytime you see "jobj.h" it's an inline from jobj.h
e.g. instead of 
```c
            digit_jobj = state->jobjs[i];
            if (digit_jobj == NULL) {
                __assert("jobj.h", 993, "jobj");
            }
            state->translation_x[i] = digit_jobj->translate.x;
```
you should look for the value of 993 in the jobj.h file, find that that corresponds to 
```c
static inline f32 HSD_JObjGetTranslationX(HSD_JObj* jobj)
{
    HSD_ASSERT(993, jobj);
    return jobj->translate.x;
}
```
and change your code to
```c
          state->translation_x[i] = HSD_JobjGetTranslationX(digit_jobj)
```


## __assert vs HSD_ASSERT
Anytime you see __assert, it should be one ofthese macros:
```c
#define HSD_ASSERT(line, cond)                                                \
    ((cond) ? ((void) 0) : __assert(__FILE__, line, #cond))
#define HSD_ASSERTMSG(line, cond, msg)                                        \
    ((cond) ? ((void) 0) : __assert(__FILE__, line, msg))
#define HSD_ASSERTREPORT(line, cond, ...)                                     \
    ((cond) ? (void) 0                                                        \
            : (OSReport(__VA_ARGS__), __assert(__FILE__, line, #cond)))
```
e.g. instead of 
```c
if(!new){
    __assert("aobj.c", 489, "new");
}
```
it should be
```c
HSD_ASSERT(489, new);
```

Same goes with HSD_ASSERTMSG and HSD_ASSERTREPORT


# Matching Tricks
In this section I invite anyone to put tricks they have found work during getting the last few % of a function.

## Stack padding with an inline
If you need 8 fewer bytes in your stack size and your function contains an inline such as `GET_JOBJ`, you can get those 8 bytes by manually inlining

Example:

`gobj->hsd_obj` instead of `GET_JOBJ`

<br>
<br>

## Switching the register order of arithmetic operations
If you have an arithmetic operation such as `a * (b - c)`, and you want to swap the register order of the *, you will have to store `b - c` in a variable. This will take up stack space, but is required to swap the register order.

Example:

```c
tmp = b - c
result = tmp * a
```

<br>
<br>

##  Two branches in a row
This can be two things:
- If it is after a comparison with a number, it is likely a switch statement
- If it is after a comparison with another variable (and is of the format bgt b or something like that), it is likely a ternary. Try using the MIN, MAX or CLAMP defines, but if these don't work, create your own ternary

Examples:

### Switch Statement:
Instead of:
```c
if (lbl_80479A98.x4 < 3) {
    if (lbl_80479A98.x4 < 0) {
    } else {
        lbl_80479A98.x18 = 1;
    }
}
```

It is
```c
switch (lbl_80479A98.x4) {
    case 0:
    case 1:
    case 2:
        lbl_80479A98.x18 = 1;
}
```

### Ternary:
Instead of:
```c
var_r4 = lbl_80479A98.xC;
temp_r0 = lbl_80479A98.x8 - lbl_80479A98.x10;
if (temp_r0 < var_r4) {
} else {
var_r4 = temp_r0;
}
lbl_80479A98.x8 = var_r4;
```

It is 
```c
lbl_80479A98.x8 =
    ((lbl_80479A98.x8 - lbl_80479A98.x10) < (lbl_80479A98.xC))
       ? (lbl_80479A98.xC)
       : (lbl_80479A98.x8 - lbl_80479A98.x10);
```

## Struct assignment

When copying multiple contiguous fields, MWCC uses int stores/loads, regardless of the types of the fields being copied. So these expressions produce different assembly:

```c
// uses stw/lwz
Vec3 v = foo;

// uses stfs/lfs
Vec3 v;
v.x = foo.x;
v.y = foo.y;
v.z = foo.z;
```

## Loop unrolling

MWCC only unrolls loops if the counter is exactly type `int` -- it will *not* work for `s32`, even though these should be equivalent.

## matching swapped fcmpu 0.0f
`if(v != 0.0f)`
```asm
 1bb8:    lfs     f1,grI1_804DB5C8@sda21(0) // 0.0f
 1bbc:    lfs     f2,0xf0(r31) // variable, v
 1bc0:    fcmpu   cr0,f2,f1 // cmp both
```

`if(v)`
```asm
 1bb8:    lfs     f1,grI1_804DB5C8@sda21(0) // 0.0f
 1bbc:    lfs     f2,0xf0(r31) // variable, v
 1bc0:    fcmpu   cr0,f1,f2 // cmp both
```


## Pooling statics / globals

When looking at code it can be hard to determine if a reference is part of a larger struct or an independent object. After 3 or more references to globals/statics within a specific section (i.e. .data or .bss) MWCC will pool it and references will be an offset of that even though the original code used distinct variables. Note that this threshold/count is _per function_.

Given some code like:
```c
typedef struct Foo {
    int a;
    int b;
    int c;
    int d;
} Foo;                /* 0x10 */

static Foo first[4];  /* .bss + 0x00 */
static Foo second[4]; /* .bss + 0x40 */
static Foo third[4];  /* .bss + 0x80 */

void two_uses(int i, int v)
{
    second[i].a = v;
    second[i].b = v;
}

void three_uses(int i, int v)
{
    second[i].a = v;
    second[i].b = v;
    second[i].c = v;
}
```

It produces the following code:

```asm
two_uses:
    lis  r5, second@ha // direct reference
    slwi r3, r3, 4
    addi r0, r5, second@l
    add  r3, r0, r3
    stw  r4, 0x0(r3) // usage with no offset
    stw  r4, 0x4(r3)
    blr

three_uses:
    lis  r5, ...bss.0@ha // pooled reference
    addi r0, r5, ...bss.0@l
    slwi r3, r3, 4
    add  r3, r0, r3
    stw  r4, 0x40(r3) // usage with an offset
    stw  r4, 0x44(r3)
    stw  r4, 0x48(r3)
    blr


```

Notice how when there are only 2 uses the reference to the data is direct (`lis  r5, second@ha` and `stw  r4, 0x0(r3)`) however when there are 3 or more references, it pools into the section base and all references to the data are computed as offsets from that base. This can appear like these globals are in a struct but this is entirely invented by MWCC.

This threshold of 3 references applies even in mutually exclusive branches and to multiple different objects:

```c
void one_each(int i, int v)
{
    first[i].a = v;
    second[i].a = v;
    third[i].a = v;
}
```

```asm
one_each:
    lis  r5, ...bss.0@ha
    addi r5, r5, ...bss.0@l
    slwi r0, r3, 4
    stwx r4, r5, r0
    add  r3, r5, r0
    stw  r4, 0x40(r3)
    stw  r4, 0x80(r3)
    blr
```

If you ever see a reference to an object directly, even if inconsistently, that means that that object must have existed in retail. Given this pooling behavior it's not uncommon to see both direct and indirect accesses to the same data in different functions.

Referencing the global in a variable with a runtime pointer offset will prevent it from counting on each use. i.e. `Foo* f = &second[i];` and later `f->c` counts as 1 regardless of how many times `f->` is used but `Foo* f = &second[i + 1];` used later in the same function _does_ add an additional count. Said plainly, duplicate object + address expressions do not add additional counts but new address expressions or references to new objects do. Note that `Foo* f = second;` with accesses like `f[i].c` also still counts per use.

Uses inside of inlined functions also count for the base function being compiled.

Once the base has been pooled even code that would otherwise be a direct reference will be computed from the offset and this can change codegen.

References to `.sbss` will never pool; this does not affect small data.