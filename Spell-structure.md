Spell structure
===============
Spell effects:

    SPELL_EFFECT_NAME          | SPELL_EFFECT_ID | EFFECT_VALUE_1 | EFFECT_VALUE_2 | EFFECT_VALUE_3 | EFFECT_VALUE_4
    SPELL_EFFECT_DIRECT_DAMAGE | 0               | DAMAGE         | NOT_USED       | NOT_USED       | NOT_USED
    SPELL_EFFECT_APPLY_AURA    | 1               | AURA_EFFECT_ID | AURA_DURATION  | AURA_VALUE_1   | AURA_VALUE_2
    SPELL_EFFECT_HEAL          | 2               | HEAL           | NOT_USED       | NOT_USED       | NOT_USED

Spell attributes:


Spell targets:

    TARGET_NAME               | TARGET_ID
    TARGET_UNIT_TARGET_ENEMY  | 0
    TARGET_UNIT_TARGET_FRIEND | 1
    TARGET_UNIT_CLEAVE_ENEMY  | 2
    
Spell aura effects:

    SPELL_AURA_EFFECT_NAME        | AURA_EFFECT_ID | AURA_VALUE_1  | AURA_VALUE_2
    SPELL_AURA_EFFECT_DAMAGE      | 0              | TICK_INTERVAL | DAMAGE
    SPELL_AURA_EFFECT_MODIFY_STAT | 1              | CARD_STAT_ID  | VALUE
    SPELL_AURA_EFFECT_HEAL        | 2              | TICK_INTERVAL | HEAL

Card stats:

    CARD_STAT_NAME    | CARD_STAT_ID
    CARD_STAT_DEFENSE | 1
    CARD_STAT_DAMAGE  | 2
