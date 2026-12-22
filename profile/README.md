<p align="center"><img src="https://raw.githubusercontent.com/verisproject/.github/main/profile/veris-2yil.svg" alt="VERIS turns 2 · 22.12.2024 – 22.12.2026" width="720"></p>

# VERIS

**Verified Election via Resilient Immutable System**

## 1:1-scale election simulation completed · 4–5 December 2026

All valid domestic votes of the second round of Turkey's 2023 presidential election, **51,418,556 votes**, were cast and counted on VERIS in 92 regions over a 9-hour election day.

| **51,418,556** | **92 / 92** | **1.7 s** | **1.9 min** |
|:-:|:-:|:-:|:-:|
| every vote counted; the result matches the official final results exactly | regions passed the audit, recounted from the public chain | 95% of votes were recorded on the chain within this time | after polls closed, the national result was ready |

Elections are a cornerstone of democratic societies worldwide and confidence in their outcomes is critical to the healthy functioning of democracy. Despite this, suspicions and allegations of manipulation regarding election results are increasing in many countries while centralized election systems used globally lack the tools to definitively refute these allegations. In widely used traditional systems, votes cannot be independently audited, voters cannot verify that their vote has been counted correctly, and the rules governing the process may be changed by centralized authorities during the course of an election. In addition, slow vote-counting processes and high operational costs observed in elections around the world continue to represent structural challenges on a global scale.

VERIS is a blockchain protocol being developed to offer an innovative and viable solution to these common global problems. Through the distributed and immutable nature of blockchain technology, the VERIS Project aims to ensure that election rules cannot be altered by any authority once the electoral process has begun; that votes can be independently audited and counted by anyone; that every voter can verify that their vote has been correctly recorded and counted; and that election costs arising from high labor requirements can be reduced, enabling elections to be conducted in a more sustainable manner. The project also aims to demonstrate the protocol's scalability through a 1:1-scale election simulation.

## Design Approach

Much of the work on electronic voting aims either to let voters vote from home or to add a verification layer to the existing polling process. These approaches offer strong solutions for their own goals. VERIS starts from a different question: at which stages can an election be manipulated? Because the system was designed around this question from the start, voter verification, coercion resistance and protection against ballot stuffing are not separate add-on layers but natural consequences of the architecture.

## Problems Solved

| | |
|---|---|
| **1 · Voters can be sure of their vote** | Every voter can personally verify that their vote was recorded for the party they chose and included in the count. |
| **2 · Safe under coercion** | Even if a voter is forced to reveal their verification information, their real vote is not exposed. |
| **3 · Identity and vote never meet** | Who voted and how they voted are never brought together in any record or by any institution. |
| **4 · Anyone can audit the count** | Any observer can recount the national result from the votes on the public chain; a forged count or even a single altered vote is detected. |
| **5 · No forged or double votes** | Unauthorised or repeated votes are rejected. Even if the nodes operating the system collude, independent auditing detects it. |
| **6 · Designed for national scale** | The system scales to handle a national election load, as shown by a 1:1-scale simulation with 51.4 million votes. |

> **No other published system provides all three of these properties at the same time:**
> voters verify their vote · resists coercion · national scale.

