## General Information
### Card details
<p align="center"><b><u>Koakuma the Scarlet Assistant</u></b><br/>
<b>Japanese:</b> スカーレットアシスタント <ruby>小<rt>こ</rt></ruby><ruby>悪魔<rt>あくま</rt></ruby> &middot; <b>Base:</b> スカーレットアシスタント 小悪魔 &middot; <b>Kana:</b> スカーレットアシスタント こあくま &middot; <b>Rōmaji:</b> Sukāretto Ashisutanto Koakuma &middot; <b>Translated:</b> Scarlet Assistant Little Devil</p>
<p align="center"><img width="300" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/52362024.png">
<img width="300" src="https://i.imgur.com/6sq9Vx3.png"></p>
<table align="center">
<tbody>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Card_type">Card type</a></th><td><a href="https://yugipedia.com/wiki/Monster_Card">Monster</a></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Attribute">Attribute</a></th><td><a href="https://yugipedia.com/wiki/DARK">DARK</a> <img src="https://ms.yugipedia.com//d/de/DARK.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Type">Types</a</th><td><a href="https://yugipedia.com/wiki/Fiend">Fiend</a> / <a href="https://yugipedia.com/wiki/Tuner_monster">Tuner</a> / <a href="https://yugipedia.com/wiki/Effect_Monster">Effect</a></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Level">Level</a></th><td>4 <img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/ATK">ATK</a> / <a href="https://yugipedia.com/wiki/DEF">DEF</a></th><td>600 / 1600</td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Password">Password</a></th><td>52362024</td></tr>
<tr><th align="left">Effect types</th><td><a href="https://yugipedia.com/wiki/Unclassified_effect">Unclassified</a>, <a href="https://yugipedia.com/wiki/Condition">Condition</a>, <a href="https://yugipedia.com/wiki/Trigger_Effect">Trigger</a>, <a href="https://yugipedia.com/wiki/Condition">Condition</a></td></tr>
</tbody>
</table>

### Card effect
<details open>
<summary>English</summary>

> If you control a "Scarlet" monster other than "Koakuma the Scarlet Assistant", you can Special Summon this card (from your hand). You can only Special Summon "Koakuma the Scarlet Assistant" once per turn this way. If this card is banished: You can target 1 "Scarlet" Spell/Trap in your GY or banishment; place it on the bottom of the Deck, then draw 1 card. You can only use this effect of "Koakuma the Scarlet Assistant" once per turn.

</details>
<details>
<summary>Japanese</summary>

>このカード名の、①の方法による特殊召喚は１ターンに１度しかできず、②の効果はそれぞれ１ターンに１度しか使用できない。①：自分フィールドに「スカーレットアシスタント 小悪魔」以外の「スカーレット」モンスターが存在する場合、このカードは手札から特殊召喚できる。②：このカードが除外された場合、自分の墓地・除外状態の「スカーレット」魔法・罠カード１枚を対象として発動できる。そのカードをデッキの一番下に戻す。その後、自分は１枚ドローする。

</details>

### Gallery
<details>
<summary>English</summary>
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/0b5578222d9e95c52d3d386721f18e53e562ee6f/pics/52362024.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/0b5578222d9e95c52d3d386721f18e53e562ee6f/pics/52362025.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/0b5578222d9e95c52d3d386721f18e53e562ee6f/pics/52362026.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/0b5578222d9e95c52d3d386721f18e53e562ee6f/pics/52362027.png">
</details>

<details>
<summary>Japanese</summary>
<img width="150" src="https://i.imgur.com/6sq9Vx3.png">
<img width="150" src="https://i.imgur.com/TB2cAJE.png">
<img width="150" src="https://i.imgur.com/bL1lNXY.png">
<img width="150" src="https://i.imgur.com/vW9eSFl.png">
</details>

### Effect search categories
- Special Summon &middot; Back to hand

## Card script
<details>
<summary>EDOPro</summary>

