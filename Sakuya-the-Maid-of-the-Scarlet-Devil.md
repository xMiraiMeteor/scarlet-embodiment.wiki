## General Information
### Card details
<p align="center"><b><u>Sakuya the Maid of the Scarlet Devil</u></b><br/>
<b>Japanese:</b> スカーレット悪魔のメイド <ruby>咲<rt>さく</rt></ruby><ruby>夜<rt>や</rt></ruby> &middot; <b>Base:</b> スカーレット悪魔のメイド 咲夜 &middot; <b>Kana:</b> スカーレット悪魔のメイド さくや &middot; <b>Rōmaji:</b> Sukāretto Akuma no Meido Sakuya &middot; <b>Translated:</b> Scarlet Devil Maid Sakuya</p>
<p align="center"><img width="300" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/90140333.png">
<img width="300" src="https://i.imgur.com/EGjz7ve.png"></p>
<table align="center">
<tbody>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Card_type">Card type</a></th><td><a href="https://yugipedia.com/wiki/Monster_Card">Monster</a></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Attribute">Attribute</a></th><td><a href="https://yugipedia.com/wiki/DARK">DARK</a> <img src="https://ms.yugipedia.com//d/de/DARK.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Type">Types</a</th><td><a href="https://yugipedia.com/wiki/Spellcaster">Spellcaster</a> / <a href="https://yugipedia.com/wiki/Synchro_Monster">Synchro</a> / <a href="https://yugipedia.com/wiki/Effect_Monster">Effect</a></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Level">Level</a></th><td>8 <img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/ATK">ATK</a> / <a href="https://yugipedia.com/wiki/DEF">DEF</a></th><td>2600 / 600</td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Password">Password</a></th><td>90140333</td></tr>
<tr><th align="left">Effect types</th><td><a href="https://yugipedia.com/wiki/Quick_Effect">Quick</a>, <a href="https://yugipedia.com/wiki/Quick_Effect">Quick</a>, <a href="https://yugipedia.com/wiki/Condition">Condition</a></td></tr>
</tbody>
</table>

### Card effect
<details open>
<summary>English</summary>

> 1 Tuner + 1+ non-Tuner DARK monsters<br/>
When your opponent activates a card or effect while you control a Zombie monster (Quick Effect): You can negate the activation, and if you do, destroy that card. During the Main Phase (Quick Effect): You can banish this card until the End Phase; until the end of this turn, "Scarlet" monsters you control cannot be destroyed by your opponent's card effects. You can only use each effect of "Sakuya the Maid of the Scarlet Devil" once per turn.

</details>
<details>
<summary>Japanese</summary>

> チューナー＋チューナー以外の闇属性モンスター１体以上<br/>
このカード名の①②の効果はそれぞれ１ターンに１度しか使用できない。①：自分フィールドにアンデット族モンスターが存在し、相手が魔法・罠・モンスターの効果を発動した時に発動できる。その発動を無効にし破壊する。②：自分・相手のメインフェイズに、フィールドのこのカードをエンドフェイズまで除外して発動できる。ターン終了時まで、自分フィールドの「スカーレット」モンスターは相手の効果では破壊されない。

</details>

### Gallery
<details>
<summary>English</summary>
<br/>
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/90140333.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/90140334.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/90140335.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/90140336.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/90140337.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/90140338.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/90140339.png">
</details>

<details>
<summary>Japanese</summary>
<br/>
<img width="150" src="https://i.imgur.com/EGjz7ve.png">
<img width="150" src="https://i.imgur.com/44BwiGQ.png">
<img width="150" src="https://i.imgur.com/f1I7yc3.png">
<img width="150" src="https://i.imgur.com/RiyvFns.png">
<img width="150" src="https://i.imgur.com/98HcGxn.png">
<img width="150" src="https://i.imgur.com/Yx8YTsa.png">
<img width="150" src="https://i.imgur.com/Ee3s2hf.png">
</details>

### Effect search categories
- Negate Activation
## Card script
<details>
<summary>EDOPro</summary>

