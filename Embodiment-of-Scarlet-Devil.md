## General Information
### Card details
<p align="center"><b><u>Embodiment of Scarlet Devil</u></b><br/>
<b>Japanese:</b> <ruby>Embodiment<rt>エンボディメント</rt></ruby> <ruby>of<rt>オブ</rt><ruby> <ruby>Scarlet<rt>スカーレット</rt></ruby> <ruby>Devil<rt>デビル</rt></ruby> &middot; <b>Base:</b> Embodiment of Scarlet Devil &middot; <b>Kana:</b> エンボディメント・オブ・スカーレット・デビル  &middot; <b>Furigana rōmaji:</b> Enbodimento Obu Sukāretto Debiru &middot; <b>Furigana translated:</b> Embodiment of Scarlet Devil</p>
<p align="center"><img width="300" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/53930930.png">
<img width="300" src="https://i.imgur.com/Lntr5jV.png"></p>
<table align="center">
<tbody>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Card_type">Card type</a></th><td><a href="https://yugipedia.com/wiki/Trap_Card">Trap</a> <img src="https://ms.yugipedia.com//2/28/TRAP.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Property">Property</a></th><td><a href="https://yugipedia.com/wiki/Continuous_Trap_Card">Continuous</a> <img src="https://ms.yugipedia.com//7/7c/Continuous.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Password">Password</a></th><td>53930930</td></tr>
<tr><th align="left">Effect types</th><td><a href="https://yugipedia.com/wiki/Continuous-like_Effect">Continuous-like</a>, <a href="https://yugipedia.com/wiki/Trigger-like_Effect">Trigger-like</a>, <a href="https://yugipedia.com/wiki/Condition">Condition</a>, <a href="https://yugipedia.com/wiki/Quick-like_Effect">Quick-like</a></td></tr>
</tbody>
</table>

### Card effect
<details open>
<summary>English</summary>

> Your opponent cannot activate cards and effects in response to the activation of your "Scarlet" Quick-Play Spell Cards. If this face-up card is sent from the Spell & Trap Zone to the GY: Destroy all monsters you control, and if you do, banish them. You can only use the following effect of "Embodiment of Scarlet Devil" once per turn. You can activate 1 of these effects;
● Special Summon 1 "Remilia the Scarlet Devil" or "Flandre the Scarlet Devil's Sister" from your GY or banishment.
● Set 1 "Scarlet" Quick-Play Spell from your Deck. It can be activated this turn.

</details>
<details>
<summary>Japanese</summary>

> このカード名の①の効果は１ターンに１度しか使用できない。①：以下の効果から１つを選択して発動できる。
●自分の墓地・除外状態から「スカーレット悪魔 レミリア」か「スカーレット悪魔の{妹|いもうと} フランドール」１体を特殊召喚する。
●自分のデッキから「スカーレット」速攻魔法カード１枚を自分フィールドにセットする。この効果でセットしたカードはセットしたターンでも発動できる。
②：自分の「スカーレット」速攻魔法カードの発動に対して、相手は魔法・罠・モンスターの効果を発動できない。③：魔法＆罠ゾーンの表側表示のこのカードが墓地へ送られた場合に発動する。自分フィールドの表側表示のモンスターを全て破壊し除外する。

</details>

### Effect search categories
- Destroy Monster &middot; Banish &middot; Special Summon

## Card script
<details>
<summary>EDOPro</summary>

