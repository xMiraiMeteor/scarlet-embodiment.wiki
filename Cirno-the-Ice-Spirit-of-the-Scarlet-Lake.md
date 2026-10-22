## General Information
### Card details
<p align="center"><b><u>Cirno the Ice Spirit of the Scarlet Lake</u></b><br/>
<b>Japanese:</b> スカーレットの<ruby>湖<rt>みずうみく</rt></ruby>の<ruby>氷<rt>こおり</rt></ruby><ruby>精<rt>せい</rt></ruby> チルノ &middot; <b>Base:</b> スカーレットの湖の氷精 チルノ &middot; <b>Kana:</b> スカーレットのみずうみのこおりせい チルノ &middot; <b>Rōmaji:</b> Sukāretto no Mizu Umi no Kōrisei Chiruno &middot; <b>Translated:</b> Scarlet Lake Ice Fairy Cirno</p>
<p align="center"><img width="300" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/19099299.png">
<img width="300" src="https://i.imgur.com/r18NN8w.png"></p>
<table align="center">
<tbody>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Card_type">Card type</a></th><td><a href="https://yugipedia.com/wiki/Monster_Card">Monster</a></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Attribute">Attribute</a></th><td><a href="https://yugipedia.com/wiki/WATER">WATER</a> <img src="https://ms.yugipedia.com//4/40/WATER.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Type">Types</a</th><td><a href="https://yugipedia.com/wiki/Fairy">Fairy</a> / <a href="https://yugipedia.com/wiki/Link_Monster">Link</a> / <a href="https://yugipedia.com/wiki/Effect_Monster">Effect</a></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Link_Arrow">Link Arrows</a></th><td><img src="https://ms.yugipedia.com/5/5e/LM-TopLeft.png" width="18"><img src="https://ms.yugipedia.com//f/f0/LM-TopRight.png" width="18"> Top-Left, Top-Right</td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/ATK">ATK</a> / <a href="https://yugipedia.com/wiki/Link_Rating">LINK</a></th><td>900 / 2</td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Password">Password</a></th><td>19099299</td></tr>
<tr><th align="left">Effect types</th><td><a href="https://yugipedia.com/wiki/Condition">Condition</a>, <a href="https://yugipedia.com/wiki/Continuous_Effect">Continuous</a>, <a href="https://yugipedia.com/wiki/Ignition_Effect">Ignition</a>, <a href="https://yugipedia.com/wiki/Condition">Condition</a></td></tr>
</tbody>
</table>

### Card effect
<details open>
<summary>English</summary>

> 2 Level 9 or lower monsters<br>
You cannot Summon/Set monsters to a zone(s) this card points to. Monsters this card points to cannot attack. If this card is Link Summoned: You can target 1 face-up monster on the field; it loses ATK equal to its Level x 900, until the end of this turn. You can only use this effect of "Cirno the Ice Spirit of the Scarlet Lake" once per turn.

</details>
<details>
<summary>Japanese</summary>

> レベル９以下のモンスター２体<br>
自分はこのカードのリンク先にモンスターを出せない。このカード名の②の効果は１ターンに１度しか使用できない。①：このカードのリンク先のモンスターは攻撃できない。②：このカードがＬ召喚した場合、フィールドの表側表示モンスター１体を対象として発動できる。そのモンスターの攻撃力はターン終了時までそのレベル×９００ダウンし。

</details>

### Gallery
<details>
<summary>English</summary>
<br/>
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/19099299.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/19099300.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/19099301.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/19099302.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/19099303.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/19099304.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/19099305.png">
</details>

<details>
<summary>Japanese</summary>
<br/>
<img width="150" src="https://i.imgur.com/r18NN8w.png">
<img width="150" src="https://i.imgur.com/ip5XBPT.png">
<img width="150" src="https://i.imgur.com/f9kk4gL.png">
<img width="150" src="https://i.imgur.com/5iMAtZJ.png">
<img width="150" src="https://i.imgur.com/FzKNn5r.png">
<img width="150" src="https://i.imgur.com/lYAQUVL.png">
<img width="150" src="https://i.imgur.com/nGZ2L3d.png">
</details>

### Effect search categories
- Change ATK/DEF

## Card script
<details>
<summary>EDOPro</summary>

