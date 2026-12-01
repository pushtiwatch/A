# Allegation review priority: version 1

This is a transparent editorial triage policy, not a finding of fact, guilt, credibility, legal liability, or a prediction of danger. Scores describe the seriousness of allegations as presented by speakers; they are not measures of proof. Do not identify victims or private people. Record relevant denials and offer a route for corrections. These numerical choices are policy judgments, not statutory rankings. This policy was informed by a Claude Opus 5.5 review and remains subject to testing and correction.

## Machine-readable priority tiers

```json
{"version":"priority-v1","scale":"highest_applicable_tier_plus_separate_compound_score","tiers":[{"id":"child_lethal","score":100},{"id":"child_sexual_act_or_exploitation","score":95},{"id":"child_sexual_targeting","score":90},{"id":"child_serious_harm","score":85},{"id":"child_serious_harm_concealment","score":80},{"id":"killing_or_attempt","score":80},{"id":"group_rape_allegation","score":75},{"id":"rape_or_coerced_sex","score":70},{"id":"sexual_recording_coercion","score":65},{"id":"organized_sexual_exploitation","score":60},{"id":"family_community_grooming_for_exploitation","score":55},{"id":"death_linked_to_misconduct","score":50},{"id":"coercion_serious_threat_confinement_or_psychological_abuse","score":45},{"id":"other_sexual_exploitation","score":40},{"id":"nonsexual_extortion","score":30},{"id":"coverup_intimidation_or_unspecified_psychological_harm","score":20},{"id":"general_concern","score":10},{"id":"no_qualifying_concern_after_complete_review","score":0}],"compound_max":20,"unknown":null}
```

## What qualifies

Apply the highest supported tier to each separate incident or source-linked series; the video score is its highest supported incident tier. Child tiers require an explicit age under 18 at the time or a clear statement that the person was a minor. Kinship words, gendered words, a school grade alone, and the lineage title Balak do not establish age. Keep possible child cases in a priority review queue without asserting a child's age.

- **100–80, child:** alleged killing or attempted killing (100); sexual act, recording or exploitation (95); sexual targeting, grooming, solicitation or threats (90); serious physical or psychological harm, abduction, confinement, trafficking, or self-harm linked by the speaker to misconduct (85); concealment of serious child harm where the act is not described (80).
- **80, killing or attempt:** an alleged intentional killing or attempted killing, not an unexplained death, suicide, threat or metaphor.
- **75, group rape allegation:** alleged nonconsensual sex involving multiple participants acting together. Record the role alleged for each; presence alone does not establish participation. This is a review label, not a determination of a statutory offence.
- **70, rape or coerced sex:** alleged rape, forced or otherwise nonconsensual sex, sexual acts performed while the person was unable to consent, or sexual acts compelled through threats. This includes alleged rape facilitated by a substance causing incapacitation. Spiritual authority, therapeutic dependence and abuse of trust are separately assessed below. A substance or drink alone does not establish incapacitation or nonconsent.
- **65, sexual recording coercion:** alleged use or threatened creation or release of sexual images or recordings to compel an act, money or silence, when no compelled sexual act is stated. A recording need not be proven to exist. Mentioning a video or threatening an exposé alone does not establish this category.
- **60, organized sexual exploitation:** alleged arrangement of sexual exploitation of multiple victims, trafficking for sex, or repeated exploitation organized by multiple participants, when higher tiers are not supported.
- **55, family or community grooming:** alleged pressure or persuasion of a family or community member in order to send or procure someone for sexual exploitation. A relationship alone is insufficient.
- **50, linked death:** suicide or another death that the speaker links to misconduct; never convert it to murder without an allegation of intentional killing.
- **45, serious coercion or psychological abuse:** covert drugging, explicit threats of serious violence or sexual assault, confinement, or sustained described conduct such as threats, humiliation, isolation or control. Do not infer a diagnosis.
- **40, other sexual exploitation:** described sexual exploitation, sexual grooming, or sexual conduct obtained by deception, if not in a higher tier. Deception is recorded as alleged and is not automatically a legal finding.
- **30, 20, 10:** nonsexual extortion; cover-up, intimidation or stated psychological harm without described conduct; general concern or criticism. Religious practices and religious titles alone are not crimes or severity factors.
- **0** means complete review found no qualifying concern. **null** means unreviewed, insufficient, unresolved or failed; never substitute zero for missing information. Scores from inventory text alone are provisional and do not mean the full video was reviewed.

An actual conditional threat is a threat: “he said he would release it if she spoke” is not hypothetical, but it does not establish that release occurred. Exclude questions, denials, figurative language, hypothetical events and accusations quoted only to reject them. A bedroom reference alone does not establish sexual contact or nonconsent. Use source-linked context without merging unrelated incidents. Keep related videos linked but do not count retellings as separate incidents or independent corroboration without evidence.

