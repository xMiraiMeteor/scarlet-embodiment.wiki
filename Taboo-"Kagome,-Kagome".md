## General Information
### Card details
<p align="center"><b><u>Taboo "Kagome, Kagome"</u></b><br/>
<b>Japanese:</b> <ruby>禁忌<rt>きんき</rt></ruby>「カゴメカゴメ」 &middot; <b>Base:</b> 禁忌「カゴメカゴメ」 &middot; <b>Kana:</b> きんき「カゴメカゴメ」 &middot; <b>Rōmaji:</b> Kinki "Kagomekagome" &middot; <b>Translated:</b> Taboo "Kagome, Kagome"</p>
<p align="center"><img width="300" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/77903043.png">
<img width="300" src="https://i.imgur.com/U9pvK4G.png"></p>
<table align="center">
<tbody>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Card_type">Card type</a></th><td><a href="https://yugipedia.com/wiki/Spell_Card">Spell</a> <img src="https://ms.yugipedia.com//0/09/SPELL.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Property">Property</a></th><td><a href="https://yugipedia.com/wiki/Quick-Play_Spell_Card">Quick-Play</a> <img src="https://ms.yugipedia.com//0/05/Quick-Play.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Password">Password</a></th><td>77903043</td></tr>
<tr><th align="left">Effect types</th><td><a href="https://yugipedia.com/wiki/Condition">Condition</a>, <a href="https://yugipedia.com/wiki/Effect">Effect</a>, <a href="https://yugipedia.com/wiki/Ignition-like_Effect">Ignition-like</a>, <a href="https://yugipedia.com/wiki/Condition">Condition</a></td></tr>
</tbody>
</table>

### Card effect
<details open>
<summary>English</summary>

> (This card is always treated as a "Scarlet" card.)<br/>
If you control "Flandre the Scarlet Devil's Sister": Target up to 2 monsters your opponent controls; return them to the hand, then you can destroy 1 random card in your opponent's hand. You can banish this card from your GY, then target 1 monster your opponent controls; it loses 600 ATK for each "Scarlet" monster you currently control. You can only use each effect of "Taboo "Kagome, Kagome"" once per turn.

</details>
<details>
<summary>Japanese</summary>

> このカードはルール上「スカーレット」カードとしても扱う。このカード名の①②の効果はそれぞれ１ターンに１度しか使用できない。①：自分フィールドに「スカーレット悪魔の{妹|いもうと}フランドール」が存在する場合に発動できる。相手フィールドのモンスターを２体まで対象として発動できる。そのカードを持ち主の手札に戻す。その後、相手の手札をランダムに１枚選んで破壊する。②：墓地のこのカードを除外し、相手フィールドのモンスター１体を対象として発動できる。自分フィールドの「スカーレット」モンスターの数×６００ダウンする。

</details>

### Effect search categories
- Destroy Hand &middot; Send to Hand &middot; Change ATK/DEF

## Card script
<details>
<summary>EDOPro</summary>

