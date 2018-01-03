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
# Making it visible 
## Server Side 
If you've got a sprite and you're happy with it, then you can skip this part. If you would like to make your mob look like another mob, or even a player, then you need to take a look at {{git|db/mob_avail.txt|full}}

For normal mobs, you can use the data that's already in the file as an example to work on:
 // mob_id,sprite_id,equip #
 // iRO Halloween Event 2008
 //3000,1015,0
 //3001,1036,0
 //3002,1298,0
 
 // iRO Halloween Event 2009
 //3014,1179,0
 //3015,1272,0


However, if you would like to make your mob look like a character, you need to add more options:<br />
// Valaris
{| class="wikitable"
|-
| MobID || SpriteID || Sex || Hair || Hair_Color || Weapon || Shield || Head_Top || Head_Middle || Head_Bottom || Option || Dye_Color
|-
| 1900, || 4013, || 1, || 1, || 1, || 1254, || 0, || 67, || 12, || 54, || 16, || 1
|}
You will need to use the Item ID for your mob's weapon and shield instead of the View ID of the item. Doing so may have undesirable effects.

A more in-depth look at each value:<br />
<br>'''<u>MobID</u>''': This is your mob ID.
<br>'''<u>SpriteID</u>''': The Job number you want it to look like. They are:
<pre>Job_Novice 0
Job_Swordman 1
Job_Mage 2
Job_Archer 3
Job_Acolyte 4
Job_Merchant 5
Job_Thief 6
Job_Knight 7
Job_Priest 8
Job_Wizard 9
Job_Blacksmith 10
etc</pre>
They can also be found on {{git|db/const.txt}} file.

<br>'''<u>Sex</u>''': 0 for female, 1 for male
<br>'''<u>Hair</u>''': The mob hair style, goes from 1 to 23
<br>'''<u>Hair_Color</u>''': The mob hair color. Goes from 0 to 8 or 10, but it depends on the server's palette files.
<br>'''<u>Weapon</u>''':The ID of the Weapon you want. See [Weapons]([Custom_weapons|Custom)] for it. Also read at the end of the pre if you cant find the headgear you want. 
<br>'''<u>Shield</u>''': Same as above
<br>'''<u>Head_Top</u>''': Same as above
<br>'''<u>Head_Middle</u>''': Same as above
<br>'''<u>Head_Bottom</u>''': Same as above
<br>'''<u>Option</u>''': this option parameter will make the mob change its status, as well as give them carts, pecopecos, and falcons. In other words, this will change the visual effects of your mobs. The options are these*:
<pre>
 1 Sight             32 Peco Peco riding   2048 Orc Head
 2 Hide              64 GM Perfect Hide    4096 Wedding Sprites
 4 Cloak            128 Level 2 Cart       8192 Ruwach
 8 Level 1 Cart     256 Level 3 Cart
16 Falcon           512 Level 4 Cart
                   1024 Level 5 Cart
</pre>

<br>'''<u>Dye_Color</u>''': Same as hair color. It goes from 0 to 77

