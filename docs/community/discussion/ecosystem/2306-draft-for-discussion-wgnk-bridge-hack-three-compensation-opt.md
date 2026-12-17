---
title: "#2306 — [Draft for discussion] WGNK bridge hack: three compensation options, per-address register, open data"
source: https://github.com/gonka-ai/gonka/discussions/2306
discussion_number: 2306
category: ecosystem
synced_at: 2026-12-17T21:07:05Z
---

> 🔄 **Auto-sync:** from [Discussion #2306](https://github.com/gonka-ai/gonka/discussions/2306) every hour. 

# [Draft for discussion] WGNK bridge hack: three compensation options, per-address register, open data

**Автор:** [@Konyakoff](https://github.com/Konyakoff) · **Категория:** :jigsaw: Ecosystem · **Создано:** 2026-11-23 08:16 UTC · **Обновлено:** 2026-12-16 23:52 UTC

---

## 📝 Описание

> [!NOTE]
> **Update, 11 Dec 2026 — version 0.3 is published:** [fingerprints and what changed](https://github.com/gonka-ai/gonka/discussions/2306#discussioncomment-20316709) · [release v0.3-draft](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/releases/tag/v0.3-draft). Version 0.2: [comment](https://github.com/gonka-ai/gonka/discussions/2306#discussioncomment-20261765) · [release v0.2-draft](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/releases/tag/v0.2-draft). The text below describes v0.1 and is left as it was; its links point to the v0.1 commit and keep working.

> [!IMPORTANT]
> **Draft for community discussion — not an official position of Gonka or its Core Team.** I am Sergey Konyakov, a community member acting in a personal capacity. The research was done with Claude Code (Fable 5.2); I have not yet independently verified every address and amount. **I ask community members and the Core Team to re-check the logic of the calculation and the listed addresses and amounts.** A shared position on compensation should be reached here, in discussion.

Everything is open: **https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/tree/6339c5b446f3b5ca51411b4149759bd294d95b75** (method, raw on-chain data, calculation code, per-address register, a critique of the method, three independent reviews; English with a full Russian version).

## Motivation

On 18 Nov 2026 an attacker drained the Gonka ↔ Ethereum bridge reserve (884,150.87 USDT and 647.74 USDC) and minted 22,000,000 unbacked WGNK, which were dumped into the Uniswap pools. The attacker later returned 593.435 ETH and 12,900,401 GNK. People still hold losses: holders of WGNK whose backing was taken, those who bought or sold during the incident, liquidity providers, holders of bridged USDT/USDC on Gonka.

There is no public, checkable calculation yet of who lost what and what making everyone whole would cost the community pool. This draft offers one, so that the discussion can be about numbers and principles rather than impressions.

## High-level solution

Three rules, the same for everyone:

1. **What was yours before the hack is yours** — WGNK at the last block before the unbacked mint is honoured one for one in native GNK (or new WGNK).
2. **Lost money is returned in the same currency** — USDT for USDT, USDC for USDC, ETH for ETH, net of what was received.
3. **Payouts let nobody profit** — gains are deducted, WGNK bought after the hack is voided, the attacker gets nothing.

One dividing line: the project's official warning “Do not trade WGNK”, **19 Nov 2026 00:24:07 UTC**. Losses on trades before it are treated as a commitment; for trades after it there are three options:

| Option | Recipients | GNK | USDT | USDC | ETH | Protocol top-up | Share of community pool |
|---|---:|---:|---:|---:|---:|---:|---:|
| **1** — before the warning only | 948 | 13,032,441 | 213,395.34 | 21,880.08 | 34.1599 | $158,074 | 0.96% |
| **2** — plus a declining share after (½ → ¼ → ⅛ → 0 within a day) | 989 | 13,035,064 | 215,650.17 | 22,345.27 | 34.3856 | $161,563 | 0.98% |
| **3** — plus everything after (until the data freeze, 23 Nov 04:30 UTC) | 997 | 13,037,901 | 225,171.55 | 24,192.27 | 35.5408 | $175,340 | 1.06% |

In every option the bridge reserve is restored and 27 senders of GNK → WGNK bridge requests that were never minted get 1,509.70 GNK back. “Protocol top-up” is what is missing beyond the attacker's return and the 98,277 GNK still in the bridge escrow, at ETH = $1,729.15. The options differ by $17,266 — it is a choice of principle more than of money.

- Proposal in words: [PROPOSAL.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/6339c5b446f3b5ca51411b4149759bd294d95b75/PROPOSAL.md) · slides (visual summary only): [EN](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/6339c5b446f3b5ca51411b4149759bd294d95b75/presentations/Gonka_Compensation_3_Options_EN.pdf), [RU](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/6339c5b446f3b5ca51411b4149759bd294d95b75/presentations/Gonka_Compensation_3_Options_RU.pdf)
- Method: [METHODOLOGY.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/6339c5b446f3b5ca51411b4149759bd294d95b75/METHODOLOGY.md)
- **Find your address:** [registers/register.csv](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/6339c5b446f3b5ca51411b4149759bd294d95b75/registers/register.csv) (searchable table)
- Recompute the register from raw data with one command: [verify/](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/tree/6339c5b446f3b5ca51411b4149759bd294d95b75/verify)

## Implementation roadmap

1. Discussion here: the dividing line and the option.
2. Everyone checks their line in the register; an objection window; address-specific corrections as issues in the repository.
3. Preconditions, each needing an on-chain decision: cancel the pending bridge claims for unbacked WGNK (1,280,942 WGNK were burned after the hack and are still `BRIDGE_PENDING`), stop the old WGNK contract, convert the returned ETH (the top-up moves by about ±$97K per 10% of the ETH price).
4. An on-chain governance proposal with the final register. Nothing in this draft decides or pays anything.

## Open questions

The method has weak points, and I would rather name them myself — [CRITIQUE.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/6339c5b446f3b5ca51411b4149759bd294d95b75/CRITIQUE.md):

1. **Someone did profit.** About $96,606 of trading profit stays with 131 addresses; the protocol cannot claw it back. Is that acceptable?
2. **Is the line too generous?** 88% of the refunds to traders are for purchases made after the first public alert (18:28 UTC on 18 Nov) but before the official warning. Should the line be earlier, or stepped?
3. **Concentration.** One liquidity provider receives 30% of all GNK and 43% of all money. The arithmetic was re-checked against contract state, but should the largest recipients confirm their addresses and disclose any link to the team?
4. **An address is not a person.** Off-chain deals are invisible; two unlinked wallets of one person are treated as two people. How long should the objection window be?
5. **Which option** — 1, 2 or 3 — and are the fractions of option 2 right?

## Please re-check

- the logic (`METHODOLOGY.md`, section 5 is the formula);
- the addresses and amounts (`registers/`);
- anything in the data or the code — `AGENTS.md` in the repository is a guide for AI assistants, with ready-made review tasks.

## Who I am

Sergey Konyakov ([@Konyakoff](https://github.com/Konyakoff)), a member of the Gonka community; not a member of the Core Team and not speaking for it. I have followed the WGNK market on Uniswap since launch. This work was done with an AI coding assistant, checked by three separate AI reviewers and by a recomputation script — and not yet by people. That is why it is published as a draft and why I ask for your review.

## Integrity of the published files

So that nobody has to trust my repository: this post refers to one fixed version.

- commit: `6339c5b446f3b5ca51411b4149759bd294d95b75` (tag `v0.1-draft`)
- release archive: `gonka-wgnk-bridge-compensation-v0.1-draft.zip`, SHA-256 `3176c3ce9533edbdfbffe64e61c229df290d865941b3f0310b244dfd009649cc`
- independent archive (Software Heritage): `swh:1:rev:6339c5b446f3b5ca51411b4149759bd294d95b75` — https://archive.softwareheritage.org/swh:1:rev:6339c5b446f3b5ca51411b4149759bd294d95b75;origin=https://github.com/Konyakoff/gonka-wgnk-bridge-compensation

Published content will not be rewritten; any correction will be a new tagged version announced in this thread with its own hash. If you can, please quote the commit hash in a reply — a comment by someone else cannot be edited by me.

<details>
<summary><b>Русская версия</b></summary>

> **Проект для обсуждения — не официальная позиция Gonka и её Core Team.** Я, Сергей Коньяков, член сообщества, действую как частное лицо. Исследование сделано с помощью Claude Code (Fable 5.2); я ещё не проверил самостоятельно каждый адрес и каждую сумму. **Прошу членов сообщества и Core Team перепроверить логику расчёта и перечисленные адреса с суммами.** К общему мнению о компенсациях нужно прийти здесь, в ходе обсуждения.

Всё открыто: **https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/tree/6339c5b446f3b5ca51411b4149759bd294d95b75** (методика, сырые данные блокчейнов, код расчёта, реестр по адресам, критика метода, три независимые проверки; английский и полная русская версия — файлы `*.ru.md`).

**Зачем.** 18.11.2026 атакующий вывел резерв моста Gonka ↔ Ethereum (884,150.87 USDT и 647.74 USDC) и выпустил 22,000,000 необеспеченных WGNK, которые были слиты в пулы Uniswap. Позже он вернул 593.435 ETH и 12,900,401 GNK. У людей остались потери: у держателей WGNK, у покупавших и продававших во время инцидента, у поставщиков ликвидности, у держателей перенесённых USDT/USDC в сети Gonka. Публичного проверяемого расчёта — кто сколько потерял и во что это обойдётся комьюнити-пулу — пока нет. Этот черновик предлагает такой расчёт, чтобы спорить о числах и принципах, а не о впечатлениях.

**Что предлагается.** Три правила, одинаковые для всех: что было твоим до взлома — твоё (WGNK на последнем блоке до выпуска — один к одному нативными GNK или новыми WGNK); потерянные деньги возвращаются той же валютой за вычетом полученного; на выплатах никто не зарабатывает (прибыль вычитается, купленные после взлома WGNK аннулируются, атакующий не получает ничего). Одна граница — официальное предупреждение проекта «Do not trade WGNK», **19.11.2026 00:24:07 UTC**: потери по сделкам до него — обязательство, по сделкам после него — три варианта (таблица выше): 1 — только до предупреждения; 2 — плюс убывающая доля после (½ → ¼ → ⅛ → 0 за сутки); 3 — плюс всё после, до заморозки данных. Доплата протокола — $158,074, $161,563 и $175,340 (0.96%, 0.98% и 1.06% комьюнити-пула). Во всех вариантах восстанавливается резерв моста.

**Найдите свой адрес:** [registers/register.csv](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/6339c5b446f3b5ca51411b4149759bd294d95b75/registers/register.csv) — таблица с поиском. Предложение текстом: [PROPOSAL.ru.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/6339c5b446f3b5ca51411b4149759bd294d95b75/PROPOSAL.ru.md); методика: [METHODOLOGY.ru.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/6339c5b446f3b5ca51411b4149759bd294d95b75/METHODOLOGY.ru.md); презентация (только наглядное изложение): [RU](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/6339c5b446f3b5ca51411b4149759bd294d95b75/presentations/Gonka_Compensation_3_Options_RU.pdf).

**Шаги.** Обсуждение границы и варианта → каждый проверяет свою строку реестра, окно возражений → условия, требующие решения в сети: отменить висящие заявки моста за необеспеченные WGNK (1,280,942 WGNK), остановить старый контракт WGNK, обменять возвращённые ETH → предложение на голосование в сети с итоговым реестром. Этот черновик ничего не решает и не выплачивает.

**Открытые вопросы** — слабые места метода я называю сам, [CRITIQUE.ru.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/6339c5b446f3b5ca51411b4149759bd294d95b75/CRITIQUE.ru.md): около $96,606 прибыли остаётся у 131 адресов; 88% возврата трейдерам — за покупки после первого публичного сигнала (18:28 UTC 18.11), но до официального предупреждения; один поставщик ликвидности получает 30% всех GNK и 43% всех денег; адрес — не человек, сделки вне сети не видны; какой вариант выбрать и верны ли доли варианта 2.

**Неизменность файлов.** Этот пост ссылается на одну зафиксированную версию: коммит `6339c5b446f3b5ca51411b4149759bd294d95b75` (метка `v0.1-draft`), архив выпуска `gonka-wgnk-bridge-compensation-v0.1-draft.zip` с SHA-256 `3176c3ce9533edbdfbffe64e61c229df290d865941b3f0310b244dfd009649cc`, независимый архив Software Heritage — `swh:1:rev:6339c5b446f3b5ca51411b4149759bd294d95b75` — https://archive.softwareheritage.org/swh:1:rev:6339c5b446f3b5ca51411b4149759bd294d95b75;origin=https://github.com/Konyakoff/gonka-wgnk-bridge-compensation. Опубликованное не переписывается; любая правка — новая версия с новой меткой и новым хэшем, объявленная в этой ветке. Если можете, процитируйте хэш коммита в ответе — чужой комментарий я отредактировать не могу.

</details>


---

## 💬 Комментарии (4)

### Комментарий 1 — [@Konyakoff](https://github.com/Konyakoff)

*2026-12-09 13:09 UTC*

## Version 0.2 of the draft is published

> [!IMPORTANT]
> Still a draft for community discussion — not an official position of Gonka or its Core Team. I am a community member acting in a personal capacity; the research was done with Claude Code (Fable 5.2), and I have not yet independently verified every address and amount.

**Fingerprints of `v0.2-draft`**

- commit: `8105e3e036f4b1f79c472ef92f1b53e64539f28f` — https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/tree/8105e3e036f4b1f79c472ef92f1b53e64539f28f
- release archive `gonka-wgnk-bridge-compensation-v0.2-draft.zip`: SHA-256 `bbf210b3102d91be67f65fd2cf9da664d34d673ff42d27ea179023bff52aa8a2` — https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/releases/tag/v0.2-draft
- Software Heritage: `swh:1:rev:8105e3e036f4b1f79c472ef92f1b53e64539f28f`

The release is immutable: GitHub locks its tag and its archive, and they cannot be changed or deleted, not even by me. Version 0.1 stays available unchanged (`v0.1-draft`, commit `6339c5b446f3b5ca51411b4149759bd294d95b75`); the text at the top of this thread describes v0.1.

**What changed since v0.1**

- **Corrections after a community review.** A community member checked the register row by row and found six wrong rows and a wrong list of bridge requests. All of it was confirmed. The causes were corrected for every address, not only for those rows: internal ETH transfers are now collected for every transaction; a converter on the route is no longer counted as a second payer; tips to block builders are neither proceeds nor a purchase price; bridge requests are matched to mints by request id; trades settled in other tokens are valued; fee wallets are not buyers. 55 payee addresses change for these reasons.
- **One address is one person.** Addresses linked by a plain WGNK transfer are no longer merged: a link is a guess, and a wrong guess reduces an innocent person's payout by someone else's gain. 8 payee addresses change; payouts rise by about 890 USD in option 1 — the price of the rule, stated openly in the critique.
- **The form of payout.** Every asset comes back in the form it had at the hack. Pre-hack WGNK is paid as WGNK v2 — the token of the relaunched bridge — to the same Ethereum address (13,037,329 WGNK v2 to 845 addresses in option 1); nobody has to register a Gonka address. Native GNK is paid only for WGNK burned before the attack and not delivered (3 addresses, 1,195.80 GNK) and for GNK locked by requests that were never minted (27 senders, 1,509.70 GNK). No amount changes because of this. 27 payees are contracts; for two of them — the token bridge of another network and a vault — a token must not be sent to the listed address (`registers/contract_payee_notes.csv`, `CRITIQUE.md` section 3.8). The order and timing of payouts are not part of the proposal.
- **Totals.** Recipients 946 / 986 / 994 (options 1 / 2 / 3); protocol top-up at the ETH price of the data freeze 158,825 / 162,300 / 175,918 USD. Every changed amount with its reason: [`registers/changes_vs_v0.1.csv`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.2-draft/registers/changes_vs_v0.1.csv).
- **Checked independently** (by separate AI reviewers with their own code; I have not yet checked every address myself). All 1,350 addresses × 3 options × 5 currencies were recomputed from the raw data: 20,250 of 20,250 cells match. A second reviewer re-derived the form of payout from the raw data and re-read the kind of all 994 paid addresses from the chain: no difference.

**The largest open question is not in the register: the ETH price.** The attacker's return is still held in ETH and is worth about 229,000 USD less than on the day it arrived (as of 9 Dec 2026). Claims in ETH are paid in ETH; the stablecoin claims (235,000 USD to people and the 885,000 USD bridge reserve) have to be bought with ETH. Who bears the difference is for the community to decide; the figures are in `CRITIQUE.md` section 3.6.

**Where to look**

- find your address: [`registers/register.csv`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.2-draft/registers/register.csv) (a searchable table), or one list per option in `registers/`
- the proposal in words: [PROPOSAL.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.2-draft/PROPOSAL.md) · slides: [EN](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.2-draft/presentations/Gonka_Compensation_3_Options_EN.pdf) · [RU](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.2-draft/presentations/Gonka_Compensation_3_Options_RU.pdf)
- the method: [METHODOLOGY.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.2-draft/METHODOLOGY.md) · the weak points, named by ourselves: [CRITIQUE.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.2-draft/CRITIQUE.md)
- check it yourself, one command, no network: [`verify/`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/tree/v0.2-draft/verify); for AI assistants: [AGENTS.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.2-draft/AGENTS.md)

Please keep checking the logic, the addresses and the amounts. Thank you to the reviewer of v0.1.

---

## Опубликована версия 0.2 проекта

**Отпечатки `v0.2-draft`** — те же, что выше: коммит `8105e3e036f4b1f79c472ef92f1b53e64539f28f`, SHA-256 архива выпуска `bbf210b3102d91be67f65fd2cf9da664d34d673ff42d27ea179023bff52aa8a2`. Выпуск неизменяемый: метку и архив GitHub запирает, изменить или удалить их не могу даже я. Версия 0.1 остаётся доступной без изменений; текст в начале этой ветки описывает v0.1. Это по-прежнему проект для обсуждения, а не официальная позиция Gonka.

**Что изменилось по сравнению с v0.1**

- **Исправления после проверки членом сообщества.** Член сообщества проверил реестр построчно и нашёл шесть неверных строк и неверный список заявок моста. Всё подтвердилось. Причины исправлены для всех адресов, а не только для этих строк: внутренние переводы ETH собраны по каждой транзакции; обменник на маршруте больше не считается вторым плательщиком; чаевые сборщикам блоков — не выручка и не цена покупки; заявки моста сопоставлены с выпусками по идентификатору; сделки, оплаченные другими токенами, оцениваются; кошельки комиссий — не покупатели. По этим причинам меняются выплаты 55 адресов.
- **Один адрес — один человек.** Адреса, связанные простым переводом WGNK, больше не объединяются: связь — догадка, а неверная догадка уменьшает выплату невиновного человека на чужую прибыль. Меняются выплаты 8 адресов; выплаты в варианте 1 выше примерно на 890 USD — цена правила, она прямо названа в критике.
- **Форма выплаты.** Каждый актив возвращается в той форме, в какой он был на момент взлома. WGNK, бывшие до взлома, выплачиваются как WGNK v2 — токен перезапущенного моста — на тот же адрес Ethereum (13,037,329 WGNK v2 на 845 адресов в варианте 1); регистрировать Gonka-адрес никому не нужно. Нативными GNK выплачивается только то, что было сожжено до атаки и не выдано (3 адреса, 1,195.80 GNK), и GNK, запертые заявками без выпуска (27 отправителей, 1,509.70 GNK). Суммы от этого не меняются. 27 получателей — контракты; двум из них — мосту другой сети и хранилищу — отправлять токен на адрес из реестра нельзя (`registers/contract_payee_notes.csv`, `CRITIQUE.ru.md`, раздел 3.8). Порядок и сроки выплат в предложение не входят.
- **Итоги.** Получателей 946 / 986 / 994 (варианты 1 / 2 / 3); доплата протокола по курсу ETH на заморозку данных — 158,825 / 162,300 / 175,918 USD. Каждая изменившаяся сумма с причиной: [`registers/changes_vs_v0.1.csv`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.2-draft/registers/changes_vs_v0.1.csv).
- **Независимая проверка** (отдельными ИИ-проверяющими со своим кодом; сам я каждый адрес ещё не проверял). Все 1,350 адресов × 3 варианта × 5 валют пересчитаны по сырым данным: совпали 20,250 ячеек из 20,250. Второй проверяющий заново вывел форму выплаты из сырых данных и перечитал из сети вид всех 994 адресов с выплатой: расхождений нет.

**Самый крупный открытый вопрос в реестр не входит — курс ETH.** Возврат атакующего до сих пор лежит в ETH и стоит примерно на 229,000 USD меньше, чем в день поступления (на 09.12.2026). Требования в ETH выплачиваются в ETH; требования в стейблкоинах (235,000 USD людям и резерв моста 885,000 USD) нужно покупать за ETH. Кто несёт разницу — решает сообщество; цифры — в `CRITIQUE.ru.md`, раздел 3.6.

**Где смотреть:** свой адрес — [`registers/register.csv`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.2-draft/registers/register.csv); предложение простыми словами — [PROPOSAL.ru.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.2-draft/PROPOSAL.ru.md); презентация — [RU](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.2-draft/presentations/Gonka_Compensation_3_Options_RU.pdf); методика — [METHODOLOGY.ru.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.2-draft/METHODOLOGY.ru.md); слабые места — [CRITIQUE.ru.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.2-draft/CRITIQUE.ru.md).

Просим продолжать проверку логики, адресов и сумм. Спасибо проверившему v0.1.


### Комментарий 2 — [@Konyakoff](https://github.com/Konyakoff)

*2026-12-11 12:08 UTC*

## Version 0.3 of the draft is published

> [!IMPORTANT]
> Still a draft for community discussion — not an official position of Gonka or its Core Team. I am a community member acting in a personal capacity; the research was done with Claude Code (Fable 5.2; final checks with Opus 5.5), and I have not yet independently verified every address and amount.

**Fingerprints of `v0.3-draft`**

- commit: `362642dea506557eda3bd8d2ad6e54767196f676` — https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/tree/362642dea506557eda3bd8d2ad6e54767196f676
- release archive `gonka-wgnk-bridge-compensation-v0.3-draft.zip`: SHA-256 `9f8237c39ad7106db2d637d29c2c54b8b8802eaecc133a939f7f645545062bc8` — https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/releases/tag/v0.3-draft
- Software Heritage: `swh:1:rev:362642dea506557eda3bd8d2ad6e54767196f676`

The release is immutable: GitHub locks its tag and its archive, and they cannot be changed or deleted, not even by me. Versions 0.2 and 0.1 stay available unchanged (`v0.2-draft`, `v0.1-draft`); the text at the top of this thread describes v0.1.

**What changed since v0.2**

A community member reviewed v0.2 and made four remarks, and later a fifth. Each was checked on chain.

- **Uniswap v4 swaps missing — confirmed, corrected.** Three transactions that buy WGNK in one pool and sell it in another move no WGNK and were not in the data set. Transactions are now collected from pool events. Effect: three payouts of option 2 change by fractions of a cent.
- **Payments for liquidity added through a service not counted — confirmed, corrected.** A user paid a service that bought WGNK, added the liquidity and handed the position over to the user; the user's payment (16.47 USDT) was recorded to nobody. It is now recorded to the user, whose payout stays zero. The service itself had stood in the register with one to two cents and leaves it.
- **The cost of sending the payouts not fully counted — confirmed for the network fees, corrected.** The fees of sending WGNK v2 to 828 addresses were not in the budget: about 8.75 USD at the gas price of the data freeze. What the conversion of the returned ETH into stablecoins will cost (pool fee, slippage) is still not in it — it depends on how and when it is done, and I leave it as an open question.
- **An address paid 1 USDC although the proceeds came back to it — facts confirmed, payout not changed.** The address bought WGNK for 1 USDC, passed them to a second address, and that address sold them and sent the proceeds back. The first address has no loss. But the rule of v0.2 is “one address is one person”, and an exception here would again rest on a guess about who stands behind two addresses. The price of the rule in this case is 1 USDC; it is now named in `CRITIQUE.md`, section 3.5, together with the mirror case.
- **Smart contracts among the payees — confirmed, one rule now.** A pool of another protocol was to be paid at its own address, where a token reaches none of the people it is owed to. I went through all 26 contracts among the payees and applied one rule with three outcomes. A wallet (a multisig, a smart wallet, a contract moved by its owner's key) is paid at its address: 5 contracts. Where the chain shows whose tokens or money these are — the share token of that pool, the only depositor of a market escrow, the owner who paid for a contract's trades — those addresses are paid: 4 contracts, 3,492.40 WGNK v2 and up to 416.22 USDT to 5 addresses. Where a token would not reach the person it is owed to, and Ethereum data do not show whom it is owed to or whether the owner could take it out — a bridge of another network, fee vaults and exchange contracts of protocols, contracts with no published code and no proof of control — nothing is paid: 17 contracts, 956.24 WGNK v2 and 40.00 USDT. They stay listed with the reason in [`model/critique/contract_payees.csv`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.3-draft/model/critique/contract_payees.csv): **if one of them is yours, please come forward.** The amounts are computed as before; only the destination changes. This is a judgement made contract by contract — its weak points are in `CRITIQUE.md`, section 3.8.
- **Found by the independent re-check: the pre-hack price.** It had been computed from two Uniswap v3 pools; the Uniswap v4 WGNK/ETH pool carried 36% of the volume of those 24 hours and was not in it. The price is 0.142737 USD per WGNK instead of 0.142881 (−0.10%). Only the GNK part of addresses whose trading gain is deducted depends on it: 15 addresses, −49.81 GNK in option 1 in total, the largest change 30.21 GNK.
- **Totals.** Recipients 929 / 968 / 976 (options 1 / 2 / 3); protocol top-up at the ETH price of the data freeze 158,643 / 162,118 / 175,735 USD. 45 addresses change, 139 amounts; each with its reason: [`registers/changes_vs_v0.2.csv`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.3-draft/registers/changes_vs_v0.2.csv).
- **Checked independently** (by separate AI reviewers with their own code; I have not yet checked every address myself). Before the corrections one reviewer checked the four remarks on chain without my conclusions and confirmed them with the same figures. After the corrections another recomputed the whole register of v0.3, as it stood before the rule for contracts, from the raw data with an engine that does not use the code of the model: all 1,350 addresses × 3 options × 5 currencies match (20,250 of 20,250 cells). A third then checked the rule for contracts against the chain through other nodes — the set of contracts, every decision, the arithmetic — disputed four decisions and called the evidence for a fifth weak; I changed all five.

**The largest open question is still not in the register: the ETH price.** The attacker's return is held in ETH and is worth about 214,000 USD less than on the day it arrived (as of 2026-12-11). Claims in ETH are paid in ETH; the stablecoin claims (235,000 USD to people and the 885,000 USD bridge reserve) have to be bought with ETH. Who bears the difference is for the community to decide; the figures are in `CRITIQUE.md` section 3.6.

**Where to look**

- find your address: [`registers/register.csv`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.3-draft/registers/register.csv) (a searchable table), or one list per option in `registers/`
- the proposal in words: [PROPOSAL.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.3-draft/PROPOSAL.md) · slides: [EN](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.3-draft/presentations/Gonka_Compensation_3_Options_EN.pdf) · [RU](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.3-draft/presentations/Gonka_Compensation_3_Options_RU.pdf)
- the method: [METHODOLOGY.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.3-draft/METHODOLOGY.md) · the weak points, named by ourselves: [CRITIQUE.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.3-draft/CRITIQUE.md)
- our answers to the review: [`reviews/community_review_2026-12b/`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/tree/v0.3-draft/reviews/community_review_2026-12b)
- check it yourself, one command, no network: [`verify/`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/tree/v0.3-draft/verify); for AI assistants: [AGENTS.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.3-draft/AGENTS.md)

Please keep checking the logic, the addresses and the amounts.

---

## Опубликована версия 0.3 проекта

**Отпечатки `v0.3-draft`** — те же, что выше: коммит `362642dea506557eda3bd8d2ad6e54767196f676`, SHA-256 архива выпуска `9f8237c39ad7106db2d637d29c2c54b8b8802eaecc133a939f7f645545062bc8`. Выпуск неизменяемый: метку и архив GitHub запирает, изменить или удалить их не могу даже я. Версии 0.2 и 0.1 остаются доступными без изменений; текст в начале этой ветки описывает v0.1. Это по-прежнему проект для обсуждения, а не официальная позиция Gonka.

**Что изменилось по сравнению с v0.2**

Член сообщества проверил v0.2 и сделал четыре замечания, а позже — пятое. Каждое проверено по блокчейну.

- **Не хватает обменов Uniswap v4 — подтверждено, исправлено.** Три транзакции «купил WGNK в одном пуле — продал в другом» идут без движения WGNK, и в наборе данных их не было. Теперь транзакции собираются по событиям пулов. Итог: три выплаты варианта 2 меняются на доли цента.
- **Не учтены платежи за ликвидность, внесённую через сервис, — подтверждено, исправлено.** Пользователь заплатил сервису, тот купил WGNK, внёс ликвидность и отдал ему позицию; платёж пользователя (16.47 USDT) не был записан никому. Теперь он записан ему; его выплата остаётся нулевой. Сам сервис стоял в реестре с одним-двумя центами и выходит из него.
- **Расходы на рассылку выплат учтены не полностью — подтверждено в части комиссий сети, исправлено.** В бюджет не входили комиссии за рассылку WGNK v2 на 828 адресов: около 8.75 USD по цене газа на дату заморозки данных. Во что обойдётся сам обмен возвращённых ETH на стейблкоины (комиссия пула, проскальзывание), в бюджет по-прежнему не входит — это зависит от способа и момента обмена, и я оставляю это открытым вопросом.
- **Адресу положен 1 USDC, хотя выручка вернулась к нему, — факты подтверждены, выплата не меняется.** Адрес купил WGNK за 1 USDC, передал их второму адресу, а тот продал их и прислал выручку обратно. Убытка у первого адреса нет. Но правило v0.2 — «один адрес — один человек», и исключение здесь снова опиралось бы на догадку о том, кто стоит за двумя адресами. Цена правила в этом случае — 1 USDC; он теперь назван прямо в `CRITIQUE.ru.md`, раздел 3.5, вместе с зеркальным случаем.
- **Смарт-контракты среди получателей — подтверждено, теперь одно правило.** Пулу другого протокола выплата шла на его собственный адрес, а токен, присланный туда, не достаётся никому из тех, кому он положен. Я разобрал все 26 контрактов среди получателей и применил одно правило с тремя исходами. Кошелёк (мультиподпись, смарт-кошелёк, контракт, которым распоряжается ключ владельца) получает выплату на свой адрес: контрактов — 5. Если блокчейн показывает, чьи это токены или деньги, — токен долей того пула, единственный вкладчик торговой площадки, владелец, оплативший сделки контракта, — выплату получают эти адреса: контрактов — 4, 3,492.40 WGNK v2 и до 416.22 USDT, адресов — 5. Если присланный токен не достался бы тому, кому он положен, а данные Ethereum не показывают, кому он положен и сможет ли владелец его забрать, — мост другой сети, хранилища комиссий и обменные контракты протоколов, контракты без опубликованного кода и без подтверждения контроля, — выплата не производится: контрактов — 17, 956.24 WGNK v2 и 40.00 USDT. Они остаются в списке с причиной — [`model/critique/contract_payees.csv`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.3-draft/model/critique/contract_payees.csv): **если один из них ваш — пожалуйста, заявите о себе.** Суммы считаются как раньше, меняется только адресат. Это суждение по каждому контракту; его слабые места — в `CRITIQUE.ru.md`, раздел 3.8.
- **Найдено независимой перепроверкой: цена до взлома.** Она считалась по двум пулам Uniswap v3; на пул Uniswap v4 WGNK/ETH пришлось 36% объёма тех 24 часов, и в расчёт он не входил. Цена — 0.142737 USD за WGNK вместо 0.142881 (−0.10%). От неё зависит только GNK-часть адресов, с которых вычитается прибыль от торговли: 15 адресов, всего −49.81 GNK в варианте 1, самое большое изменение — 30.21 GNK.
- **Итоги.** Получателей 929 / 968 / 976 (варианты 1 / 2 / 3); доплата протокола по курсу ETH на заморозку данных — 158,643 / 162,118 / 175,735 USD. Меняются значения у 45 адресов, 139 сумм; каждая с причиной: [`registers/changes_vs_v0.2.csv`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.3-draft/registers/changes_vs_v0.2.csv).
- **Независимая проверка** (отдельные ИИ-проверяющие со своим кодом; каждый адрес я сам ещё не проверил). До исправлений один проверяющий проверил четыре замечания по блокчейну, не зная моих выводов, и подтвердил их с теми же цифрами. После исправлений другой пересчитал весь реестр v0.3 (до правила о контрактах) из сырых данных движком, который не использует код модели: совпали все 1,350 адресов × 3 варианта × 5 валют (20,250 ячеек из 20,250). Третий проверил правило о контрактах по блокчейну через другие узлы — состав контрактов, каждое решение, арифметику — оспорил четыре решения и назвал слабым доказательство по пятому; я изменил все пять.

**Самый крупный открытый вопрос по-прежнему в реестр не входит — курс ETH.** Возврат атакующего лежит в ETH и стоит примерно на 214,000 USD меньше, чем в день поступления (на 2026-12-11). Требования в ETH выплачиваются в ETH; требования в стейблкоинах (235,000 USD людям и резерв моста 885,000 USD) нужно покупать за ETH. Кто несёт разницу — решает сообщество; цифры — в `CRITIQUE.ru.md`, раздел 3.6.

Просим продолжать проверку: свой адрес (`registers/register.csv` или список по каждому варианту), методику (`METHODOLOGY.ru.md`), слабые места (`CRITIQUE.ru.md`).

---

**Thanks · Спасибо**

- Members of the Gonka community who checked their addresses in the register and questioned the method · членам сообщества Gonka, которые проверяли свои адреса в реестре и спорили с методикой.
- @Sqwero — remarks on v0.1 and v0.2, some of which are taken into v0.3 · замечания к v0.1 и v0.2, часть которых вошла в v0.3.

Being thanked does not mean endorsing the proposal; the work and every remaining error are mine. · Благодарность не означает согласия с предложением; работа и все оставшиеся ошибки — мои.


### Комментарий 3 — [@AceMax66](https://github.com/AceMax66)

*2026-12-13 07:17 UTC*

Support for Option 3 (Row #660 in the register)
I am a regular retail user (row #660 in register.csv, 0x27d7...2fd79), not a professional trader or arbitrageur. I bought WGNK for USDT through the built-in swap in Binance Web3 Wallet before the data freeze. At the time of the swaps, there were no warnings or restrictions inside the Binance Web3 interface, and as an everyday wallet user I was not monitoring real-time alerts in Discord or X.
Looking at the draft numbers, the difference for the community pool between Option 1 and Option 3 is only ~$17.3k (~0.1% of the pool), whereas for retail buyers like me who purchased in good faith without knowing about the exploit, Option 3 means recovering the actual USDT spent rather than taking a massive loss. Please support Option 3 so that uninformed retail users are not treated like late speculators.

В поддержку Варианта 3 (строка №660 в реестре)
Я обычный розничный пользователь (строка №660 в register.csv, 0x27d7...2fd79), а не профессиональный трейдер или арбитражник. Я покупал WGNK за USDT через встроенный обменник в Binance Web3 Wallet до заморозки данных. В момент покупок в интерфейсе Binance Web3 не было никаких предупреждений или ограничений, а как рядовой пользователь кошелька я не отслеживаю экстренные сообщения в Discord или X в реальном времени.
Судя по расчётам в черновике, разница для пула сообщества между Вариантом 1 и Вариантом 3 составляет всего около $17.3 тыс. (~0.1% пула), тогда как для обычных покупателей вроде меня, добросовестно купивших токен без информации об эксплойте, Вариант 3 позволяет вернуть реально потраченные USDT. Прошу поддержать Вариант 3, чтобы розничные пользователи, не знавшие о взломе, не приравнивались к спекулянтам.

### Комментарий 4 — [@KEITA-yy](https://github.com/KEITA-yy)

*2026-12-14 01:04 UTC*

Hello, thank you for putting together this detailed compensation proposal.

I would like to raise a critical edge case regarding Section 7 (Step 3: "Nothing to register / direct payout to the original Ethereum address").

**My Situation & The Issue:**
I purchased WGNK during Window A (between the bridge hack and the official warning) using ETH, which makes my address eligible for an ETH refund under this proposal.

However, my original Ethereum wallet was recently compromised, and an automated sweeper bot is now active on that address. Fortunately, before the wallet was compromised, I had already moved the purchased WGNK to a separate, clean wallet—so I still hold the exact WGNK tokens required to verify my claim/exchange.

Under the current draft, if the ETH refund is automatically sent directly to my original compromised address, the attacker's sweeper bot will immediately drain the ETH upon arrival, making it impossible for me to receive my compensation.

**Request / Suggestion:**
Could the team and community consider adding an optional, opt-in mechanism during the "objection window" (Step 2) for verified victims whose original wallets have been compromised?
For example:
- Keeping direct automatic airdrop/refund as the default for normal users.
- Allowing compromised wallet holders to verify their ownership (e.g., via an off-chain message signature from the original wallet so no gas ETH is lost to sweeper bots, and/or proving possession of the moved WGNK in the new wallet) to redirect their ETH/token payout to a clean Ethereum address before distribution occurs.

Thank you for considering this safeguard so that refunds reach the actual victims rather than au

**↳ Ответ от [@KEITA-yy](https://github.com/KEITA-yy)** · *2026-12-14 08:03 UTC*

> This hacking incident was not caused by individual negligence, but rather because the project became entangled in an organized crime scheme.
> For your reference, I have attached a link to Etherscan where you can view the transaction history of one of the hackers’ main wallets.
>
> https://etherscan.io/address/0x28Cb6e872AeeF373Cc5d5612eEfD8b4D9C68E5DE
>
> Address
> 0x28Cb6e872AeeF373Cc5d5612eEfD8b4D9C68E5DE
>
> As of now, there are still over 10,000 WGNK held there.
> *This is not my WGNK. I was the victim of a hack after transferring my WGNK to a different wallet. However, the receiving wallet was compromised by a bot.
>
> If there is anything I can do to assist the GONKA team regarding this matter, please let me know.

**↳ Ответ от [@KEITA-yy](https://github.com/KEITA-yy)** · *2026-12-15 00:28 UTC*

> This large-scale hacking incident has been covered by news sites.
>
> We hope this helps you understand the magnitude of the situation.
>
> https://tml.news/stories/dop-presale-sweeper-3037-wallets-370000/
>
> Thank you for your cooperation.

**↳ Ответ от [@Konyakoff](https://github.com/Konyakoff)** · *2026-12-16 13:05 UTC*

> @KEITA-yy, thank you for raising this — and for the links. You are right that a refund sent to a compromised address would most likely be taken, and the current draft had no answer for that.
>
> The next version of the proposal (v0.4) will include an optional mechanism for exactly this case. The default stays the same: nothing to register, payouts go to the address in the register. A holder whose key was stolen may name a different delivery address if all three conditions are met:
>
> 1. The original (compromised) address itself sent WGNK to the new address by a direct transfer of at least 1 WGNK, no later than Ethereum block 26,476,573 (23 Nov 2026 08:15:11 UTC, the moment the compensation rules were first published).
> 2. A short fixed text naming both addresses is signed with the keys of BOTH addresses — the original one and the new one. These are off-chain text signatures: no transaction and no gas, so nothing needs to be sent to the compromised address.
> 3. The new address is an ordinary wallet address, not a smart contract.
>
> Requests will be filed through a simple web page linked from the repository (a GitHub account is needed). They are checked automatically, and every accepted request is published so that anyone can re-check it.
>
> Why we ask for this: a signature made with the compromised key alone cannot tell the owner from whoever stole the key, because both hold it. A transfer made before the theft and recorded on chain can. The signature of the new address shows that the person filing the request controls the wallet that will receive the money. If two different requests are filed for the same original address, its payout is not sent anywhere and stays listed. That way a thief gains nothing by filing a request of their own.
>
> From your description, if the transfer of your WGNK to the separate wallet was made by your original address itself before that block, your case is the one this mechanism is meant for. Please keep the key of the new wallet safe. Never type a private key or seed phrase into any website: the only thing you will ever be asked to sign is a text starting with "Gonka WGNK bridge compensation".
>
> A note on my role: I prepare this proposal as a community member and take no decisions; the rules, including this one, are decided by the network's governance vote. I will post the details here when v0.4 is published.

**↳ Ответ от [@KEITA-yy](https://github.com/KEITA-yy)** · *2026-12-16 23:52 UTC*

> Thank you very much for presenting such a wonderful, highly professional, and precise proposal for a solution.
> I am truly grateful.
>
> I hope that this will open the door to relief for other hacking victims, including myself.
>
> Once again, thank you very much.
