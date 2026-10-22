## General Information
### Card details
<p align="center"><b><u>Hong Meiling the Scarlet Gatekeeper</u></b><br/>
<b>Japanese:</b> スカーレット<ruby>門<rt>もん</rt></ruby><ruby>番<rt>ばん</rt></ruby> <ruby>紅<rt>ホン</rt></ruby><ruby>美<rt>メイ</rt></ruby><ruby>鈴<rt>リン</rt></ruby> &middot; <b>Base:</b> スカーレット門番 紅美鈴 &middot; <b>Kana:</b> スカーレットもんばん ホンメイリン &middot; <b>Rōmaji:</b> Sukāretto Monban Hon Meirin &middot; <b>Translated:</b> Scarlet Gatekeeper Hong Meiling</p>
<p align="center"><img width="300" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/87871952.png">
<img width="300" src="https://i.imgur.com/brk7poc.png"></p>
<table align="center">
<tbody>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Card_type">Card type</a></th><td><a href="https://yugipedia.com/wiki/Monster_Card">Monster</a></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Attribute">Attribute</a></th><td><a href="https://yugipedia.com/wiki/DARK">DARK</a> <img src="https://ms.yugipedia.com//d/de/DARK.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Type">Types</a</th><td><a href="https://yugipedia.com/wiki/Warrior">Warrior</a> / <a href="https://yugipedia.com/wiki/Effect_Monster">Effect</a></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Level">Level</a></th><td>4 <img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/ATK">ATK</a> / <a href="https://yugipedia.com/wiki/DEF">DEF</a></th><td>2000 / 600</td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Password">Password</a></th><td>87871952</td></tr>
<tr><th align="left">Effect types</th><td><a href="https://yugipedia.com/wiki/Continuous_Effect">Continuous</a>, <a href="https://yugipedia.com/wiki/Condition">Conndition</a>, <a href="https://yugipedia.com/wiki/Ignition_Effect">Ignition</a>, <a href="https://yugipedia.com/wiki/Unclassified_effect">Unclassified</a></td></tr>
</tbody>
</table>

### Card effect
<details open>
<summary>English</summary>

> Cannot attack directly. You can only use each of the following effects of "Hong Meiling the Scarlet Gatekeeper" once per turn. During your Main Phase: You can add 1 "Scarlet" monster from your Deck to your hand, except "Hong Meiling the Scarlet Gatekeeper". If a "Scarlet" monster(s) you control would be destroyed by battle or card effect, you can banish this card from your GY instead.

</details>
<details>
<summary>Japanese</summary>

>このカード名の②③の効果はそれぞれ１ターンに１度しか使用できない。①：このカードは直接攻撃できない。②：自分メインフェイズに発動できる。デッキから「スカーレット門番 紅美鈴」以外の「スカーレット」モンスター１体を手札に加える。③：自分フィールドの「スカーレット」モンスターが戦闘・効果で破壊される場合、代わりに墓地のこのカードを除外できる。

</details>

### Gallery
<details>
<summary>English</summary>
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/0b5578222d9e95c52d3d386721f18e53e562ee6f/pics/87871952.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/0b5578222d9e95c52d3d386721f18e53e562ee6f/pics/87871953.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/0b5578222d9e95c52d3d386721f18e53e562ee6f/pics/87871954.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/0b5578222d9e95c52d3d386721f18e53e562ee6f/pics/87871955.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/0b5578222d9e95c52d3d386721f18e53e562ee6f/pics/87871956.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/0b5578222d9e95c52d3d386721f18e53e562ee6f/pics/87871957.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/0b5578222d9e95c52d3d386721f18e53e562ee6f/pics/87871958.png">
</details>

<details>
<summary>Japanese</summary>
<img width="150" src="https://i.imgur.com/brk7poc.png">
<img width="150" src="https://i.imgur.com/IybFXCh.png">
<img width="150" src="https://i.imgur.com/R3RmPLk.png">
<img width="150" src="https://i.imgur.com/3V1djuI.png">
<img width="150" src="https://i.imgur.com/d3ZBXo0.png">
<img width="150" src="https://i.imgur.com/AB6wQUd.png">
<img width="150" src="https://i.imgur.com/TuDxZAR.png">
</details>