```lua
--Koakuma the Scarlet Assistant
--スカーレットアシスタント 小悪魔
local s,id=GetID()
function s.initial_effect(c)
    --Special Summon from hand
    local e1=Effect.CreateEffect(c)
    e1:SetType(EFFECT_TYPE_FIELD)
    e1:SetCode(EFFECT_SPSUMMON_PROC)
    e1:SetProperty(EFFECT_FLAG_UNCOPYABLE)  
    e1:SetRange(LOCATION_HAND)
    e1:SetCountLimit(1,id,EFFECT_COUNT_CODE_OATH)
    e1:SetCondition(s.spcon)
    c:RegisterEffect(e1)
    --Place 1 "Scarlet" Spell/Trap from your GY or banishment on the bottom of the Deck, then draw 1 card
	local e2=Effect.CreateEffect(c)
	e2:SetDescription(aux.Stringid(id,0))
	e2:SetCategory(CATEGORY_TODECK+CATEGORY_DRAW)
	e2:SetType(EFFECT_TYPE_SINGLE+EFFECT_TYPE_TRIGGER_O)
	e2:SetProperty(EFFECT_FLAG_DELAY+EFFECT_FLAG_CARD_TARGET)
	e2:SetCode(EVENT_REMOVE)
	e2:SetCountLimit(1,{id,1})
	e2:SetTarget(s.tdtg)
	e2:SetOperation(s.tdop)
	c:RegisterEffect(e2)
end
s.listed_series={0x322}
--e1 effect code
function s.cfilter(c)
	--"Scarlet" monster, except this card
    return c:IsFaceup() and c:IsSetCard(0x322) and not c:IsCode(id)
end
function s.spcon(e,c)
    if c==nil then return true end
    return Duel.GetLocationCount(c:GetControler(),LOCATION_MZONE)>0
        and Duel.IsExistingMatchingCard(s.cfilter,c:GetControler(),LOCATION_MZONE,0,1,nil)
end
--e2 effect code
function s.tdfilter(c,e,tp)
	--"Scarlet" Spell/Trap
 	return  c:IsSetCard(0x322) and c:IsSpellTrap() and c:IsAbleToDeck()
end
function s.tdtg(e,tp,eg,ep,ev,re,r,rp,chk,chkc)
	if chkc then return chkc:IsLocation(LOCATION_GRAVE|LOCATION_REMOVED) and chkc:IsControler(tp) and s.tdfilter(chkc) end
	if chk==0 then return Duel.IsPlayerCanDraw(tp,1)
		and Duel.IsExistingTarget(s.tdfilter,tp,LOCATION_GRAVE|LOCATION_REMOVED,0,1,nil) end
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_TODECK)
	local g=Duel.SelectTarget(tp,s.tdfilter,tp,LOCATION_GRAVE|LOCATION_REMOVED,0,1,1,nil)
	Duel.SetOperationInfo(0,CATEGORY_TODECK,g,1,0,0)
	Duel.SetOperationInfo(0,CATEGORY_DRAW,nil,1,tp,0)
end
function s.tdop(e,tp,eg,ep,ev,re,r,rp)
	local tc=Duel.GetFirstTarget()
	if tc:IsRelateToEffect(e) and Duel.SendtoDeck(tc,nil,SEQ_DECKBOTTOM,REASON_EFFECT)>0
		and tc:IsLocation(LOCATION_DECK) and Duel.IsPlayerCanDraw(tp) then
		Duel.BreakEffect()
		Duel.Draw(tp,1,REASON_EFFECT)
	end
end
```

</details>
<details>
<summary>YGOPro/MDPro4</summary>

