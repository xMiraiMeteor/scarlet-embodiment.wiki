## General Information
### Card details
<p align="center"><b><u>Patchouli the Scarlet Librarian</u></b><br/>
<b>Japanese:</b> スカーレット<ruby>司書<rt>ししょ</rt></ruby> パチュリー &middot; <b>Base:</b> スカーレット司書 パチュリー &middot; <b>Kana:</b> スカーレットししょ パチュリー &middot; <b>Rōmaji:</b> Sukāretto Shisho Pachurī &middot; <b>Translated:</b> Scarlet Librarian Patchouli</p>
<p align="center"><img width="300" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/47811495.png">
<img width="300" src="https://i.imgur.com/FcrpykL.png"></p>
<table align="center">
<tbody>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Card_type">Card type</a></th><td><a href="https://yugipedia.com/wiki/Monster_Card">Monster</a></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Attribute">Attribute</a></th><td><a href="https://yugipedia.com/wiki/DARK">DARK</a> <img src="https://ms.yugipedia.com//d/de/DARK.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Type">Types</a</th><td><a href="https://yugipedia.com/wiki/Spellcaster">Spellcaster</a> / <a href="https://yugipedia.com/wiki/Link_Monster">Link</a> / <a href="https://yugipedia.com/wiki/Effect_Monster">Effect</a></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Link_Arrow">Link Arrows</a></th><td><img src="https://ms.yugipedia.com//f/f0/LM-TopRight.png" width="18"> Top-Right</td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/ATK">ATK</a> / <a href="https://yugipedia.com/wiki/Link_Rating">LINK</a></th><td>600 / 1</td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Password">Password</a></th><td>47811495</td></tr>
<tr><th align="left">Effect types</th><td><a href="https://yugipedia.com/wiki/Trigger_Effect">Trigger</a>, <a href="https://yugipedia.com/wiki/Ignition_Effect">Ignition</a>, <a href="https://yugipedia.com/wiki/Condition">Condition</a></td></tr>
</tbody>
</table>

### Card effect
<details open>
<summary>English</summary>

> 1 "Scarlet" monster, except "Patchouli the Scarlet Librarian"<br/>
If this card is Link Summoned: You can add 1 "Scarlet" Spell/Trap from your Deck to your hand, except a Quick-Play Spell. If this card is in your GY: You can banish 1 other "Scarlet" monster in your GY; Special Summon this card. You can only use each effect of "Patchouli the Scarlet Librarian" once per turn.

</details>
<details>
<summary>Japanese</summary>

> 「スカーレット司書 パチュリー」以外の「スカーレット」モンスター１体<br/>
このカード名の①②の効果はそれぞれ１ターンに１度しか使用できない。①：このカードがＬ召喚した場合に発動できる。デッキから速攻魔法カード以外の「スカーレット」魔法・罠カード１枚を手札に加える。②：このカードが墓地に存在する場合、アンデット族以外の自分の墓地の「スカーレット」モンスター１体を対象として発動できる。そのモンスターとこのカードの内の１体を特殊召喚し、もう１体を除外する。

</details>

### Gallery
<details>
<summary>English</summary>
<br/>
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/47811495.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/47811496.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/47811497.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/47811498.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/47811499.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/47811500.png">
</details>
</details>

<details>
<summary>Japanese</summary>
<br/>
<img width="150" src="https://i.imgur.com/FcrpykL.png">
<img width="150" src="https://i.imgur.com/kzviiwa.png">
<img width="150" src="https://i.imgur.com/89DG1du.png">
<img width="150" src="https://i.imgur.com/Tq9rKJf.png">
<img width="150" src="https://i.imgur.com/fIOU4nz.png">
<img width="150" src="https://i.imgur.com/ZhLRP5d.png">
</details>

### Effect search categories
- Search &middot; Special Summon &middot; Banish
## Card script
<details>
<summary>EDOPro</summary>

