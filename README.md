# FlapJax Q125 audit - treasury FLAPJAX outflows, 2026-12-17 COT

Handle: Younes Ai Tech
wallet=0x5788b547019B1832493994b85008051826bdC3aB
uncovered_tx=none
src=taskmarket

Treasury: 0x7C34E9e21eE28A49Ff0b84B61774119E6633359f
FLAPJAX token: 0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df (BSC, 18 decimals)
Day window: 2026-12-17 COT (UTC-5), first block 139813490, last block 140005416.
Completeness: treasury nonce 1369 -> 1378 across the day = exactly 9 treasury transactions, all listed below; archive FLAPJAX balance 841,755,098 -> 841,450,098 = -305,000 exactly, matching the 9 transfers. No unexplained transfers.

## Transfers out of the treasury

| # | Block | Time (COT) | Amount (FLAPJAX) | Recipient | Tx |
|---|---|---|---|---|---|
| 1 | 139826774 | 2026-12-17 01:39:40 | 15,000 | 0x109a8915c3e8eb793b99206d4d86c095321012ea | 0xa0f7290f7f977e00b357a4cb660cc7c0e698b520356369cb9348c909dc15814d |
| 2 | 139950353 | 2026-12-17 17:06:53 | 15,000 | 0x2f0bf814e39af7dcb77e06386fa156d154845759 | 0x4ee024eea52f61ba571d288103b58e1ced46c8f645497b4986fca61afce9f428 |
| 3 | 139950363 | 2026-12-17 17:06:57 | 15,000 | 0xc8659d399ee0a95ba1518351da4fa8d2afe1a424 | 0xca2a4d9fc20c6fa60a478b83b19d1c02c869e5590448f118a51ecadcc79ad1ae |
| 4 | 139950374 | 2026-12-17 17:07:02 | 15,000 | 0x50bebc7bb5da2148522d0cc02490027d42b891ec | 0xda8d5a653f74dd742b99898ee5f460e62d855999d1f110dcb27a6c5f12e15e93 |
| 5 | 139950384 | 2026-12-17 17:07:07 | 100,000 | 0x4252c05a077dda1c629ddd22b8126d9c06128a2a | 0xb0c880d6ea779831da91b6017ee39ec4c084c9f586fc1fbcdd3029498fc7ae20 |
| 6 | 139950395 | 2026-12-17 17:07:12 | 100,000 | 0xf5877b2c27f93857a61307eb80caf8a6222c6a | 0x6be62da6a060e8580dd5a2afef455124d6455e96338b798e1633aef474ea9e05 |
| 7 | 139970179 | 2026-12-17 19:35:38 | 15,000 | 0x40019aeb0d655914aa25429160a40691507434a0 | 0x06aee63e109f3f64eda5b7bd31120925ca1207fddbda18d1cfe61180cf42f5be |
| 8 | 139970189 | 2026-12-17 19:35:42 | 15,000 | 0xfba9d25c8db37f4ee09119b851bb28030dff457e | 0x9742952a38b4eb4767cbe4498682c9b87b8bb38660d2b997d68ae7126bdcb8ae |
| 9 | 139970200 | 2026-12-17 19:35:47 | 15,000 | 0xcf69718f06ded1e7fee613d34c3b495389bdaed6 | 0xa759cbb628a4365e99311b49ab4412d73e03b58c3017c1391b85adc2b6816c6c |

Total sent: 305,000 FLAPJAX (7 x 15,000 + 2 x 100,000). Distinct recipients: 9.

## First BNB funder per recipient

Every one of the 9 recipients has BNB balance 0 and nonce 0 at the latest block checked and holds no contract code. A wallet that had ever received BNB but never sent a transaction (nonce 0) would still hold that BNB, so none of the 9 has ever received BNB: no first BNB funder exists for any of them. This applies to each recipient listed in the table above (balance 0 wei, nonce 0, code 0 bytes - never received BNB, no first funder).

## Groups and operator count

No recipient shares a first BNB funder with another recipient or with the treasury, because none has a first BNB funder at all. The funder evidence therefore implies 9 distinct recipient wallets with no funder link between them; on funder evidence alone they count as 9 separate operators (this says nothing about off-chain links).

## Uncovered receipt checked in full

uncovered_tx=none: each of the 9 transfers above was already named as uncovered_tx in an earlier Taskmarket submission for this task (a0f729..., 4ee024..., ca2a4d..., da8d5a..., b0c880..., 6be62d..., 06aee6..., 974295..., a759cb...), so no transfer in the day window remains uncovered.

Method: public BSC archive node reads (treasury nonce and FLAPJAX balance at day-boundary blocks, block and receipt reads per treasury nonce; balance/nonce/code per recipient). Every tx above can be re-checked on BscScan.
