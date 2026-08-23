## General Information
### Card details
<p align="center"><b><u>Taboo "Four of a Kind"</u></b><br/>
<b>Japanese:</b> <ruby>禁忌<rt>きんき</rt></ruby>「フォーオブアカインド」 &middot; <b>Base:</b> 禁忌「フォーオブアカインド」 &middot; <b>Kana:</b> きんき「フォーオブアカインド」 &middot; <b>Rōmaji:</b> Kinki "Fōobuakaindo" &middot; <b>Translated:</b> Taboo "Four of a Kind"</p>
<p align="center"><img width="300" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/74085844.png">
<img width="300" src="https://i.imgur.com/PUvgdFv.png"></p>
<table align="center">
<tbody>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Card_type">Card type</a></th><td><a href="https://yugipedia.com/wiki/Spell_Card">Spell</a> <img src="https://ms.yugipedia.com//0/09/SPELL.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Property">Property</a></th><td><a href="https://yugipedia.com/wiki/Quick-Play_Spell_Card">Quick-Play</a> <img src="https://ms.yugipedia.com//0/05/Quick-Play.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Password">Password</a></th><td>74085844</td></tr>
<tr><th align="left">Effect types</th><td><a href="https://yugipedia.com/wiki/Condition">Condition</a>, <a href="https://yugipedia.com/wiki/Effect">Effect</a>, <a href="https://yugipedia.com/wiki/Condition">Condition</a></td></tr>
</tbody>
</table>

### Card effect
<details open>
<summary>English</summary>

> (This card is always treated as a "Scarlet" card.)<br/>
If you control "Flandre the Scarlet Devil's Sister": Special Summon 3 "Flandre Scarlet Tokens" (Zombie/DARK/Level 6/ATK 2600/DEF 2600) in Defense Position, also for the rest of this turn you cannot Special Summon from the Extra Deck, except DARK monsters, and all Tokens you control cannot be used as Fusion Material and are destroyed during the End Phase. You can only activate 1 "Taboo "Four of a Kind"" per turn.

</details>
<details>
<summary>Japanese</summary>

> このカードはルール上「スカーレット」カードとしても扱う。このカード名のカードは１ターンに１枚しか発動できない。①：自分フィールドに「スカーレット悪魔の{妹|いもうと}フランドール」が存在する場合に発動できる。自分フィールドに「フランドール・スカーレット・トークン」（アンデット族・闇・星6・攻／守2６００）３体を守備表示で特殊召喚する。このカードの発動後、ターン終了時まで自分は闇属性モンスターしかＥＸデッキから特殊召喚できない。自分フィールドのトークンは融合素材できずエンドフェイズに破壊される。

</details>

### Effect search categories
- Special Summon &middot; Token-related

## Card script
<details>
<summary>EDOPro</summary>

