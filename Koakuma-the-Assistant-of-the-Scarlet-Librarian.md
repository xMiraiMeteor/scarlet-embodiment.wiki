## General Information
### Card details
<p align="center"><b><u>Koakuma the Assistant of the Scarlet Librarian</u></b><br/>
<b>Japanese:</b> スカーレット<ruby>司書<rt>ししょ</rt></ruby>のアシスタント <ruby>小<rt>こ</rt></ruby><ruby>悪魔<rt>あくま</rt></ruby> &middot; <b>Base:</b> スカーレット司書のアシスタント 小悪魔 &middot; <b>Kana:</b> スカーレッししょのトアシスタント こあくま &middot; <b>Rōmaji:</b> Sukāretto Shisho no Ashisutanto Koakuma &middot; <b>Translated:</b> Scarlet Librarian's Assistant Little Devil</p>
<p align="center"><img width="300" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/14700296.png">
<img width="300" src="https://i.imgur.com/UdVbYZU.png"></p>
<table align="center">
<tbody>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Card_type">Card type</a></th><td><a href="https://yugipedia.com/wiki/Monster_Card">Monster</a></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Attribute">Attribute</a></th><td><a href="https://yugipedia.com/wiki/DARK">DARK</a> <img src="https://ms.yugipedia.com//d/de/DARK.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Type">Types</a</th><td><a href="https://yugipedia.com/wiki/Fiend">Fiend</a> / <a href="https://yugipedia.com/wiki/Tuner_monster">Tuner</a> / <a href="https://yugipedia.com/wiki/Effect_Monster">Effect</a></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Level">Level</a></th><td>4 <img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/ATK">ATK</a> / <a href="https://yugipedia.com/wiki/DEF">DEF</a></th><td>600 / 1600</td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Password">Password</a></th><td>14700296</td></tr>
<tr><th align="left">Effect types</th><td><a href="https://yugipedia.com/wiki/Ignition_Effect">Ignition</a>, <a href="https://yugipedia.com/wiki/Quick_Effect">Quick</a>, <a href="https://yugipedia.com/wiki/Condition">Condition</a></td></tr>
</tbody>
</table>

### Card effect
<details open>
<summary>English</summary>

> You can send 1 "Scarlet" monster, except "Koakuma the Assistant of the Scarlet Librarian", from your Deck to the GY; Special Summon this card from your hand, also you cannot Special Summon from the Extra Deck for the rest of this turn, except DARK monsters. During your opponent's turn, if this card is in your GY (Quick Effect): You can target 1 "Scarlet" Quick-Play Spell in your GY or banishment; shuffle this card into the Deck, and if you do, Set that card. You can only use each effect of "Koakuma the Assistant of the Scarlet Librarian" once per turn.

</details>
<details>
<summary>Japanese</summary>

> このカード名の①②の効果はそれぞれ１ターンに１度しか使用できない。①：デッキから「スカーレット{司書|ししょ}のアシスタント 小悪魔」以外の「スカーレット」モンスター１体を墓地へ送って発動できる。このカードを手札から特殊召喚する。この効果の発動後、ターン終了時まで自分は闇属性モンスターしかＥＸデッキから特殊召喚できない。②：相手ターンに、このカードが墓地に存在する場合、自分の墓地の「スカーレット」族速攻魔法カード１体を対象として発動できる。このカードをデッキに戻し、対象のカードをそのままセットする。

</details>

### Gallery
<details>
<summary>English</summary>
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/14700296.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/14700297.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/14700298.png">
</details>

<details>
<summary>Japanese</summary>
<img width="150" src="https://i.imgur.com/UdVbYZU.png">
<img width="150" src="https://i.imgur.com/zqIbWOk.png">
<img width="150" src="https://i.imgur.com/mEy4Lrd.png">
</details>

### Effect search categories
- Destroy Deck &middot; Special Summon &middot; Send to Deck

## Card script
<details>
<summary>EDOPro</summary>

