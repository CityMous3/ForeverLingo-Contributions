# Предложения по добавлению фразовых глаголов в pv()

Файл для возможной интеграции в `Discourse.lua`.  
Все правила в стиле существующего `pv()`.  
Фразовые обрабатываются **до** временных шаблонов.

## Что добавляется (краткий список)

- `set up` — собрать (рейдовый состав)
- `turn in` — сдать (квест)
- `run out of` — закончиться (ресурс)
- `wipe` / `wipe on` — вайпнуться
- `show up` — появиться / прийти
- `log in` — зайти в игру
- `log out` — выйти из игры
- `carry` — протащить
- `drop` — выкинуть лут / потерять агро
- `check out` — посмотреть / проверить
- `get back` — вернуться
- `call out` — объявить / вызвать

## Предлагаемые правила для pv()

```lua
-- set up (собрать состав)
pv({"set","sets","setting"}, "up", {"@flsetup","@flsetups","@flsetup","@flsetting"}, {team=true, raid=true, group=true, roster=true, party=true})

-- turn in (сдать квест)
pv({"turn","turns","turned","turning"}, "in", {"@flturnin","@flturnins","@flturnedin","@flturningin"}, {quest=true, quests=true, it=true, them=true})

-- run out of (закончиться)
pv({"run","runs","ran","running"}, "out of", {"@flrunout","@flrunouts","@flranout","@flrunningout"}, {mana=true, time=true, gold=true, reagents=true, mats=true, money=true})

-- wipe / wipe on
pv({"wipe","wipes","wiped","wiping"}, "on", {"@flwipe","@flwipes","@flwiped","@flwiping"}, {boss=true, trash=true, pull=true})
pv({"wipe","wipes","wiped","wiping"}, "", {"@flwipe","@flwipes","@flwiped","@flwiping"})  -- без частицы тоже

-- show up
pv({"show","shows","showed","showing"}, "up", {"@flshowup","@flshowups","@flshowedup","@flshowingup"})

-- log in / log out
pv({"log","logs","logged","logging"}, "in", {"@fllogin","@fllogins","@flloggedin","@flloggingin"})
pv({"log","logs","logged","logging"}, "out", {"@fllogout","@fllogouts","@flloggedout","@flloggingout"})

-- carry (протащить)
pv({"carry","carries","carried","carrying"}, "", {"@flcarry","@flcarries","@flcarried","@flcarrying"}, {me=true, us=true, group=true, raid=true, run=true})

-- drop (лут / агро)
pv({"drop","drops","dropped","dropping"}, "", {"@fldrop","@fldrops","@fldropped","@fldropping"}, {loot=true, aggro=true, threat=true, tank=true})

-- check out
pv({"check","checks","checked","checking"}, "out", {"@flcheckout","@flcheckouts","@flcheckedout","@flcheckingout"}, {boss=true, mechanics=true, guide=true, it=true})

-- get back (вернуться)
pv({"get","gets","got","getting"}, "back", {"@flgetback","@flgetbacks","@flgotback","@flgettingback"})

-- call out
pv({"call","calls","called","calling"}, "out", {"@flcallout","@flcallouts","@flcalledout","@flcallingout"}, {mechanics=true, soak=true, interrupt=true, add=true})
```

## Контрпримеры (не применять)

- `set up a campfire` / `set someone up`
- `turn in bed` / `turn in early`
- `run out of the cave` / `run out of the room`
- `wipe the table`
- `carry a bag` / `carry on`
- `drop dead` / `drop by`
- `check out of a hotel`
- `get back at someone`

## Примечания

- Целевые формы (`@fl...`) — заглушки. В реальной интеграции их нужно связать с морфологией или словарём.
- Все правила должны иметь приоритет выше обычного разбора.
- После срабатывания `pv()` временной шаблон (если есть) работает уже с целевым смыслом.
