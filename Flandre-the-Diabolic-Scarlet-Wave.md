## General Information
### Card details
<p align="center"><b><u>Flandre the Diabolic Scarlet Wave</u></b><br/>
<b>Japanese:</b> <ruby>恐<rt>おそ</rt></ruby>ろしいのスカーレット<ruby>波動<rt>はどう</rt></ruby> フランドール &middot; <b>Base:</b> 恐ろしいのスカーレット波動 フランドール &middot; <b>Kana:</b> おそろしいのスカーレットはどう フランドール <b>Rōmaji:</b> Osoroshī no Sukāretto Hadō Furandōru &middot; <b>Translated:</b> Diabolic Scarlet Wave Flandre</p>
<p align="center"><img width="300" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/28071816.png">
<img width="300" src="https://i.imgur.com/0Bxnamk.png"></p>
<table align="center">
<tbody>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Card_type">Card type</a></th><td><a href="https://yugipedia.com/wiki/Monster_Card">Monster</a></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Attribute">Attribute</a></th><td><a href="https://yugipedia.com/wiki/DARK">DARK</a> <img src="https://ms.yugipedia.com//d/de/DARK.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Type">Types</a</th><td><a href="https://yugipedia.com/wiki/Zombie">Zombie</a> / <a href="https://yugipedia.com/wiki/Effect_Monster">Effect</a></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Level">Level</a></th><td>8 <img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/ATK">ATK</a> / <a href="https://yugipedia.com/wiki/DEF">DEF</a></th><td>3000 / 600</td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Password">Password</a></th><td>28071816</td></tr>
<tr><th align="left">Effect types</th><td><a href="https://yugipedia.com/wiki/Continuous_Effect">Continuous</a>, <a href="https://yugipedia.com/wiki/Condition">Condition</a>, <a href="https://yugipedia.com/wiki/Trigger_Effect">Trigger</a>, <a href="https://yugipedia.com/wiki/Quick_Effect">Quick</a></td></tr>
</tbody>
</table>

### Card effect
<details open>
<summary>English</summary>

> This card's name becomes "Flandre the Scarlet Devil's Sister" while on the field. You can only use each of the following effects of "Flandre the Diabolic Scarlet Wave" once per turn, and can only activate them while "Remilia the Scarlet Devil" is on your field or in your GY. If a monster(s) you control is destroyed by battle or card effect: You can Special Summon this card from the GY (if it was there when the monster was destroyed) or hand (even if not). During the Main Phase (Quick Effect): You can place 1 "Scarlet" Quick-Play Spell from your hand or banishment on the bottom of the Deck; destroy 1 monster your opponent controls.

</details>
<details>
<summary>Japanese</summary>

> このカード名の①③の効果はそれぞれ１ターンに１度しか使用できない、自分のフィールドか墓地に「スカーレット悪魔 レミリア」が存在する場合にしか発動できない。①：このカードが手札・墓地に存在し、自分フィールドのモンスターが戦闘・効果で破壊された場合に発動できる。このカードを特殊召喚する。②：このカードはモンスターゾーンに存在する限り、カード名を「スカーレット悪魔の妹 フランドール」として扱う。③：自分・相手のメインフェイズに、手札・除外状態から「スカーレット」速攻魔法カード１枚をデッキの一番下に戻して発動できる。相手フィールドのモンスター１体を破壊し。

</details>

### Gallery
<details>
<summary>English</summary>
<br/>
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/0b5578222d9e95c52d3d386721f18e53e562ee6f/pics/28071816.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/0b5578222d9e95c52d3d386721f18e53e562ee6f/pics/28071817.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/0b5578222d9e95c52d3d386721f18e53e562ee6f/pics/28071818.png">
</details>

<details>
<summary>Japanese</summary>
<br/>
<img width="150" src="https://i.imgur.com/0Bxnamk.png">
<img width="150" src="https://i.imgur.com/oIrDPv5.png">
<img width="150" src="https://i.imgur.com/cQ3Bw6p.png">
</details>