```lua
--Koakuma the Assistant of the Scarlet Librarian
--スカーレット司書のアシスタント 小悪魔
local s,id=GetID()
function s.initial_effect(c)
    --Special Summon
    local e1=Effect.CreateEffect(c)
    e1:SetDescription(aux.Stringid(id,0))
    e1:SetCategory(CATEGORY_SPECIAL_SUMMON)
    e1:SetType(EFFECT_TYPE_IGNITION)
    e1:SetRange(LOCATION_HAND)
    e1:SetCountLimit(1,id)
    e1:SetCost(s.spcost)
    e1:SetTarget(s.sptg)
    e1:SetOperation(s.spop)
    c:RegisterEffect(e1)
    --Set
    local e2=Effect.CreateEffect(c)
    e2:SetDescription(aux.Stringid(id,1))
    e2:SetCategory(CATEGORY_TODECK+CATEGORY_SET)
    e2:SetType(EFFECT_TYPE_QUICK_O)
    e2:SetCode(EVENT_FREE_CHAIN)
    e2:SetProperty(EFFECT_FLAG_CARD_TARGET)
    e2:SetRange(LOCATION_GRAVE)
    e2:SetHintTiming(0,TIMING_END_PHASE)
    e2:SetCountLimit(1,{id,1})
    e2:SetCondition(s.setcon)
    e2:SetTarget(s.settg)
    e2:SetOperation(s.setop)
    c:RegisterEffect(e2)
end
s.listed_names={14700296} --itself
--e1 effect code
function s.costfilter(c)
    --"Scarlet" monster, except itself
    return c:IsSetCard(0x322) and c:IsMonster() and not c:IsCode(id) and c:IsAbleToGraveAsCost()
end
function s.spcost(e,tp,eg,ep,ev,re,r,rp,chk)
    if chk==0 then return Duel.IsExistingMatchingCard(s.costfilter,tp,LOCATION_DECK,0,1,nil) end
    Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_TOGRAVE)
    local g=Duel.SelectMatchingCard(tp,s.costfilter,tp,LOCATION_DECK,0,1,1,nil)
    Duel.SendtoGrave(g,REASON_COST)
end
function s.sptg(e,tp,eg,ep,ev,re,r,rp,chk)
    if chk==0 then return Duel.GetLocationCount(tp,LOCATION_MZONE)>0
        and e:GetHandler():IsCanBeSpecialSummoned(e,0,tp,false,false) end
    Duel.SetOperationInfo(0,CATEGORY_SPECIAL_SUMMON,e:GetHandler(),1,0,0)
end
function s.spop(e,tp,eg,ep,ev,re,r,rp)
    local c=e:GetHandler()
    if c:IsRelateToEffect(e) then
        Duel.SpecialSummon(c,0,tp,tp,false,false,POS_FACEUP)
    end
    local e1=Effect.CreateEffect(e:GetHandler())
    e1:SetDescription(aux.Stringid(id,2))
    e1:SetType(EFFECT_TYPE_FIELD)
    e1:SetProperty(EFFECT_FLAG_PLAYER_TARGET+EFFECT_FLAG_CLIENT_HINT)
    e1:SetCode(EFFECT_CANNOT_SPECIAL_SUMMON)
    e1:SetTargetRange(1,0)
    e1:SetTarget(s.splimit)
    e1:SetReset(RESET_PHASE+PHASE_END)
    Duel.RegisterEffect(e1,tp)
end
function s.splimit(e,c)
    return c:IsLocation(LOCATION_EXTRA) and not c:IsAttribute(ATTRIBUTE_DARK) 
end
--e2 effect code
function s.setcon(e,tp,eg,ep,ev,re,r,rp)
    return Duel.GetTurnPlayer()==1-tp
end
function s.setfilter(c,e,tp)
    --"Scarlet" Quick-Play Spell
    return c:IsFaceUp() and c:IsSetCard(0x322) and c:IsQuickPlaySpell() and c:IsSSetable()
end
function s.settg(e,tp,eg,ep,ev,re,r,rp,chk,chkc)
    local c=e:GetHandler()
    if chkc then return chkc:IsLocation(LOCATION_GRAVE|LOCATION_REMOVED) and chkc:IsControler(tp) and s.setfilter(chkc,e,tp) end
    if chk==0 then return Duel.IsExistingTarget(s.setfilter,tp,LOCATION_GRAVE|LOCATION_REMOVED,0,1,nil,e,tp) 
        and c:IsAbleToDeck() end
    Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_SET)
    local g=Duel.SelectTarget(tp,s.setfilter,tp,LOCATION_GRAVE|LOCATION_REMOVED,0,1,1,nil,e,tp)
    Duel.SetOperationInfo(0,CATEGORY_TODECK,c,1,0,0)
    Duel.SetOperationInfo(0,CATEGORY_LEAVE_GRAVE,g,1,0,0)
end
function s.setop(e,tp,eg,ep,ev,re,r,rp)
    local c=e:GetHandler()
    local tc=Duel.GetFirstTarget()
    if c:IsRelateToEffect(e) and aux.NecroValleyFilter()(c) and Duel.SendtoDeck(c,nil,SEQ_DECKSHUFFLE,REASON_EFFECT)~=0 and c:IsLocation(LOCATION_DECK)
        and Duel.GetLocationCount(tp,LOCATION_SZONE)>0 and tc:IsRelateToEffect(e) and aux.NecroValleyFilter()(tc) then
        Duel.SSet(tp,tc)
    end
end
```

</details>
<details>
<summary>YGOPro/MDPro3</summary>