```lua
--Taboo "Four of a Kind"
--禁忌「フォーオブアカインド」
local s,id=GetID()
function s.initial_effect(c)
	--Special Summon 3 Tokens
	local e1=Effect.CreateEffect(c)
	e1:SetDescription(aux.Stringid(id,0))
	e1:SetCategory(CATEGORY_SPECIAL_SUMMON+CATEGORY_TOKEN)
	e1:SetType(EFFECT_TYPE_ACTIVATE)
	e1:SetCode(EVENT_FREE_CHAIN)
	e1:SetHintTiming(0,TIMING_END_PHASE)
    e1:SetCountLimit(1,id,EFFECT_COUNT_CODE_OATH)
	e1:SetCondition(s.condition)
	e1:SetTarget(s.target)
	e1:SetOperation(s.activate)
	c:RegisterEffect(e1)
end
s.listed_names={89155913} --"Flandre the Scarlet Devil's Sister"
--e1 effect code
function s.cfilter(c)
	--"Flandre the Scarlet Devil's Sister"
	return c:IsFaceup() and c:IsCode(89155913)
end
function s.condition(e,tp,eg,ep,ev,re,r,rp)
	return Duel.IsExistingMatchingCard(s.cfilter,tp,LOCATION_ONFIELD,0,1,nil)
end
function s.target(e,tp,eg,ep,ev,re,r,rp,chk)
	if chk==0 then return Duel.GetLocationCount(tp,LOCATION_MZONE)>2
		and Duel.IsPlayerCanSpecialSummonMonster(tp,id+1,0,TYPES_TOKEN,2600,2600,6,RACE_ZOMBIE,ATTRIBUTE_DARK) end
	Duel.SetOperationInfo(0,CATEGORY_TOKEN,nil,3,0,0)
	Duel.SetOperationInfo(0,CATEGORY_SPECIAL_SUMMON,nil,3,tp,0)
end
function s.activate(e,tp,eg,ep,ev,re,r,rp)
	if Duel.GetLocationCount(tp,LOCATION_MZONE)>2 and Duel.IsPlayerCanSpecialSummonMonster(tp,id+1,0,TYPES_TOKEN,2600,2600,6,RACE_ZOMBIE,ATTRIBUTE_DARK) then
        for i=1,3 do
			--"Flandre Scarlet Token"
		    local token=Duel.CreateToken(tp,id+1)
		    Duel.SpecialSummon(token,0,tp,tp,false,false,POS_FACEUP_DEFENSE)
	        local e1=Effect.CreateEffect(e:GetHandler())
	        e1:SetType(EFFECT_TYPE_SINGLE)
	        e1:SetCode(EFFECT_CANNOT_BE_FUSION_MATERIAL)
		    e1:SetReset(RESET_EVENT|RESETS_STANDARD)
	        e1:SetValue(1)
	        token:RegisterEffect(e1,true)
        end
		Duel.SpecialSummonComplete()
	end
	local e2=Effect.CreateEffect(e:GetHandler())
	e2:SetType(EFFECT_TYPE_FIELD+EFFECT_TYPE_CONTINUOUS)
	e2:SetCode(EVENT_PHASE+PHASE_END)
	e2:SetProperty(EFFECT_FLAG_IGNORE_IMMUNE)
	e2:SetCountLimit(1)
	e2:SetReset(RESET_PHASE|PHASE_END)
	e2:SetOperation(s.desop)
	Duel.RegisterEffect(e2,tp)
	local e3=Effect.CreateEffect(e:GetHandler())
	e3:SetType(EFFECT_TYPE_FIELD)
	e3:SetCode(EFFECT_CANNOT_SPECIAL_SUMMON)
	e3:SetProperty(EFFECT_FLAG_PLAYER_TARGET+EFFECT_FLAG_CLIENT_HINT)
	e3:SetDescription(aux.Stringid(id,1))
	e3:SetTargetRange(1,0)
	e3:SetTarget(s.splimit)
	e3:SetReset(RESET_PHASE|PHASE_END)
	Duel.RegisterEffect(e3,tp)
end
function s.splimit(e,c,sump,sumtype,sumpos,targetp,se)
	return not c:IsAttribute(ATTRIBUTE_DARK) and c:IsLocation(LOCATION_EXTRA)
end
function s.desop(e,tp,eg,ep,ev,re,r,rp)
	local g=Duel.GetMatchingGroup(Card.IsType,tp,LOCATION_MZONE,0,nil,TYPE_TOKEN)
	Duel.Destroy(g,REASON_EFFECT)
end
```

</details>
<details>
<summary>YGOPro/MDPro3</summary>

