## General Information
### Card details
<p align="center"><b><u>Patchouli the Unmovable Scarlet Librarian</u></b><br/>
<b>Japanese:</b> <ruby>動<rt>うご</rt></ruby>かないスカーレット<ruby>司書<rt>ししょ</rt></ruby> パチュリー &middot; <b>Base:</b> 動かないスカーレット司書 パチュリー &middot; <b>Kana:</b> うごかないスカーレットししょ パチュリー &middot; <b>Rōmaji:</b> Ugokanai Sukāretto Shisho Pachurī &middot; <b>Translated:</b> Unmovable Scarlet Librarian Patchouli</p>
<p align="center"><img width="300" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/44386465.png">
<img width="300" src="https://i.imgur.com/ZxrTpxH.png"></p>
<table align="center">
<tbody>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Card_type">Card type</a></th><td><a href="https://yugipedia.com/wiki/Monster_Card">Monster</a></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Attribute">Attribute</a></th><td><a href="https://yugipedia.com/wiki/DARK">DARK</a> <img src="https://ms.yugipedia.com//d/de/DARK.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Type">Types</a</th><td><a href="https://yugipedia.com/wiki/Spellcaster">Spellcaster</a> / <a href="https://yugipedia.com/wiki/Link_Monster">Link</a> / <a href="https://yugipedia.com/wiki/Effect_Monster">Effect</a></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Link_Arrow">Link Arrows</a></th><td><img src="https://ms.yugipedia.com//f/f9/LM-BottomLeft.png" width="18"><img src="https://ms.yugipedia.com//f/f0/LM-TopRight.png" width="18"> Bottom-Left, Top-Right</td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/ATK">ATK</a> / <a href="https://yugipedia.com/wiki/Link_Rating">LINK</a></th><td>1600 / 2</td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Password">Password</a></th><td>44386465</td></tr>
<tr><th align="left">Effect types</th><td><a href="https://yugipedia.com/wiki/Continuous_Effect">Continuous</a>, <a href="https://yugipedia.com/wiki/Ignition_Effect">Ignition</a>, <a href="https://yugipedia.com/wiki/Condition">Condition</a></td></tr>
</tbody>
</table>

### Card effect
<details open>
<summary>English</summary>

> 2 DARK monsters, including a "Scarlet" monster<br/>
Cannot be destroyed by card effects while it points to a DARK monster. You can target 1 "Scarlet" Spell/Trap in your GY or banishment; shuffle it into the Deck, then you can Special Summon 1 DARK monster from your GY or banishment. You can only use this effect of "Patchouli the Unmovable Scarlet Librarian" once per turn.

</details>
<details>
<summary>Japanese</summary>

> 「スカーレット」モンスターを含む闇属性モンスター２体<br/>
このカード名の②の効果は１ターンに１度しか使用できない。①：このカードのリンク先に「スカーレット」モンスターが存在する限り、このカードは効果では破壊されない。②：自分の墓地・除外状態の「スカーレット」魔法・罠カード１体を対象として発動できる。そのモンスターをデッキに戻す。その後、自分の墓地・除外状態から闇属性モンスター１体を特殊召喚できる。

</details>

### Gallery
<details>
<summary>English</summary>
<br/>
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/44386465.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/44386466.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/44386467.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/44386468.png">
</details>

<details>
<summary>Japanese</summary>
<br/>
<img width="150" src="https://i.imgur.com/ZxrTpxH.png">
<img width="150" src="https://i.imgur.com/Uksf6nr.png">
<img width="150" src="https://i.imgur.com/3DdDsm0.png">
<img width="150" src="https://i.imgur.com/pZg3Pmb.png">
</details>

### Effect search categories
- Send to Deck &middot; Special Summon
## Card script
<details>
<summary>EDOPro</summary>