```lua
--Sakuya the Maid of the Scarlet Devil
--スカーレット悪魔のメイド 咲夜
local s,id=GetID()
function s.initial_effect(c)
	c:EnableReviveLimit()
    --Synchro Materials: 1 Tuner + 1+ non-Tuner DARK monsters
	Synchro.AddProcedure(c,nil,1,1,Synchro.NonTunerEx(Card.IsAttribute,ATTRIBUTE_DARK),1,99)
    --Negates a card activation while you control a Zombie monster
	local e1=Effect.CreateEffect(c)
	e1:SetDescription(aux.Stringid(id,0))
	e1:SetCategory(CATEGORY_NEGATE+CATEGORY_DESTROY)
	e1:SetType(EFFECT_TYPE_QUICK_O)
	e1:SetProperty(EFFECT_FLAG_DAMAGE_STEP+EFFECT_FLAG_DAMAGE_CAL)
	e1:SetCode(EVENT_CHAINING)
	e1:SetRange(LOCATION_MZONE)
	e1:SetCountLimit(1,id)
	e1:SetCondition(s.negcon)
	e1:SetTarget(s.negtg)
	e1:SetOperation(s.negop)
	c:RegisterEffect(e1)
    --"Scarlet" monsters you control cannot be destroyed by card effects
	local e2=Effect.CreateEffect(c)
	e2:SetDescription(aux.Stringid(id,1))
	e2:SetType(EFFECT_TYPE_QUICK_O)
	e2:SetCode(EVENT_FREE_CHAIN)
	e2:SetRange(LOCATION_MZONE)
	e2:SetCountLimit(1,{id,1})
	e2:SetCondition(function() return Duel.IsMainPhase() end)
	e2:SetCost(s.indcost)
	e2:SetOperation(s.indop)
	c:RegisterEffect(e2)
end
s.listed_series={0x322}
--e1 effect code
function s.negcfilter(c)
	--Zombie monster
	return c:IsFaceup() and c:IsRace(RACE_ZOMBIE)
end
function s.negcon(e,tp,eg,ep,ev,re,r,rp)
	return rp==1-tp and not e:GetHandler():IsStatus(STATUS_BATTLE_DESTROYED) and Duel.IsChainNegatable(ev)
		and Duel.IsExistingMatchingCard(s.negcfilter,tp,LOCATION_MZONE,0,1,nil)
end
function s.negtg(e,tp,eg,ep,ev,re,r,rp,chk)
	if chk==0 then return true end
	local rc=re:GetHandler()
	Duel.SetOperationInfo(0,CATEGORY_NEGATE,eg,1,tp,0)
	if rc:IsDestructable() and rc:IsRelateToEffect(re) then
		Duel.SetOperationInfo(0,CATEGORY_DESTROY,eg,1,tp,0)
	end
end
function s.negop(e,tp,eg,ep,ev,re,r,rp)
	if Duel.NegateActivation(ev) and re:GetHandler():IsRelateToEffect(re) then
		Duel.Destroy(eg,REASON_EFFECT)
	end
end
--e2 effect code
function s.indcost(e,tp,eg,ep,ev,re,r,rp,chk)
	local c=e:GetHandler()
	if chk==0 then return c:IsAbleToRemoveAsCost() end
	--Banish this card until the End Phase
	aux.RemoveUntil(c,nil,REASON_COST,PHASE_END,id,e,tp,aux.DefaultFieldReturnOp)
end
function s.indop(e,tp,eg,ep,ev,re,r,rp)
	local c=e:GetHandler()
	local e1=Effect.CreateEffect(c)
	e1:SetType(EFFECT_TYPE_FIELD)
	e1:SetCode(EFFECT_INDESTRUCTABLE_EFFECT)
	e1:SetValue(aux.indoval)
	e1:SetTargetRange(LOCATION_MZONE,0)
	e1:SetTarget(aux.TargetBoolFunction(Card.IsSetCard,0x322))
	e1:SetReset(RESET_PHASE|PHASE_END)
	Duel.RegisterEffect(e1,tp)
end
```

</details>
<details>
<summary>YGOPro/MDPro4</summary>