### Effect search categories
- Destroy Monster &middot; Special Summon

## Card script
<details>
<summary>EDOPro</summary>

```lua
--Flandre the Diabolic Scarlet Wave
--恐ろしいのスカーレット波動 フランドール
local s,id=GetID()
function s.initial_effect(c)
	--This card's name becomes "Flandre the Scarlet Devil's Sister" while on the field
	local e1=Effect.CreateEffect(c)
	e1:SetType(EFFECT_TYPE_SINGLE)
	e1:SetProperty(EFFECT_FLAG_SINGLE_RANGE)
	e1:SetCode(EFFECT_CHANGE_CODE)
	e1:SetRange(LOCATION_MZONE)
	e1:SetValue(89155913)
	c:RegisterEffect(e1)
    --Special Summon this card from the GY or hand
    local e2=Effect.CreateEffect(c)
    e2:SetDescription(aux.Stringid(id,0))
    e2:SetCategory(CATEGORY_SPECIAL_SUMMON)
    e2:SetType(EFFECT_TYPE_FIELD+EFFECT_TYPE_TRIGGER_O)
    e2:SetCode(EVENT_DESTROYED)
    e2:SetProperty(EFFECT_FLAG_DELAY+EFFECT_FLAG_DAMAGE_STEP)
    e2:SetRange(LOCATION_HAND|LOCATION_GRAVE)
    e2:SetCountLimit(1,id)
    e2:SetCondition(s.spcon)
    e2:SetTarget(s.sptg)
    e2:SetOperation(s.spop)
    c:RegisterEffect(e2)
    --Destroy 1 monster your opponent controls
    local e3=Effect.CreateEffect(c)
    e3:SetDescription(aux.Stringid(id,1))
    e3:SetCategory(CATEGORY_DESTROY)
    e3:SetType(EFFECT_TYPE_QUICK_O)
    e3:SetCode(EVENT_FREE_CHAIN)
    e3:SetRange(LOCATION_MZONE)
    e3:SetHintTiming(0,TIMINGS_CHECK_MONSTER|TIMING_MAIN_END)
    e3:SetCountLimit(1,{id,1})
    e3:SetCondition(s.descon)
    e3:SetCost(s.descost)
    e3:SetTarget(s.destg)
    e3:SetOperation(s.desop)
    c:RegisterEffect(e3)
end
s.listed_names={89155913,11091144} --"Flandre the Scarlet Devil's Sister", "Remilia the Scarlet Devil"
s.listed_series={0x322}
function s.cfilter(c)
    --"Remilia the Scarlet Devil"
    return (c:IsFaceup() or c:IsLocation(LOCATION_GRAVE)) and c:IsCode(11091144)
end
function s.condition(e,tp,eg,ep,ev,re,r,rp)
    return Duel.IsExistingMatchingCard(s.cfilter,tp,LOCATION_ONFIELD+LOCATION_GRAVE,0,1,nil)
end
--e2 effect code
function s.spfilter(c,tp)
    return c:IsReason(REASON_BATTLE|REASON_EFFECT) 
        and c:GetPreviousControler()==tp and c:IsPreviousLocation(LOCATION_MZONE)
end
function s.spcon(e,tp,eg,ep,ev,re,r,rp)
    local c=e:GetHandler()
    return s.condition(e,tp,eg,ep,ev,re,r,rp) and eg:IsExists(s.spfilter,1,nil,tp) and (not eg:IsContains(c) or c:IsLocation(LOCATION_HAND))
end
function s.sptg(e,tp,eg,ep,ev,re,r,rp,chk)
    local c=e:GetHandler()
    if chk==0 then return Duel.GetLocationCount(tp,LOCATION_MZONE)>0 and c:IsCanBeSpecialSummoned(e,0,tp,false,false) end
    Duel.SetOperationInfo(0,CATEGORY_SPECIAL_SUMMON,c,1,0,0)
end
function s.spop(e,tp,eg,ep,ev,re,r,rp)
    local c=e:GetHandler()
    if c:IsRelateToEffect(e) then
        Duel.SpecialSummon(c,0,tp,tp,false,false,POS_FACEUP)
    end
end
--e3 effect code
function s.descon(e,tp,eg,ep,ev,re,r,rp)
    return Duel.IsMainPhase() and s.condition(e,tp,eg,ep,ev,re,r,rp)
end
function s.desfilter(c)
    --"Scarlet" Quick-Play Spell
    return c:IsSetCard(0x322) and c:IsQuickPlaySpell() and c:IsAbleToDeckAsCost()
end
function s.descost(e,tp,eg,ep,ev,re,r,rp,chk)
    if chk==0 then return Duel.IsExistingMatchingCard(s.desfilter,tp,LOCATION_HAND|LOCATION_REMOVED,0,1,nil) end
    Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_TODECK)
    local g=Duel.SelectMatchingCard(tp,s.desfilter,tp,LOCATION_HAND|LOCATION_REMOVED,0,1,1,nil)
    Duel.ConfirmCards(1-tp,g)
    Duel.SendtoDeck(g,nil,SEQ_DECKBOTTOM,REASON_COST)
end
function s.destg(e,tp,eg,ep,ev,re,r,rp,chk)
    local c=e:GetHandler()
    if chk==0 then return Duel.IsExistingMatchingCard(aux.TRUE,tp,0,LOCATION_MZONE,1,nil) end
    local g=Duel.GetMatchingGroup(aux.TRUE,tp,0,LOCATION_MZONE,nil)
    Duel.SetOperationInfo(0,CATEGORY_DESTROY,g,1,0,0)
end
function s.desop(e,tp,eg,ep,ev,re,r,rp)
    Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_DESTROY)
    local g=Duel.SelectMatchingCard(tp,aux.TRUE,tp,0,LOCATION_MZONE,1,1,nil)
    if g:GetCount()>0 then
        Duel.Destroy(g,REASON_EFFECT)
    end
end
```