## Compound harm: separate 0–20 score

The main tier always dominates; compound score orders cases within the same tier. Add the following only when the same source supports the fact for the same incident or a linked series. Do not count the same fact twice or give credit for a fact already necessary to define the tier. Record unknown counts as null, not zero.

| Factor | Points |
| --- | --- |
| Sexual recording used or threatened to silence or pressure | 3; use 4 if used to compel further sexual acts; skip if it alone defined the tier |
| Nature of coercion | Highest only: non-recording threat 1; stated incapacitation 2; physical violence, restraint or weapon 3; serious injury 4 |
| Repeated acts in a source-linked series | 2 for repetition or two occasions; 3 for 3–9; 4 for 10 or more or at least a year. If repetition defined the tier, add 2 only for at least 10 or a year |
| Additional active participants | 1 per participant beyond the minimum needed for the tier, up to 3; presence alone does not count |
| Additional victims | 2 for one additional victim; 3 for two or more, when explicitly linked to the incident and not already required for the tier |
| Separate psychological abuse or effects | 3 for sustained abuse; 1 for serious effects explicitly attributed to the abuse; skip if this defined the tier |
| Abuse of a stated position of trust or authority | 2, including a spiritual adviser, caregiver or therapist where the relationship is linked to the abuse; do not infer solely from title |
| Drugging as a separate means | 2 only when independently supported and not already counted as the same fact under incapacitation or the defining tier |
| Another distinct linked serious harm | 2, where the harm and connection are stated and not counted elsewhere |
| Separate cover-up or obstruction | 1, unless already defining the tier |

Cap the compound score at 20. A separate fact can be an aggravator even where another fact establishes nonconsent. Do not assume that an allegation of rape means a particular technique was used. For example, an alleged rape accompanied by stated unconsciousness and abuse of a spiritual trust relationship has tier 70 and compound 4, assuming those two factors are independently described. Alleged repeated sex compelled by sexual recordings has tier 70 and compound 6 (recordings 4, repetition 2), if the source supports both. An explicitly 16-year-old victim of sexual abuse receives tier 95; a reference only to a daughter does not establish age.

## Sorting and evidence

Store `priority_score` as the tier, `compound_score` separately, `priority_version` as `priority-v1`, `priority_status` as provisional or source-checked, and `basis` as inventory-summary or timestamped source. Sort descending by priority score, then compound score, then stable video ID. Preserve the existing `explosive_score` as a legacy score; it uses different rules and cannot be compared directly. Missing scores remain null and sort after scored records. A separate urgent-review queue may elevate possible child cases and recent, explicitly alleged danger without inventing an age or changing the score. A historical speaker's “now” refers to the recording date; it is not proof of current danger. Unknown dates require checking.

For each incident record the timestamp, source passage, assertion context, age evidence, alleged participants and roles, qualifying tier, applicable factors and evidence status. Inventory labels, first-hand flags and machine predictions are leads, not evidence that an act occurred. First-hand status does not increase severity. Record only minimum counts supported by the source, and do not combine unrelated incidents to manufacture aggravators.

TypeSafe Jev should answer small, separate factual questions about each inventory record; deterministic code applies this policy. Model probabilities express model uncertainty, not probability an allegation is true. Ambiguous, conflicting or incomplete outputs require review. The proposed inventory-only run cannot verify original Gujarati wording, speaker intent, timing, or all content in each video. Assess false positives and false negatives against a stratified, independently reviewed sample before treating automated classifications as validated.

## References and policy basis

Child protection informs the prioritization: [UN Convention on the Rights of the Child](https://www.ohchr.org/sites/default/files/crc.pdf), articles 3, 19 and 34; [India Code: Protection of Children from Sexual Offences Act](https://www.indiacode.nic.in/indiacode/handle/123456789/2079?view_type=browse). The [Bharatiya Nyaya Sanhita](https://www.indiacode.nic.in/bitstream/123456789/20062/1/a2023-45.pdf) is a legal reference, not a substitute for assessing which law applies to a particular event. The ranking and weights above are editorial choices, not statements of law.

## Initial Jev experiment (1 December 2026)

The first experiment supplied this policy and each public inventory entry to Jev 1.14.0. The model answered 23 separate yes/no questions; code chose the highest tier whose corresponding answer was at least 0.80. This threshold is an uncalibrated experiment, not a probability that an allegation is true. Model answers and the proposed tier were saved for audit; compound scores were not assigned, since separate answers do not establish that details belong to the same incident.

All 148 entries received responses. The run produced 137 tentative tiers and 11 unresolved entries. A spot check found serious errors: a general hypothetical scenario was treated as a specific incident, and details from separate accounts were combined. These outputs have not been applied to the inventory or used to reorder it. Review and correction against source context and a labeled sample are needed before public rollout. Existing inventory scores remain legacy scores, not scores from this policy.