```lua
--Taboo "Kagome, Kagome"
--禁忌「カゴメカゴメ」
local s,id=GetID()
function s.initial_effect(c)
	--Return up to 2 monsters your opponent controls to the hand, then destroy 1 random card from their hand
    local e1=Effect.CreateEffect(c)
	e1:SetCategory(CATEGORY_TOHAND+CATEGORY_DESTROY)
	e1:SetType(EFFECT_TYPE_ACTIVATE)
	e1:SetProperty(EFFECT_FLAG_CARD_TARGET)
	e1:SetCode(EVENT_FREE_CHAIN)
	e1:SetHintTiming(0,TIMINGS_CHECK_MONSTER_E)
	e1:SetCountLimit(1,id)
	e1:SetCondition(s.descon)
	e1:SetTarget(s.destg)
	e1:SetOperation(s.desop)
	c:RegisterEffect(e1)
	--1 opponent's monster loses 600 ATK for each "Scarlet" monster you currently control
	local e2=Effect.CreateEffect(c)
	e2:SetCategory(CATEGORY_ATKCHANGE)
	e2:SetType(EFFECT_TYPE_IGNITION)
	e2:SetProperty(EFFECT_FLAG_CARD_TARGET)
	e2:SetRange(LOCATION_GRAVE)
	e2:SetCountLimit(1,{id,1})
    e2:SetCost(Cost.SelfBanish)
	e2:SetTarget(s.atktg)
	e2:SetOperation(s.atkop)
	c:RegisterEffect(e2)
end
s.listed_names={89155913} --"Flandre the Scarlet Devil's Sister"
s.listed_series={0x322}
--e1 effect code
function s.cfilter(c)
	--"Flandre the Scarlet Devil's Sister"
	return c:IsFaceup() and c:IsCode(89155913)
end
function s.descon(e,tp,eg,ep,ev,re,r,rp)
	return Duel.IsExistingMatchingCard(s.cfilter,tp,LOCATION_ONFIELD,0,1,nil)
end
function s.destg(e,tp,eg,ep,ev,re,r,rp,chk,chkc)
	if chkc then return chkc:IsLocation(LOCATION_MZONE) and chkc:IsAbleToHand() end
	if chk==0 then return Duel.IsExistingTarget(Card.IsAbleToHand,tp,0,LOCATION_MZONE,1,nil) end
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_RTOHAND)
	local g=Duel.SelectTarget(tp,Card.IsAbleToHand,tp,0,LOCATION_MZONE,1,2,nil)
	Duel.SetOperationInfo(0,CATEGORY_TOHAND,g,#g,0,0)
	Duel.SetPossibleOperationInfo(0,CATEGORY_DESTROY,nil,1,1-tp,LOCATION_HAND)
end
function s.desop(e,tp,eg,ep,ev,re,r,rp)
	local tg=Duel.GetChainInfo(0,CHAININFO_TARGET_CARDS):Filter(Card.IsRelateToEffect,nil,e)
	if tg:GetCount()>0 and Duel.SendtoHand(tg,nil,REASON_EFFECT)~=0 and tg:IsExists(Card.IsLocation,1,nil,LOCATION_HAND) then
        if Duel.GetFieldGroupCount(tp,0,LOCATION_HAND)>0 and Duel.SelectYesNo(tp,aux.Stringid(id,0)) then
	        local g=Duel.GetFieldGroup(tp,0,LOCATION_HAND)
	        local sg=g:RandomSelect(tp,1)
	        Duel.Destroy(sg,REASON_EFFECT)
        end
	end
end
--e2 effect code
function s.atkfilter(c)
	--"Scarlet" monster
	return c:IsSetCard(0x322) and c:IsFaceup()
end
function s.atktg(e,tp,eg,ep,ev,re,r,rp,chk,chkc)
	if chkc then return chkc:IsLocation(LOCATION_MZONE) and chkc:IsControler(1-tp) and chkc:IsFaceup() end
	if chk==0 then return Duel.IsExistingTarget(Card.IsFaceup,tp,0,LOCATION_MZONE,1,nil)
		and Duel.IsExistingMatchingCard(s.atkfilter,tp,LOCATION_MZONE,0,1,nil) end
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_FACEUP)
	Duel.SelectTarget(tp,Card.IsFaceup,tp,0,LOCATION_MZONE,1,1,nil)
end
function s.atkop(e,tp,eg,ep,ev,re,r,rp)
	local c=e:GetHandler()
	local tc=Duel.GetFirstTarget()
	if tc:IsFaceup() and tc:IsRelateToEffect(e) then
		local atkval=Duel.GetMatchingGroupCount(s.atkfilter,tp,LOCATION_MZONE,0,nil)*600
		local e1=Effect.CreateEffect(c)
		e1:SetType(EFFECT_TYPE_SINGLE)
		e1:SetCode(EFFECT_UPDATE_ATTACK)
		e1:SetValue(-atkval)
		e1:SetReset(RESETS_STANDARD_PHASE_END)
		tc:RegisterEffect(e1)
	end
end
```

</details>
<details>
<summary>YGOPro/MDPro3</summary>