```lua
--Patchouli the Unmovable Scarlet Librarian
--動けないスカーレット司書 パチュリー
local s,id=GetID()
function s.initial_effect(c)
	c:EnableReviveLimit()
	--Link Materials: 2 DARK monsters, including a "Scarlet" monster
	Link.AddProcedure(c,aux.FilterBoolFunctionEx(Card.IsAttribute,ATTRIBUTE_DARK),2,nil,s.matcheck)
    --Cannot be destroyed by card effects
	local e1=Effect.CreateEffect(c)
	e1:SetType(EFFECT_TYPE_SINGLE)
	e1:SetProperty(EFFECT_FLAG_SINGLE_RANGE)
	e1:SetRange(LOCATION_MZONE)
	e1:SetCode(EFFECT_INDESTRUCTABLE_EFFECT)
	e1:SetCondition(s.incon)
	e1:SetValue(1)
	c:RegisterEffect(e1)
    --Shuffle 1 "Scarlet" Spell/Trap from your GY or banishment into the Deck, then you can Special Summon 1 DARK monster from your GY or banishment
	local e2=Effect.CreateEffect(c)
	e2:SetDescription(aux.Stringid(id,0))
	e2:SetCategory(CATEGORY_TODECK+CATEGORY_SPECIAL_SUMMON)
	e2:SetType(EFFECT_TYPE_IGNITION)
	e2:SetProperty(EFFECT_FLAG_CARD_TARGET)
	e2:SetRange(LOCATION_MZONE)
	e2:SetCountLimit(1,id)
	e2:SetTarget(s.tdtg)
	e2:SetOperation(s.tdop)
	c:RegisterEffect(e2)
end
s.listed_series={0x322}
--Material filter
function s.matcheck(g,lc,sumtype,tp)
	return g:IsExists(Card.IsSetCard,1,nil,0x322,lc,sumtype,tp)
end
--e1 effect code
function s.incon(e)
	return e:GetHandler():GetLinkedGroupCount()>0 
	and e:GetHandler():GetLinkedGroup():IsExists(aux.FaceupFilter(Card.IsAttribute,ATTRIBUTE_DARK),1,nil)
end
--e2 effect code
function s.tdfilter(c)
	--"Scarlet" Spell/Trap
	return c:IsFaceup() and c:IsSetCard(0x322) and c:IsSpellTrap() and c:IsAbleToDeck()
end
function s.tdtg(e,tp,eg,ep,ev,re,r,rp,chk,chkc)
	if chkc then return chkc:IsControler(tp) and chkc:IsLocation(LOCATION_GRAVE|LOCATION_REMOVED) and s.tdfilter(chkc) end
	if chk==0 then return Duel.IsExistingTarget(s.tdfilter,tp,LOCATION_GRAVE|LOCATION_REMOVED,0,1,1,nil) end
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_TODECK)
	local g=Duel.SelectTarget(tp,s.tdfilter,tp,LOCATION_GRAVE|LOCATION_REMOVED,0,1,1,nil)
	Duel.SetOperationInfo(0,CATEGORY_TODECK,g,#g,0,0)
	Duel.SetPossibleOperationInfo(0,CATEGORY_SPECIAL_SUMMON,nil,1,tp,LOCATION_GRAVE|LOCATION_REMOVED)
end
function s.filter(c,e,tp)
	--DARK monster
	return c:IsAttribute(ATTRIBUTE_DARK) and c:IsFaceup() and c:IsCanBeSpecialSummoned(e,0,tp,false,false)
end
function s.tdop(e,tp,eg,ep,ev,re,r,rp)
	local tc=Duel.GetFirstTarget()
	if tc:IsRelateToEffect(e) and Duel.SendtoDeck(tc,nil,SEQ_DECKSHUFFLE,REASON_EFFECT)>0
		and tc:IsLocation(LOCATION_DECK) and Duel.GetLocationCount(tp,LOCATION_MZONE)>0
		and Duel.IsExistingMatchingCard(s.filter,tp,LOCATION_GRAVE|LOCATION_REMOVED,0,1,nil,e,tp)
		and Duel.SelectYesNo(tp,aux.Stringid(id,1)) then
		Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_SPSUMMON)
		local sg=Duel.SelectMatchingCard(tp,s.filter,tp,LOCATION_GRAVE|LOCATION_REMOVED,0,1,1,nil,e,tp)
		if #sg>0 then
			Duel.BreakEffect()
			Duel.SpecialSummon(sg,0,tp,tp,false,false,POS_FACEUP)
		end
	end
end
```

</details>
<details>
<summary>YGOPro/MDPro3</summary>

