## General Information
### Card details
<p align="center"><b><u>Flandre the Devil of Scarlet Blood</u></b><br/>
<b>Japanese:</b> スカーレット<ruby>血<rt>けつ</rt></ruby><ruby>液<rt>えき</rt></ruby>の<ruby>悪<rt>あく</rt></ruby><ruby>魔<rt>ま</rt></ruby> フランドール &middot; <b>Base:</b> スカーレット血液の悪魔 フランドール &middot; <b>Kana:</b> スカーレットけつえきのあくま フランドール &middot; <b>Rōmaji:</b> Sukāretto Ketsueki no Akuma Furandōru &middot; <b>Translated:</b> Scarlet Blood Devil Flandre</p>
<p align="center"><img width="300" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/12993025.png">
<img width="300" src="https://i.imgur.com/ha9oFZo.png"></p>
<table align="center">
<tbody>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Card_type">Card type</a></th><td><a href="https://yugipedia.com/wiki/Monster_Card">Monster</a></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Attribute">Attribute</a></th><td><a href="https://yugipedia.com/wiki/DARK">DARK</a> <img src="https://ms.yugipedia.com//d/de/DARK.svg" width="28"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Type">Types</a</th><td><a href="https://yugipedia.com/wiki/Zombie">Zombie</a> / <a href="https://yugipedia.com/wiki/Fusion_Monster">Fusion</a> / <a href="https://yugipedia.com/wiki/Effect_Monster">Effect</a></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Level">Level</a></th><td>10 <img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"><img src="https://ms.yugipedia.com//e/e3/CG_Star.svg" width="18"></td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/ATK">ATK</a> / <a href="https://yugipedia.com/wiki/DEF">DEF</a></th><td>3600 / 1600</td></tr>
<tr><th align="left"><a href="https://yugipedia.com/wiki/Password">Password</a></th><td>12993025</td></tr>
<tr><th align="left">Effect types</th><td><a href="https://yugipedia.com/wiki/Summoning_condition">Summoning condition</a>, <a href="https://yugipedia.com/wiki/Unclassified_effect">Unclassified</a>, <a href="https://yugipedia.com/wiki/Condition">Condition</a>, <a href="https://yugipedia.com/wiki/Trigger_Effect">Trigger</a>, <a href="https://yugipedia.com/wiki/Quick_Effect">Quick</a></td></tr>
</tbody>
</table>

### Card effect
<details open>
<summary>English</summary>

> "Flandre the Scarlet Devil's Sister" + 1 DARK Fusion or Synchro Monster<br/>
Must be Fusion Summoned. This card's name becomes "Flandre the Scarlet Devil's Sister" while on the field or in the GY. You can only use each of the following effects of "Flandre the Devil of Scarlet Blood" once per turn. If this card is Special Summoned: You can destroy all cards your opponent controls. (Quick Effect): You can banish 1 DARK Fusion, Synchro, Xyz, or Link Monster from your GY; make your opponent banish 1 monster from their field face-down.

</details>
<details>
<summary>Japanese</summary>

> 「スカーレット悪魔の{妹|いもうと} フランドール」 + 闇属性融合・Ｓモンスター<br/>
このカードは融合召喚でしか特殊召喚できない。このカード名の②③の効果は１ターンに１度しか使用できない。①：このカードのカード名は、フィールド・墓地に存在する限り「スカーレット悪魔の{妹|いもうと}フランドール」として扱う。②：このカードが特殊召喚した場合に発動できる。相手フィールドのカードを全て破壊する。③：自分・相手ターンに、墓地から闇属性融合・Ｓ・Ｘ・Ｌモンスター１枚を除外して発動できる。相手は自身のフィールドから１枚のモンスターを裏側で除外しなければならない。

</details>

### Gallery
<details>
<summary>English</summary>
<br/>
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/12993025.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/12993026.png">
<img width="150" src="https://raw.githubusercontent.com/xMiraiMeteor/scarlet-embodiment/refs/heads/main/pics/12993027.png">
</details>

