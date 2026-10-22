## General Information
### Card details
<p align="center"><b><u>Divine Spear "Spear the Gungnir"</u></b><br/>
<b>Japanese:</b> <ruby>神<rt>かみ</rt></ruby><ruby>槍<rt>やり</rt></ruby>「スピア・ザ・グングニル」 &middot; <b>Base:</b> 神槍「スピア・ザ・グングニル」 &middot; <b>Kana:</b> かみやり「スピア・ザ・グングニル」 &middot; <b>Rōmaji:</b> Kami Yari "Supia za Gunguniru" &middot; <b>Translated:</b> Divine Spear "Spear the Gungnir"</p>
<p align="center"><img width="300" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/95897494.png">
<img width="300" src="https://i.imgur.com/9EYT3hA.png"></p>
<table align="center">
<tbody>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Card_type">Card type</a></th><td><a href="https://yugipedia.com/wiki/Spell_Card">Spell</a> <img src="https://ms.yugipedia.com//0/09/SPELL.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Property">Property</a></th><td><a href="https://yugipedia.com/wiki/Quick-Play_Spell_Card">Quick-Play</a> <img src="https://ms.yugipedia.com//0/05/Quick-Play.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Password">Password</a></th><td>95897494</td></tr>
<tr><th align="left">Effect types</th><td><a href="https://yugipedia.com/wiki/Condition">Condition</a>, <a href="https://yugipedia.com/wiki/Effect">Effect</a>, <a href="https://yugipedia.com/wiki/Trigger-like_Effect">Trigger-like</a>, <a href="https://yugipedia.com/wiki/Condition">Condition</a></td></tr>
</tbody>
</table>

### Card effect
<details open>
<summary>English</summary>

> (This card is always treated as a "Scarlet" card.)<br/>
If you control "Remilia the Scarlet Devil": Target 1 face-up monster your opponent controls; destroy it, and if you do, inflict damage to your opponent equal to its ATK, also for the rest of this turn after this card resolves, your opponent takes no damage. If a face-up DARK monster(s) you control is destroyed by card effect, while this card is in your GY (except during the Damage Step): You can banish this card; destroy 1 monster your opponent controls. You can only use each effect of "Divine Spear "Spear the Gungnir"" once per turn.

</details>
<details>
<summary>Japanese</summary>

> このカードはルール上「スカーレット」カードとしても扱う。このカード名の①②の効果はそれぞれ１ターンに１度しか使用できず。①：自分フィールドに「スカーレット悪魔 レミリア」が存在する場合、相手フィールドの表側表示モンスター１枚を対象として発動できる。そのモンスターを破壊し、その攻撃力分のダメージを相手に与える。このカードの発動後、ターン終了時まで相手が受ける全てのダメージは０になる。②：このカードが墓地に存在する状態で、自分フィールドの表側表示の闇属族モンスターが効果で破壊された場合、このカードを除外して発動できる。相手フィールドのモンスター１体を破壊する。
</details>

### Gallery
<details>
<summary>English</summary>
<br/>
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/95897494.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/95897495.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/95897496.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/95897497.png">
</details>
<details>
<summary>Japanese</summary>
<br/>
<img width="150" src="https://i.imgur.com/9EYT3hA.png">
<img width="150" src="https://i.imgur.com/B8Ljrqi.png">
<img width="150" src="https://i.imgur.com/8tTiu5E.png">
<img width="150" src="https://i.imgur.com/2cswpMT.png">
</details>

### Effect search categories
- Destroy Monster &middot; Damage LP

## Card script
<details>
<summary>EDOPro</summary>

