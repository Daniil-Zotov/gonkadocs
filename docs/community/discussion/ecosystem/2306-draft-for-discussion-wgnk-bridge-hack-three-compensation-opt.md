---
title: "#2306 — [Draft for discussion] WGNK bridge hack: three compensation options, per-address register, open data"
source: https://github.com/gonka-ai/gonka/discussions/2306
discussion_number: 2306
category: ecosystem
synced_at: 2027-01-01T22:08:37Z
---

> 🔄 **Auto-sync:** from [Discussion #2306](https://github.com/gonka-ai/gonka/discussions/2306) every hour. 

# [Draft for discussion] WGNK bridge hack: three compensation options, per-address register, open data

**Автор:** [@Konyakoff](https://github.com/Konyakoff) · **Категория:** :jigsaw: Ecosystem · **Создано:** 2026-11-23 08:16 UTC · **Обновлено:** 2026-12-29 12:04 UTC

---

## 📝 Описание

> [!NOTE]
> **Update, 18 Dec 2026 — version 0.4 is published:** [fingerprints and what changed](https://github.com/gonka-ai/gonka/discussions/2306#discussioncomment-20503577) · [release v0.4-draft](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/releases/tag/v0.4-draft). Version 0.3: [comment](https://github.com/gonka-ai/gonka/discussions/2306#discussioncomment-20316709) · [release v0.3-draft](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/releases/tag/v0.3-draft). Version 0.2: [comment](https://github.com/gonka-ai/gonka/discussions/2306#discussioncomment-20261765) · [release v0.2-draft](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/releases/tag/v0.2-draft). The text below describes v0.1 and is left as it was; its links point to the v0.1 commit and keep working.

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

## 💬 Комментарии (6)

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

### Комментарий 5 — [@Konyakoff](https://github.com/Konyakoff)

*2026-12-18 03:55 UTC*

## Version 0.4 of the draft is published

> [!IMPORTANT]
> Still a draft for community discussion — not an official position of Gonka or its Core Team. I am a community member acting in a personal capacity and I take no decisions: I prepare the calculation and put it up for discussion; only the network's governance vote decides. The research was done with Claude Code (Fable 5.2 and Opus 5.5), and I have not yet independently verified every address and amount.

**Fingerprints of `v0.4-draft`**

- commit: `feafe3ea3790143c3db15a1cecaf140cd4ec33d2` — https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/tree/feafe3ea3790143c3db15a1cecaf140cd4ec33d2
- release archive `gonka-wgnk-bridge-compensation-v0.4-draft.zip`: SHA-256 `9450358acb3173d2781a9a3cfe7a4e3b511357cbffc96e37f7d4c8171146ca81` — https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/releases/tag/v0.4-draft
- Software Heritage: `swh:1:rev:feafe3ea3790143c3db15a1cecaf140cd4ec33d2`

The release is immutable: GitHub locks its tag and its archive, and they cannot be changed or deleted, not even by me. Versions 0.3, 0.2 and 0.1 stay available unchanged (`v0.3-draft`, `v0.2-draft`, `v0.1-draft`); the text at the top of this thread describes v0.1.

**What changed since v0.3 — three things**

**1. Smart contracts among the payees (the answer to the third community review).** A community member re-checked the 17 contracts that v0.3 left without a payout (956.24 WGNK v2) and named addresses behind most of them. I checked every statement on chain; the facts were confirmed. But paying “the address behind a contract” needs a judgement for each contract, so the rule is replaced as a whole.

- **A contract is paid at its own address — as the holder of record.** The debt is owed to the address where the asset lay at the snapshot and is paid by one transfer to that address. No verification of each address, no claim procedure. 14 of the 17 contracts are now paid this way: 517.14 WGNK v2.
- **The only exception: the contract's own books.** Where the published code shows that a token sent to the address would reach nobody, the amount goes by the contract's own accounting: a liquidity pool — by net position; an order-book market — to the makers of the offers; a fee vault — by its accounts (2.01 WGNK v2); a bridge — to the holders of the wrapped token on the destination network at the snapshot time, at the same address on Ethereum if it is a key address (239.79 WGNK v2 credited to 6 addresses, 239.78 of it paid to 4 of them).
- **What cannot be delivered is not issued.** 1,323.13 WGNK v2 (about 189 USD) in 14 rows: 193.00 is wrapped WGNK on Solana, whose holders have no Ethereum address, and 1,125.83 are balances of the Uniswap pools above their positions, for which the pools name no address. Each part stays a row with its reason in [`registers/contract_amounts_not_issued.csv`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.4-draft/registers/contract_amounts_not_issued.csv). There is no reserve. The right is kept: a payout can be set by an ordinary governance vote, and the right is proved by a signature with the key of the address recorded in the list.
- **No redirection by inference.** A payout is not moved to another address by `owner()`, by a “treasury” or by a chain of calls. Row by row: [`reviews/community_review_2026-12c/`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/tree/v0.4-draft/reviews/community_review_2026-12c).
- **Found by ourselves.** A pool of another protocol was split by its share token alone, although the larger holder had borrowed liquidity from the pool; it is now split by net position. The settlement contract of an exchange protocol held 706.90 WGNK of its own at the snapshot but stood in no row; it is now paid at its address.

**2. Two facts that happened after the first data collection.**

- **All the GNK came back.** The 99,599 GNK that the attacker had sent to 18 other Gonka addresses were paid into the community pool by recipients of that GNK on 23–25 Nov 2026 (18 contributions by 17 of those addresses; [`registers/gnk_returned_to_pool.csv`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.4-draft/registers/gnk_returned_to_pool.csv)). My data had been collected ten hours before the first of them, and v0.1 – v0.3 said that this GNK was not returned. That was wrong, and it is corrected. I state only what the chain records about these addresses: they received a transfer, and the GNK was paid into the pool.
- **The network upgrade v0.2.17 was executed** (governance proposal 124, 17 Dec 2026). The bridge itself paid the 8 burns made before the hack — 6,048.59 GNK to 4 owners — so these burns left the register (3 recipients fewer). The bridge paid 4,090.78 GNK more than my formula would have given them; the register cannot change that. The upgrade also voided the 72 records of WGNK burned during the incident. It pays no compensation: “No incident token distribution is included in this upgrade.”

**3. The rules are now written out in full.** Before publication an earlier, unpublished build was reviewed internally against its own rules. Most of its points are about wording: the calculation did something that the rules did not say, or said in two ways.

- **Rule 1 covers the bridge reserve:** “everything the bridge and the contracts that keep their own books had recorded for an address before the attacker's first action on that asset”. The reserve has its own snapshot block (26,443,609).
- **The two windows are counted separately:** a gain is always deducted, a loss after the warning counts only in the share of the chosen option. No amount changed.
- **One rule says whose a trade is:** the address that received or gave the WGNK. The money of a contract's row follows the same rule: it goes to the contract that received the WGNK (4 addresses change, the totals do not).
- **The end of window B is a rule:** block 26,476,573 (23 Nov 2026 08:15:11 UTC), the last block not later than the first publication of the compensation rules — the first push of draft v0.1. Before it, no trade could have been made in reliance on the rules. Option 3 is “in full, up to the first publication of these rules”. The old token cannot be stopped and is still traded; trades after the boundary count in no option.
- **One payout threshold of 0.01 USD:** a row is paid if its GNK part is worth at least 0.01 USD at the pre-hack price or its money together is more than 0.01 USD. 39 more addresses are paid. Amounts below the threshold are not paid and not reserved.
- **No objection window with a term and no “separate review”.** Nobody could say what such a term would be counted from. Every version is published in the open repository, and a calculation error can be reported at any time, by an issue there. A report is accepted if it names a transaction of the calculation set that was misread or missed; a payment made by a separate transaction, a second wallet or an off-chain arrangement does not change a payout. A payout requires neither consent nor a waiver.
- **The old token.** WGNK burned on the bridge after block 26,443,612 gives no right to GNK, whenever the burn is made. WGNK v2 is issued only to the addresses and in the amounts of the register; the old token is not exchanged for the new one. “Stop the old contract” was wrong: the contract has no pause; the bridge is moved to an administrative mode, the old token stays transferable and gives no rights.
- **For information only:** 276,751 USDT of the bridge reserve belong to the governance-controlled community-sale contract. It is a separate line; I make no proposal about the order of payouts.

**A new rule: if the key of your payee address was stolen.** By default nothing has to be registered. A payee whose key is also in someone else's hands may name another delivery address if the payee address itself sent at least 1 WGNK to the new address by a direct `transfer` call not later than block 26,476,573, and the request is signed off chain with the keys of both addresses; the new address must be an ordinary key address. Two different requests — the payout is not issued and stays listed. No deadlines. Accepted requests are public in [`redirects/`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/tree/v0.4-draft/redirects), and anyone can re-check them. 139 of the 1,029 payees have an eligible second address. Lost keys are not covered. The form: https://konyakoff.github.io/gonka-wgnk-bridge-compensation/; its description and the code that verifies every request: [`redirect_form/`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/tree/v0.4-draft/redirect_form). The form never asks for a private key, a seed phrase, a transaction or an approval.

**Totals.** Recipients 982 / 1,021 / 1,029 (options 1 / 2 / 3; were 929 / 968 / 976); protocol top-up at the ETH price of the first data collection 152,884 / 156,013 / 169,425 USD (were 158,643 / 162,118 / 175,735). 71 addresses change, 213 amounts; each with its reason: [`registers/changes_vs_v0.3.csv`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.4-draft/registers/changes_vs_v0.3.csv).

**Weak points, named by myself** (`CRITIQUE.md`). Option 3 costs 16,540 USD more than option 1, and the refunds it adds are concentrated: 49% of them go to four addresses, and of the 23,137 USD paid for WGNK after the warning, 9,093 USD was received directly by one address whose gain stays with it; I found no on-chain link between that address and its buyers in the transfers I read, and the limits of that search are stated (section 3.3). 15 of the contracts paid at their own address have no published code, and a new token may stay there unmoved (3.8). 259 payee addresses carry an EIP-7702 delegation; ETH has to be sent to them with a gas allowance, in a batch that one failing recipient cannot revert (3.8). The change of the delivery address helps few payees and adds risks of its own (3.9).

**Checked independently** (by separate AI reviewers with their own code; I have not yet checked every address myself). A separate reviewer — an AI agent with its own code, without the code of the model — rebuilt the register of this build (16 Dec 2026): 20,340 of 20,355 cells match (3 options × 5 currencies for each of 1,357 addresses), the paid flags in 4,071 of 4,071 cells, and the same 213 amounts changed against v0.3 at 71 addresses. It found no error in the amounts. 15 payout cells of five liquidity providers differ in the last digits: 12 by 2 to 847 base units of WGNK (at most 0.00000085 WGNK, about 0.0000001 USD) and 3 by one base unit of USDT (0.000001). The model computes the content of liquidity positions in floating-point arithmetic, the reviewer in exact integer arithmetic; the same values were already in v0.3, and no paid flag, recipient count or top-up changes. The report: [`reviews/independent_recheck_v0.4/round4_final_build/`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/tree/v0.4-draft/reviews/independent_recheck_v0.4/round4_final_build).

**The largest open question is still not in the register: the ETH price.** The attacker's return is held in ETH and is worth about 258,000 USD less than on the day it arrived (as of 2026-12-16). Claims in ETH are paid in ETH; the stablecoin claims (235,000 USD to people and the 885,000 USD bridge reserve) have to be bought with ETH. Besides the returned ETH the protocol holds no free stablecoins and no ETH. Who bears the difference is for the community to decide; the figures are in `CRITIQUE.md` section 3.6.

**Where to look**

- find your address: [`registers/register.csv`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.4-draft/registers/register.csv) (a searchable table), or one list per option in `registers/`
- the proposal in words: [PROPOSAL.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.4-draft/PROPOSAL.md) · slides: [EN](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.4-draft/presentations/Gonka_Compensation_3_Options_EN.pdf) · [RU](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.4-draft/presentations/Gonka_Compensation_3_Options_RU.pdf)
- the method: [METHODOLOGY.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.4-draft/METHODOLOGY.md) · the weak points, named by ourselves: [CRITIQUE.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.4-draft/CRITIQUE.md)
- the contracts among the payees, with the decision and the evidence for each: [`model/critique/contract_payees.csv`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.4-draft/model/critique/contract_payees.csv)
- check it yourself, one command, no network: [`verify/`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/tree/v0.4-draft/verify); for AI assistants: [AGENTS.md](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.4-draft/AGENTS.md)
- to reach me: Telegram `@Konyakoff`

Please keep checking the logic, the addresses and the amounts.

---

## Опубликована версия 0.4 проекта

**Отпечатки `v0.4-draft`** — те же, что выше: коммит `feafe3ea3790143c3db15a1cecaf140cd4ec33d2`, SHA-256 архива выпуска `9450358acb3173d2781a9a3cfe7a4e3b511357cbffc96e37f7d4c8171146ca81`. Выпуск неизменяемый: метку и архив GitHub запирает, изменить или удалить их не могу даже я. Версии 0.3, 0.2 и 0.1 остаются доступными без изменений; текст в начале этой ветки описывает v0.1. Это по-прежнему проект для обсуждения, а не официальная позиция Gonka. Я член сообщества и решений не принимаю: готовлю расчёт и выношу его на обсуждение, а решает только голосование сети.

**Что изменилось по сравнению с v0.3 — три вещи**

**1. Смарт-контракты среди получателей (ответ на третью проверку членом сообщества).** Член сообщества перепроверил 17 контрактов, которым в v0.3 выплата не производилась (956,24 WGNK v2), и назвал адреса, стоящие за большинством из них. Я проверил каждое утверждение по блокчейну; факты подтвердились. Но выплата «адресу за контрактом» требует отдельного суждения по каждому контракту, поэтому правило заменено целиком.

- **Контракт получает выплату на свой адрес — как держатель по реестру.** Долг существует перед адресом, на котором актив лежал на снимке, и исполняется одним переводом на этот адрес. Без проверки каждого адреса и без процедуры заявок. Так теперь получают выплату 14 из 17 контрактов: 517,14 WGNK v2.
- **Единственное исключение — собственный учёт контракта.** Если опубликованный код показывает, что присланный на адрес токен не достанется никому, сумма идёт по учёту самого контракта: пул ликвидности — по чистой позиции; площадка с заявками — авторам заявок; хранилище комиссий — по счетам (2,01 WGNK v2); мост — держателям обёрнутого токена в сети назначения на момент снимка, на тот же адрес в Ethereum, если это адрес с ключом (записано 239,79 WGNK v2 на 6 адресов, выплату — 239,78 WGNK v2 — получают 4).
- **Что доставить нельзя, не выпускается.** 1 323,13 WGNK v2 (около 189 USD) в 14 строках: 193,00 — обёрнутые WGNK в Solana, у держателей которых нет адреса Ethereum, а 1 125,83 — остатки пулов Uniswap сверх позиций, для которых пулы не называют адреса. Каждая часть остаётся строкой с причиной в [`registers/contract_amounts_not_issued.csv`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.4-draft/registers/contract_amounts_not_issued.csv). Резерва нет. Право сохраняется: выплату может назначить обычное голосование сети, а право подтверждается подписью ключа того адреса, который записан в списке.
- **Никакого перенаправления по догадке.** Выплата не переносится на другой адрес ни по `owner()`, ни по «казне», ни по цепочке вызовов. Построчно: [`reviews/community_review_2026-12c/`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/tree/v0.4-draft/reviews/community_review_2026-12c).
- **Нашли сами.** Пул другого протокола делился только по токену долей, хотя крупный держатель занял у пула ликвидность; теперь он делится по чистой позиции. Расчётный контракт обменного протокола держал на снимке собственные 706,90 WGNK, но не стоял ни в одной строке; теперь он получает выплату на свой адрес.

**2. Два факта, случившиеся после первого сбора данных.**

- **GNK вернулись все.** 99 599 GNK, которые атакующий разослал на 18 других адресов сети Gonka, получатели этих GNK внесли в комьюнити-пул 23–25.11.2026 (взносов: 18, вносили 17 из этих адресов; [`registers/gnk_returned_to_pool.csv`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.4-draft/registers/gnk_returned_to_pool.csv)). Мои данные были собраны за десять часов до первого из них, и v0.1 – v0.3 говорили, что эти GNK не возвращены. Это было неверно и исправлено. Об этих адресах я утверждаю только то, что записано в блокчейне: они получили перевод, и эти GNK внесены в пул.
- **Обновление сети v0.2.17 исполнено** (предложение сети №124, 17.12.2026). Мост сам выплатил сжигания, сделанные до взлома (записей: 8), — 6 048,59 GNK (владельцев: 4), — поэтому эти сжигания из реестра ушли (получателей меньше на 3). Мост выплатил на 4 090,78 GNK больше, чем дала бы им моя формула; изменить это реестр не может. Обновление также аннулировало записи о WGNK, сожжённых во время взлома (72). Компенсаций оно не выплачивает: «No incident token distribution is included in this upgrade».

**3. Правила теперь записаны полностью.** До публикации более ранняя, неопубликованная сборка прошла внутреннюю проверку на соответствие собственным правилам. Большинство её пунктов — о формулировках: расчёт делал то, чего правила не говорили или говорили двумя способами.

- **Правило 1 охватывает резерв моста:** «всё, что мост и контракты, ведущие свой учёт, записали за адресом перед первым действием атакующего над этим активом». У резерва свой блок снимка (26 443 609).
- **Два окна считаются раздельно:** прибыль вычитается всегда, убыток после предупреждения входит только в доле выбранного варианта. Ни одна сумма не изменилась.
- **Одно правило говорит, чья сделка:** адреса, который получил или отдал WGNK. Деньги строки контракта подчиняются тому же правилу: они идут контракту, получившему WGNK (меняются 4 адреса, итоги — нет).
- **Конец окна Б — правило:** блок 26 476 573 (23.11.2026 08:15:11 UTC), последний блок не позже первой публикации правил компенсации — первой отправки черновика v0.1. До неё ни одна сделка не могла быть совершена в расчёте на правила. Вариант 3 — «полностью, до первой публикации этих правил». Старый токен остановить нельзя, и им торгуют до сих пор; сделки после границы не учитываются ни в одном варианте.
- **Один порог выплаты 0,01 USD:** строка выплачивается, если её GNK-часть стоит не меньше 0,01 USD по курсу до взлома или деньги строки вместе больше 0,01 USD. Выплату получают ещё 39 адресов. Суммы ниже порога не выплачиваются и не резервируются.
- **Окна возражений со сроком и «отдельного разбора» нет.** От чего отсчитывать такой срок, сказать было некому. Каждая версия публикуется в открытом репозитории, и об ошибке расчёта можно сообщить в любое время — обращением там же. Сообщение принимается, если оно называет транзакцию из набора расчёта, прочитанную неверно или пропущенную; платёж отдельной транзакцией, второй кошелёк и договорённости вне сети выплату не меняют. Согласия и отказа от претензий выплата не требует.
- **Старый токен.** WGNK, сожжённые в мост после блока 26 443 612, права на GNK не дают, когда бы сжигание ни было сделано. WGNK v2 выпускается только адресам и в суммах реестра; старый токен на новый не обменивается. «Остановить старый контракт» было неверно: паузы у контракта нет; мост переводится в административный режим, старый токен продолжает переводиться и прав не даёт.
- **Только для сведения:** 276 751 USDT резерва моста принадлежат контракту продажи сообществу, которым управляет голосование сети. Это отдельная строка; о порядке выплат я ничего не предлагаю.

**Новое правило: если ключ вашего адреса получателя украден.** По умолчанию регистрировать ничего не нужно. Получатель, ключ которого оказался ещё и в чужих руках, может указать другой адрес доставки, если его адрес сам, прямым вызовом `transfer`, отправил не меньше 1 WGNK на новый адрес не позже блока 26 476 573, а заявка подписана вне блокчейна ключами обоих адресов; новый адрес — обычный адрес с ключом. Две разные заявки — выплата не выпускается и остаётся в списке. Сроков нет. Принятые заявки открыты в [`redirects/`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/tree/v0.4-draft/redirects), перепроверить их может любой. Подходящий второй адрес есть у 139 получателей из 1 029. Потерянные ключи правило не покрывает. Форма: https://konyakoff.github.io/gonka-wgnk-bridge-compensation/; её описание и код, который проверяет каждую заявку: [`redirect_form/`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/tree/v0.4-draft/redirect_form). Форма никогда не просит приватный ключ, сид-фразу, транзакцию или разрешение.

**Итоги.** Получателей 982 / 1 021 / 1 029 (варианты 1 / 2 / 3; было 929 / 968 / 976); доплата протокола по курсу ETH на первый сбор данных — 152 884 / 156 013 / 169 425 USD (было 158 643 / 162 118 / 175 735). Меняются значения у 71 адреса, 213 сумм; каждая с причиной: [`registers/changes_vs_v0.3.csv`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/blob/v0.4-draft/registers/changes_vs_v0.3.csv).

**Слабые места — называю сам** (`CRITIQUE.ru.md`). Вариант 3 стоит на 16 540 USD больше варианта 1, и возвраты, которые он добавляет, сконцентрированы: 49% достаётся четырём адресам, а из 23 137 USD, уплаченных за WGNK после предупреждения, 9 093 USD напрямую получил один адрес, прибыль которого остаётся у него; связи в блокчейне между этим адресом и его покупателями в прочитанных переводах я не нашёл, пределы этого поиска названы (раздел 3.3). У 15 контрактов, получающих выплату на свой адрес, код не опубликован, и новый токен может остаться там без движения (3.8). У 259 адресов получателей стоит делегирование EIP-7702; ETH им нужно отправлять с запасом газа, пакетом, который не срывается из-за сбоя одного получателя (3.8). Смена адреса выплаты помогает немногим и приносит свои риски (3.9).

**Независимая проверка** (отдельные ИИ-проверяющие со своим кодом; каждый адрес я сам ещё не проверил). Отдельный проверяющий — ИИ-агент со своим кодом, без кода модели — заново собрал реестр этой сборки (16.12.2026): совпали 20 340 ячеек из 20 355 (3 варианта × 5 валют по каждому из 1 357 адресов), флаги выплаты — в 4 071 ячейке из 4 071, к v0.3 изменились те же 213 сумм у 71 адреса. Ошибок в суммах он не нашёл. 15 ячеек выплат у пяти поставщиков ликвидности отличаются в последних знаках: 12 — на 2–847 минимальных единиц WGNK (не больше 0,00000085 WGNK, около 0,0000001 USD) и 3 — на одну минимальную единицу USDT (0,000001). Модель считает содержимое позиций ликвидности в числах с плавающей точкой, проверяющий — в точной целочисленной арифметике; те же значения были уже в v0.3, флаги выплаты, число получателей и доплата не меняются. Отчёт: [`reviews/independent_recheck_v0.4/round4_final_build/`](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/tree/v0.4-draft/reviews/independent_recheck_v0.4/round4_final_build).

**Самый крупный открытый вопрос по-прежнему в реестр не входит — курс ETH.** Возврат атакующего лежит в ETH и стоит примерно на 258 тыс. USD меньше, чем в день поступления (на 16.12.2026). Требования в ETH выплачиваются в ETH; требования в стейблкоинах (235 тыс. USD людям и резерв моста 885 тыс. USD) нужно покупать за ETH. Кроме возвращённых ETH, свободных стейблкоинов и ETH у протокола нет. Кто несёт разницу — решает сообщество; цифры — в `CRITIQUE.ru.md`, раздел 3.6.

Просим продолжать проверку: свой адрес (`registers/register.csv` или список по каждому варианту), методику (`METHODOLOGY.ru.md`), слабые места (`CRITIQUE.ru.md`). Связаться со мной: Telegram `@Konyakoff`.

---

**Thanks · Спасибо**

- Members of the Gonka community who checked their addresses in the register and questioned the method · членам сообщества Gonka, которые проверяли свои адреса в реестре и спорили с методикой.
- [Sqwero](https://github.com/Sqwero) — remarks on v0.1, v0.2 and v0.3, some of which are taken into v0.3 and v0.4 · замечания к v0.1, v0.2 и v0.3, часть которых вошла в v0.3 и v0.4.

Being thanked does not mean endorsing the proposal; the work and every remaining error are mine. · Благодарность не означает согласия с предложением; работа и все оставшиеся ошибки — мои.


### Комментарий 6 — [@gsemyong](https://github.com/gsemyong)

*2026-12-29 12:04 UTC*

As a significantly affected pre-exploit WGNK holder, I would appreciate clarification from the Core Team and governance participants regarding the compensation process.

Specifically:

* Who will determine the final compensation options submitted for governance voting?
* Will affected WGNK holders have an opportunity to review and influence the final proposal before voting begins?
* Why was native GNK compensation removed after v0.1?
* Can compensation be approved and distributed independently of the replacement bridge?
* Can holders voluntarily choose native GNK rather than waiting for WGNK v2?

The absence of a confirmed bridge relaunch date means that affected holders remain involuntarily exposed to GNK price movements and have no clear timeline for recovering access to their assets.

I support the development of a secure replacement bridge, but I believe compensation and bridge development should be treated as separate matters.

An optional native GNK settlement mechanism could restore access to affected holders’ assets without requiring additional token-denominated compensation.

I would appreciate a concrete response from the Core Team and hosts on whether this alternative can be included in the formal governance proposal.