```lua
--Sakuya the Maid of the Scarlet Devil
--スカーレット悪魔のメイド 咲夜
local s,id,o=GetID()
function s.initial_effect(c)
	c:EnableReviveLimit()
	--Synchro Materials: 1 Tuner + 1+ non-Tuner DARK monsters
	aux.AddSynchroProcedure(c,nil,aux.NonTuner(Card.IsAttribute,ATTRIBUTE_DARK),1)
    --Negates a card activation while you control a Zombie monster
	local e1=Effect.CreateEffect(c)
	e1:SetDescription(aux.Stringid(id,0))
	e1:SetCategory(CATEGORY_NEGATE+CATEGORY_DESTROY)
	e1:SetProperty(EFFECT_FLAG_DAMAGE_STEP+EFFECT_FLAG_DAMAGE_CAL)
	e1:SetType(EFFECT_TYPE_QUICK_O)
	e1:SetCode(EVENT_CHAINING)
	e1:SetRange(LOCATION_MZONE)
	e1:SetCountLimit(1,id)
	e1:SetCondition(s.discon)
	e1:SetTarget(s.distg)
	e1:SetOperation(s.disop)
	c:RegisterEffect(e1)
    --"Scarlet" monsters you control cannot be destroyed by card effects
	local e2=Effect.CreateEffect(c)
	e2:SetDescription(aux.Stringid(id,1))
	e2:SetType(EFFECT_TYPE_QUICK_O)
	e2:SetCode(EVENT_FREE_CHAIN)
	e2:SetRange(LOCATION_MZONE)
	e2:SetHintTiming(0,TIMINGS_CHECK_MONSTER+TIMING_MAIN_END)
	e2:SetCountLimit(1,id+o)
	e2:SetCondition(s.indcon)
	e2:SetCost(s.indcost)
	e2:SetOperation(s.indop)
	c:RegisterEffect(e2)
end
--e1 effect code
function s.cfilter(c)
	--Zombie monster
	return c:IsFaceup() and c:IsRace(RACE_ZOMBIE)
end
function s.discon(e,tp,eg,ep,ev,re,r,rp)
	return rp==1-tp and not e:GetHandler():IsStatus(STATUS_BATTLE_DESTROYED) and Duel.IsChainNegatable(ev)
		and Duel.IsExistingMatchingCard(s.cfilter,tp,LOCATION_MZONE,0,1,nil)
end
function s.distg(e,tp,eg,ep,ev,re,r,rp,chk)
	if chk==0 then return true end
	Duel.SetOperationInfo(0,CATEGORY_NEGATE,eg,1,0,0)
	if re:GetHandler():IsDestructable() and re:GetHandler():IsRelateToEffect(re) then
		Duel.SetOperationInfo(0,CATEGORY_DESTROY,eg,1,0,0)
	end
end
function s.disop(e,tp,eg,ep,ev,re,r,rp)
	local c=e:GetHandler()
	if Duel.NegateActivation(ev) and re:GetHandler():IsRelateToEffect(re) then
		Duel.Destroy(eg,REASON_EFFECT)
	end
end
--e2 effect code
function s.indcon(e,tp,eg,ep,ev,re,r,rp)
	local ph=Duel.GetCurrentPhase()
	return ph==PHASE_MAIN1 or ph==PHASE_MAIN2
end
function s.indcost(e,tp,eg,ep,ev,re,r,rp,chk)
	local c=e:GetHandler()
	if chk==0 then return c:IsAbleToRemoveAsCost() end
	if Duel.Remove(c,0,REASON_COST+REASON_TEMPORARY)~=0 and c:GetOriginalCode()==id then
		c:RegisterFlagEffect(id,RESET_EVENT+RESETS_STANDARD+RESET_PHASE+PHASE_END,EFFECT_FLAG_CLIENT_HINT,1,0,aux.Stringid(id,2))
		--Banish this card until the End Phase
		local e1=Effect.CreateEffect(c)
		e1:SetType(EFFECT_TYPE_FIELD+EFFECT_TYPE_CONTINUOUS)
		e1:SetCode(EVENT_PHASE+PHASE_END)
		e1:SetReset(RESET_PHASE+PHASE_END)
		e1:SetLabelObject(c)
		e1:SetCountLimit(1)
		e1:SetOperation(s.retop)
		Duel.RegisterEffect(e1,tp)
	end
end
function s.retop(e,tp,eg,ep,ev,re,r,rp)
	Duel.ReturnToField(e:GetLabelObject())
end
function s.indop(e,tp,eg,ep,ev,re,r,rp)
	local c=e:GetHandler()
	local e1=Effect.CreateEffect(c)
	e1:SetType(EFFECT_TYPE_FIELD)
	e1:SetCode(EFFECT_INDESTRUCTABLE_EFFECT)
	e1:SetValue(aux.indoval)
	e1:SetTargetRange(LOCATION_MZONE,0)
	e1:SetTarget(aux.TargetBoolFunction(Card.IsSetCard,0x322))
	e1:SetReset(RESET_PHASE+PHASE_END)
	Duel.RegisterEffect(e1,tp)
end
```

</details>

## Miscellaneous
### Artwork sources
- Standard artwork: [https://www.pixiv.net/en/artworks/39142971](https://www.pixiv.net/en/artworks/39142971)
- Alternate artwork 1, including the Extended Art variant: [From: Touhou Gensou Eclipse](https://danbooru.donmai.us/posts/10140228)
- Alternate artwork 2, including the Extended Art variant: [From: Touhou Gensou Eclipse](https://danbooru.donmai.us/posts/10140257)
- Alternate artwork 3: [https://www.pixiv.net/en/artworks/105287025](https://www.pixiv.net/en/artworks/105287025)
- Alternate artwork 4: [https://www.pixiv.net/en/artworks/150033282](https://www.pixiv.net/en/artworks/150033282)

### Original version
<img width="300" src="https://i.imgur.com/1yFFwK2.png">