```lua
--Divine Spear "Spear the Gungnir"
--神槍「スピア・ザ・グングニル」
local s,id=GetID()
function s.initial_effect(c)
    --Destroy 1 monster your opponent controls, and inflict damage equal to its ATK
    local e1=Effect.CreateEffect(c)
    e1:SetDescription(aux.Stringid(id,0))
    e1:SetCategory(CATEGORY_DESTROY+CATEGORY_DAMAGE)
    e1:SetType(EFFECT_TYPE_ACTIVATE)
    e1:SetProperty(EFFECT_FLAG_CARD_TARGET)
    e1:SetCode(EVENT_FREE_CHAIN)
    e1:SetHintTiming(0,TIMINGS_CHECK_MONSTER_E)
    e1:SetCountLimit(1,id)
    e1:SetCondition(s.condition)
    e1:SetTarget(s.target)
    e1:SetOperation(s.activate)
    c:RegisterEffect(e1)
    --Destroy 1 monster your opponent controls
    local e2=Effect.CreateEffect(c)
    e2:SetDescription(aux.Stringid(id,1))
    e2:SetCategory(CATEGORY_DESTROY)
    e2:SetType(EFFECT_TYPE_FIELD+EFFECT_TYPE_TRIGGER_O)
    e2:SetCode(EVENT_DESTROYED)
    e2:SetProperty(EFFECT_FLAG_DELAY)
    e2:SetRange(LOCATION_GRAVE)
    e2:SetCountLimit(1,{id,1})
    e2:SetCondition(s.descon)
    e2:SetCost(Cost.SelfBanish)
    e2:SetTarget(s.destg)
    e2:SetOperation(s.desop)
    c:RegisterEffect(e2)
end
s.listed_names={11091144} --"Remilia the Scarlet Devil"
--e1 effect code
function s.cfilter(c)
    --"Remilia the Scarlet Devil"
    return c:IsFaceup() and c:IsCode(11091144)
end
function s.condition(e,tp,eg,ep,ev,re,r,rp)
    return Duel.IsExistingMatchingCard(s.cfilter,tp,LOCATION_ONFIELD,0,1,nil)
end
function s.filter(c)
    return c:IsFaceup()
end
function s.target(e,tp,eg,ep,ev,re,r,rp,chk,chkc)
    if chkc then return chkc:IsLocation(LOCATION_MZONE) and chkc:IsControler(1-tp) and s.filter(chkc) end
    if chk==0 then return Duel.IsExistingTarget(s.filter,tp,0,LOCATION_MZONE,1,nil) end
    Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_DESTROY)
    local g=Duel.SelectTarget(tp,s.filter,tp,0,LOCATION_MZONE,1,1,nil)
    Duel.SetOperationInfo(0,CATEGORY_DESTROY,g,1,0,0)
	Duel.SetOperationInfo(0,CATEGORY_DAMAGE,nil,0,1-tp,0)
end
function s.activate(e,tp,eg,ep,ev,re,r,rp)
    local tc=Duel.GetFirstTarget()
    if tc and tc:IsRelateToEffect(e) then
        if Duel.Destroy(tc,REASON_EFFECT)>0 then
            Duel.Damage(1-tp,tc:GetAttack(),REASON_EFFECT)
        end
    end
    if e:IsHasType(EFFECT_TYPE_ACTIVATE) then
        local e1=Effect.CreateEffect(e:GetHandler())
        e1:SetDescription(aux.Stringid(id,2))
        e1:SetType(EFFECT_TYPE_FIELD)
        e1:SetProperty(EFFECT_FLAG_PLAYER_TARGET+EFFECT_FLAG_CLIENT_HINT)
        e1:SetCode(EFFECT_CHANGE_DAMAGE)
        e1:SetTargetRange(0,1)
        e1:SetValue(0)
        e1:SetReset(RESET_PHASE+PHASE_END)
        Duel.RegisterEffect(e1,tp)
        local e2=e1:Clone()
        e2:SetCode(EFFECT_NO_EFFECT_DAMAGE)
        e2:SetReset(RESET_PHASE+PHASE_END)
        Duel.RegisterEffect(e2,tp)
    end
end
--e2 effect code
function s.desfilter(c,tp)
    --DARK monster(s)
    return c:IsPreviousPosition(POS_FACEUP) and c:IsPreviousControler(tp)
        and bit.band(c:GetPreviousAttributeOnField(),ATTRIBUTE_DARK)~=0
        and c:IsReason(REASON_EFFECT) and c:IsPreviousLocation(LOCATION_MZONE)
end
function s.descon(e,tp,eg,ep,ev,re,r,rp)
    return eg:IsExists(s.desfilter,1,nil,tp) and not eg:IsContains(e:GetHandler())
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
<summary>YGOPro/MDPro4</summary>

```lua
--Divine Spear "Spear the Gungnir"
--神槍「スピア・ザ・グングニル」
local s,id,o=GetID()
function s.initial_effect(c)
    aux.AddCodeList(c,11091144) --"Remilia the Scarlet Devil"
    --Destroy 1 monster your opponent controls, and inflict damage equal to its ATK
    local e1=Effect.CreateEffect(c)
    e1:SetDescription(aux.Stringid(id,0))
    e1:SetCategory(CATEGORY_DESTROY+CATEGORY_DAMAGE)
    e1:SetType(EFFECT_TYPE_ACTIVATE)
    e1:SetProperty(EFFECT_FLAG_CARD_TARGET)
    e1:SetCode(EVENT_FREE_CHAIN)
    e1:SetHintTiming(0,TIMINGS_CHECK_MONSTER_E)
    e1:SetCountLimit(1,id)
    e1:SetCondition(s.condition)
    e1:SetTarget(s.target)
    e1:SetOperation(s.activate)
    c:RegisterEffect(e1)
    --Destroy 1 monster your opponent controls
    local e2=Effect.CreateEffect(c)
    e2:SetDescription(aux.Stringid(id,1))
    e2:SetCategory(CATEGORY_DESTROY)
    e2:SetType(EFFECT_TYPE_FIELD+EFFECT_TYPE_TRIGGER_O)
    e2:SetCode(EVENT_DESTROYED)
    e2:SetProperty(EFFECT_FLAG_DELAY)
    e2:SetRange(LOCATION_GRAVE)
    e2:SetCountLimit(1,id+o)
    e2:SetCondition(s.descon)
    e2:SetCost(aux.bfgcost)
    e2:SetTarget(s.destg)
    e2:SetOperation(s.desop)
    c:RegisterEffect(e2)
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
    return c:IsFaceup()
