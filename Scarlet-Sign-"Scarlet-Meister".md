## General Information
### Card details
<p align="center"><b><u>Scarlet Sign "Scarlet "Meister"</u></b><br/>
<b>Japanese:</b> <ruby>紅<rt>べに</rt></ruby><ruby>符<rt>ふ</rt></ruby>「スカーレットマイスタ」 &middot; <b>Base:</b> 紅符「スカーレットマイスタ」 &middot; <b>Kana:</b> べにふ「スカーレットマイスタ」 &middot; <b>Rōmaji:</b> Kurenai Fu "Sukāretto Maisuta" &middot; <b>Translated:</b> Scarlet Sign "Scarlet Meister"</p>
<p align="center"><img width="300" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/26521740.png">
<img width="300" src="https://i.imgur.com/hBvzZth.png"></p>
<table align="center">
<tbody>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Card_type">Card type</a></th><td><a href="https://yugipedia.com/wiki/Spell_Card">Spell</a> <img src="https://ms.yugipedia.com//0/09/SPELL.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Property">Property</a></th><td><a href="https://yugipedia.com/wiki/Quick-Play_Spell_Card">Quick-Play</a> <img src="https://ms.yugipedia.com//0/05/Quick-Play.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Password">Password</a></th><td>26521740</td></tr>
<tr><th align="left">Effect types</th><td><a href="https://yugipedia.com/wiki/Effect">Effect</a>, <a href="https://yugipedia.com/wiki/Condition">Condition</a></td></tr>
</tbody>
</table>

### Card effect
<details open>
<summary>English</summary>

> If you control "Remilia the Scarlet Devil": Target face-up cards your opponent controls, up to the number of DARK Zombie monsters you control; negate their effects (until the end of this turn), then you can apply this effect.<br>
● Banish 1 "Scarlet" Quick-Play Spell from your GY, except "Scarlet Sign "Scarlet Meister"", and if you do, destroy 1 of those targeted face-up cards.<br>
You can only activate 1 "Scarlet Sign "Scarlet Meister"" per turn.

</details>
<details>
<summary>Japanese</summary>

> このカード名のカードは１ターンに１枚しか発動できない。①：自分フィールドに「スカーレット悪魔 レミリア」が存在する場合に発動できる。自分フィールドのアンデット族・闇属族モンスターの数まで、相手フィールドの表側表示カードを対象として発動できる。そのカードの効果をターン終了時まで無効にする。その後、以下を適用できる。●自分の墓地の「紅符「スカーレットマイスタ」」を除く、「スカーレット」速攻魔法カード１枚を除外し、対象の表側表示カードの内の１枚を破壊する。

</details>

### Gallery
<details>
<summary>English</summary>
<br/>
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/26521740.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/26521741.png">
</details>

<details>
<summary>Japanese</summary>
<br/>
<img width="150" src="https://i.imgur.com/hBvzZth.png">
<img width="150" src="https://i.imgur.com/gMJFNaz.png">
</details>

### Effect search categories
- Destroy Monster &middot; Destroy Spell/Trap &middot; Negate Effect

## Card script
<details>
<summary>EDOPro</summary>