</details>
<details>
<summary>YGOPro/MDPro3</summary>

```lua
--Flandre the Diabolic Scarlet Wave
--恐ろしいのスカーレット波動 フランドール
local s,id,o=GetID()
function s.initial_effect(c)
	aux.AddCodeList(c,89155913,11091144) --"Flandre the Scarlet Devil's Sister", "Remilia the Scarlet Devil"
	--This card's name becomes "Flandre the Scarlet Devil's Sister" while on the field
	aux.EnableChangeCode(c,89155913,LOCATION_MZONE)
	--Special Summon this card from the GY or hand
	local e2=Effect.CreateEffect(c)
	e2:SetDescription(aux.Stringid(id,0))
	e2:SetCategory(CATEGORY_SPECIAL_SUMMON)
	e2:SetType(EFFECT_TYPE_FIELD+EFFECT_TYPE_TRIGGER_O)
	e2:SetCode(EVENT_DESTROYED)
	e2:SetProperty(EFFECT_FLAG_DELAY+EFFECT_FLAG_DAMAGE_STEP)
	e2:SetRange(LOCATION_HAND+LOCATION_GRAVE)
	e2:SetCountLimit(1,id)
	e2:SetCondition(s.spcon)
	e2:SetTarget(s.sptg)
	e2:SetOperation(s.spop)
	c:RegisterEffect(e2)
	--Destroy 1 monster your opponent controls
	local e3=Effect.CreateEffect(c)
	e3:SetDescription(aux.Stringid(id,1))
	e3:SetCategory(CATEGORY_DESTROY)
	e3:SetType(EFFECT_TYPE_QUICK_O)
	e3:SetCode(EVENT_FREE_CHAIN)
	e3:SetRange(LOCATION_MZONE)
	e3:SetHintTiming(0,TIMINGS_CHECK_MONSTER+TIMING_MAIN_END)
	e3:SetCountLimit(1,id+o)
	e3:SetCondition(s.descon)
	e3:SetCost(s.descost)
	e3:SetTarget(s.destg)
	e3:SetOperation(s.desop)
	c:RegisterEffect(e3)
end
function s.cfilter(c)
    --"Remilia the Scarlet Devil"
	return (c:IsFaceup() or c:IsLocation(LOCATION_GRAVE)) and c:IsCode(11091144)
end
function s.condition(e,tp,eg,ep,ev,re,r,rp)
	return Duel.IsExistingMatchingCard(s.cfilter,tp,LOCATION_ONFIELD+LOCATION_GRAVE,0,1,nil)
end
--e2 effect code
function s.spfilter(c,tp)
	return c:IsReason(REASON_BATTLE+REASON_EFFECT)
		and c:IsPreviousControler(tp) and c:IsPreviousLocation(LOCATION_MZONE)
end
function s.spcon(e,tp,eg,ep,ev,re,r,rp)
	local c=e:GetHandler()
	return s.condition(e,tp,eg,ep,ev,re,r,rp) and eg:IsExists(s.spfilter,1,nil,tp) and (not eg:IsContains(c) or c:IsLocation(LOCATION_HAND))
end
function s.sptg(e,tp,eg,ep,ev,re,r,rp,chk)
	local c=e:GetHandler()
	if chk==0 then return Duel.GetLocationCount(tp,LOCATION_MZONE)>0 and c:IsCanBeSpecialSummoned(e,0,tp,false,false) end
	Duel.SetOperationInfo(0,CATEGORY_SPECIAL_SUMMON,c,1,0,0)
end
function s.spop(e,tp,eg,ep,ev,re,r,rp)
	local c=e:GetHandler()
	if c:IsRelateToEffect(e) then
		Duel.SpecialSummon(c,0,tp,tp,false,false,POS_FACEUP)
	end
end
--e3 effect code
function s.descon(e,tp,eg,ep,ev,re,r,rp)
	local ph=Duel.GetCurrentPhase()
	return ph==PHASE_MAIN1 or ph==PHASE_MAIN2 and s.condition(e,tp,eg,ep,ev,re,r,rp)
end
function s.desfilter(c)
    --"Scarlet" Quick-Play Spell
	return c:IsSetCard(0x322) and c:IsType(TYPE_QUICKPLAY) and c:IsAbleToDeckAsCost()
end
function s.descost(e,tp,eg,ep,ev,re,r,rp,chk)
	if chk==0 then return Duel.IsExistingMatchingCard(s.desfilter,tp,LOCATION_HAND+LOCATION_REMOVED,0,1,nil) end
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_TODECK)
	local g=Duel.SelectMatchingCard(tp,s.desfilter,tp,LOCATION_HAND+LOCATION_REMOVED,0,1,1,nil)
	Duel.ConfirmCards(1-tp,g)
	Duel.SendtoDeck(g,nil,SEQ_DECKBOTTOM,REASON_COST)
end
function s.destg(e,tp,eg,ep,ev,re,r,rp,chk)
	local c=e:GetHandler()
	if chk==0 then return Duel.IsExistingMatchingCard(aux.TRUE,tp,0,LOCATION_MZONE,1,nil) end
	local g=Duel.GetMatchingGroup(aux.TRUE,tp,0,LOCATION_MZONE,nil)
	Duel.SetOperationInfo(0,CATEGORY_DESTROY,g,1,0,0)
end
function s.desop(e,tp,eg,ep,ev,re,r,rp)
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_DESTROY)
	local g=Duel.SelectMatchingCard(tp,aux.TRUE,tp,0,LOCATION_MZONE,1,1,nil)
	if g:GetCount()>0 then
		Duel.Destroy(g,REASON_EFFECT)
	end
end
```

</details>

## Miscellaneous
### Artwork sources
- Standard artwork: [https://www.pixiv.net/en/artworks/109626478](https://www.pixiv.net/en/artworks/109626478)
- Alternate artwork 1, including the Extended Art variant: [From: Touhou Gensou Eclipse](https://danbooru.donmai.us/posts/8774177)

### Original version
<img width="300" src="https://i.imgur.com/ltoQbbY.png">