```lua
--Taboo "Kagome, Kagome"
--禁忌「カゴメカゴメ」
local s,id,o=GetID()
function s.initial_effect(c)
	aux.AddCodeList(c,89155913) --"Flandre the Scarlet Devil's Sister"
	--Return up to 2 monsters your opponent controls to the hand, then destroy 1 random card from their hand
	local e1=Effect.CreateEffect(c)
	e1:SetDescription(aux.Stringid(id,0))
	e1:SetCategory(CATEGORY_TOHAND+CATEGORY_DESTROY)
	e1:SetType(EFFECT_TYPE_ACTIVATE)
	e1:SetProperty(EFFECT_FLAG_CARD_TARGET)
	e1:SetCode(EVENT_FREE_CHAIN)
	e1:SetHintTiming(0,TIMINGS_CHECK_MONSTER_E)
	e1:SetCountLimit(1,id)
	e1:SetCondition(s.descon)
	e1:SetTarget(s.destg)
	e1:SetOperation(s.desop)
	c:RegisterEffect(e1)
	--1 opponent's monster loses 600 ATK for each "Scarlet" monster you currentl control
	local e2=Effect.CreateEffect(c)
	e2:SetDescription(aux.Stringid(id,1))
	e2:SetCategory(CATEGORY_ATKCHANGE)
	e2:SetProperty(EFFECT_FLAG_CARD_TARGET)
	e2:SetType(EFFECT_TYPE_IGNITION)
	e2:SetRange(LOCATION_GRAVE)
	e2:SetCountLimit(1,id+o)
	e2:SetCost(aux.bfgcost)
	e2:SetTarget(s.atktg)
	e2:SetOperation(s.atkop)
	c:RegisterEffect(e2)
end
--e1 effect code
function s.cfilter(c)
	--"Flandre the Scarlet Devil's Sister"
	return c:IsFaceup() and c:IsCode(89155913)
end
function s.descon(e,tp,eg,ep,ev,re,r,rp)
	return Duel.IsExistingMatchingCard(s.cfilter,tp,LOCATION_ONFIELD,0,1,nil)
end
function s.destg(e,tp,eg,ep,ev,re,r,rp,chk,chkc)
	if chkc then return chkc:IsLocation(LOCATION_MZONE) and chkc:IsAbleToHand() end
	if chk==0 then return Duel.IsExistingTarget(Card.IsAbleToHand,tp,0,LOCATION_MZONE,1,nil) end
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_RTOHAND)
	local g=Duel.SelectTarget(tp,Card.IsAbleToHand,tp,0,LOCATION_MZONE,1,2,nil)
	Duel.SetOperationInfo(0,CATEGORY_TOHAND,g,#g,0,0)
	Duel.SetOperationInfo(0,CATEGORY_DESTROY,nil,1,1-tp,LOCATION_HAND)
end
function s.desop(e,tp,eg,ep,ev,re,r,rp)
    local tg=Duel.GetChainInfo(0,CHAININFO_TARGET_CARDS):Filter(Card.IsRelateToEffect,nil,e)
    if tg:GetCount()>0 and Duel.SendtoHand(tg,nil,REASON_EFFECT)~=0 and tg:IsExists(Card.IsLocation,1,nil,LOCATION_HAND) then
        if Duel.GetFieldGroupCount(tp,0,LOCATION_HAND)>0 and Duel.SelectYesNo(tp,aux.Stringid(id,2)) then
            local g=Duel.GetFieldGroup(tp,0,LOCATION_HAND)
            local sg=g:RandomSelect(tp,1)
            Duel.Destroy(sg,REASON_EFFECT)
        end
    end
end
--e2 effect code
function s.atkfilter(c)
	--"Scarlet" monster
	return c:IsSetCard(0x322) and c:IsFaceup()
end
function s.atktg(e,tp,eg,ep,ev,re,r,rp,chk,chkc)
	if chkc then return chkc:IsLocation(LOCATION_MZONE) and chkc:IsControler(1-tp) and chkc:IsFaceup() end
	if chk==0 then return Duel.IsExistingTarget(Card.IsFaceup,tp,0,LOCATION_MZONE,1,nil)
		and Duel.IsExistingMatchingCard(s.atkfilter,tp,LOCATION_MZONE,0,1,nil) end
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_FACEUP)
	Duel.SelectTarget(tp,Card.IsFaceup,tp,0,LOCATION_MZONE,1,1,nil)
end
function s.atkop(e,tp,eg,ep,ev,re,r,rp)
	local c=e:GetHandler()
	local tc=Duel.GetFirstTarget()
	if tc:IsFaceup() and tc:IsRelateToEffect(e) then
		local atkval=Duel.GetMatchingGroupCount(s.atkfilter,tp,LOCATION_MZONE,0,nil)*600
		local e1=Effect.CreateEffect(c)
		e1:SetType(EFFECT_TYPE_SINGLE)
		e1:SetCode(EFFECT_UPDATE_ATTACK)
		e1:SetValue(-atkval)
		e1:SetReset(RESETS_STANDARD_PHASE_END)
		tc:RegisterEffect(e1)
	end
end
```

</details>

## Miscellaneous
### Artwork sources
- Standard artwork: [https://www.pixiv.net/en/artworks/105425910](https://www.pixiv.net/en/artworks/105425910)

### Original version
<img width="300" src="https://i.imgur.com/oojyXwQ.png">