| System | Voter verifies their vote | Coercion-resistant | Manipulation security | National scale | Public audit |
|---|:-:|:-:|:-:|:-:|:-:|
| **VERIS** | ✅ | ✅ | ✅ | ✅ | ✅ |
| ElectionGuard | 🟡 the device's honesty is checked by random audits; voters never see their own vote | ✅ | ❌ against ballot stuffing, relies only on procedures and poll workers | 🟡 designed to scale; used only in pilots of a few hundred voters | ✅ |
| Prêt à Voter (vVote) | 🟡 the device's honesty is checked by random audits; voters never see their own vote | ✅ | ❌ against ballot stuffing, relies only on procedures and poll workers | ❌ largest use: 1,121 votes in the 2014 Victorian election | ✅ |
| Scantegrity II | 🟡 the device's honesty is checked by random audits; voters never see their own vote | ✅ | ❌ against ballot stuffing, relies only on procedures and poll workers | ❌ used only in municipal elections | ✅ |
| STAR-Vote | 🟡 the device's honesty is checked by random audits; voters never see their own vote | ✅ | ❌ against ballot stuffing, relies only on procedures and poll workers | ❌ designed but never used in a real election | ✅ |
| Electryo | ✅ | 🟡 uses Selene's method; only mitigates coercion | ✅ | ❌ no implementation or measurement | ✅ |
| Estonia i-Voting | 🟡 verification limited to 15 minutes after voting, on a separate device | ❌ relies only on revoting against coercion | 🟡 only authorised auditors can verify ballot eligibility | ✅ | 🟡 tally data is not public, only authorised auditors receive it |
| VoteAgain 🔴 *broken* | 🟡 voters see their encrypted ballot, not their vote | ❌ relies on revoting against coercion | ❌ requires trust in the voting authorities | 🟡 designed to scale; not used in a real election | ✅ |
| Swiss Post | 🟡 voters see return codes, not their vote | ❌ has no mechanism to protect votes cast at home from coercion | 🟡 only authorised auditors can verify ballot eligibility | 🟡 the law caps electronic voting at 30% of a canton's and 10% of the national electorate | 🟡 audit data is not public, only authorised auditors receive it |
| Helios | 🟡 voters check a tracking code of their encrypted ballot, not their vote | ❌ voters can produce a receipt that proves their vote | ❌ the server can add forged ballots undetected | ❌ depends on one central server; its designers do not recommend it for public elections | ✅ |
| Belenios | 🟡 voters check a tracking code of their encrypted ballot, not their vote | ❌ voters can produce a receipt that proves their vote | 🟡 the server and the credential authority together can add forged ballots | 🟡 credentials are distributed to voters by email; not used in national elections | ✅ |
| Civitas (JCJ) | 🟡 voters see their encrypted ballot, not their vote | ✅ | 🟡 assumes the registration tellers do not collude | ❌ every vote is compared with every other; cost grows quadratically with voters | ✅ |
| Hyperion | ✅ | 🟡 needs a private notification channel to each voter; protects only against a limited coercer | 🟡 assumes an honest registration authority | ❌ heavy mixing and decryption: 100k voters ≈ 3.2 hours | ✅ |

✅ provides · 🟡 partially · ❌ does not

<details><summary>Why is ElectionGuard the closest competitor?</summary>

ElectionGuard, developed by Microsoft, is an end-to-end verifiable voting system used at the polling station, like VERIS. It is coercion-resistant and has been used in pilot elections in the United States. It differs from VERIS in three key ways:

- **Verification relies on sampling.** A voter can test that the device encrypts correctly only by spoiling that ballot; they never see the vote they actually cast. A device that alters only the ballots it expects not to be tested may go unnoticed.
- **Ballot stuffing depends on procedure.** Whether a ballot was cast by an eligible voter cannot be verified from outside; in this respect it relies on the same safeguards as today's paper system.
- **It is not a blockchain.** The election record is not kept on a distributed ledger; it is published by the election authority after the election.

</details>

<details><summary>Why is revoting not a solution?</summary>

Some systems rely on revoting against coercion: a vote cast under pressure is overridden if the voter later casts a new vote in secret. This approach fails under real coercion:

- The coercer can keep the voter under watch until voting closes, or take their credentials; the voter cannot vote again.
- Voting again in secret carries the fear of being caught. The coercion keeps working through that fear.
- If traces such as the number or timing of votes are visible in the records, the coercer can tell whether the vote was changed.
- If revoting is capped, the coercer can make the voter use up the cap; if it is not, the system can be flooded with revotes and slowed down.

For this reason, approaches that rely on revoting are not counted as coercion-resistant in the table.


</details>

<details><summary>How was VoteAgain broken?</summary>

VoteAgain (USENIX Security 2020) is a revoting-based system presented as scalable. Haines and Müller showed that its security claims do not hold under its own trust assumptions: one voting authority must be trusted for every security property, and all authorities must be trusted for coercion resistance. According to the authors, the problem lies in the foundations of the design.