```lua
--Patchouli the Scarlet Librarian
--スカーレット司書 パチュリー
local s,id=GetID()
function s.initial_effect(c)
	c:EnableReviveLimit()
	--Link Material: 1 "Scarlet" monster, except "Patchouli the Scarlet Librarian"
	Link.AddProcedure(c,s.matfilter,1,1)
	--Add 1 "Scarlet" Spell/Trap from your Deck to your hand
	local e1=Effect.CreateEffect(c)
	e1:SetDescription(aux.Stringid(id,0))
	e1:SetCategory(CATEGORY_TOHAND+CATEGORY_SEARCH)
	e1:SetType(EFFECT_TYPE_SINGLE+EFFECT_TYPE_TRIGGER_O)
	e1:SetCode(EVENT_SPSUMMON_SUCCESS)
	e1:SetProperty(EFFECT_FLAG_DELAY)
	e1:SetCountLimit(1,id)
	e1:SetCondition(s.thcon)
	e1:SetTarget(s.thtg)
	e1:SetOperation(s.thop)
	c:RegisterEffect(e1)
	--Special Summon
	local e2=Effect.CreateEffect(c)
	e2:SetDescription(aux.Stringid(id,1))
	e2:SetCategory(CATEGORY_SPECIAL_SUMMON+CATEGORY_REMOVE)
	e2:SetProperty(EFFECT_FLAG_CARD_TARGET)
	e2:SetType(EFFECT_TYPE_IGNITION)
	e2:SetRange(LOCATION_GRAVE)
	e2:SetCountLimit(1,{id,1})
	e2:SetTarget(s.sptg)
	e2:SetOperation(s.spop)
	c:RegisterEffect(e2)
end
s.listed_series={0x322}
--Material check
function s.matfilter(c,lc,sumtype,tp)
	return c:IsSetCard(0x322,lc,sumtype,tp) and not c:IsSummonCode(lc,sumtype,tp,id)
end
--e1 effect code
function s.thcon(e,tp,eg,ep,ev,re,r,rp)
	return e:GetHandler():IsLinkSummoned()
end
function s.thfilter(c)
	--"Scarlet" Spell/Trap that is not a Quick-Play Spell
	return c:IsSetCard(0x322) and c:IsSpellTrap() and c:IsAbleToHand() and not c:IsQuickPlaySpell()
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
--e2 effect code
function s.tgfilter(c,e,tp,rmv_chk,sp_chk)
	return not c:IsRace(RACE_ZOMBIE) and c:IsSetCard(0x322) and c:IsMonster() and ((sp_chk and c:IsAbleToRemove()) or (rmv_chk and c:IsCanBeSpecialSummoned(e,0,tp,false,false)))
end
function s.sptg(e,tp,eg,ep,ev,re,r,rp,chk,chkc)
	local c=e:GetHandler()
	local rmv_chk=c:IsAbleToRemove()
	local sp_chk=c:IsCanBeSpecialSummoned(e,0,tp,false,false)
	if chkc then return chkc:IsLocation(LOCATION_GRAVE) and chkc:IsControler(tp) and s.tgfilter(chkc,e,tp,rmv_chk,sp_chk) end
	if chk==0 then return (rmv_chk or sp_chk)
		and Duel.GetLocationCount(tp,LOCATION_MZONE)>0
		and Duel.IsExistingTarget(s.tgfilter,tp,LOCATION_GRAVE,0,1,nil,e,tp,rmv_chk,sp_chk) end
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_TARGET)
	local g=Duel.SelectTarget(tp,s.tgfilter,tp,LOCATION_GRAVE,0,1,1,nil,e,tp,rmv_chk,sp_chk)
	g:AddCard(c)
	Duel.SetOperationInfo(0,CATEGORY_SPECIAL_SUMMON,g,1,0,0)
	Duel.SetOperationInfo(0,CATEGORY_REMOVE,g,1,0,0)
end
function s.spfilter(c,e,tp,g)
	return c:IsCanBeSpecialSummoned(e,0,tp,false,false) and g:IsExists(Card.IsAbleToRemove,1,c)
end
function s.spop(e,tp,eg,ep,ev,re,r,rp)
	if Duel.GetLocationCount(tp,LOCATION_MZONE)==0 then return end
	local c=e:GetHandler()
	local tc=Duel.GetFirstTarget()
	if not (c:IsRelateToEffect(e) and tc:IsRelateToEffect(e)) then return end
	local g=Group.FromCards(c,tc)
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_SPSUMMON)
	local sg=g:FilterSelect(tp,s.spfilter,1,1,nil,e,tp,g)
	if #sg>0 and Duel.SpecialSummon(sg,0,tp,tp,false,false,POS_FACEUP)>0 then
		Duel.Remove(g:Sub(sg),POS_FACEUP,REASON_EFFECT)
	end
end
```

</details>
<details>
<summary>YGOPro/MDPro4</summary>

