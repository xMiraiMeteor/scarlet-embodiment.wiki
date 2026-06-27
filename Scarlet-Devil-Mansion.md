## General Information
### Card details
<p align="center"><b><u>Scarlet Devil Mansion</u></b><br/>
<b>Japanese:</b> <ruby>紅<rt>こう</rt></ruby><ruby>魔<rt>ま</rt></ruby><ruby>館<rt>かん</rt></ruby> &middot; <b>Base:</b> 紅魔館 &middot; <b>Kana:</b> こうまかん <b>Romaji:</b> Koumakan &middot; <b>Translated:</b> Scarlet Devil Mansion</p>
<p align="center"><img width="300" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/0b5578222d9e95c52d3d386721f18e53e562ee6f/pics/74647294.png">
<img width="300" src="https://i.imgur.com/F55qKPy.png"></p>
<table align="center">
<tbody>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Card_type">Card type</a></th><td><a href="https://yugipedia.com/wiki/Spell_Card">Spell</a> <img src="https://ms.yugipedia.com//0/09/SPELL.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Property">Property</a></th><td><a href="https://yugipedia.com/wiki/Field_Spell_Card">Field</a> <img src="https://ms.yugipedia.com//1/14/Field.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Password">Password</a></th><td>74647294</td></tr>
<tr><th align="left">Effect types</th><td><a href="https://yugipedia.com/wiki/Effect">Effect</a>, <a href="https://yugipedia.com/wiki/Continuous-like_Effect">Continuous-like</a>, <a href="https://yugipedia.com/wiki/Trigger-like_Effect">Trigger-like</a>, <a href="https://yugipedia.com/wiki/Condition">Condition</a></td></tr>
</tbody>
</table>

### Card effect
<details open>
<summary>English</summary>

> When this card is activated: You can Set 1 "Scarlet" Quick-Play Spell from your GY or banishment. "Scarlet" monsters you control gain 600 ATK/DEF during any turn in which you opponent has activated a Spell/Trap Card or effect. If this face-up card in the Field Zone sent to the GY or banished: You can target 1 DARK monster in your GY or banishment; Special Summon it, ignoring its Summoning conditions. You can only use this effect of "Scarlet Devil Mansion" once per turn. You can only activate 1 "Scarlet Devil Mansion" per turn.

</details>
<details>
<summary>Japanese</summary>

>このカード名はルール上「スカーレット」カードとしても扱う。このカード名のカードは１ターンに１枚しか発動できない、このカード名の③の効果はそれぞれ１ターンに１度しか使用できない。①：このカードの発動時の効果処理として、墓地・除外状態から「スカーレット」速攻魔法カード１枚を自分フィールドにセットできる。②：相手が魔法・罠カードの効果を発動したターン、自分フィールドの「スカーレット」モンスターの攻撃力・守備力は６００アップする。③：フィールドゾーンの表側表示のこのカードが、墓地へ送られた場合または除外された場合に発動する、自分の墓地・除外状態の闇属性モンスター１体を対象として発動できる。そのモンスターを召喚条件を無視して特殊召喚する。

</details>

### Effect search categories
- Change ATK/DEF &middot; Special Summon

## Card script
<details>
<summary>EDOPro</summary>