```lua
--Cirno the Ice Spirit of the Scarlet Lake
--スカーレットの湖の氷精 チルノ
local s,id=GetID()
function s.initial_effect(c)
	c:EnableReviveLimit()
    --Link Material: 2 Level 9 or lower monsters
	Link.AddProcedure(c,aux.FilterBoolFunctionEx(Card.IsLevelBelow,9),2,2)
	--You cannot Summon/Set monsters to a zone(s) this card points to
	local e1=Effect.CreateEffect(c)
	e1:SetType(EFFECT_TYPE_FIELD)
	e1:SetProperty(EFFECT_FLAG_PLAYER_TARGET+EFFECT_FLAG_CANNOT_DISABLE+EFFECT_FLAG_UNCOPYABLE)
	e1:SetCode(EFFECT_FORCE_MZONE)
	e1:SetRange(LOCATION_MZONE)
	e1:SetTargetRange(1,0)
	e1:SetValue(function(e,fp,rp,r) return r==LOCATION_REASON_CONTROL and (ZONES_MMZ|ZONES_EMZ)|~(ZONES_MMZ|ZONES_EMZ) or ~e:GetHandler():GetLinkedZone() end)
	c:RegisterEffect(e1)
    --Cannot attack
    local e2=Effect.CreateEffect(c)
    e2:SetType(EFFECT_TYPE_FIELD)
    e2:SetCode(EFFECT_CANNOT_ATTACK)
    e2:SetRange(LOCATION_MZONE)
    e2:SetTargetRange(LOCATION_MZONE,LOCATION_MZONE)
    e2:SetTarget(s.antg)
    c:RegisterEffect(e2)
    --ATK down
    local e3=Effect.CreateEffect(c)
    e3:SetDescription(aux.Stringid(id,0))
    e3:SetCategory(CATEGORY_ATKCHANGE)
    e3:SetType(EFFECT_TYPE_SINGLE+EFFECT_TYPE_TRIGGER_O)
    e3:SetProperty(EFFECT_FLAG_CARD_TARGET+EFFECT_FLAG_DELAY)
    e3:SetCode(EVENT_SPSUMMON_SUCCESS)
    e3:SetCountLimit(1,id)
    e3:SetCondition(s.atkcon)
    e3:SetTarget(s.atktg)
    e3:SetOperation(s.atkop)
    c:RegisterEffect(e3)
end
--e2 effect code
function s.antg(e,c)
    return e:GetHandler():GetLinkedGroup():IsContains(c)
end
--e3 effect code
function s.atkcon(e,tp,eg,ep,ev,re,r,rp)
	return e:GetHandler():IsLinkSummoned()
end
function s.atkfilter(c)
	return c:IsFaceup() and c:HasLevel() and c:GetAttack()>0
end
function s.atktg(e,tp,eg,ep,ev,re,r,rp,chk,chkc)
    if chkc then return chkc:IsLocation(LOCATION_MZONE) and chkc:IsFaceup() end
    if chk==0 then return Duel.IsExistingTarget(s.atkfilter,tp,LOCATION_MZONE,LOCATION_MZONE,1,nil) end
    Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_FACEUP)
    Duel.SelectTarget(tp,s.atkfilter,tp,LOCATION_MZONE,LOCATION_MZONE,1,1,nil)
end
function s.atkop(e,tp,eg,ep,ev,re,r,rp)
    local c=e:GetHandler()
    local tc=Duel.GetFirstTarget()
    if tc:IsFaceup() and tc:IsRelateToEffect(e) then
        local e1=Effect.CreateEffect(c)
        e1:SetType(EFFECT_TYPE_SINGLE)
        e1:SetProperty(EFFECT_FLAG_CANNOT_DISABLE)
        e1:SetCode(EFFECT_UPDATE_ATTACK)
        e1:SetValue(-tc:GetLevel()*900)
        e1:SetReset(RESETS_STANDARD_PHASE_END)
        tc:RegisterEffect(e1)
    end
end
```

</details>
<details>
<summary>YGOPro/MDPro4</summary>