```lua
--Patchouli, the Scarlet Librarian
--スカーレット司書 パチュリー
local s,id,o=GetID()
function s.initial_effect(c)
    aux.AddCodeList(c,47811495)
    c:EnableReviveLimit()
    --Link Material: 1 "Scarlet" monster, except "Patchouli, the Scarlet Librarian"
    aux.AddLinkProcedure(c,s.matfilter,1,1)
    --Add 1 "Scarlet" Spell/Trap from your Deck to your hand
    local e1=Effect.CreateEffect(c)
    e1:SetDescription(aux.Stringid(id,0))
    e1:SetCategory(CATEGORY_TOHAND+CATEGORY_SEARCH)
    e1:SetType(EFFECT_TYPE_SINGLE+EFFECT_TYPE_TRIGGER_O)
    e1:SetCode(EVENT_SPSUMMON_SUCCESS)
    e1:SetProperty(EFFECT_FLAG_DELAY)
    e1:SetCountLimit(1,id)
    e1:SetCondition(s.thcon)
    e1:SetTarget(s.thtg)
    e1:SetOperation(s.thop)
    c:RegisterEffect(e1)
    --Special Summon
    local e2=Effect.CreateEffect(c)
    e2:SetDescription(aux.Stringid(id,1))
    e2:SetCategory(CATEGORY_SPECIAL_SUMMON+CATEGORY_REMOVE)
    e2:SetProperty(EFFECT_FLAG_CARD_TARGET)
    e2:SetType(EFFECT_TYPE_IGNITION)
    e2:SetRange(LOCATION_GRAVE)
    e2:SetCountLimit(1,id+o)
    e2:SetTarget(s.sptg)
    e2:SetOperation(s.spop)
    c:RegisterEffect(e2)
end
--Material check
function s.matfilter(c)
    return c:IsLinkSetCard(0x322) and not c:IsLinkCode(id)
end
--e1 effect code
function s.thcon(e,tp,eg,ep,ev,re,r,rp)
    return e:GetHandler():IsSummonType(SUMMON_TYPE_LINK)
end
function s.thfilter(c)
    --"Scarlet" Spell/Trap that is not a Quick-Play Spell
    return c:IsSetCard(0x322) and (c:IsType(TYPE_SPELL) and not c:IsType(TYPE_QUICKPLAY) or c:IsType(TYPE_TRAP)) and c:IsAbleToHand()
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
--e2 effect code
function s.filter(c,ec,e,tp)
    --non-Zombie "Scarlet" monster
    if not (c:IsSetCard(0x322) and c:IsType(TYPE_MONSTER) and not c:IsRace(RACE_ZOMBIE)) then return false end
    local g=Group.FromCards(c,ec)
    return g:IsExists(s.ofilter,1,nil,g,e,tp)
end
function s.ofilter(c,g,e,tp)
    return c:IsCanBeSpecialSummoned(e,0,tp,false,false) and g:IsExists(Card.IsAbleToRemove,1,c)
end
function s.sptg(e,tp,eg,ep,ev,re,r,rp,chk,chkc)
    local c=e:GetHandler()
    if chkc then return chkc:IsLocation(LOCATION_GRAVE) and chkc:IsControler(tp) and s.filter(chkc,c,e,tp) end
    if chk==0 then return Duel.GetLocationCount(tp,LOCATION_MZONE)>0
        and Duel.IsExistingTarget(s.filter,tp,LOCATION_GRAVE,0,1,nil,c,e,tp) end
    Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_OPERATECARD)
    local g=Duel.SelectTarget(tp,s.filter,tp,LOCATION_GRAVE,0,1,1,nil,c,e,tp)
    Duel.SetOperationInfo(0,CATEGORY_REMOVE,g,1,0,0)
    Duel.SetOperationInfo(0,CATEGORY_SPECIAL_SUMMON,g,1,0,0)
end
function s.spop(e,tp,eg,ep,ev,re,r,rp)
    if Duel.GetLocationCount(tp,LOCATION_MZONE)<=0 then return end
    local fg=(Duel.GetChainInfo(0,CHAININFO_TARGET_CARDS)+e:GetHandler()):Filter(Card.IsRelateToEffect,nil,e)
    if fg:GetCount()~=2 then return end
    Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_SPSUMMON)
    local sg=fg:FilterSelect(tp,s.ofilter,1,1,nil,fg,e,tp)
    if Duel.SpecialSummon(sg,0,tp,tp,false,false,POS_FACEUP)>0 then Duel.Remove(fg-sg,POS_FACEUP,REASON_EFFECT) end
end
```

</details>

## Miscellaneous
### Artwork sources
- Standard artwork: [https://www.pixiv.net/en/artworks/104599343](https://www.pixiv.net/en/artworks/104599343)
- Alternate artwork 1, including the Extended Art variant: [From the game: Touhou Lost Word](https://imgur.com/a/r4pGbE7)
- Alternate artwork 2: [https://x.com/USUMENO_/status/1736217651679289510](https://x.com/USUMENO_/status/1736217651679289510)
- Alternate artwork 3: [https://www.pixiv.net/en/artworks/97355369](https://www.pixiv.net/en/artworks/97355369)
- Alternate artwork 4: [https://www.pixiv.net/en/artworks/149552832](https://www.pixiv.net/en/artworks/149552832)

### Original version
<img width="300" src="https://i.imgur.com/uFGk7Z1.png">