### Effect search categories
- Search &middot; Banish

## Card script
<details>
<summary>EDOPro</summary>

```lua
--Hong Meiling the Scarlet Gatekeeper
--スカーレット門番 紅美鈴
local s,id=GetID()
function s.initial_effect(c)
	--Cannot attack directly 
	local e1=Effect.CreateEffect(c)
	e1:SetType(EFFECT_TYPE_SINGLE)
	e1:SetCode(EFFECT_CANNOT_DIRECT_ATTACK)
	c:RegisterEffect(e1)
    --Add 1 "Scarlet" monster from your Deck to your hand
	local e2=Effect.CreateEffect(c)
	e2:SetDescription(aux.Stringid(id,1))
	e2:SetCategory(CATEGORY_TOHAND+CATEGORY_SEARCH)
	e2:SetType(EFFECT_TYPE_IGNITION)
	e2:SetRange(LOCATION_MZONE)
	e2:SetCountLimit(1,id)
	e2:SetTarget(s.thtg)
	e2:SetOperation(s.thop)
	c:RegisterEffect(e2)
	--Destruction replacement for a "Scarlet" monster(s)
	local e3=Effect.CreateEffect(c)
	e3:SetType(EFFECT_TYPE_FIELD+EFFECT_TYPE_CONTINUOUS)
	e3:SetCode(EFFECT_DESTROY_REPLACE)
	e3:SetRange(LOCATION_GRAVE)
	e3:SetCountLimit(1,{id,1})
	e3:SetTarget(s.reptg)
	e3:SetValue(s.repval)
	e3:SetOperation(s.repop)
	c:RegisterEffect(e3)
end
s.listed_names={id} --"Hong Meiling the Scarlet Gatekeeper"
s.listed_series={0x322}
--e2 effect code
function s.thfilter(c)
	--"Scarlet" monster, except "Hong Meiling the Scarlet Gatekeeper"
	return c:IsSetCard(0x322) and c:IsMonster() and not c:IsCode(id) and c:IsAbleToHand()
end
function s.thtg(e,tp,eg,ep,ev,re,r,rp,chk)
	if chk==0 then return Duel.IsExistingMatchingCard(s.thfilter,tp,LOCATION_DECK,0,1,nil) end
	Duel.SetOperationInfo(0,CATEGORY_TOHAND,nil,1,tp,LOCATION_DECK)
end
function s.thop(e,tp,eg,ep,ev,re,r,rp)
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_ATOHAND)
	local g=Duel.SelectMatchingCard(tp,s.thfilter,tp,LOCATION_DECK,0,1,1,nil)
	if #g>0 then
		Duel.SendtoHand(g,nil,REASON_EFFECT)
		Duel.ConfirmCards(1-tp,g)
	end
end
--e3 effect code
function s.repfilter(c,tp)
	--"Scarlet" monster
	return c:IsFaceup() and c:IsSetCard(0x322) and c:IsMonster() and not c:IsReason(REASON_REPLACE)
		and c:IsOnField() and c:IsControler(tp) and c:IsReason(REASON_EFFECT|REASON_BATTLE)
end
function s.reptg(e,tp,eg,ep,ev,re,r,rp,chk)
	local c=e:GetHandler()
	if chk==0 then return c:IsAbleToRemove() and eg:IsExists(s.repfilter,1,nil,tp) end
	return Duel.SelectEffectYesNo(tp,c,96)
end
function s.repval(e,c)
	return s.repfilter(c,e:GetHandlerPlayer())
end
function s.repop(e,tp,eg,ep,ev,re,r,rp)
	Duel.Remove(e:GetHandler(),POS_FACEUP,REASON_EFFECT|REASON_REPLACE)
end
```

</details>
<details>
<summary>YGOPro/MDPro4</summary>