```lua
--Cirno the Ice Spirit of the Scarlet Lake
--スカーレットの湖の氷精 チルノ
local s,id,o=GetID()
function s.initial_effect(c)
    c:EnableReviveLimit()
    --2 Level 9 or lower Effect Monsters
    aux.AddLinkProcedure(c,s.matfilter,2)
    --Zone limit
    local e1=Effect.CreateEffect(c)
    e1:SetType(EFFECT_TYPE_FIELD)
    e1:SetCode(EFFECT_MUST_USE_MZONE)
    e1:SetRange(LOCATION_MZONE)
    e1:SetProperty(EFFECT_FLAG_PLAYER_TARGET+EFFECT_FLAG_CANNOT_DISABLE+EFFECT_FLAG_UNCOPYABLE)
    e1:SetTargetRange(1,0)
    e1:SetValue(s.zonelimit)
    c:RegisterEffect(e1)
    --Cannot attack
    local e2=Effect.CreateEffect(c)
    e2:SetType(EFFECT_TYPE_FIELD)
    e2:SetCode(EFFECT_CANNOT_ATTACK)
    e2:SetRange(LOCATION_MZONE)
    e2:SetTargetRange(LOCATION_MZONE,LOCATION_MZONE)
    e2:SetTarget(s.antg)
    c:RegisterEffect(e2)
    --ATK Down
    local e3=Effect.CreateEffect(c)
    e3:SetDescription(aux.Stringid(id,0))
    e3:SetCategory(CATEGORY_ATKCHANGE)
    e3:SetType(EFFECT_TYPE_SINGLE+EFFECT_TYPE_TRIGGER_O)
    e3:SetProperty(EFFECT_FLAG_CARD_TARGET+EFFECT_FLAG_DELAY)
    e3:SetCode(EVENT_SPSUMMON_SUCCESS)
    e3:SetCountLimit(1,id)
    e3:SetCondition(s.atkcon)
    e3:SetTarget(s.atktg)
    e3:SetOperation(s.atkop)
    c:RegisterEffect(e3)
end
--Material filter
function s.matfilter(c)
    return c:IsLevelBelow(9)
end
--e1 effect code
function s.zonelimit(e)
    return 0x7f007f & ~e:GetHandler():GetLinkedZone()
end
--e2 effect code
function s.antg(e,c)
    return e:GetHandler():GetLinkedGroup():IsContains(c)
end
--e3 effect code
function s.atkcon(e,tp,eg,ep,ev,re,r,rp)
    return e:GetHandler():IsSummonType(SUMMON_TYPE_LINK)
end
function s.atkfilter(c)
    return c:IsFaceup() and c:IsHasLevel() and c:GetAttack()>0
end
function s.atktg(e,tp,eg,ep,ev,re,r,rp,chk,chkc)
    if chkc then return chkc:IsLocation(LOCATION_MZONE) and chkc:IsFaceup() end
    if chk==0 then return Duel.IsExistingTarget(s.atkfilter,tp,LOCATION_MZONE,LOCATION_MZONE,1,nil) end
    Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_FACEUP)
    Duel.SelectTarget(tp,s.atkfilter,tp,LOCATION_MZONE,LOCATION_MZONE,1,1,nil)
end
function s.atkop(e,tp,eg,ep,ev,re,r,rp)
    local c=e:GetHandler()
    local tc=Duel.GetFirstTarget()
    if tc:IsFaceup() and tc:IsRelateToEffect(e) then
        local e1=Effect.CreateEffect(c)
        e1:SetType(EFFECT_TYPE_SINGLE)
        e1:SetProperty(EFFECT_FLAG_CANNOT_DISABLE)
        e1:SetCode(EFFECT_UPDATE_ATTACK)
        e1:SetValue(-tc:GetLevel()*900)
        e1:SetReset(RESET_EVENT+RESETS_STANDARD+RESET_PHASE+PHASE_END)
        tc:RegisterEffect(e1)
    end
end
```

</details>

## Miscellaneous
### Artwork sources
- Standard artwork: [https://www.pixiv.net/en/artworks/146571735](https://www.pixiv.net/en/artworks/146571735)
- Alternate artwork 1: [https://x.com/hinoiti/status/2097658527666114943](https://x.com/hinoiti/status/2097658527666114943)
- Alternate artwork 2, including the Extended Art variant: [From the game: Touhou Lost Word](https://imgur.com/a/r4pGbE7)
- Alternate artwork 3: [https://danbooru.donmai.us/posts/9860356](https://danbooru.donmai.us/posts/9860356)
- Alternate artwork 4, including the Extended Art variant: [From: Hakurei Frontier Spell Strive](https://danbooru.donmai.us/posts/11970534)

### Original version
<img width="300" src="https://i.imgur.com/DjVR046.png">
<img width="300" src="https://i.imgur.com/WqLlgxq.png">
<img width="300" src="https://i.imgur.com/ef9tAqB.png">
<img width="300" src="https://i.imgur.com/qtVmtTw.png">