end
function s.target(e,tp,eg,ep,ev,re,r,rp,chk,chkc)
    if chkc then return chkc:IsLocation(LOCATION_MZONE) and chkc:IsControler(1-tp) and s.filter(chkc) end
    if chk==0 then return Duel.IsExistingTarget(s.filter,tp,0,LOCATION_MZONE,1,nil) end
    Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_DESTROY)
    local g=Duel.SelectTarget(tp,s.filter,tp,0,LOCATION_MZONE,1,1,nil)
    Duel.SetOperationInfo(0,CATEGORY_DESTROY,g,1,0,0)
	Duel.SetOperationInfo(0,CATEGORY_DAMAGE,nil,0,1-tp,0)
end
function s.activate(e,tp,eg,ep,ev,re,r,rp)
    local tc=Duel.GetFirstTarget()
    if tc and tc:IsRelateToEffect(e) then
        if Duel.Destroy(tc,REASON_EFFECT)>0 then
            Duel.Damage(1-tp,tc:GetAttack(),REASON_EFFECT)
        end
    end
    if e:IsHasType(EFFECT_TYPE_ACTIVATE) then
        local e1=Effect.CreateEffect(e:GetHandler())
        e1:SetDescription(aux.Stringid(id,2))
        e1:SetType(EFFECT_TYPE_FIELD)
        e1:SetProperty(EFFECT_FLAG_PLAYER_TARGET+EFFECT_FLAG_CLIENT_HINT)
        e1:SetCode(EFFECT_CHANGE_DAMAGE)
        e1:SetTargetRange(0,1)
        e1:SetValue(0)
        e1:SetReset(RESET_PHASE+PHASE_END)
        Duel.RegisterEffect(e1,tp)
        local e2=e1:Clone()
        e2:SetCode(EFFECT_NO_EFFECT_DAMAGE)
        e2:SetReset(RESET_PHASE+PHASE_END)
        Duel.RegisterEffect(e2,tp)
    end
end
--e2 effect code
function s.desfilter(c,tp)
    --DARK monster(s)
    return c:IsPreviousPosition(POS_FACEUP) and c:IsPreviousControler(tp)
        and bit.band(c:GetPreviousAttributeOnField(),ATTRIBUTE_DARK)~=0
        and c:IsReason(REASON_EFFECT) and c:IsPreviousLocation(LOCATION_MZONE)
end
function s.descon(e,tp,eg,ep,ev,re,r,rp)
    return eg:IsExists(s.desfilter,1,nil,tp) and not eg:IsContains(e:GetHandler())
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
- Standard artwork: [https://danbooru.donmai.us/posts/1394417](https://danbooru.donmai.us/posts/1394417)
- Alternate artwork 1: [https://x.com/itiyann/status/498468154629054464](https://x.com/itiyann/status/498468154629054464)
- Alternate artwork 2: [https://www.pixiv.net/en/artworks/18018954](https://www.pixiv.net/en/artworks/18018954)
- Alternate artwork 3: [https://www.pixiv.net/en/artworks/7641478](https://www.pixiv.net/en/artworks/7641478)