```lua
--Scarlet Sign "Scarlet Meister"
--紅符「スカーレットマイスタ」
local s,id=GetID()
function s.initial_effect(c)
	--Negate cards up to the number of DARK Zombie monsters you control
	local e1=Effect.CreateEffect(c)
	e1:SetDescription(aux.Stringid(id,0))
	e1:SetCategory(CATEGORY_DISABLE+CATEGORY_REMOVE+CATEGORY_DESTROY)
	e1:SetType(EFFECT_TYPE_ACTIVATE)
	e1:SetProperty(EFFECT_FLAG_CARD_TARGET)
	e1:SetCode(EVENT_FREE_CHAIN)
	e1:SetHintTiming(0,TIMINGS_CHECK_MONSTER_E)
	e1:SetCountLimit(1,id,EFFECT_COUNT_CODE_OATH)
    e1:SetCondition(s.negcon)
	e1:SetTarget(s.negtg)
	e1:SetOperation(s.negop)
	c:RegisterEffect(e1)
end
s.listed_names={11091144} --"Remilia the Scarlet Devil"
s.listed_series={0x322}
--e1 effect code
function s.cfilter(c)
	--"Remilia the Scarlet Devil"
	return c:IsFaceup() and c:IsCode(11091144)
end
function s.negcon(e,tp,eg,ep,ev,re,r,rp)
	return Duel.IsExistingMatchingCard(s.cfilter,tp,LOCATION_ONFIELD,0,1,nil)
end
function s.qpfilter(c)
	--"Scarlet" Quick-Play Spell
	return c:IsSetCard(0x322) and c:IsQuickPlaySpell() and not c:IsCode(id) and c:IsAbleToRemove()
end
function s.filter(c)
	--DARK Zombie monster
    return c:IsFaceup() and c:IsAttribute(ATTRIBUTE_DARK) and c:IsRace(RACE_ZOMBIE)
end
function s.negtg(e,tp,eg,ep,ev,re,r,rp,chk,chkc)
	if chkc then return chkc:IsOnField() and chkc:IsControler(1-tp) and chkc:IsNegatable() end
	local ct=Duel.GetMatchingGroupCount(s.filter,tp,LOCATION_MZONE,0,nil)
	if chk==0 then return ct>0 and Duel.IsExistingTarget(Card.IsNegatable,tp,0,LOCATION_ONFIELD,1,nil) end
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_NEGATE)
	local g=Duel.SelectTarget(tp,Card.IsNegatable,tp,0,LOCATION_ONFIELD,1,ct,nil)
	Duel.SetOperationInfo(0,CATEGORY_DISABLE,g,1,0,0)
	Duel.SetPossibleOperationInfo(0,CATEGORY_REMOVE,nil,1,tp,LOCATION_GRAVE)
	Duel.SetPossibleOperationInfo(0,CATEGORY_DESTROY,g,1,0,0)
end
function s.negop(e,tp,eg,ep,ev,re,r,rp)
	local g=Duel.GetTargetCards(e):Match(Card.IsFaceup,nil)
	if #g==0 then return end
	local neg_chk=false
	local c=e:GetHandler()
	for tc in g:Iter() do
		if tc:IsCanBeDisabledByEffect(e) then neg_chk=true end
		--Negate effects
		local e1=Effect.CreateEffect(c)
		e1:SetType(EFFECT_TYPE_SINGLE)
		e1:SetCode(EFFECT_DISABLE)
		e1:SetReset(RESETS_STANDARD_PHASE_END)
		tc:RegisterEffect(e1)
		local e2=e1:Clone()
		e2:SetCode(EFFECT_DISABLE_EFFECT)
		e2:SetValue(RESET_TURN_SET)
		tc:RegisterEffect(e2)
	end
	if not neg_chk then return end
	local rg=Duel.GetMatchingGroup(aux.AND(s.qpfilter,Card.IsAbleToRemove),tp,LOCATION_GRAVE,0,nil)
	if #rg==0 or not Duel.SelectYesNo(tp,aux.Stringid(id,1)) then return end
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_REMOVE)
	local srg=rg:Select(tp,1,1,nil)
	if #srg==0 then return end
	Duel.BreakEffect()
	if Duel.Remove(srg,POS_FACEUP,REASON_EFFECT)==0 then return end
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_DESTROY)
	local dg=g:Select(tp,1,1,nil)
	if #dg>0 then
		Duel.HintSelection(dg,true)
		Duel.Destroy(dg,REASON_EFFECT)
	end
end
```

</details>
<details>
<summary>YGOPro/MDPro3</summary>