```lua
--Koakuma the Scarlet Assistant
--スカーレットアシスタント 小悪魔
local s,id,o=GetID()
function s.initial_effect(c)
	--Special Summon from hand
	local e1=Effect.CreateEffect(c)
	e1:SetType(EFFECT_TYPE_FIELD)
	e1:SetCode(EFFECT_SPSUMMON_PROC)
	e1:SetProperty(EFFECT_FLAG_UNCOPYABLE)  
	e1:SetRange(LOCATION_HAND)
	e1:SetCountLimit(1,id+EFFECT_COUNT_CODE_OATH)
	e1:SetCondition(s.spcon)
	c:RegisterEffect(e1)
    --Place 1 "Scarlet" Spell/Trap from your GY or banishment on the bottom of the Deck, then draw 1 card
	local e2=Effect.CreateEffect(c)
	e2:SetDescription(aux.Stringid(id,0))
	e2:SetCategory(CATEGORY_TODECK+CATEGORY_DRAW)
	e2:SetType(EFFECT_TYPE_SINGLE+EFFECT_TYPE_TRIGGER_O)
	e2:SetProperty(EFFECT_FLAG_DELAY+EFFECT_FLAG_CARD_TARGET)
	e2:SetCode(EVENT_REMOVE)
	e2:SetCountLimit(1,id+o)
	e2:SetTarget(s.tdtg)
	e2:SetOperation(s.tdop)
	c:RegisterEffect(e2)
end
--e1 effect code
function s.cfilter(c)
	--"Scarlet" monster, except this card
	return c:IsFaceup() and c:IsSetCard(0x322) and not c:IsCode(id)
end
function s.spcon(e,c)
	if c==nil then return true end
	return Duel.GetLocationCount(c:GetControler(),LOCATION_MZONE)>0
		and Duel.IsExistingMatchingCard(s.cfilter,c:GetControler(),LOCATION_MZONE,0,1,nil)
end
--e2 effect code
function s.tdfilter(c,e,tp)
	--"Scarlet" Spell/Trap
	return  c:IsSetCard(0x322) and c:IsType(TYPE_SPELL+TYPE_TRAP) and c:IsAbleToDeck()
end
function s.tdtg(e,tp,eg,ep,ev,re,r,rp,chk,chkc)
	if chkc then return chkc:IsLocation(LOCATION_GRAVE+LOCATION_REMOVED) and chkc:IsControler(tp) and s.tdfilter(chkc) end
	if chk==0 then return Duel.IsPlayerCanDraw(tp,1)
		and Duel.IsExistingTarget(s.tdfilter,tp,LOCATION_GRAVE+LOCATION_REMOVED,0,1,nil) end
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_TODECK)
	local g=Duel.SelectTarget(tp,s.tdfilter,tp,LOCATION_GRAVE+LOCATION_REMOVED,0,1,1,nil)
	Duel.SetOperationInfo(0,CATEGORY_TODECK,g,1,0,0)
	Duel.SetOperationInfo(0,CATEGORY_DRAW,nil,1,tp,0)
end
function s.tdop(e,tp,eg,ep,ev,re,r,rp)
	local tc=Duel.GetFirstTarget()
	if tc:IsRelateToEffect(e) and Duel.SendtoDeck(tc,nil,SEQ_DECKBOTTOM,REASON_EFFECT)>0
		and tc:IsLocation(LOCATION_DECK) and Duel.IsPlayerCanDraw(tp) then
		Duel.BreakEffect()
		Duel.Draw(tp,1,REASON_EFFECT)
	end
end
```

</details>

## Miscellaneous
### Artwork sources
- Standard artwork: [https://www.bilibili.com/h5/mall/digital-card/home?-Abrowser=live&act_id=105435
](https://www.bilibili.com/h5/mall/digital-card/home?-Abrowser=live&act_id=105435)
- Alternate artwork 1, including the Extended Art variant: [From the game: Touhou Lost Word](https://imgur.com/a/r4pGbE7)
- Alternate artwork 2: [https://x.com/i/status/1736295166443737372](https://x.com/i/status/1736295166443737372)

### Original version
<img width="300" src="https://i.imgur.com/IyDotef.png">