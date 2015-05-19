Spells creation
===============
Spell effects:

    <b>SPELL_EFFECT_NAME          | SPELL_EFFEC_ID | EFFECT_VALUE_1 | EFFECT_VALUE_2 | EFFECT_VALUE_3 | EFFECT_VALUE_4</b>
    SPELL_EFFECT_DIRECT_DAMAGE = 1
    SPELL_EFFECT_APPLY_AURA    = 2

Contains:

    Opcode (hex : 4)
    Opcode (dec)
    Ctor or Packet reader / writer
    CallHandler for Jams, Vtable offset for CMSG, empty for legacy
    Offset for Jam calculations
    Type

* 0x0002  2  006BE279  006E2749  0  SMSG
* 0x0003  3  006CDAA1  006F8150  1  SMSG
* 0x0006  6  006ED641  006D7866  2  SMSG