```lua
--Scarlet Sign "Scarlet Meister"
--紅符「スカーレットマイスタ」
local s,id,o=GetID()
function s.initial_effect(c)
	aux.AddCodeList(c,11091144) --"Remilia the Scarlet Devil"
	--Negate cards up to the number of DARK Zombie monsters you control
	local e1=Effect.CreateEffect(c)
	e1:SetDescription(aux.Stringid(id,0))
	e1:SetCategory(CATEGORY_DISABLE+CATEGORY_REMOVE+CATEGORY_DESTROY+CATEGORY_GRAVE_ACTION)
	e1:SetType(EFFECT_TYPE_ACTIVATE)
	e1:SetProperty(EFFECT_FLAG_CARD_TARGET)
	e1:SetCode(EVENT_FREE_CHAIN)
	e1:SetHintTiming(0,TIMINGS_CHECK_MONSTER_E)
	e1:SetCountLimit(1,id,EFFECT_COUNT_CODE_OATH)
	e1:SetCondition(s.condition)
	e1:SetTarget(s.target)
	e1:SetOperation(s.activate)
	c:RegisterEffect(e1)
end
--e1 effect code
function s.cfilter(c)
	--"Remilia the Scarlet Devil"
	return c:IsFaceup() and c:IsCode(11091144)
end
function s.condition(e,tp,eg,ep,ev,re,r,rp)
	return Duel.IsExistingMatchingCard(s.cfilter,tp,LOCATION_ONFIELD,0,1,nil)
end
function s.filter(c)
	--DARK Zombie monster
	return c:IsFaceup() and c:IsAttribute(ATTRIBUTE_DARK) and c:IsRace(RACE_ZOMBIE)
end
function s.target(e,tp,eg,ep,ev,re,r,rp,chk,chkc)
	local ct=Duel.GetMatchingGroupCount(s.filter,tp,LOCATION_MZONE,0,nil)
	if chkc then return chkc:IsControler(1-tp) and chkc:IsOnField() and aux.NegateAnyFilter(chkc) end
	if chk==0 then return ct>0 and Duel.IsExistingTarget(aux.NegateAnyFilter,tp,0,LOCATION_ONFIELD,1,nil) end
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_DISABLE)
	local g=Duel.SelectTarget(tp,aux.NegateAnyFilter,tp,0,LOCATION_ONFIELD,1,ct,nil)
	Duel.SetOperationInfo(0,CATEGORY_DISABLE,g,g:GetCount(),0,0)
end
function s.rmfilter(c)
	--"Scarlet" Quick-Play Spell
	return c:IsSetCard(0x322) and c:IsType(TYPE_QUICKPLAY) and not c:IsCode(id) and c:IsAbleToRemove()
end
function s.activate(e,tp,eg,ep,ev,re,r,rp)
	local c=e:GetHandler()
	local g=Duel.GetChainInfo(0,CHAININFO_TARGET_CARDS):Filter(Card.IsFaceup,nil)
	if #g==0 then return end
	local tc=g:GetFirst()
	while tc do
		Duel.NegateRelatedChain(tc,RESET_TURN_SET)
		local e1=Effect.CreateEffect(c)
		e1:SetType(EFFECT_TYPE_SINGLE)
		e1:SetCode(EFFECT_DISABLE)
		e1:SetReset(RESET_EVENT+RESETS_STANDARD+RESET_PHASE+PHASE_END)
		tc:RegisterEffect(e1)
		local e2=Effect.CreateEffect(c)
		e2:SetType(EFFECT_TYPE_SINGLE)
		e2:SetCode(EFFECT_DISABLE_EFFECT)
		e2:SetValue(RESET_TURN_SET)
		e2:SetReset(RESET_EVENT+RESETS_STANDARD+RESET_PHASE+PHASE_END)
		tc:RegisterEffect(e2)
		if tc:IsType(TYPE_TRAPMONSTER) then
			local e3=Effect.CreateEffect(c)
			e3:SetType(EFFECT_TYPE_SINGLE)
			e3:SetCode(EFFECT_DISABLE_TRAPMONSTER)
			e3:SetReset(RESET_EVENT+RESETS_STANDARD+RESET_PHASE+PHASE_END)
			tc:RegisterEffect(e3)
		end
		tc=g:GetNext()
	end
	Duel.AdjustInstantly(c)
	if Duel.IsExistingMatchingCard(aux.NecroValleyFilter(s.rmfilter),tp,LOCATION_GRAVE,0,1,nil)
		and Duel.SelectYesNo(tp,aux.Stringid(id,1)) then
		Duel.BreakEffect()
		Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_REMOVE)
		local rg=Duel.SelectMatchingCard(tp,aux.NecroValleyFilter(s.rmfilter),tp,LOCATION_GRAVE,0,1,1,nil)
		local tg=g:Filter(Card.IsFaceup,nil)
		if #rg>0 and #tg>0 and Duel.Remove(rg,POS_FACEUP,REASON_EFFECT)>0 then
			Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_DESTROY)
			local sg=tg:Select(tp,1,1,nil)
			Duel.HintSelection(sg)
			Duel.Destroy(sg,REASON_EFFECT)
		end
	end
end
```

</details>

## Miscellaneous
### Artwork sources
- Standard artwork: [https://danbooru.donmai.us/posts/3759209](https://danbooru.donmai.us/posts/3759209)
- Alternate artwork 1: [https://www.pixiv.net/en/artworks/53998812](https://www.pixiv.net/en/artworks/53998812)