```lua
--Koakuma the Assistant of the Scarlet Librarian
--スカーレット司書のアシスタント 小悪魔
local s,id,o=GetID()
function s.initial_effect(c)
    aux.AddCodeList(c,14700296) -- itself
    --Special Summon
    local e1=Effect.CreateEffect(c)
    e1:SetDescription(aux.Stringid(id,0))
    e1:SetCategory(CATEGORY_SPECIAL_SUMMON)
    e1:SetType(EFFECT_TYPE_IGNITION)
    e1:SetRange(LOCATION_HAND)
    e1:SetCountLimit(1,id)
    e1:SetCost(s.spcost)
    e1:SetTarget(s.sptg)
    e1:SetOperation(s.spop)
    c:RegisterEffect(e1)
    --Set
    local e2=Effect.CreateEffect(c)
    e2:SetDescription(aux.Stringid(id,1))
    e2:SetCategory(CATEGORY_TODECK+CATEGORY_SSET)
    e2:SetType(EFFECT_TYPE_QUICK_O)
    e2:SetCode(EVENT_FREE_CHAIN)
    e2:SetProperty(EFFECT_FLAG_CARD_TARGET)
    e2:SetRange(LOCATION_GRAVE)
    e2:SetHintTiming(0,TIMING_END_PHASE)
    e2:SetCountLimit(1,id+o)
    e2:SetCondition(s.setcon)
    e2:SetTarget(s.settg)
    e2:SetOperation(s.setop)
    c:RegisterEffect(e2)
end
--e1 effect code
function s.costfilter(c)
    --"Scarlet" monster, except itself
    return c:IsSetCard(0x322) and c:IsType(TYPE_MONSTER) and not c:IsCode(id) and c:IsAbleToGraveAsCost()
end
function s.spcost(e,tp,eg,ep,ev,re,r,rp,chk)
    if chk==0 then return Duel.IsExistingMatchingCard(s.costfilter,tp,LOCATION_DECK,0,1,nil) end
    Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_TOGRAVE)
    local g=Duel.SelectMatchingCard(tp,s.costfilter,tp,LOCATION_DECK,0,1,1,nil)
    Duel.SendtoGrave(g,REASON_COST)
end
function s.sptg(e,tp,eg,ep,ev,re,r,rp,chk)
    if chk==0 then return Duel.GetLocationCount(tp,LOCATION_MZONE)>0
        and e:GetHandler():IsCanBeSpecialSummoned(e,0,tp,false,false) end
    Duel.SetOperationInfo(0,CATEGORY_SPECIAL_SUMMON,e:GetHandler(),1,0,0)
end
function s.spop(e,tp,eg,ep,ev,re,r,rp)
    local c=e:GetHandler()
    if c:IsRelateToEffect(e) then
        Duel.SpecialSummon(c,0,tp,tp,false,false,POS_FACEUP)
    end
    local e1=Effect.CreateEffect(e:GetHandler())
    e1:SetDescription(aux.Stringid(id,2))
    e1:SetType(EFFECT_TYPE_FIELD)
    e1:SetProperty(EFFECT_FLAG_PLAYER_TARGET+EFFECT_FLAG_CLIENT_HINT)
    e1:SetCode(EFFECT_CANNOT_SPECIAL_SUMMON)
    e1:SetTargetRange(1,0)
    e1:SetTarget(s.splimit)
    e1:SetReset(RESET_PHASE+PHASE_END)
    Duel.RegisterEffect(e1,tp)
end
function s.splimit(e,c)
    return c:IsLocation(LOCATION_EXTRA) and not c:IsAttribute(ATTRIBUTE_DARK) 
end
--e2 effect code
function s.setcon(e,tp,eg,ep,ev,re,r,rp)
    return Duel.GetTurnPlayer()==1-tp
end
function s.setfilter(c,e,tp)
    --"Scarlet" Quick-Play Spell
    return c:IsFaceupEx() and c:IsSetCard(0x322) and c:IsType(TYPE_QUICKPLAY) and c:IsSSetable()
end
function s.settg(e,tp,eg,ep,ev,re,r,rp,chk,chkc)
    local c=e:GetHandler()
    if chkc then return chkc:IsLocation(LOCATION_GRAVE+LOCATION_REMOVED) and chkc:IsControler(tp) and s.setfilter(chkc,e,tp) end
    if chk==0 then return Duel.IsExistingTarget(s.setfilter,tp,LOCATION_GRAVE+LOCATION_REMOVED,0,1,nil,e,tp) 
        and c:IsAbleToDeck() end
    Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_SET)
    local g=Duel.SelectTarget(tp,s.setfilter,tp,LOCATION_GRAVE+LOCATION_REMOVED,0,1,1,nil,e,tp)
    Duel.SetOperationInfo(0,CATEGORY_TODECK,c,1,0,0)
    Duel.SetOperationInfo(0,CATEGORY_LEAVE_GRAVE,g,1,0,0)
end
function s.setop(e,tp,eg,ep,ev,re,r,rp)
    local c=e:GetHandler()
    local tc=Duel.GetFirstTarget()
    if c:IsRelateToEffect(e) and aux.NecroValleyFilter()(c) and Duel.SendtoDeck(c,nil,SEQ_DECKSHUFFLE,REASON_EFFECT)~=0 and c:IsLocation(LOCATION_DECK)
        and Duel.GetLocationCount(tp,LOCATION_SZONE)>0 and tc:IsRelateToEffect(e) and aux.NecroValleyFilter()(tc) then
        Duel.SSet(tp,tc)
    end
end
```

</details>

## Miscellaneous
### Artwork sources
- Standard artwork: [https://danbooru.donmai.us/posts/5099617](https://danbooru.donmai.us/posts/5099617)
- Alternate artwork 1, including the Extended Art variant: [From: Touhou Gensou Eclipse](https://danbooru.donmai.us/posts/9237923)