```lua
--Hong Meiling the Scarlet Gatekeeper
--スカーレット門番 紅美鈴
local s,id,o=GetID()
function s.initial_effect(c)
    aux.AddCodeList(c,87871952) --"Hong Meiling the Scarlet Gatekeeper"
    --Cannot attack directly 
    local e1=Effect.CreateEffect(c)
    e1:SetType(EFFECT_TYPE_SINGLE)
    e1:SetCode(EFFECT_CANNOT_DIRECT_ATTACK)
    c:RegisterEffect(e1)
    --Add 1 "Scarlet" monster from your Deck to your hand
    local e2=Effect.CreateEffect(c)
    e2:SetDescription(aux.Stringid(id,0))
    e2:SetCategory(CATEGORY_TOHAND+CATEGORY_SEARCH)
    e2:SetType(EFFECT_TYPE_IGNITION)
    e2:SetRange(LOCATION_MZONE)
    e2:SetCountLimit(1,id)
    e2:SetTarget(s.thtg)
    e2:SetOperation(s.thop)
    c:RegisterEffect(e2)
    --Destruction replacement for a "Scarlet" monster(s)
    local e3=Effect.CreateEffect(c)
    e3:SetType(EFFECT_TYPE_FIELD+EFFECT_TYPE_CONTINUOUS)
    e3:SetCode(EFFECT_DESTROY_REPLACE)
    e3:SetRange(LOCATION_GRAVE)
    e3:SetCountLimit(1,id+o)
    e3:SetTarget(s.reptg)
    e3:SetValue(s.repval)
    e3:SetOperation(s.repop)
    c:RegisterEffect(e3)
end
--e2 effect code
function s.thfilter(c)
    --"Scarlet" monster, except "Hong Meiling the Scarlet Gatekeeper"
    return c:IsSetCard(0x322) and c:IsType(TYPE_MONSTER) and not c:IsCode(id) and c:IsAbleToHand()
end
function s.thtg(e,tp,eg,ep,ev,re,r,rp,chk)
    if chk==0 then return Duel.IsExistingMatchingCard(s.thfilter,tp,LOCATION_DECK,0,1,nil) end
    Duel.SetOperationInfo(0,CATEGORY_TOHAND,nil,1,tp,LOCATION_DECK)
end
function s.thop(e,tp,eg,ep,ev,re,r,rp)
    Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_ATOHAND)
    local g=Duel.SelectMatchingCard(tp,s.thfilter,tp,LOCATION_DECK,0,1,1,nil)
    if #g>0 then
        Duel.SendtoHand(g,nil,REASON_EFFECT)
        Duel.ConfirmCards(1-tp,g)
    end
end
--e3 effect code
function s.repfilter(c,tp)
    return c:IsFaceup() and c:IsSetCard(0x322) and c:IsType(TYPE_MONSTER) and not c:IsReason(REASON_REPLACE)
        and c:IsOnField() and c:IsControler(tp) and c:IsReason(REASON_EFFECT+REASON_BATTLE)
end
function s.reptg(e,tp,eg,ep,ev,re,r,rp,chk)
    local c=e:GetHandler()
    if chk==0 then return c:IsAbleToRemove() and eg:IsExists(s.repfilter,1,nil,tp) end
    return Duel.SelectEffectYesNo(tp,c,96)
end
function s.repval(e,c)
    return s.repfilter(c,e:GetHandlerPlayer())
end
function s.repop(e,tp,eg,ep,ev,re,r,rp)
    Duel.Remove(e:GetHandler(),POS_FACEUP,REASON_EFFECT+REASON_REPLACE)
end
```

</details>

## Miscellaneous
### Artwork sources
- Standard artwork: [https://www.zerochan.net/3440900](https://www.zerochan.net/3440900)
- Alternate artwork 1, including the Extended Art variant: [From the game: Touhou Lost Word](https://imgur.com/a/r4pGbE7)
- Alternate artwork 2: [https://x.com/USUMENO_/status/1735932777378512943](https://x.com/USUMENO_/status/1735932777378512943)
- Alternate artwork 3: [https://www.pixiv.net/en/artworks/97355369](https://www.pixiv.net/en/artworks/97355369)
- Alternate artwork 4, including the Extended Art variant: [From the game: Touhou Arcadia Record](https://danbooru.donmai.us/posts/11407261)

### Original version
<img width="300" src="https://i.imgur.com/7XbZnmX.png">