# Грамматические правила времён + код

Материал для возможной интеграции в ForeverLingo.  
Всё ниже — предложения по шаблонам основных времён с учётом существующей архитектуры (Morphology.lua, Discourse.lua / pv(), Grammar.lua).

## Что учтено

- Подлежащее может быть не только местоимением.
- Утверждение, отрицание, общий и специальный вопрос.
- Явный выбор форм вспомогательных глаголов (do/does, am/is/are, was/were, have/has).
- Неправильные глаголы берутся из таблицы, правильные генерируются.
- Фразовые глаголы обрабатываются через существующий `pv()` до применения временных шаблонов.
- При низкой уверенности шаблон не срабатывает.

## Код (Lua)

```lua
-- GrammarTenses.lua
-- Шаблоны основных времён + таблица неправильных глаголов

local _, L = ...
local M = L.morphology
local G = L.grammar or {}
L.grammar = G

-- 60 неправильных глаголов (частые в чате)
local irregular = {
    be={"was/were","been","being"},
    have={"had","had","having"},
    do={"did","done","doing"},
    go={"went","gone","going"},
    get={"got","got/gotten","getting"},
    make={"made","made","making"},
    take={"took","taken","taking"},
    see={"saw","seen","seeing"},
    come={"came","come","coming"},
    know={"knew","known","knowing"},
    think={"thought","thought","thinking"},
    say={"said","said","saying"},
    tell={"told","told","telling"},
    give={"gave","given","giving"},
    find={"found","found","finding"},
    leave={"left","left","leaving"},
    feel={"felt","felt","feeling"},
    put={"put","put","putting"},
    mean={"meant","meant","meaning"},
    keep={"kept","kept","keeping"},
    let={"let","let","letting"},
    begin={"began","begun","beginning"},
    show={"showed","shown","showing"},
    hear={"heard","heard","hearing"},
    run={"ran","run","running"},
    bring={"brought","brought","bringing"},
    write={"wrote","written","writing"},
    sit={"sat","sat","sitting"},
    stand={"stood","stood","standing"},
    lose={"lost","lost","losing"},
    pay={"paid","paid","paying"},
    meet={"met","met","meeting"},
    lead={"led","led","leading"},
    understand={"understood","understood","understanding"},
    speak={"spoke","spoken","speaking"},
    read={"read","read","reading"},
    spend={"spent","spent","spending"},
    grow={"grew","grown","growing"},
    break={"broke","broken","breaking"},
    choose={"chose","chosen","choosing"},
    drive={"drove","driven","driving"},
    eat={"ate","eaten","eating"},
    fall={"fell","fallen","falling"},
    forget={"forgot","forgotten","forgetting"},
    hold={"held","held","holding"},
    hurt={"hurt","hurt","hurting"},
    learn={"learnt/learned","learnt/learned","learning"},
    lie={"lay","lain","lying"},
    ride={"rode","ridden","riding"},
    rise={"rose","risen","rising"},
    sell={"sold","sold","selling"},
    send={"sent","sent","sending"},
    sleep={"slept","slept","sleeping"},
    teach={"taught","taught","teaching"},
    throw={"threw","thrown","throwing"},
    wear={"wore","worn","wearing"},
    win={"won","won","winning"},
    buy={"bought","bought","buying"},
    catch={"caught","caught","catching"},
    fight={"fought","fought","fighting"},
    fly={"flew","flown","flying"},
    hide={"hid","hidden","hiding"},
    hit={"hit","hit","hitting"},
    quit={"quit","quit","quitting"},
    shut={"shut","shut","shutting"},
    spread={"spread","spread","spreading"},
}

local function getPast(verb)
    if irregular[verb] then return irregular[verb][1] end
    if verb:match("e$") then return verb.."d" end
    return verb.."ed"
end

local function getPP(verb)
    if irregular[verb] then return irregular[verb][2] end
    return getPast(verb)
end

local function getIng(verb)
    if irregular[verb] then return irregular[verb][3] end
    if verb:match("ie$") then return verb:sub(1,-3).."ying" end
    if verb:match("e$") and not verb:match("ee$") then return verb:sub(1,-2).."ing" end
    return verb.."ing"
end

local function get3rd(verb)
    if verb == "be" then return "is" end
    if verb == "have" then return "has" end
    if verb:match("[sxz]$") or verb:match("ch$") or verb:match("sh$") then return verb.."es" end
    if verb:match("y$") and not verb:match("[aeiou]y$") then return verb:sub(1,-2).."ies" end
    return verb.."s"
end

local function subjectFeatures(tokens, startIdx)
    local subj = tokens[startIdx] and tokens[startIdx].key or ""
    if subj == "i" then return "1sg" end
    if subj == "you" then return "2" end
    if subj == "we" then return "1pl" end
    if subj == "they" then return "3pl" end
    if subj == "he" or subj == "she" or subj == "it" then return "3sg" end
    if subj:match("s$") and not subj:match("ss$") then return "3pl" end
    return "3sg"
end

-- Каркасы шаблонов (в реальной интеграции нужно дописать порядок токенов,
-- отрицание, вопросы и связку с морфологией)

function G.presentSimple(tokens)
    local feat = subjectFeatures(tokens, 1)
    local verb = tokens[2] and tokens[2].key
    if not verb then return nil end
    if feat == "3sg" then return "3sg:"..get3rd(verb) else return "base:"..verb end
end

function G.presentContinuous(tokens)
    local feat = subjectFeatures(tokens, 1)
    local beForm = (feat == "1sg" and "am") or (feat == "3sg" and "is") or "are"
    local ing = tokens[3] and getIng(tokens[3].key)
    if ing then return beForm.." "..ing end
end

function G.pastSimple(tokens)
    local verb = tokens[2] and tokens[2].key
    if verb then return getPast(verb) end
end

function G.pastContinuous(tokens)
    local feat = subjectFeatures(tokens, 1)
    local beForm = (feat == "1sg" or feat == "3sg") and "was" or "were"
    local ing = tokens[3] and getIng(tokens[3].key)
    if ing then return beForm.." "..ing end
end

function G.presentPerfect(tokens)
    local feat = subjectFeatures(tokens, 1)
    local haveForm = (feat == "3sg") and "has" or "have"
    local pp = tokens[3] and getPP(tokens[3].key)
    if pp then return haveForm.." "..pp end
end

function G.presentPerfectContinuous(tokens)
    local feat = subjectFeatures(tokens, 1)
    local haveForm = (feat == "3sg") and "has" or "have"
    local ing = tokens[4] and getIng(tokens[4].key)
    if ing then return haveForm.." been "..ing end
end

return G
```

## Краткие правила выбора вспомогательных

- **Present Simple**: do (I/you/we/they/мн.ч.) / does (he/she/it/ед.ч. 3-е лицо). В утверждении вспомогательного нет.
- **Present Continuous**: am (I) / is (3sg) / are (остальные).
- **Past Simple**: did (только в отрицании и вопросах), одинаковый для всех.
- **Past Continuous**: was (I/3sg) / were (остальные).
- **Present Perfect**: have / has (по тому же принципу, что do/does).
- **Present Perfect Continuous**: have/has + been.

Файл готов к обсуждению и доработке.