```lua
--Patchouli the Unmovable Scarlet Librarian
--動けないスカーレット司書 パチュリー
local s,id,o=GetID()
function s.initial_effect(c)
	c:EnableReviveLimit()
	--Link Materials: 2 DARK monsters, including a "Scarlet" monster
	aux.AddLinkProcedure(c,aux.FilterBoolFunction(Card.IsLinkAttribute,ATTRIBUTE_DARK),2,2,s.lcheck)
	--Cannot be destroyed by card effects
	local e1=Effect.CreateEffect(c)
	e1:SetType(EFFECT_TYPE_SINGLE)
	e1:SetProperty(EFFECT_FLAG_SINGLE_RANGE)
	e1:SetRange(LOCATION_MZONE)
	e1:SetCode(EFFECT_INDESTRUCTABLE_EFFECT)
	e1:SetCondition(s.indcon)
	e1:SetValue(1)
	c:RegisterEffect(e1)
    --Shuffle 1 "Scarlet" Spell/Trap from your GY or banishment into the Deck, then you can Special Summon 1 DARK monster from your GY or banishment
	local e2=Effect.CreateEffect(c)
	e2:SetDescription(aux.Stringid(id,0))
	e2:SetCategory(CATEGORY_TODECK+CATEGORY_SPECIAL_SUMMON)
	e2:SetType(EFFECT_TYPE_IGNITION)
	e2:SetProperty(EFFECT_FLAG_CARD_TARGET)
	e2:SetRange(LOCATION_MZONE)
	e2:SetCountLimit(1,id)
	e2:SetTarget(s.tdtg)
	e2:SetOperation(s.tdop)
	c:RegisterEffect(e2) 
end
--Material filter
function s.lcheck(g)
	return g:IsExists(Card.IsLinkSetCard,1,nil,0x322)
end
function s.lkfilter(c)
	return c:IsFaceup() and c:IsAttribute(ATTRIBUTE_DARK)
end
--e1 effect code
function s.indcon(e)
	return e:GetHandler():GetLinkedGroup():IsExists(s.lkfilter,1,nil)
end
--e2 effect code
function s.tdfilter(c)
	--"Scarlet" Spell/Trap
	return c:IsFaceup() and c:IsSetCard(0x322) and c:IsType(TYPE_SPELL+TYPE_TRAP) and c:IsAbleToDeck()
end
function s.tdtg(e,tp,eg,ep,ev,re,r,rp,chk,chkc)
	if chkc then return chkc:IsLocation(LOCATION_GRAVE+LOCATION_REMOVED) and chkc:IsControler(tp) and s.tdfilter(chkc) end
	if chk==0 then return Duel.IsExistingTarget(s.tdfilter,tp,LOCATION_GRAVE+LOCATION_REMOVED,0,1,nil) end
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_TODECK)
	local g=Duel.SelectTarget(tp,s.tdfilter,tp,LOCATION_GRAVE+LOCATION_REMOVED,0,1,1,nil)
	Duel.SetOperationInfo(0,CATEGORY_TODECK,g,1,0,0)
end
function s.spfilter(c,e,tp)
	--DARK monster
	return c:IsAttribute(ATTRIBUTE_DARK) and c:IsFaceup() and c:IsCanBeSpecialSummoned(e,0,tp,false,false)
end
function s.tdop(e,tp,eg,ep,ev,re,r,rp)
	local tc=Duel.GetFirstTarget()
	if tc:IsRelateToEffect(e) and Duel.SendtoDeck(tc,nil,SEQ_DECKSHUFFLE,REASON_EFFECT)~=0 and tc:IsLocation(LOCATION_DECK+LOCATION_EXTRA) then
		local g=Duel.GetMatchingGroup(aux.NecroValleyFilter(s.spfilter),tp,LOCATION_GRAVE+LOCATION_REMOVED,0,nil,e,tp)
		if g:GetCount()>0 and Duel.GetLocationCount(tp,LOCATION_MZONE)>0
			and Duel.SelectYesNo(tp,aux.Stringid(id,1)) then
			Duel.BreakEffect()
			Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_SPSUMMON)
			local sc=g:Select(tp,1,1,nil)
			Duel.SpecialSummon(sc,0,tp,tp,false,false,POS_FACEUP)
		end
	end
end

```

</details>

## Miscellaneous
### Artwork sources
- Standard artwork: [https://www.pixiv.net/en/artworks/89825744](https://www.pixiv.net/en/artworks/89825744)
- Alternate artwork 1: [https://www.pixiv.net/en/artworks/110011602](https://www.pixiv.net/en/artworks/110011602)
- Alternate artwork 2, including the Extended Art variant: [From: Touhou Gensou Eclipse](https://danbooru.donmai.us/posts/8865722)

### Original version
<img width="300" src="https://i.imgur.com/0Johq38.png">