```lua
--Scarlet Devil Mansion
--紅魔館
local s,id=GetID()
function s.initial_effect(c)
    --Activate
    local e1=Effect.CreateEffect(c)
    e1:SetDescription(aux.Stringid(id,0))
    e1:SetCategory(CATEGORY_SET)
    e1:SetType(EFFECT_TYPE_ACTIVATE)
    e1:SetCode(EVENT_FREE_CHAIN)
    e1:SetCountLimit(1,id,EFFECT_COUNT_CODE_OATH)
    e1:SetOperation(s.setop)
    c:RegisterEffect(e1)
    --ATK/DEF up
    local e2=Effect.CreateEffect(c)
    e2:SetType(EFFECT_TYPE_FIELD)
    e2:SetCode(EFFECT_UPDATE_ATTACK)
    e2:SetRange(LOCATION_FZONE)
    e2:SetTargetRange(LOCATION_MZONE,0)
    e2:SetTarget(aux.TargetBoolFunction(Card.IsSetCard,0x322))
    e2:SetCondition(s.atkdefcon)
    e2:SetValue(600)
    c:RegisterEffect(e2)
    local e3=e2:Clone()
    e3:SetCode(EFFECT_UPDATE_DEFENSE)
    c:RegisterEffect(e3)
    --Special Summon
    local e4=Effect.CreateEffect(c)
    e4:SetDescription(aux.Stringid(id,1))
    e4:SetCategory(CATEGORY_SPECIAL_SUMMON)
    e4:SetType(EFFECT_TYPE_SINGLE+EFFECT_TYPE_TRIGGER_O)
    e4:SetProperty(EFFECT_FLAG_DELAY|EFFECT_FLAG_CARD_TARGET)
    e4:SetCode(EVENT_DESTROYED)
    e4:SetCountLimit(1,id)
    e4:SetCondition(s.spcon)
    e4:SetTarget(s.sptg)
    e4:SetOperation(s.spop)
    c:RegisterEffect(e4)
    Duel.AddCustomActivityCounter(id,ACTIVITY_CHAIN,s.chainfilter)
end
s.listed_series={0x322}
--Activity counter
function s.chainfilter(re,tp,cid)
    return not re:IsActiveType(TYPE_SPELL+TYPE_TRAP)
end
--e1 effect code
function s.setfilter(c)
    --"Scarlet" Quick-Play Spell
    return c:IsSetCard(0x322) and c:IsQuickPlaySpell() and c:IsSSetable()
end
function s.setop(e,tp,eg,ep,ev,re,r,rp)
    local g=Duel.GetMatchingGroup(s.setfilter,tp,LOCATION_GRAVE+LOCATION_REMOVED,0,nil,e,tp)
    if #g>0 and Duel.GetLocationCount(tp,LOCATION_SZONE)>0 
        and Duel.SelectYesNo(tp,aux.Stringid(id,2)) then
        Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_SET)
        local sg=g:Select(tp,1,1,nil)
        Duel.SSet(tp,sg)
    end
end
--e2/e3 effect code
function s.atkdefcon(e,tp,eg,ep,ev,re,r,rp)
    return Duel.GetCustomActivityCount(id,1-e:GetHandlerPlayer(),ACTIVITY_CHAIN)>0
end
--e4 effect code
function s.spcon(e,tp,eg,ep,ev,re,r,rp)
    local c=e:GetHandler()
    return c:IsPreviousLocation(LOCATION_FZONE) and c:IsPreviousPosition(POS_FACEUP)
end
function s.spfilter(c,e,tp)
    --DARK monster
    return c:IsMonster() and c:IsAttribute(ATTRIBUTE_DARK) and c:IsFaceup() and c:IsCanBeSpecialSummoned(e,0,tp,true,false)
end
function s.sptg(e,tp,eg,ep,ev,re,r,rp,chk,chkc)
    if chkc then return chkc:IsLocation(LOCATION_GRAVE|LOCATION_REMOVED) and chkc:IsControler(tp) and s.spfilter(chkc,e,tp) end
    if chk==0 then return Duel.GetLocationCount(tp,LOCATION_MZONE)>0
        and Duel.IsExistingTarget(s.spfilter,tp,LOCATION_GRAVE|LOCATION_REMOVED,0,1,nil,e,tp) end
    Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_SPSUMMON)
    local g=Duel.SelectTarget(tp,s.spfilter,tp,LOCATION_GRAVE|LOCATION_REMOVED,0,1,1,nil,e,tp)
    Duel.SetOperationInfo(0,CATEGORY_SPECIAL_SUMMON,g,1,0,0)
end
function s.spop(e,tp,eg,ep,ev,re,r,rp)
    local tc=Duel.GetFirstTarget()
    if tc:IsRelateToEffect(e) then
        Duel.SpecialSummon(tc,0,tp,tp,true,false,POS_FACEUP)
    end
end
```

</details>
<details>
<summary>YGOPro/MDPro3</summary>