```lua
--Embodiment of Scarlet Devil
local s,id=GetID()
function s.initial_effect(c)
	--Activate
	local e1=Effect.CreateEffect(c)
	e1:SetType(EFFECT_TYPE_ACTIVATE)
	e1:SetCode(EVENT_FREE_CHAIN)
	e1:SetHintTiming(0,TIMING_END_PHASE)
	c:RegisterEffect(e1)
    --Your opponent cannot activate cards and effects in response to the activation of your "Scarlet" Quick-Play Spells Cards
	local e2=Effect.CreateEffect(c)
	e2:SetType(EFFECT_TYPE_FIELD+EFFECT_TYPE_CONTINUOUS)
	e2:SetCode(EVENT_CHAINING)
	e2:SetRange(LOCATION_SZONE)
	e2:SetOperation(s.chainop)
	c:RegisterEffect(e2)
    --Destroy all monsters you control, and if you do, banish them
	local e3=Effect.CreateEffect(c)
	e3:SetCategory(CATEGORY_DESTROY+CATEGORY_REMOVE)
	e3:SetType(EFFECT_TYPE_SINGLE+EFFECT_TYPE_TRIGGER_F)
	e3:SetCode(EVENT_TO_GRAVE)
	e3:SetCondition(s.rmcon)
	e3:SetTarget(s.rmtg)
	e3:SetOperation(s.rmop)
	c:RegisterEffect(e3)
    --Special Summon "Remilia the Scarlet Devil" or "Flandre the Scarlet Devil's Sister" from your GY or banishment
	local e4=Effect.CreateEffect(c)
	e4:SetDescription(aux.Stringid(id,0))
	e4:SetCategory(CATEGORY_SPECIAL_SUMMON)
	e4:SetType(EFFECT_TYPE_QUICK_O)
	e4:SetCode(EVENT_FREE_CHAIN)
	e4:SetRange(LOCATION_SZONE)
	e4:SetHintTiming(0,TIMING_END_PHASE)
	e4:SetCountLimit(1,id)
	e4:SetTarget(s.sptg)
	e4:SetOperation(s.spop)
	c:RegisterEffect(e4)
    --Set 1 "Scarlet" Quick-Play Spell from your Deck
    local e5=Effect.CreateEffect(c)
    e5:SetDescription(aux.Stringid(id,1))
    e5:SetCategory(CATEGORY_SET)
    e5:SetType(EFFECT_TYPE_QUICK_O)
    e5:SetCode(EVENT_FREE_CHAIN)
    e5:SetRange(LOCATION_SZONE)
    e5:SetHintTiming(0,TIMING_END_PHASE)
    e5:SetCountLimit(1,id)
    e5:SetTarget(s.settg)
    e5:SetOperation(s.setop)
    c:RegisterEffect(e5)
end
s.listed_names={11091144,89155913} --"Remilia the Scarlet Devil", "Flandre the Scarlet Devil's Sister"
s.listed_series={0x322}
--e2 effect code
function s.chainop(e,tp,eg,ep,ev,re,r,rp)
	local rc=re:GetHandler()
	if rp==tp and rc:IsQuickPlaySpell() and re:IsHasType(EFFECT_TYPE_ACTIVATE) then
		Duel.SetChainLimit(s.chainlm)
	end
end
function s.chainlm(e,rp,tp)
	return rp==tp
end
--e3 effect code
function s.rmcon(e,tp,eg,ep,ev,re,r,rp)
	local c=e:GetHandler()
	return c:IsPreviousPosition(POS_FACEUP) and c:IsPreviousLocation(LOCATION_SZONE)
end
function s.rmtg(e,tp,eg,ep,ev,re,r,rp,chk)
	if chk==0 then return true end
	local g=Duel.GetMatchingGroup(nil,tp,LOCATION_MZONE,0,nil)
	Duel.SetOperationInfo(0,CATEGORY_REMOVE,g,#g,0,0)
end
function s.rmop(e,tp,eg,ep,ev,re,r,rp)
	if not e:GetHandler():IsRelateToEffect(e) then return end
	local g=Duel.GetMatchingGroup(nil,tp,LOCATION_MZONE,0,nil)
	Duel.Destroy(g,REASON_EFFECT,LOCATION_REMOVED)
end
--e4 effect code
function s.spfilter(c,e,tp)
	--"Remilia the Scarlet Devil" or "Flandre the Scarlet Devil's Sister"
	return c:IsCode(11091144,89155913) and c:IsFaceup() and c:IsCanBeSpecialSummoned(e,0,tp,false,false)
end
function s.sptg(e,tp,eg,ep,ev,re,r,rp,chk)
	if chk==0 then return Duel.GetLocationCount(tp,LOCATION_MZONE)>0
		and Duel.IsExistingMatchingCard(s.spfilter,tp,LOCATION_GRAVE|LOCATION_REMOVED,0,1,nil,e,tp) end
	Duel.Hint(HINT_OPSELECTED,1-tp,e:GetDescription())
	Duel.SetOperationInfo(0,CATEGORY_SPECIAL_SUMMON,nil,1,tp,LOCATION_GRAVE|LOCATION_REMOVED)
end
function s.spop(e,tp,eg,ep,ev,re,r,rp)
	if not e:GetHandler():IsRelateToEffect(e) then return end
	if Duel.GetLocationCount(tp,LOCATION_MZONE)<=0 then return end
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_SPSUMMON)
	local g=Duel.SelectMatchingCard(tp,aux.NecroValleyFilter(s.spfilter),tp,LOCATION_GRAVE|LOCATION_REMOVED,0,1,1,nil,e,tp)
	if #g>0 then
		Duel.SpecialSummon(g,0,tp,tp,false,false,POS_FACEUP)
	end
end
--e5 effect code
function s.setfilter(c)
	--"Scarlet" Quick-Play Spell
    return c:IsSetCard(0x322) and c:IsQuickPlaySpell() and c:IsSSetable()
end
function s.settg(e,tp,eg,ep,ev,re,r,rp,chk)
    if chk==0 then return Duel.GetLocationCount(tp,LOCATION_SZONE)>0
        and Duel.IsExistingMatchingCard(s.setfilter,tp,LOCATION_DECK,0,1,nil) end
end
function s.setop(e,tp,eg,ep,ev,re,r,rp)
    Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_SET)
    local sc=Duel.SelectMatchingCard(tp,s.setfilter,tp,LOCATION_DECK,0,1,1,nil):GetFirst()
    if sc and Duel.SSet(tp,sc)>0 then
        local e1=Effect.CreateEffect(e:GetHandler())
        e1:SetDescription(aux.Stringid(id,2))
        e1:SetType(EFFECT_TYPE_SINGLE)
        e1:SetProperty(EFFECT_FLAG_SET_AVAILABLE+EFFECT_FLAG_CLIENT_HINT)
        e1:SetCode(EFFECT_QP_ACT_IN_SET_TURN)
        e1:SetReset(RESETS_STANDARD_PHASE_END)
        sc:RegisterEffect(e1)
    end
end
```

