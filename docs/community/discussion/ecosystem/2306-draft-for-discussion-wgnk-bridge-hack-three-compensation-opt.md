---
title: "#2306 — [Draft for discussion] WGNK bridge hack: three compensation options, per-address register, open data"
source: https://github.com/gonka-ai/gonka/discussions/2306
discussion_number: 2306
category: ecosystem
synced_at: 2026-12-11T03:17:42Z
---

> 🔄 **Auto-sync:** from [Discussion #2306](https://github.com/gonka-ai/gonka/discussions/2306) every hour. 

# [Draft for discussion] WGNK bridge hack: three compensation options, per-address register, open data

**Автор:** [@Konyakoff](https://github.com/Konyakoff) · **Категория:** :jigsaw: Ecosystem · **Создано:** 2026-11-23 08:16 UTC · **Обновлено:** 2026-12-10 04:09 UTC

---

## 📝 Описание

> [!NOTE]
> **Update, 9 Dec 2026 — version 0.2 is published:** [fingerprints and what changed](https://github.com/gonka-ai/gonka/discussions/2306#discussioncomment-20261765) · [release v0.2-draft](https://github.com/Konyakoff/gonka-wgnk-bridge-compensation/releases/tag/v0.2-draft). The text below describes v0.1 and is left as it was; its links point to the v0.1 commit and keep working.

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

## 💬 Комментарии (1)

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

