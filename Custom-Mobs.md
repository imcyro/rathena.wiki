Intro
=====

You can have up to 10,000 mob IDs. This guide was written without
testing on Git; use at your own discretion. Well, its pretty easy if you
do it correctly and go step by step without rushing.

Gettings Started
================

Database Structure
------------------

Let's take a look at the structure of the entries in mob\_db.conf:

Note: If you're adding custom mobs, it's better to add them to
mob\_db2.conf

    {
        // =================== Mandatory fields ===============================
        Id: ID                                (int)
        SpriteName: "SPRITE_NAME"             (string)
        Name: "Mob name"                      (string)
        // =================== Optional fields ================================
        Lv: level                             (int, defaults to 1)
        Hp: health                            (int, defaults to 1)
        Sp: mana                              (int, defaults to 0)
        Exp: basic experience                 (int, defaults to 0)
        JExp: job experience                  (int, defaults to 0)
        AttackRange: attack range             (int, defaults to 1)
        Attack: [attack1, attack2]            (int, defaults to 0)
        Def: defence                          (int, defaults to 0)
        Mdef: magic defence                   (int, defaults to 0)
        Stats: {
            Str: strength                 (int, defaults to 0)
            Agi: agility                  (int, defaults to 0)
            Vit: vitality                 (int, defaults to 0)
            Int: intelligence             (int, defaults to 0)
            Dex: dexterity                (int, defaults to 0)
            Luk: luck                     (int, defaults to 0)
        }
        ViewRange: view range                 (int, defaults to 1)
        ChaseRange: chase range               (int, defaults to 1)
        Size: size                            (int, defaults to 1)
        Race: race                            (int, defaults to 0)
        Element: (type, level)
        Mode: {
            CanMove: true/false           (bool)
            Looter: true/false            (bool)
            Aggressive: true/false        (bool)
            Assist: true/false            (bool)
            CastSensorIdle:true/false     (bool)
            Boss: true/false              (bool)
            Plant: true/false             (bool)
            CanAttack: true/false         (bool)
            Detector: true/false          (bool)
            CastSensorChase: true/false   (bool)
            ChangeChase: true/false       (bool)
            Angry: true/false             (bool)
            ChangeTargetMelee: true/false (bool)
            ChangeTargetChase: true/false (bool)
            TargetWeak: true/false        (bool)
        }
        MoveSpeed: move speed                 (int, defaults to 0)
        AttackDelay: attack delay             (int, defaults to 4000)
        AttackMotion: attack motion           (int, defaults to 2000)
        DamageMotion: damage motion           (int, defaults to 0)
        MvpExp: mvp experience                (int, defaults to 0)
        MvpDrops: {
            AegisName: chance             (string: int)
            ...
        }
        Drops: {
            AegisName: chance         (string: int)
            ...
        }

    },
{| class="wikitable"
|-
! Fields !! Description
|-
| '''<u>Id</u>''' || ID of the mob
|-
| '''<u>SpriteName</u>''' || This first name is the DB name. When you use @spawn/@summon and you know the name of the mob, but not the ID, type this name instead. Try making the normal name the same as this so you wont get confused.
|-
| '''<u>Name</u>''' || This is the name the server shows.
|-
| '''<u>Lv</u>''' || Level of the mob
|-
| '''<u>Hp</u>''' || HP of the mob
|-
| '''<u>Sp</u>''' || SP of the mob
|-
| '''<u>Exp</u>''' || Exp granted by the mob
|-
| '''<u>JExp</u>''' || Job exp granted by the mob
|-
| '''<u>AttackRange</u>''' || Range of the mob attack. If set to 1 or 2, it will melee. 3 or more than 3 will set it to ranged
|-
| '''<u>Attack1</u>''' ||  Affects ATK of the mob
|-
| '''<u>Attack2</u>''' || Affects MATK of the mob
|-
| '''<u>Def</u>''' || Defense of the mob (Tip: 100 def = Invulnerability below 8K attack. Watch out, only melee/ranged attacks, but generally direct hits attacks are drastically reduced. Setting this high enough may make monks pretty cheap to level because of of Psychic Wave/Occult Impact/Investigate.)
|-
| '''<u>MDef</u>''' || Magic Defense of the mob (Hint: 100 mdef = golden thief bug effect below 9K magic attack. It's for all magic-using skills.)
|-
| '''<u>Stats</u>''' || All Stats of mobs belongs to this block.
{| class="wikitable"
|-
! Stats !! Description
|-
| '''<u>Str</u>''' || Strength of the mob. This also affects its ATK.
|-
| '''<u>Agi</u>''' || Agility of the mob. This also affects the mob flee rate.
|-
| '''<u>Vit</u>''' || Vitality of the mob. This affects the duration of stun status.
|-
| '''<u>Int</u>''' || Intelligence of the mob. This also affects its MATK.
|-
| '''<u>Dex</u>''' || Dexterity of the mob. This also affects the mob hit rate.
|-
| '''<u>Luk</u>''' || Luck of the mob. This also defines the mob perfect dodge/lucky flee/perfect flee/lucky dodge rate.
|}
|-
| '''<u>ViewRange</u>''' || Maximum Skill Range
|-
| '''<u>ChaseRange</u>''' || Sight limit for mobs. If set to 1000 or beyond, mobs will follow you all over the map.
|-
| '''<u>Size</u>''' ||
{| class="wikitable"
|-
| 0 || Small || Size_Small
|-
| 1 || Medium || Size_Medium
|-
| 2 || Large || Size_Large
|}
|-
| '''<u>Race</u>''' ||
{| class="wikitable"
|-
| 0 || formless || RC_Formless
|-
| 1 || undead || RC_Undead
|-
| 2 || animal || RC_Brute
|-
| 3 || plant || RC_Plant
|-
| 4 || insect || RC_Insect
|-
| 5 || fish || RC_Fish
|-
| 6 || demon || RC_Demon
|-
| 7 || demihuman || RC_DemiHuman
|-
| 8 || angel || RC_Angel
|-
| 9 || dragon || RC_Dragon
|}