[Haines & Müller, “How not to VoteAgain”, IACR ePrint 2020/1406](https://eprint.iacr.org/2020/1406)

</details>

## Processing Capacity

In the full-scale simulation, VERIS processed votes as fast as they arrived throughout the election day: the processing rate followed the rate expected from the 2023 election hour by hour. In a separate capacity test on 1 December 2026, the system processed about **5,900 votes per second** steadily for 12 minutes, about 2.9 times the estimated load in the busiest hour of Turkey's 2023 general election.

<img src="https://raw.githubusercontent.com/verisproject/.github/main/profile/capacity.svg" alt="Votes processed per second over the 9-hour election day of the full-scale simulation, following the rate expected from the 2023 election." width="640">

<sub>Votes processed per second in the full-scale simulation, 5-minute averages. The expected curve spreads each of the 92 regions' votes over an assumed hourly turnout (hourly turnout is not published officially). The dip in the first 25 minutes came from a memory fault in the test tool that sends the votes; once it was fixed, the backlog was processed.</sub>

## Frequently Asked Questions

<details><summary>Is there a technical specification or paper?</summary>

The technical specification of the protocol will be published after 4 January 2027. Until then, researchers who wish to review the code can write to contact@veris.vote.

</details>

<details><summary>Have the security properties been formally verified?</summary>

Yes. The core security properties of VERIS have been proved with the ProVerif verifier:

- **Against manipulation:** no votes can be added for voters who did not come, and a cast vote cannot be changed.
- **For the voter:** voters can verify that their vote was counted correctly.
- **For privacy:** a vote cannot be linked to the voter who cast it, and a coerced voter cannot be made to prove how they voted.

The models will be published with the technical specification.

</details>

<details><summary>Has there been an independent security audit?</summary>

Not yet. The protocol's security properties have been formally verified (see above); once the technical specification is published, the protocol will be opened to academic and independent review.

</details>

<details><summary>Do quantum computers or the December 2026 encryption warning affect VERIS?</summary>

Not today. It has long been known that quantum computers will eventually weaken widely used public-key cryptography. The statement by US agencies in December 2026 indicates that this transition may need to come sooner; it does not show that the algorithms in use have been broken, and the agencies state that there is no immediate or widespread threat. In VERIS:

- **Keys are generated anew for each election.** Changing the result would require breaking them during election day itself; breaking them afterwards does not affect the result.
- **The core layer that keeps a vote from being linked to its voter** does not rely on a key that could be broken later; it cannot be undone afterwards, even with quantum computers. The key agreement in the network layer will move to a hybrid post-quantum scheme so that recorded traffic cannot be decrypted later.
- **Algorithms can be replaced.** The move to post-quantum standards is on the roadmap.

</details>

<details><summary>Where do voters cast their votes?</summary>

There is no voting from home or from personal devices. Voters vote at the polling station as they do today; the only difference is that a voting module replaces the paper ballot. The moment of voting stays under existing polling-station safeguards.

</details>

<details><summary>What if a voter's phone or computer is infected with malware?</summary>

Votes are not cast from personal devices, so the voter's own device is not part of the voting process.

</details>

<details><summary>Who operates the nodes?</summary>

Before the election, the election authority sets the number of nodes and publishes requirements for network quality and computing power. Nodes that meet the requirements are whitelisted. Nodes can be operated by companies, foundations, universities or individuals. The authority must accept every node that meets the requirements; it cannot pick and choose.

</details>

<details><summary>What if the nodes collude?</summary>

Every vote's proof of eligibility is public, and anyone can recount the result from the public chain. A forged vote or an altered count introduced by colluding nodes is detectable by any observer.

</details>

<details><summary>Can an ordinary voter understand the verification?</summary>

Yes. Voters do not need to know any cryptography; verification shows them the party they chose.

</details>

<details><summary>Has the 1:1-scale simulation been run, and are the results public?</summary>

Yes. The simulation was completed on 4–5 December 2026; the results are summarised at the top of this page. The detailed report, measurements and logs will be published with the technical specification.

</details>

## Development

The VERIS repositories are private while the protocol is under closed development. Researchers and developers who would like to review the code or take part in development can write to contact@veris.vote. Participation does not come with any obligation to contribute.

---

https://veris.vote | contact@veris.vote