<details>
<summary>Japanese</summary>
<br/>
<img width="150" src="https://i.imgur.com/ha9oFZo.png">
<img width="150" src="https://i.imgur.com/UeOlN5W.png">
<img width="150" src="https://i.imgur.com/DvNwhvW.png">
</details>

### Effect search categories
- Destroy Monster &middot; Destroy Spell/Trap &middot; Banish
## Card script
<details>
<summary>EDOPro</summary>

```lua
--Flandre the Devil of Scarlet Blood
--スカーレット血液の悪魔 フランドール
local s,id=GetID()
function s.initial_effect(c)
	c:EnableReviveLimit()
	--Fusion Materials: "Flandre the Scarlet Devil's Sister" + 1 Fusion or Synchro Monster
	Fusion.AddProcMix(c,true,true,89155913,s.matfilter)
    --Must be Fusion Summoned
	local e1=Effect.CreateEffect(c)
	e1:SetType(EFFECT_TYPE_SINGLE)
	e1:SetProperty(EFFECT_FLAG_CANNOT_DISABLE+EFFECT_FLAG_UNCOPYABLE)
	e1:SetCode(EFFECT_SPSUMMON_CONDITION)
	e1:SetValue(aux.fuslimit)
	c:RegisterEffect(e1)
	--This card's name becomes "Flandre the Scarlet Devil's Sister" while on the field or in the GY
	local e2=Effect.CreateEffect(c)
	e2:SetType(EFFECT_TYPE_SINGLE)
	e2:SetProperty(EFFECT_FLAG_SINGLE_RANGE)
	e2:SetCode(EFFECT_CHANGE_CODE)
	e2:SetRange(LOCATION_MZONE|LOCATION_GRAVE)
	e2:SetValue(89155913)
	c:RegisterEffect(e2)
    --Destroy all cards your opponent controls
	local e3=Effect.CreateEffect(c)
	e3:SetDescription(aux.Stringid(id,0))
	e3:SetCategory(CATEGORY_DESTROY)
	e3:SetType(EFFECT_TYPE_SINGLE+EFFECT_TYPE_TRIGGER_O)
	e3:SetProperty(EFFECT_FLAG_DELAY)
	e3:SetCode(EVENT_SPSUMMON_SUCCESS)
	e3:SetCountLimit(1,id)
	e3:SetTarget(s.destg)
	e3:SetOperation(s.desop)
	c:RegisterEffect(e3)
    --Make your opponent banish 1 monster from their field
	local e4=Effect.CreateEffect(c)
	e4:SetDescription(aux.Stringid(id,1))
	e4:SetCategory(CATEGORY_REMOVE)
	e4:SetType(EFFECT_TYPE_QUICK_O)
	e4:SetCode(EVENT_FREE_CHAIN)
	e4:SetRange(LOCATION_MZONE)
	e4:SetHintTiming(0,TIMING_MAIN_END|TIMINGS_CHECK_MONSTER)
	e4:SetCountLimit(1,{id,1})
	e4:SetCost(s.rmcost)
	e4:SetTarget(s.rmtg)
	e4:SetOperation(s.rmop)
	c:RegisterEffect(e4)
end
s.listed_names={89155913} --"Flandre the Scarlet Devil's Sister"
--Material filter
function s.matfilter(c,fc,sumtype,tp)
	return c:IsAttribute(ATTRIBUTE_DARK,fc,sumtype,tp) and c:IsType(TYPE_FUSION|TYPE_SYNCHRO,fc,sumtype,tp)
end
--e3 effect code
function s.destg(e,tp,eg,ep,ev,re,r,rp,chk)
	local g=Duel.GetFieldGroup(tp,0,LOCATION_ONFIELD)
	if chk==0 then return #g>0 end
	Duel.SetOperationInfo(0,CATEGORY_DESTROY,g,#g,tp,0)
end
function s.desop(e,tp,eg,ep,ev,re,r,rp)
	local g=Duel.GetFieldGroup(tp,0,LOCATION_ONFIELD)
	if #g>0 then
		Duel.Destroy(g,REASON_EFFECT)
	end
end
--e4 effect code
function s.rmfilter(c,atk)
	--DARK Fusion, Synchro, Xyz, or Link Monster
	return c:IsAttribute(ATTRIBUTE_DARK) and c:IsType(TYPE_FUSION|TYPE_SYNCHRO|TYPE_XYZ|TYPE_LINK) and c:IsMonster() and c:IsAbleToRemove()
end
function s.rmcost(e,tp,eg,ep,ev,re,r,rp,chk)
	if chk==0 then return Duel.IsExistingMatchingCard(s.rmfilter,tp,LOCATION_GRAVE,0,1,nil) end
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_REMOVE)
	local g=Duel.SelectMatchingCard(tp,s.rmfilter,tp,LOCATION_GRAVE,0,1,1,nil)
	Duel.Remove(g,POS_FACEUP,REASON_COST)
end
function s.rmtg(e,tp,eg,ep,ev,re,r,rp,chk)
	if chk==0 then return Duel.IsExistingMatchingCard(Card.IsAbleToRemove,tp,0,LOCATION_MZONE,1,nil,1-tp) end
	Duel.SetOperationInfo(0,CATEGORY_REMOVE,nil,1,1-tp,LOCATION_MZONE)
end
function s.rmop(e,tp,eg,ep,ev,re,r,rp)
	local hg=Duel.GetFieldGroup(tp,0,LOCATION_MZONE)
	if Duel.IsPlayerAffectedByEffect(1-tp,30459350) or #hg==0 then return end
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_REMOVE)
	local g=hg:Select(1-tp,1,1,nil)
	local tc=g:GetFirst()
	Duel.Remove(g,POS_FACEDOWN,REASON_EFFECT,PLAYER_NONE,1-tp)
end
```