```lua
--Taboo "Four of a Kind"
--禁忌「フォーオブアカインド」
local s,id,o=GetID()
function s.initial_effect(c)
	aux.AddCodeList(c,89155913) --"Flandre the Scarlet Devil's Sister"
	--Special Summon 3 Tokens
	local e1=Effect.CreateEffect(c)
	e1:SetDescription(aux.Stringid(id,0))
	e1:SetCategory(CATEGORY_SPECIAL_SUMMON+CATEGORY_TOKEN)
	e1:SetType(EFFECT_TYPE_ACTIVATE)
	e1:SetCode(EVENT_FREE_CHAIN)
	e1:SetHintTiming(0,TIMING_END_PHASE)
	e1:SetCountLimit(1,id+EFFECT_COUNT_CODE_OATH)
	e1:SetCondition(s.condition)
	e1:SetTarget(s.target)
	e1:SetOperation(s.activate)
	c:RegisterEffect(e1)
end
--e1 effect code
function s.cfilter(c)
	--"Flandre the Scarlet Devil's Sister"
	return c:IsFaceup() and c:IsCode(89155913)
end
function s.condition(e,tp,eg,ep,ev,re,r,rp)
	return Duel.IsExistingMatchingCard(s.cfilter,tp,LOCATION_ONFIELD,0,1,nil)
end
function s.target(e,tp,eg,ep,ev,re,r,rp,chk)
	if chk==0 then return not Duel.IsPlayerAffectedByEffect(tp,59822133)
		and Duel.GetLocationCount(tp,LOCATION_MZONE)>2
		and Duel.IsPlayerCanSpecialSummonMonster(tp,74085845,0,TYPES_TOKEN_MONSTER,2600,2600,6,RACE_ZOMBIE,ATTRIBUTE_DARK,POS_FACEUP_DEFENSE) end
	Duel.SetOperationInfo(0,CATEGORY_TOKEN,nil,3,0,0)
	Duel.SetOperationInfo(0,CATEGORY_SPECIAL_SUMMON,nil,3,tp,0)
end
function s.activate(e,tp,eg,ep,ev,re,r,rp)
	if Duel.IsPlayerAffectedByEffect(tp,59822133) then return end
	if Duel.GetLocationCount(tp,LOCATION_MZONE)>2 
		and Duel.IsPlayerCanSpecialSummonMonster(tp,74085845,0,TYPES_TOKEN_MONSTER,2600,2600,6,RACE_ZOMBIE,ATTRIBUTE_DARK,POS_FACEUP_DEFENSE) then
		for i=1,3 do
			--"Flandre Scarlet Token"
			local token=Duel.CreateToken(tp,74085844+i)
			Duel.SpecialSummonStep(token,0,tp,tp,false,false,POS_FACEUP_DEFENSE)
			local e1=Effect.CreateEffect(e:GetHandler())
			e1:SetType(EFFECT_TYPE_SINGLE)
			e1:SetCode(EFFECT_CANNOT_BE_FUSION_MATERIAL)
			e1:SetReset(RESET_EVENT+RESETS_STANDARD)
			e1:SetValue(1)
			token:RegisterEffect(e1,true)
		end
		Duel.SpecialSummonComplete()
	end
	local e2=Effect.CreateEffect(e:GetHandler())
	e2:SetType(EFFECT_TYPE_FIELD+EFFECT_TYPE_CONTINUOUS)
	e2:SetCode(EVENT_PHASE+PHASE_END)
	e2:SetProperty(EFFECT_FLAG_IGNORE_IMMUNE)
	e2:SetCountLimit(1)
	e2:SetReset(RESET_PHASE+PHASE_END)
	e2:SetOperation(s.desop)
	Duel.RegisterEffect(e2,tp)
	local e3=Effect.CreateEffect(e:GetHandler())
	e3:SetType(EFFECT_TYPE_FIELD)
	e3:SetCode(EFFECT_CANNOT_SPECIAL_SUMMON)
	e3:SetProperty(EFFECT_FLAG_PLAYER_TARGET+EFFECT_FLAG_CLIENT_HINT)
	e3:SetDescription(aux.Stringid(id,1))
	e3:SetTargetRange(1,0)
	e3:SetTarget(s.splimit)
	e3:SetReset(RESET_PHASE+PHASE_END)
	Duel.RegisterEffect(e3,tp)
end
function s.splimit(e,c,sump,sumtype,sumpos,targetp,se)
	return not c:IsAttribute(ATTRIBUTE_DARK) and c:IsLocation(LOCATION_EXTRA)
end
function s.desop(e,tp,eg,ep,ev,re,r,rp)
	local g=Duel.GetMatchingGroup(Card.IsType,tp,LOCATION_MZONE,0,nil,TYPE_TOKEN)
	Duel.Destroy(g,REASON_EFFECT)
end
```

</details>

## Miscellaneous
### Artwork sources
- Standard artwork: [https://www.pixiv.net/en/artworks/115992903](https://www.pixiv.net/en/artworks/115992903)

### Original version
<img width="300" src="https://i.imgur.com/y6DtTK0.png">