</details>
<details>
<summary>YGOPro/MDPro3</summary>

```lua
--Embodiment of Scarlet Devil
local s,id,o=GetID()
function s.initial_effect(c)
	aux.AddCodeList(c,11091144,89155913) --"Remilia the Scarlet Devil", "Flandre the Scarlet Devil's Sister"
	--Activate
	local e1=Effect.CreateEffect(c)
	e1:SetType(EFFECT_TYPE_ACTIVATE)
	e1:SetCode(EVENT_FREE_CHAIN)
	c:RegisterEffect(e1)
	--Select Effect
	local e2=Effect.CreateEffect(c)
	e2:SetDescription(aux.Stringid(id,0))
	e2:SetCategory(CATEGORY_SPECIAL_SUMMON+CATEGORY_SSET)
	e2:SetType(EFFECT_TYPE_QUICK_O)
	e2:SetRange(LOCATION_SZONE)
	e2:SetCode(EVENT_FREE_CHAIN)
	e2:SetHintTiming(0,TIMING_END_PHASE)
	e2:SetCountLimit(1,id)
	e2:SetTarget(s.target)
	e2:SetOperation(s.operation)
	c:RegisterEffect(e2)
    --Your opponent cannot activate cards and effects in response to the activation of your "Scarlet" Quick-Play Spells Cards
	local e3=Effect.CreateEffect(c)
	e3:SetType(EFFECT_TYPE_FIELD+EFFECT_TYPE_CONTINUOUS)
	e3:SetCode(EVENT_CHAINING)
	e3:SetRange(LOCATION_SZONE)
	e3:SetOperation(s.chainop)
	c:RegisterEffect(e3)
    --Destroy all monsters you control, and if you do, banish them
	local e4=Effect.CreateEffect(c)
	e4:SetCategory(CATEGORY_DESTROY+CATEGORY_REMOVE)
	e4:SetType(EFFECT_TYPE_SINGLE+EFFECT_TYPE_TRIGGER_F)
	e4:SetCode(EVENT_TO_GRAVE)
	e4:SetCondition(s.rmcon)
	e4:SetTarget(s.rmtg)
	e4:SetOperation(s.rmop)
	c:RegisterEffect(e4)
end
--e2 effect code
function s.spfilter(c,e,tp)
	--"Remilia the Scarlet Devil" or "Flandre the Scarlet Devil's Sister"
	return c:IsCode(11091144,89155913) and c:IsFaceup() and c:IsCanBeSpecialSummoned(e,0,tp,false,false)
end
function s.setfilter(c,tp)
	--"Scarlet" Quick-Play Spell
	return c:IsSetCard(0x322) and c:IsType(TYPE_QUICKPLAY) and c:IsSSetable()
end
function s.target(e,tp,eg,ep,ev,re,r,rp,chk)
	local b1=Duel.GetLocationCount(tp,LOCATION_MZONE)>0
		and Duel.IsExistingMatchingCard(s.spfilter,tp,LOCATION_GRAVE+LOCATION_REMOVED,0,1,nil,e,tp)
	local b2=Duel.IsExistingMatchingCard(s.setfilter,tp,LOCATION_DECK,0,1,nil)
	if chk==0 then return b1 or b2 end
	local op=0
	if b1 and b2 then
		op=Duel.SelectOption(tp,aux.Stringid(id,1),aux.Stringid(id,2))
	elseif b1 then
		op=Duel.SelectOption(tp,aux.Stringid(id,1))
	else
		op=Duel.SelectOption(tp,aux.Stringid(id,2))+1
	end
	if op==0 then
		e:SetCategory(CATEGORY_SPECIAL_SUMMON)
		Duel.SetOperationInfo(0,CATEGORY_SPECIAL_SUMMON,nil,1,tp,LOCATION_GRAVE+LOCATION_REMOVED)
	else
		e:SetCategory(CATEGORY_SSET)
	end
	e:SetLabel(op)
end
function s.operation(e,tp,eg,ep,ev,re,r,rp)
	if e:GetLabel()==0 then
		if Duel.GetLocationCount(tp,LOCATION_MZONE)<=0 then return end
		Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_SPSUMMON)
		local g=Duel.SelectMatchingCard(tp,aux.NecroValleyFilter(s.spfilter),tp,LOCATION_GRAVE+LOCATION_REMOVED,0,1,1,nil,e,tp)
		if #g>0 then
			Duel.SpecialSummon(g,0,tp,tp,false,false,POS_FACEUP)
		end
	else
		Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_SET)
		local g=Duel.SelectMatchingCard(tp,s.setfilter,tp,LOCATION_DECK,0,1,1,nil,tp)
		local tc=g:GetFirst()
		if tc then
			Duel.SSet(tp,tc)
			local e1=Effect.CreateEffect(e:GetHandler())
			e1:SetDescription(aux.Stringid(id,2))
			e1:SetType(EFFECT_TYPE_SINGLE)
			e1:SetProperty(EFFECT_FLAG_SET_AVAILABLE)
			e1:SetCode(EFFECT_QP_ACT_IN_SET_TURN)
			e1:SetReset(RESET_EVENT+RESETS_STANDARD)
			tc:RegisterEffect(e1)
		end
	end
end
--e3 effect code
function s.chainop(e,tp,eg,ep,ev,re,r,rp)
	local rc=re:GetHandler()
	if rp==tp and rc:IsType(TYPE_QUICKPLAY) and re:IsHasType(EFFECT_TYPE_ACTIVATE) then
		Duel.SetChainLimit(s.chainlm)
	end
end
function s.chainlm(e,rp,tp)
	return rp==tp
end
--e4 effect code
function s.rmcon(e,tp,eg,ep,ev,re,r,rp)
	local c=e:GetHandler()
	return c:IsPreviousPosition(POS_FACEUP) and c:IsPreviousLocation(LOCATION_SZONE)
end
function s.rmtg(e,tp,eg,ep,ev,re,r,rp,chk)
	if chk==0 then return true end
	local g=Duel.GetMatchingGroup(nil,tp,LOCATION_MZONE,0,nil)
	Duel.SetOperationInfo(0,CATEGORY_REMOVE,g,#g,0,0)
end
function s.rmop(e,tp,eg,ep,ev,re,r,rp)
	if not e:GetHandler():IsRelateToEffect(e) then return end
	local g=Duel.GetMatchingGroup(nil,tp,LOCATION_MZONE,0,nil)
	Duel.Destroy(g,REASON_EFFECT,LOCATION_REMOVED)
end
```

</details>

## Miscellaneous
### Artwork sources
- Standard artwork: [https://danbooru.donmai.us/posts/755527](https://danbooru.donmai.us/posts/755527)