</details>
<details>
<summary>YGOPro/MDPro3</summary>

```lua
--Flandre the Devil of Scarlet Blood
--スカーレット血液の悪魔 フランドール
local s,id,o=GetID()
function s.initial_effect(c)
	aux.AddCodeList(c,89155913) --"Flandre the Scarlet Devil's Sister"
	c:EnableReviveLimit()
	--Fusion Materials: "Flandre the Scarlet Devil's Sister" + 1 Fusion or Synchro Monster
	aux.AddFusionProcFun2(c,89155913,s.fusmatfilter,true)
	--Must be Fusion Summoned
	local e1=Effect.CreateEffect(c)
	e1:SetType(EFFECT_TYPE_SINGLE)
	e1:SetProperty(EFFECT_FLAG_CANNOT_DISABLE+EFFECT_FLAG_UNCOPYABLE)
	e1:SetCode(EFFECT_SPSUMMON_CONDITION)
	e1:SetValue(aux.fuslimit)
	c:RegisterEffect(e1)
	--This card's name becomes "Flandre the Scarlet Devil's Sister" while on the field or in the GY
	aux.EnableChangeCode(c,89155913,LOCATION_MZONE+LOCATION_GRAVE)
	--Destroy all cards your opponent controls
	local e3=Effect.CreateEffect(c)
	e3:SetDescription(aux.Stringid(id,0))
	e3:SetCategory(CATEGORY_DESTROY)
	e3:SetType(EFFECT_TYPE_SINGLE+EFFECT_TYPE_TRIGGER_O)
	e3:SetCode(EVENT_SPSUMMON_SUCCESS)
	e3:SetProperty(EFFECT_FLAG_DELAY)
	e3:SetCountLimit(1,id)
	e3:SetTarget(s.destg)
	e3:SetOperation(s.desop)
	c:RegisterEffect(e3)
	--Make your opponent banish 1 monster from their field
	local e4=Effect.CreateEffect(c)
	e4:SetDescription(aux.Stringid(id,1))
	e4:SetCategory(CATEGORY_REMOVE)
	e4:SetType(EFFECT_TYPE_QUICK_O)
	e4:SetCode(EVENT_FREE_CHAIN)
	e4:SetRange(LOCATION_MZONE)
	e4:SetHintTiming(0,TIMING_MAIN_END+TIMINGS_CHECK_MONSTER)
	e4:SetCountLimit(1,id+o)
	e4:SetCost(s.rmcost)
	e4:SetTarget(s.rmtg)
	e4:SetOperation(s.rmop)
	c:RegisterEffect(e4)
end
--Material filter
function s.fusmatfilter(c)
	return c:IsFusionAttribute(ATTRIBUTE_DARK) and c:IsFusionType(TYPE_FUSION+TYPE_SYNCHRO)
end
--e3 effect code
function s.destg(e,tp,eg,ep,ev,re,r,rp,chk)
	if chk==0 then return Duel.IsExistingMatchingCard(aux.TRUE,tp,0,LOCATION_ONFIELD,1,nil) end
	local g=Duel.GetMatchingGroup(aux.TRUE,tp,0,LOCATION_ONFIELD,nil)
	Duel.SetOperationInfo(0,CATEGORY_DESTROY,g,g:GetCount(),0,0)
end
function s.desop(e,tp,eg,ep,ev,re,r,rp)
	local g=Duel.GetMatchingGroup(aux.TRUE,tp,0,LOCATION_ONFIELD,nil)
	Duel.Destroy(g,REASON_EFFECT)
end
--e4 effect code
function s.rmdesfilter(c,atk)
	--DARK Fusion, Synchro, Xyz, or Link Monster
	return c:IsAttribute(ATTRIBUTE_DARK) and c:IsType(TYPE_FUSION+TYPE_SYNCHRO+TYPE_XYZ+TYPE_LINK) and c:IsAbleToRemove()
end
function s.rmcost(e,tp,eg,ep,ev,re,r,rp,chk)
	if chk==0 then return Duel.IsExistingMatchingCard(s.rmdesfilter,tp,LOCATION_GRAVE,0,1,nil) end
	Duel.Hint(HINT_SELECTMSG,tp,HINTMSG_REMOVE)
	local g=Duel.SelectMatchingCard(tp,s.rmdesfilter,tp,LOCATION_GRAVE,0,1,1,nil)
	Duel.Remove(g,POS_FACEUP,REASON_COST)
end
function s.rmtg(e,tp,eg,ep,ev,re,r,rp,chk)
	if chk==0 then return Duel.IsExistingMatchingCard(Card.IsAbleToRemove,tp,0,LOCATION_MZONE,1,nil,1-tp) end
	Duel.SetOperationInfo(0,CATEGORY_REMOVE,nil,1,1-tp,LOCATION_MZONE)
end
function s.rmop(e,tp,eg,ep,ev,re,r,rp)
	local g=Duel.GetMatchingGroup(Card.IsAbleToRemove,tp,0,LOCATION_MZONE,nil,1-tp)
	if g:GetCount()==0 then return end
	Duel.Hint(HINT_SELECTMSG,1-tp,HINTMSG_REMOVE)
	local tc=g:Select(1-tp,1,1,nil):GetFirst()
	Duel.Remove(tc,POS_FACEDOWN,REASON_EFFECT)
end
```

</details>

## Miscellaneous
### Artwork sources
- Standard artwork: [https://danbooru.donmai.us/posts/52492](https://danbooru.donmai.us/posts/52492)
- Alternate artwork 1, including the Extended Art variant: [From: Touhou Gensou Eclipse](https://danbooru.donmai.us/posts/8774177)

### Original version
<img width="300" src="https://i.imgur.com/PNhwrkl.png">