```lua
--Scarlet Devil Mansion
--紅魔館
local s,id,o=GetID()
function s.initial_effect(c)
	--Activate
	local e1=Effect.CreateEffect(c)
	e1:SetDescription(aux.Stringid(id,0))
	e1:SetCategory(CATEGORY_SSET)
	e1:SetType(EFFECT_TYPE_ACTIVATE)
	e1:SetCode(EVENT_FREE_CHAIN)
	e1:SetCountLimit(1,id+EFFECT_COUNT_CODE_OATH)
	e1:SetOperation(s.setop)
	c:RegisterEffect(e1)
	--ATK/DEF up
	local e2=Effect.CreateEffect(c)
	e2:SetType(EFFECT_TYPE_FIELD)
	e2:SetCode(EFFECT_UPDATE_ATTACK)
	e2:SetRange(LOCATION_FZONE)
	e2:SetTargetRange(LOCATION_MZONE,0)
	e2:SetTarget(aux.TargetBoolFunction(Card.IsSetCard,0x322))
	e2:SetCondition(s.atkdefcon)
	e2:SetValue(600)
	c:RegisterEffect(e2)
	local e3=e2:Clone()
	e3:SetCode(EFFECT_UPDATE_DEFENSE)
	c:RegisterEffect(e3)
	--Special Summon
	local e4=Effect.CreateEffect(c)
	e4:SetDescription(aux.Stringid(id,1))
	e4:SetCategory(CATEGORY_SPECIAL_SUMMON)
	e4:SetType(EFFECT_TYPE_SINGLE+EFFECT_TYPE_TRIGGER_O)
	e4:SetProperty(EFFECT_FLAG_DELAY+EFFECT_FLAG_CARD_TARGET)
	e4:SetCode(EVENT_TO_GRAVE)
	e4:SetCountLimit(1,id)
	e4:SetCondition(s.spcon)
	e4:SetTarget(s.sptg)
	e4:SetOperation(s.spop)
	c:RegisterEffect(e4)
	local e5=e4:Clone()
	e5:SetCode(EVENT_REMOVE)
	c:RegisterEffect(e5)
	Duel.AddCustomActivityCounter(id,ACTIVITY_CHAIN,s.chainfilter)
end
--Activity counter
function s.chainfilter(re,tp,cid)
	return not re:IsActiveType(TYPE_SPELL+TYPE_TRAP)
end
--e1 effect code
function s.setfilter(c)
	return c:IsSetCard(0x322) and c:IsType(TYPE_QUICKPLAY) and c:IsSSetable()
end
function s.setop(e,tp,eg,ep,ev,re,r,rp)
	local g=Duel.GetMatchingGroup(s.setfilter,tp,LOCATION_GRAVE+LOCATION_REMOVED,0,nil,e,tp)
	if #g>0 and Duel.GetLocationCount(tp,LOCATION_SZONE)>0 
		and Duel.SelectYesNo(tp,aux.Stringid(id,2)) then
		Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_SET)
		local sg=g:Select(tp,1,1,nil)
		Duel.SSet(tp,sg)
	end
end
--e2/e3 effect code
function s.atkdefcon(e,tp,eg,ep,ev,re,r,rp)
	return Duel.GetCustomActivityCount(id,1-e:GetHandlerPlayer(),ACTIVITY_CHAIN)>0
end
--e4 effect code
function s.spcon(e,tp,eg,ep,ev,re,r,rp)
	local c=e:GetHandler()
	return c:IsPreviousLocation(LOCATION_FZONE) and c:IsPreviousPosition(POS_FACEUP)
end
function s.spfilter(c,e,tp)
	return c:IsType(TYPE_MONSTER) and c:IsAttribute(ATTRIBUTE_DARK) and c:IsFaceup() and c:IsCanBeSpecialSummoned(e,0,tp,true,false)
end
function s.sptg(e,tp,eg,ep,ev,re,r,rp,chk,chkc)
	if chkc then return chkc:IsLocation(LOCATION_GRAVE+LOCATION_REMOVED) and chkc:IsControler(tp) and s.spfilter(chkc,e,tp) end
	if chk==0 then return Duel.GetLocationCount(tp,LOCATION_MZONE)>0
		and Duel.IsExistingTarget(s.spfilter,tp,LOCATION_GRAVE+LOCATION_REMOVED,0,1,nil,e,tp) end
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_SPSUMMON)
	local g=Duel.SelectTarget(tp,s.spfilter,tp,LOCATION_GRAVE+LOCATION_REMOVED,0,1,1,nil,e,tp)
	Duel.SetOperationInfo(0,CATEGORY_SPECIAL_SUMMON,g,1,0,0)
end
function s.spop(e,tp,eg,ep,ev,re,r,rp)
	local tc=Duel.GetFirstTarget()
	if tc:IsRelateToEffect(e) then
		Duel.SpecialSummon(tc,0,tp,tp,true,false,POS_FACEUP)
	end
end
```

</details>

## Miscellaneous
### Artwork sources
- Standard artwork: [https://www.pixiv.net/en/artworks/123025730](https://www.pixiv.net/en/artworks/123025730)

### Original version
<img width="300" src="https://i.imgur.com/zZkMSdK.png">