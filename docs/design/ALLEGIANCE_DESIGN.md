# Medieval Allegiance and Defection: Historical and Mechanical Design

*French Administrative Overhaul, EU5 1.4.9. Status: design draft. This document contains no gameplay scripts.*

Path shorthand: **[V]** = `C:\Program Files (x86)\Steam\steamapps\common\Europa Universalis V\game`, **[M]** = `C:\Users\Mhamilton\Documents\Paradox Interactive\Europa Universalis V\mod\eu5_expanded`. A claim marked *(unverified)* could not be confirmed from the game files. Historical examples marked *(uncertain)* need checking before they are used in event text.

---

## Working Principles — Allegiance, Breach and Forfeiture

*Agreed historical design principles (7 December 2026), not a finalized implementation specification.*

1. **Fief-specific obligations.** Allegiance and its obligations attach to a particular title or holding and its overlord, not automatically to an entire country.
2. **Ruler's conduct.** Actions taken anywhere can breach obligations attached to a fief, but only when they violate duties actually owed for that fief.
3. **Holding-specific accusations.** An accusation of disloyalty must identify the holding, the duty allegedly violated, and the act constituting the breach. Forfeiture applies to the accused holding, not automatically to the ruler's other possessions. Multiple holdings can be accused separately.
4. **Contested legitimacy.** An accusation can be technically arguable but made in bad faith or as a political pretext. The accused and third parties may accept or reject its legitimacy.
5. **Judgment and enforcement.** Distinguish the alleged breach, who has jurisdiction to judge it, who accepts the verdict, and who has the power to enforce it.
6. **No automatic breach.** War with a third party is not automatically disloyalty. It depends on the obligations owed, the third party's relationship with the overlord, and any applicable treaties.
7. **Forfeiture ends as Enforced, Contested or Reversed (agreed 14 December 2026).** A forfeiture is not a yes-or-no state. It ends as one of three outcomes: the claimant establishes control (Enforced), the accused keeps some or all of the holding while the claim stands (Contested), or later developments overturn it (Reversed). This is more accurate than a binary result, and the mod should model it that way. How each outcome is reached is still open, and nothing here is implemented.

**Current EU5 implementation constraint**
- Aquitaine already exists as a separate country sharing England's ruler, so it is compatible with this model.
- Ponthieu is currently owned directly by England and cannot yet represent separate fief-specific obligations.

---

## Provisional — Recognition and Enforcement of Forfeiture

*Provisional (draft of 8 December 2026). Hypotheses under investigation, not agreed principles and not mechanics. Nothing in the Working Principles or sections 1–12 is changed by this section. Supporting evidence and its confidence ratings are in the separate evidence table; most of it is encyclopaedia-level and needs checking against scholarship before use in event text.*

A forfeiture judgment and a forfeiture that holds are different things. The cases reviewed suggest the result depended on who recognised the judgment and who could enforce it. Three hypotheses to test, none yet shown to matter independently of the others:

- **H1. Enforcement capacity.** A forfeiture tended to hold where the claimant could bring force to the holding (Philip II in Normandy, 1202–04; Frederick I against Henry the Lion, 1180–82). Where he could not, it was only partly enforced: Philip VI's 1337 confiscation of Gascony yielded a few towns (Saint-Macaire and Blaye, 1338) but did not remove English control of the duchy.
- **H2. Beneficiaries.** A judgment that gave the holding, or shares of it, to identifiable parties gave them a stake in enforcing it (Henry the Lion's lands went to Cologne, Anhalt and the Wittelsbachs). The Arthur and Lusignan case in 1202 is a candidate but needs closer scrutiny.
- **H3. Local political support.** Where local lords preferred the accused, enforcement met resistance (Gascon lords such as Albret in 1339; Breton barons in 1379). Where they deserted him, it succeeded (Henry the Lion's vassals, 1181–82).

**Possible outcomes (a way to avoid a binary forfeited / not forfeited state):**
- **Enforced:** the claimant establishes effective control.
- **Contested:** forfeiture is declared, but the accused keeps some or all of the holding.
- **Reversed:** later political or military developments overturn the settlement.

Forfeiture need not be all-or-nothing. A claimant might seize several towns, lose the countryside, retain a legal claim, or eventually settle by negotiation. This may be especially useful for Aquitaine.

**Cautions.**
- Henry the Lion lost most of his territory but kept the Brunswick area, so even a strongly enforced forfeiture was not total.
- Charles V's 1378 move on Brittany was an attempted annexation, not clearly a formal judicial forfeiture. John IV's restoration shows political resistance could undo it, but it should not be used as a straightforward reversal of a judgment without further evidence.
- Norgate argues that the 1202 condemnation of John by the court of France is fictitious, so the case should be described as a summons, refusal and declaration of breach.
- The three factors usually acted together.

**Open questions:** English examples before 1337 (Robert of Bellême, 1102, unverified); whether the accused's absence from court affected recognition; Holy Roman Empire cases beyond Henry the Lion.

### Research findings (14 December 2026): what made forfeiture stick

*Provisional, encyclopaedia-level (Wikipedia, Britannica and similar), not checked against scholarship. Confidence is noted per case. Nothing here is an agreed principle or a mechanic.*

**Cases added (France, England and Flanders, 1202–1340)**

1. **Gascony, 1294–1303 (high confidence on the outline).** Philip IV summoned Edward I as duke of Aquitaine to the Parlement of Paris in January 1294. Edward did not appear and Gascony was declared forfeit. Philip's forces occupied it, but Edward never accepted the judgment. The pope's envoys mediated in 1299, and the Treaty of Paris (20 May 1303) restored Gascony. Edward was to swear fealty again at Amiens, and Aquitaine returned to being a French fief. This is the nearest precedent to 1337, and it ended in a reversal by negotiation, not by a court.
2. **Flanders, 1297–1305 (medium).** Philip IV conquered Flanders in 1300 after Count Guy of Dampierre's conduct. The guild militias destroyed the French army at Courtrai (1302). The 1305 treaty of Athis-sur-Orge restored Flanders as a French fief, with heavy fines and the loss of Lille, Douai and Orchies to the French crown. The conquest held where the patrician towns accepted it and failed when the guilds rose.
3. **Toulouse, 1215–29 (medium).** The Fourth Lateran Council gave Raymond VI's conquered lands to Simon de Montfort. Raymond and his son returned in 1216 and raised troops from disaffected towns. Raymond VII had recovered everything by 1222. The 1229 Treaty of Paris (Meaux) recognised him as count, on conditions. A grant recognised by the highest authority in Christendom did not stick, because the beneficiary could not hold the country against its own people.
4. **Flemish towns and Edward III, 1339–40 (medium, mechanism not verified).** Ghent and other towns recognised Edward as king of France, and he was proclaimed at Ghent in January 1340. The usual explanation is that the towns were bound by earlier penalties for rebelling against the French king, and that recognising a different king let them act without breaching them. A third party's recognition can therefore depend on whether it can itself be accused.
5. **Robert of Artois, 1331–37 (from memory, unverified).** Robert was condemned and his lands confiscated, and he took refuge in England. The usual account is that Philip VI cited Edward's sheltering of him as the breach in the 1337 declaration over Gascony. This fits the principle that the act that counts as breach must be one the fief's duties cover.

**What seems to make a forfeiture stick**

- **Jurisdiction.** A default judgment after a refused summons (Gascony 1294) gave the claimant a legal case but not the accused's acceptance. Where the accused kept refusing, the judgment never became settled.
- **Force and local support.** Occupation alone was not enough. Each case where the occupation held (Normandy 1204, Henry the Lion) had local lords or towns that accepted the change. Each case where it failed (Flanders 1302, Toulouse 1216) had a population willing to rise. This confirms H1 and H3 and suggests H3 is usually the deciding one.
- **A beneficiary who can hold it.** Naming a recipient only helped where the recipient had local capacity (H2). Montfort at Toulouse is the counter-example.
- **Recognition by outside authority** (pope, emperor, towns) set the terms of the end, as at Montreuil in 1299, more than it decided who held the land. It rarely made a forfeiture stick on its own.
- **Settlement by treaty.** In the three treaty cases (Gascony, Flanders, Toulouse), where force did not settle it, the end was a negotiated treaty, usually near the previous position, with homage renewed, indemnities and sometimes a partial cession. A forfeiture that is "reversed" was a normal ending, not a failure of the mechanic.

**Implications for the three outcomes (candidates for discussion, not decisions)**

- *Enforced* would need the claimant to have force on the ground plus local acceptance (or a beneficiary who can hold the land).
- *Contested* is the normal state for an unaccepted judgment, and for Gascony in 1337 it lasted years.
- *Reversed* could be the usual peace result: the fief goes back with renewed homage and a cost to the accused, as in 1303 and 1305. A partial cession (some towns) fits the Flemish case.

**Still open:** whether the Gascony case needs checking against scholarship (Prestwich on Edward I; Sumption on the 1337 forfeiture) before event text uses it; whether the Flemish penalty mechanism in case 4 holds up; whether the Artois sheltering was the stated breach in 1337.


### Research findings (14 December 2026): how a liege tried to prevent defection

*Provisional and encyclopaedia-level, like the section above. This asks what tools an overlord had to keep a vassal from leaving, not how to punish one afterwards. Items marked "from memory" were not checked in this session.*

**Tools the liege had**

1. **Renewed homage and oaths.** Homage was renewed at each succession, and a peace could require it in person: the 1303 treaty had Edward I come to Amiens to swear fealty again. The oath mattered because breaking it made the act a felony, the basis for forfeiture.
2. **Control of heirs and marriages (wardship and marriage).** A lord could take a minor heir's fief and have a say in the marriage of a vassal's daughter or widow, which stopped hostile marriage alliances and kept a fief out of rival hands. Britannica says it took hold above all in Normandy and England, so it was weaker in France's great fiefs.
3. **Pulling the vassal's dependants into the liege's court.** After 1303 the French crown kept chipping away at English fiefs in Gascony by hearing appeals in the Parlement of Paris. This was prevention by legal pressure, and it weakened the vassal's rule without war.
4. **Treaty guarantees.** Athis-sur-Orge (1305) imposed a yearly penalty of 20,000 pounds, an indemnity of 400,000, 600 knights for the king, demolition of the fortresses around the large cities, and pilgrimages by Bruges. In 1310 Pope Clement V, under pressure from Philip, threatened excommunication for failing the terms. Hostages were a standard tool: the 1303 treaty freed all hostages and Edward III left hostages for his debts in Brussels in 1340.
5. **Rendability of castles** (from memory). A vassal could be bound to hand over his castles to the lord on demand. This was a common feudal guarantee but was not checked here.

**What the cases suggest**

- **Heavy guarantees did not stop defection and could provoke it.** Athis-sur-Orge was widely disliked in Flanders, riots followed in 1311, and the long peasant revolt of 1323–28 followed it. The French crown had to win at Cassel in 1328 to restore the count.
- **A competing patron weakened every tool.** Edward III paid fiefs-rentes, pensions and subsidies to many Low Countries princes and lords in 1338–40 (Lyon's study). The grants started in liege homage but later came in simple homage, so one vassal could owe several lords. The overlord's claim was weakest where a rival could pay.
- **Prevention was mostly about the incentive to stay.** The tools above either bound the vassal (oaths, hostages, marriages, guarantees) or made leaving expensive (penalties, excommunication). Outside the royal demesne their strength depended on how much power the liege actually had.

**Implications for the mod (candidates for discussion, not decisions)**

- A liege could have a small set of actions: *bind* (renew the oath, take hostages, arrange a marriage), *pay* (grant money or revenue), *pressure* (summon, hear appeals), and *guarantee* (add penalties to a treaty). Each costs something.
- Heavy guarantees should raise the risk of revolt as well as lower the risk of defection. That keeps the choice interesting, and it is something the AI can weigh.
- A rival patron paying the vassal should weaken the liege's tools, which fits the existing idea of "pull".

**Still open:** the rendability of castles; whether liege homage actually took precedence in 1337 (the 1331 clarification at Edward III's homage is from memory); how much the prevention tools worked inside France's greater fiefs outside the royal demesne.


### Research findings (14 December 2026): what happened after a defection

*Provisional and encyclopaedia-level (Wikipedia pages, with a gasconrolls.org note on Brétigny), not checked against scholarship. Items marked "from memory" were not checked in this session. This asks what became of the defector, the liege and the patron once a vassal had changed sides, not how it was prevented or punished in law.*

**Cases (France, England and Flanders, 1340–1435)**

1. **Geoffroy d'Harcourt, 1344–56 (medium).** Exiled in 1344, he paid homage to Edward III, was promised English lands and his Norman strongholds, and co-led a Crécy-campaign army in 1346. After his brother died fighting for France he negotiated his way back. Edward confiscated his English property. Philip VI pardoned him, probably because the crown was weakened by defeat, and from 1347 he held Rouen and Caen as captain with powers to tax and levy. He broke with the crown again in 1355 after John II had his nephew executed, re-allied with Edward in 1356 and died fighting in November 1356. Defection was reversible in both directions, and the price of pardon was set by the crown's weakness.
2. **Brittany, 1341–65 (medium).** On John III's death in 1341 most of the nobility backed Charles of Blois, and France made him its candidate when Montfort received English agents. Edward III backed Montfort. The Truce of Malestroit (1343) bound the kings but Charles of Blois claimed it did not bind him, so the fighting went on in Brittany. The Montfortist party collapsed in 1344 when its allies judged the fight futile, and many captains went over to Charles. The war ended at Guérande (12 April 1365) with Montfort recognised as duke. In December 1366 he swore an oath to Charles V as sovereign. The patron's candidate won, but the settlement returned the duchy to French sovereignty. Clisson's execution (1343) is from memory (executed by Philip VI on suspicion of treason) and is not confirmed here.
3. **Gascon lords and Charles V, 1368–69 (medium).** Albret, Armagnac, Comminges and Périgord appealed against the Black Prince's hearth tax. On 30 June 1368 Albret signed a secret treaty with Charles V, who promised aid and affirmed his sovereignty over Gascony, and the lords agreed to serve him for pay and swear him an oath. Albret stayed with the French crown until his death in 1401. The defection was a way for a lord to leave a lord he disliked without leaving the system. The summons of the Black Prince to Paris in 1369 is from memory. See also the treaty section below.
4. **Philip the Good, 1435 (medium).** Burgundy recognised Charles VII at Arras and was excused homage, fealty and service while either lived, with the homage to resume after a death. Charles apologised for the 1419 murder and Burgundy gained Auxerre, Boulogne, the Somme towns, Ponthieu and Vermandois. A defector switching back received lands and a personal release, and the patron England lost its ally.
5. **Flemish towns, 1339–40 (medium, repeated from above).** Ghent recognised Edward as king of France, which left the towns' obligations to the French crown legally intact until they changed the person they owed them to.

**What seems to follow a defection**

- **Reversal was normal, and it was priced.** Harcourt returned for pardon and office, and Burgundy for lands and a release from homage. The crown paid more when it was weak and demanded more when strong (compare the penalties on Flanders in 1305 above).
- **The patron's gain depended on whether the defector could hold his own lands.** The Montfortists lost allies and captains once the war looked unwinnable. Harcourt's English promises (lands, and support for his Norman strongholds) came with an invasion in 1346, so his patron's reward and his own restoration depended on the same campaign.
- **The liege's response was usually diplomatic or legal first.** Philip VI named a candidate, Charles V accepted appeals and made a secret treaty, and the Black Prince was summoned. Force came after the legal position was built (compare Gascony 1294 above).
- **Defectors who failed were punished harshly, and those who succeeded were rewarded.** Captured Breton and Norman prisoners were executed in Paris for treason after the Quimper massacre (per the Wikipedia page, not checked), while Albret became count of Dreux in the French service.
- **Defection was often followed by a second move.** Harcourt (1344, 1347, 1355) and Burgundy (1419–35) both changed sides more than once, so a defector's ruler should not be treated as permanently French or English.

**Implications for the mod (candidates for discussion, not decisions)**

- A defection could end in the same three outcomes as a forfeiture: the defector is **confirmed** with his new lord, **restored** by pardon with a price, or **lost** through defeat. These are not new states, just the same shape as Enforced, Contested and Reversed seen from the vassal's side.
- The liege's first moves were legal or diplomatic (name a rival, accept appeals, summon the defector). Force came later. This fits the existing "contest diplomatically before enforcing" order in section 6.
- A defector should be able to change sides again, with the cost of pardon rising with the liege's strength. This is something the AI could weigh.
- The patron receives a defector's loyalty but not necessarily his land, so the patron's reward should depend on the defector's local support (compare H3).

**Still open:** Clisson 1343 (what he was accused of, and what became of his son's loyalties); the Harcourt pardon date and terms; whether the Quimper execution account holds; what happened to the lands and heirs of defectors who lost, which this session did not check.


### Research findings (14 December 2026): how treaties affected defection

*Provisional and encyclopaedia-level, like the sections above. This asks how a peace treaty or truce changed whether and how a vassal could change sides. Items marked "from memory" were not checked.*

**Cases**

1. **Paris, 1259 (medium).** Henry III kept Aquitaine as duke and owed Louis IX **liege** homage, receiving Limoges, Cahors, Périgueux, Agenais, Saintonge and Quercy, and giving up Normandy, Maine, Anjou, Touraine and Poitou. Homage meant he could not aid the French king's enemies, and the French king gained full jurisdiction, with appeals going to the Parlement of Paris. Doubts arose almost at once, and Perroy is cited as calling it "at the very root of the Hundred Years' War". One treaty bound the duke and gave the liege a legal route into the duchy.
2. **Paris, 1303 (high on outline, from above).** Gascony restored with fealty renewed, so the treaty put the vassal's status back to the previous position.
3. **Athis-sur-Orge, 1305 (medium, from above).** Heavy guarantees did not stop later revolt in Flanders.
4. **Brétigny and Calais, 1360 (medium).** Edward held Aquitaine and more **without homage**, as "lord of Aquitaine" and not duke, and renounced the French crown, while John II renounced sovereignty. A separate clause at Calais (24 October 1360) tied each renunciation to the handover of territories and the removal of routier garrisons, and mutual distrust held it up. The renunciations were never exchanged. Charles V later used that gap to reclaim the ceded lands after Gascon lords complained of the Black Prince's taxes, and the war resumed in 1369. A treaty that left sovereignty unsettled gave the liege a ready-made case, and it let the lords appeal over their lord's head.
5. **Guérande, 1365 (medium).** Fixed the Breton succession, and the new duke swore to Charles V as sovereign in December 1366. The treaty ended a contested succession by naming the heir and restoring the allegiance.
6. **Arras, 1435 (medium, above).** Terms for the defector included a release from homage for life, which was a clause tied to persons, not to the office.

**What seems to follow**

- **Treaties that left the status of homage unclear created the occasions for defection.** 1259 and 1360 both left a loophole: appeals in 1259, unexchanged renunciations in 1360.
- **A treaty could fix allegiance for a time.** 1303, 1365 and 1435 restored or reset an allegiance. They held while the settlement's balance of power held.
- **Homage clauses could be personal and temporary.** Arras excused Philip while either man lived, so a new succession reopened the question.
- **A truce bound the kings, not necessarily their vassals.** Charles of Blois claimed Malestroit (1343) did not bind him, so the Breton war went on. A truce stops war between the parties and not what a vassal does (this supports the existing section 7 note that a truce does not stop realignment).
- **Treaties paired territory with obligations, and failure on one let the other side walk away.** Calais made the renunciations depend on territory and garrisons. This is a condition the AI could track: a clause is "in force" until its conditions fail.

**Implications for the mod (candidates for discussion, not decisions)**

- Section 7's clause table fits the cases. Two additions are worth discussing: a clause **tied to a person** (expires on a death, as at Arras), and a **conditional clause** that falls if its counterpart condition fails (as at Calais).
- A treaty that **leaves sovereignty unsettled** (like Brétigny) could set a flag giving the liege a case to re-open later, rather than a clean restoration.
- A truce should keep the existing rule: it stops the war between the crowns and not the realignment of a vassal.

**Still open:** the date and place of the intended renunciation exchange after Calais (the gasconrolls page does not give one, and a Bruges meeting in November 1361 is from memory); whether the 1369 summons of the Black Prince is accurate; whether Paris 1259 liege homage actually gave the Parlement the appellate role it later claimed or whether this was an 1290s development; whether personal release at Arras is typical or unique.

---

## 1. Design principle

A vassal's allegiance was a political relationship. It could be renegotiated, but changing it was a serious legal, dynastic and military act. The mod should therefore never treat defection as a button that either works or is disabled. Each change of allegiance should come from a cause, go through a negotiation that the liege might discover, and have consequences the liege chooses. The Hundred Years' War is the first test case, but the rules must also hold for the Empire, Scotland, Iberia, Italy and the rest of Europe. Historical accuracy here means the right causes and the right kinds of outcome. It does not mean the historical result is inevitable.

---

## 2. Historical rules by type of allegiance

### 2.1 Feudal vassal
**Rule.** Homage created reciprocal obligations: counsel and military service from the vassal, protection and justice from the lord. A vassal could lawfully leave only by formally renouncing homage (*diffidatio*), and only when he had a grievance: a denial of justice, a broken obligation, or a rival claim to the overlordship itself. The lord's remedy was a court judgment of forfeiture (*commise*), enforced by force. A forfeiture was only worth as much as the lord's power to carry it out.
- **Liege versus simple homage.** Edward III did simple homage at Amiens in 1329, then admitted it was liege homage by letters in 1331. Philip VI confiscated Guyenne on 24 May 1337, giving as grounds that Edward was sheltering Robert of Artois, a banished enemy of the crown.
- **Disputed succession and competing overlords.** In 1341 the court of peers at Conflans gave Brittany to Charles of Blois. John of Montfort turned to Edward III and did homage to him as king of France (1345; an earlier agreement in 1341 is *uncertain*). The Treaty of Guérande (1365) recognised John IV, who then did homage to Charles V; the form of that homage was disputed *(uncertain detail)*. In 1378 Charles V tried to confiscate Brittany outright. The Breton nobility then rallied to the exiled duke, who returned in 1379. Enforcement can backfire.
- **Individual defection and reconciliation.** Godfrey of Harcourt was banished in 1343, did homage to Edward III, guided the 1346 landing in Normandy and was reconciled with Philip VI that December. Charles of Navarre, count of Évreux, had the Constable murdered (1354), bargained with England, received concessions in the Treaty of Mantes (1354) and was arrested at Rouen (1356). He reconciled and broke again several times.
- **Discovery during a truce.** During the Truce of Malestroit (1343), Philip VI executed Olivier de Clisson for dealing with the English. Edward III used this as grounds to denounce the truce.
- **Confiscation for broken obligations (Iberia).** In 1343–44 Peter IV of Aragon used a feudal process against his vassal James III of Majorca and then conquered Majorca and Roussillon.
- **Defection of a whole house (15th century, roadmap 0.7).** After the murder at Montereau (1419), Burgundy joined England in the Treaty of Troyes (1420). It came back at Arras (1435), where Philip the Good was released from homage for Charles VII's lifetime.

### 2.2 Tributary
**Rule.** A tributary was internally independent. It paid tribute for peace or protection and could stop paying or change patrons when the balance of power shifted. This counted as a breach of agreement, not treason.
- Granada paid *parias* to Castile, but fought beside the Marinids against Castile at Río Salado (1340).
- Russian princes competed for the Golden Horde's patent (*yarlyk*). After the Tver rising of 1327, Moscow was rewarded.

### 2.3 Personal union (dynastic)
**Rule.** Two realms sharing one ruler kept separate laws and estates. A union lasted as long as the dynasty and the succession laws agreed. Estates could end it at a succession without any war.
- Navarre left France in 1328 because Navarre's succession law differed.
- The Hungary–Poland union (1370) ended in 1382 when the Polish nobility chose Jadwiga.
- England and Aquitaine is the hard case: a union in which one crown is also a vassal of the other crown's enemy.

### 2.4 Occupied territory
**Rule.** Conquered land changed allegiance by conquest, by treaty transfer, by oaths taken from local lords and towns, and sometimes by settlement. It did not change by a lord's free choice. Local consent was often grudging, and it was revoked when the occupier weakened.
- The burghers of Calais were expelled and English settlers brought in (1347).
- The lands ceded at Brétigny (1360–62) were transferred by taking local oaths. La Rochelle submitted very reluctantly.
- The Gascon lords' appeals to Charles V in 1368–69 (Armagnac, then Albret) against the Black Prince's hearth tax reopened the war on legal grounds.

### 2.5 March or frontier lord
**Rule.** Lords on a frontier had military autonomy and room to negotiate with both sides. Their loyalty was bought with autonomy and protection. Neutrality was a real option for them.
- Gaston Fébus of Foix refused homage for Béarn in 1347, claiming to hold it from God alone *(uncertain wording)*.
- The Percys, wardens of the English marches, rebelled in 1403.
- Humbert II sold the imperial Dauphiné to the French crown in 1349: a negotiated, paid realignment.

### 2.6 Confederated or elective realm
**Rule.** Allegiance depended on continued internal support, such as elections, leagues and factions. Members could join rival leagues or foreign patrons. Law tried to limit this: the Golden Bull of 1356 forbade conspiracies and leagues among cities.
- **Empire.** Edward III bought Low Countries princes with subsidies and in 1338 was made Imperial Vicar by Louis IV. The vicariate was revoked in 1341 when Louis was reconciled with France. Lucerne, under Habsburg lordship, joined the Swiss Confederation in 1332.
- **Scotland.** Nobles changed sides between the Bruce and Balliol parties from 1332 *(individual cases uncertain)*. Edward Balliol surrendered his claim to Edward III in 1356. England had recognised Scottish independence in the Treaty of Northampton (1328) and then repudiated it by backing Balliol.
- **Iberia.** In the Castilian civil war (1366–69) nobles and towns followed whichever claimant was winning: the Black Prince won at Nájera (1367), and the French-backed Henry won at Montiel (1369). In the Portuguese crisis of 1383–85 the nobility split. The Aragonese Union was defeated at Épila (1348).
- **Italy.** Communes gave lordship to foreign princes (Genoa to France in 1396), lords bought imperial titles (Gian Galeazzo Visconti became duke in 1395), and towns moved between Guelph and Ghibelline alignments.

### 2.7 Common rules
1. Legitimate grounds: disputed succession, competing claims, broken obligations, disputed overlordship, rival territorial claims.
2. Pressures: a weak lord, a succession crisis, foreign money, titles or protection, local autonomy, and religious or cultural difference (which only ever contributes). Each pressure raises the likelihood. None guarantees defection.
3. Defection is a process, not a moment: opportunity, secret talks, decision, then a response.
4. The liege's response depends on circumstances: accept, contest by law and diplomacy, or enforce by force.
5. **Treaties.** A peace treaty may name a lord's allegiance or forbid receiving the other side's vassals (Brétigny released the vassals in ceded lands). A truce stops hostilities only between its parties, and truces regularly extended to allies (Malestroit). Homage can be contested or repudiated. Guarantees create competing obligations.
6. Losing allegiance is not the end. Pardon, restoration and reconciliation were normal.

---

## 3. What EU5 1.4.9 already provides

| Need | Existing mechanic | Source |
|---|---|---|
| Feudal vassal | `vassal` (level 2, limited diplomacy, `will_join_independence_wars = yes`); `appanage` and `fiefdom` (level 3); `fiefdom`/`dominion` use the overlord's ruler | [V]`in_game/common/subject_types/vassal.txt`, `appanage.txt`, `fiefdom.txt`, `dominion.txt` |
| Tributary | `tributary`: level 0, `subject_can_cancel = yes`, `has_limited_diplomacy = no`, may declare war. Only visible for hordes, tribes, `allow_tributary_subject`, or Castile/Morocco over Granada (lines 19–31) | [V]`.../subject_types/tributary.txt`; Castile–Granada set up at [V]`main_menu/setup/1337/12_diplomacy.txt:244` |
| March | `march`: level 1, cannot be annexed, joins offensive wars, fort and defence bonuses, **limited diplomacy** | [V]`.../subject_types/march.txt`. No marches exist in the 1337 setup (no match in `12_diplomacy.txt`) |
| Personal union | union international organisation; `break_subject_union` (overlord can break a subject's foreign union); `cb_union_independence`; `on_union_split` | [V]`common/international_organizations/union.txt`, `common/country_interactions/break_union.txt`, `common/casus_belli/union_cbs.txt`, `common/on_action/_hardcoded.txt:4851` |
| Elective or confederated realm | Empire as an organisation (elector statuses, `hre_election`, join and leave triggers); Swiss confederation; Guelph and Ghibelline factions with join/leave actions and 5- and 2-year lockouts | [V]`common/international_organizations/hre.txt:50,355,381`, `swiss_confederation.txt`, `common/generic_actions/guelphs_and_ghibellines.txt:3,176–241` |
| Loyalty | `subject_loyalty`, `liberty_desire`, `is_disloyal_subject` triggers; `loyalty_to_overlord` modifier; liberty desire decays −0.5 per month; `TOO_DISLOYAL_THRESHOLD = 50`; loyalty 50 needed for subject actions | [V]`common/trigger_localization/country_triggers.txt`; [V]`loading_screen/common/defines/00_defines.txt:2297,2324,2568`. That `is_disloyal_subject` means loyalty below 50 is *unverified* |
| Foreign influence | `agitate_for_liberty`, `guarantee_vassal_independence`, `sow_discontent`, `support_loyalists`, `influence_nation` | [V]`common/scripted_relations/*.txt`, `common/country_interactions/influence_nation.txt` |
| Moving or ending a subject | `make_subject_of`, `transfer_subject`, `cancel_subject`, `change_subject_type`; `transfer_subject` interaction (sale; appanages excluded) | [V]`common/effect_localization/country_effects.txt`; [V]`common/country_interactions/transfer_subject.txt:81` |
| Enforcement | `cb_disloyal_subject` (overlord against a subject with loyalty below 50, war goal: take capital); `cb_subjugation` (granted by event, 15 years); `cb_border_war`; `cb_claim_throne` (hardcoded); `add_casus_belli` (can target a province) | [V]`common/casus_belli/disloyal_subject.txt`, `01_event_triggered.txt`, `claim_throne.txt`; [V]`in_game/events/earthquake_events.txt:5585` |
| Confiscation | `seize_location_from_subject` (needs subject loyalty of at least 50, so it cannot be used on a disloyal vassal); `change_location_owner`; `remove_core` / `add_location_as_core` | [V]`common/country_interactions/seize_location_from_subject.txt:33` |
| Truces | `add_truce_with` (`months`/`years`, `mutual`), `remove_truce_with`, `has_truce_with`; breaking an alliance creates a truce; the `on_truce_broken` reaction | [V]`common/scripted_relations/alliance.txt:132`; [V]`common/on_action/diplomatic_reactions.txt:120` |
| Penalties and rewards | `add_opinion` (e.g. `opinion_swapped_allegiances_to_france`, −100, decays 3 per year), `add_trust_equilibrium`, `add_antagonism`, `add_prestige`, `add_legitimacy`, `add_favors`, `transfer_yearly_gold`, `add_cooldown` | [V]`common/biases/03_opinion_from_events.txt:954`; [V]`in_game/events/situations/hundred_years_war.txt:1464` |
| Neutrality | `diplomatic_betrayal_modifier` sets `french_subject_prevented_from_call_to_war`, which the vassal and appanage war-joining rules check | [V]`main_menu/common/static_modifiers/country.txt:10725`; [V]`.../subject_types/vassal.txt:44–46` |
| Opportunity hooks | `on_new_ruler`, `on_ruler_death`, `on_regency_start`, `on_civil_war_start`, `on_pre_war_declared`, `on_ending_war`, `on_bankruptcy`, `on_becoming_free`, `on_dependency_gained`, `on_subject_created`, `on_subject_type_changed`, `on_location_changed_owner`, `on_truce_broken`, yearly/monthly/biyearly pulses | [V]`common/on_action/_hardcoded.txt` (3448, 3538, 3603, 3762, 6426, 6548); whether `on_dependency_gained` fires on `make_subject_of` is *unverified* |
| Storing scopes | `set_variable = { name = x value = scope:y }`, and variables that expire (`days` / `years`) | [V]`in_game/events/DHE/flavor_FRA.txt:4064`; [V]`.../generic_actions/hundred_years_war.txt:71` |

### 3.1 Existing Hundred Years' War allegiance mechanics
The mod carries a full copy of this file at [M]`in_game/common/generic_actions/hundred_years_war.txt`.

- **`hyw_defect_action` ("Betray our Allegiance", line 1479).**
  - Who can use it: subjects of France or England with their capital in the France region or the Brabant, Flanders or Holland areas.
  - Conditions: the subject is disloyal, and neither its ruler nor its heir shares the overlord's dynasty. It is allowed while the two crowns are at war, and **also whenever the subject itself is not at war**, which includes during a truce (lines 1505–1520).
  - What happens: the other crown gets `hundred_years_war.230`.
  - AI behaviour: checked monthly, every 5th tick; it weighs missing loyalty, liberty desire, the overlord's prestige and distance to England.
- **`hundred_years_war.230`** ([V]`in_game/events/situations/hundred_years_war.txt:2732`).
  - The receiving crown's AI accepts with weight 150 against 10.
  - On acceptance it applies `make_subject_of` (type `vassal`), severe liberty desire, a truce between the defector and its new overlord, and a 10-year cooldown.
  - **The old liege gets no event, no casus belli and no choice.** This is the truce-defection bug in STATUS.md, and probably why Flanders turned English.
- **`influence_french_subject` and `hundred_years_war.209`.** England pays a French vassal to stay neutral: yearly gold plus `diplomatic_betrayal_modifier`. Unlike defection, this is **blocked during a truce** (`NOT has_truce_with c:FRA`, line 221).
- **`fra_diplomacy_with_subjects`.** France's counter-move: +15 loyalty through `strong_diplomacy_modifier`.
- **`betray_our_allegiance` (line 731).** A separate action: a side switch or separate peace in wartime (`hundred_years_war.215`).
- **`hundred_years_war.220`** (the Brewer of Ghent): Flanders's alignment as a single historical choice.
- **Regional analogues.**
  - Scotland: `flavor_fra_sco.103/104` let Balliol swap to French backing, with an opinion penalty from England ([V]`in_game/events/DHE/flavor_FRA_SCO.txt:390–531`). The Bruce–Balliol civil war is running at the start ([V]`main_menu/setup/1337/16_wars.txt`).
  - Iberia: a Castilian civil war disaster, a War of the Aragonese Union disaster, and the Battle for the Strait patron rule for Granada.
  - Italy: Guelph and Ghibelline factions.

**Conclusion.** The game already has nearly every building block: subject types, loyalty, foreign influence relations, neutrality, enforcement casus belli, truce effects, opinion penalties and opportunity hooks. What it lacks is a *process* that connects them and a *liege response*.

---

## 4. How each allegiance type maps onto the game

| Type | What represents it | What a defection is | Liege remedy |
|---|---|---|---|
| Feudal vassal | `vassal` / `appanage` / `fiefdom`, plus the mod's location variable `fao_relationship` ([M]`common/scripted_effects/fao_effects.txt:2`) | `cancel_subject` + `make_subject_of` (or `transfer_subject`) through the process in section 6 | `cb_subjugation` against the defector; forfeiture of the defector's locations inside the realm (a province casus belli); opinion and trust penalties for the receiving crown |
| Tributary | `tributary` | Stop paying or change patron. Vanilla already allows cancelling. The mod adds only a patron-switch event (Granada between Castile and Morocco) | Vanilla casus belli; no forfeiture |
| Personal union | union organisation; the mod's `fao_french_fief_union` ([M]`common/subject_types/fao_subject_types.txt`) | Union split at succession (`on_union_split`, `on_new_ruler`). The dynasty matters, not a choice | `break_subject_union`; the mod's existing confiscation of Aquitaine |
| Occupied territory | `integration_level = conquered` (already the mod's layer 5), `controller`, `on_location_changed_owner` | **Not a defection.** It changes by war or treaty. A later option is local submission events for occupied towns | Peace treaty; reconquest |
| March or frontier lord | **Not the vanilla `march` type**, which has limited diplomacy and does not exist in 1337. Instead, an autonomy input set by geography (subject borders a rival of its overlord) and by named lords (Foix, Albret, Armagnac) | Same as a feudal vassal, but easier, plus a "neutrality" outcome (`diplomatic_betrayal_modifier`) | Mostly diplomatic; enforcement is costly |
| Elective or confederated | Empire, Swiss and Guelph/Ghibelline organisations; election resolutions | Joining a foreign patron (alliance plus subsidy) or a rival faction. Use the organisation actions; do not create subjects | Left to vanilla organisation rules at first. Later: Golden Bull "unlawful league" events |

---

## 5. The allegiance score

A hidden value, **Pull(subject → patron)**, from −100 to +100, worked out for at most three candidate patrons for each subject. A positive value means the subject leans towards the patron. Inputs are capped so that no single factor decides the outcome.

| Input | Range | Game data | Notes |
|---|---|---|---|
| Liege weakness | ±20 | `relative_strength`, `country_strength`, `is_in_losing_war`, `in_civil_war`, `is_during_bankruptcy`, `war_exhaustion`, `stability`, `legitimacy`, regency (`regency_type_equal` / `is_regent`) | All verified triggers. Regency details are *unverified* |
| Vassal autonomy | 0 to +20 | `is_subject_type` / level; the capital's `fao_tier` and `fao_relationship`; `fao_near_capital` ([M]`common/scripted_triggers/fao_triggers.txt:101`); `liberty_desire` | Frontier status adds to this |
| Competing claim | 0 to +20 | Hundred Years' War situation active plus the patron holding `cb_hundred_years_war` (`has_casus_belli_on`); `has_claim_on_province`; `has_core`; ruler or heir dynasty (the vanilla rule at line 1521); mod treaty variables (`fao_settled_fief`) | Sharing the liege's dynasty counts −15 instead of blocking outright |
| Diplomatic relations | ±20 | `opinion(patron) − opinion(liege)`, `trust`, `is_rival_of`, alliance or guarantee relations | |
| Military protection | 0 to +20 | `border_distance_to(patron)`, the patron's `defensive_alliance_strength`, patron-controlled locations next to the subject (`controller`) | Occupation counts as coercion here |
| Recent treatment | ±15 | Opinion modifiers; `strong_diplomacy_modifier`, `diplomatic_betrayal_modifier`; mod variables (`fao_recent_confiscation`, `fao_forced_levy`) with expiry | |
| Treaties and obligations | −30 to +5 | Mod treaty variables with expiry (section 7); `has_truce_with(liege, patron)` counts −5, not a block | |
| Religion and culture | ±5 only | Religion and culture comparison (as in `transfer_subject` acceptance) | Contributes only |

**Bands.**
- **Below 20: loyal.**
- **20–40: restless.** Flavour events, and the patron may make overtures.
- **40–60: wavering.** Secret talks become possible.
- **60 and above: ready.** The subject may decide.

The vanilla `subject_loyalty` stays as it is, and the score reads it. The score does not replace loyalty; it adds the patron as a second party.

**Two players in a pair.** The patron's willingness to receive the subject is a separate check: does the patron want the subject, can it protect it, and is it bound by a treaty?

---

## 6. The defection process

1. **Opportunity (yearly, plus events).**
   - Recompute Pull only for subjects that pass a cheap prefilter: loyalty below 60, liberty desire above 20, or the overlord at war, in civil war or in regency.
   - Hooks that re-evaluate at once: `on_new_ruler`, `on_regency_start`, `on_civil_war_start`, `on_ending_war`, `on_bankruptcy`.
   - Store `fao_allegiance_pull` and the scope variable `fao_allegiance_patron` on the subject.
2. **Negotiation or conspiracy (12–24 months).**
   - The subject opens secret talks, or the patron makes an overture. This reuses the logic of `influence_french_subject`, with money through `transfer_yearly_gold`.
   - The patron offers protection, money, a better relationship tier (march-like autonomy, or tributary-like status for great fiefs), or restoration of lands.
   - Each month the liege may discover the talks. The chance rises with `spy_network` in the subject or patron and with how close the subject is to the liege's capital.
   - **On discovery the liege chooses:**
     - summon the vassal to renew homage (Pull −20; refusal adds a grievance);
     - buy loyalty back (gold or privileges; `strong_diplomacy_modifier`);
     - try the vassal for felony (forfeiture, plus a `cb_disloyal_subject` or `cb_subjugation` casus belli);
     - ignore it.
   - Example: Clisson in 1343.
3. **Decision.**
   - Accept: transfer the subject.
   - Refuse: liege prestige +, Pull −, the patron's cooldown starts.
   - Delay: neutrality through `diplomatic_betrayal_modifier`, with the talks continuing and the risk of discovery growing.
   - Players always get the full choice. The AI uses Pull and its relative strength.
4. **Consequences: the liege's response event.** This is what is missing today.
   - **Accept.** Truce with the defector; prestige loss; the liege may write the lands off by treaty later.
   - **Contest diplomatically.** Opinion and trust penalties against the patron (an `opinion_swapped_allegiances_to_*` style modifier); the right to declare forfeiture of the defector's enclaves (province casus belli); the defector's ruler loses court favour.
   - **Enforce militarily.** `cb_subjugation` against the defector, valid 15 years ([V]`common/casus_belli/01_event_triggered.txt`). If the patron received the vassal during a truce, see section 7.
   - Which options are offered depends on circumstances, such as the liege's strength relative to defector plus patron, and whether the liege is at war elsewhere.

**Scale.**
- **Minor changes** (a county shifting, neutrality, a refused levy) happen through single events.
- **Major territorial defections** (Brittany, Flanders, Burgundy) use the full chain and may start a war.
- **Restoration is always possible:** a later "return to allegiance" or pardon event (Harcourt 1346, Arras 1435). Losing does not end a small country's game.

---

## 7. Treaty constraints

Represent clauses as mod variables with an expiry, set by the mod's scripted peace effects. The war results are already applied in [M]`common/scripted_effects/fao_hyw_effects.txt`, and the truce is set at line 163.

| Clause | Representation | Effect |
|---|---|---|
| Named allegiance (e.g. "Brittany holds of France") | `fao_treaty_allegiance` on the subject, lasting as long as the truce | Pull −30. A patron that receives the subject is **in breach** |
| No receiving each other's vassals | `fao_treaty_no_receive` on both crowns | The patron's acceptance needs a breach option. On breach, the liege may `remove_truce_with` the patron and declare without the truce-break penalty (`on_truce_broken`) |
| Truce | Vanilla truce | Stops war between the parties only. **It does not stop realignment.** Receiving a vassal during a truce gives the liege a grievance (opinion, trust, a casus belli once the truce ends, or the immediate option above if a no-receive clause exists) |
| Homage | `fao_french_fief_union` / the Aquitaine homage modifier | Can be repudiated: a grievance or claim counts toward Pull, and repudiation is itself an event |
| Guarantee or protection | `guarantee`, `guarantee_vassal_independence` | Adds to the military-protection input and creates competing obligations. Vanilla `guarantee` already breaks when the guaranteed country becomes a subject ([V]`common/scripted_relations/guarantee.txt`, `break_on_becoming_subject`) |

*(Unverified: whether declaring war on a country that has become the subject of a truce partner is blocked by the engine or only penalised. Test this before relying on `cb_subjugation` during a truce.)*

---

## 8. AI behaviour and performance across Europe

- **Subjects.**
  - Open talks if Pull ≥ 40 and the patron is willing.
  - Accept if Pull ≥ 60, otherwise delay. Delay is the default when the liege is close and strong.
  - After any switch, a cooldown of 10 years (vanilla `add_cooldown`) plus a 5-year "recently switched" Pull penalty, copying the Guelph/Ghibelline lockouts.
- **Patrons.**
  - Receive a subject if they are a rival of or at war with the liege, can defend the subject (relative strength and distance), and are not in a no-receive clause.
  - Prefer neutrality payments to outright transfer during a truce.
- **Lieges.**
  - Enforce if their strength is at least that of the defector plus the patron's likely help, and they are not at war elsewhere.
  - Otherwise contest diplomatically. Accept only when much weaker.
  - Counter-play: `fra_diplomacy_with_subjects`, generalised to any liege.
- **Performance.**
  - Compute on `yearly_country_pulse` with a trigger that checks `is_subject = yes` first.
  - At most three candidate patrons, chosen from: the overlord's rivals bordering the subject, countries already running `agitate_for_liberty` or `guarantee_vassal_independence` on it, and the fixed England/France pair.
  - No every-country-times-every-country loops.
  - Events fire only when a band is crossed. Monthly work is limited to the discovery roll for subjects with active talks. *(Iterators over rivals or relation givers are unverified; `is_rival_of` and `giving_scripted_relation` are verified as triggers.)*

---

## 9. Review of the mod's existing restrictions

| Restriction | Source | Assessment | Recommendation |
|---|---|---|---|
| No independence war or movement for "involved" subjects while the war situation is active | [M]`common/scripted_triggers/fao_triggers.txt:2–34`; [M]`common/casus_belli/independence.txt:16`, `resist_annexation.txt:8`, `international_organizations/independence_movement.txt:64,94,144` | Too broad: "involved" includes every ally of England or France and all their subjects anywhere. Too long: there is no `at_war` check, so the block lasts **through every truce** as long as the situation is active. docs/BEHAVIOUR.md notes that this includes truces. Historically, outright sovereignty was rare but realignment was common, so blocking independence while leaving defection open is the reverse of history | Keep a narrower block: direct subjects of England or France, while the crowns are actually at war. Offer the defection path as the outlet |
| 160% strength rule for participants, before and after the war | [M]`common/script_values/fao_values.txt`; veteran flag [M]`common/on_action/fao_on_actions.txt:81–88` | Counts only the rebel and its independence movement and **ignores the foreign patron** (Montfort only stood with English backing). The veteran flag is never removed, so it is permanent. The comment in on_actions says "60% rule" | Replace with Pull plus the strength of a committed patron. Expire the veteran flag about 20 years after that country's last war in the conflict |
| −50 loyalty for a French subject in a union with England or an outsider | [M]`fao_triggers.txt:65–79`, `fao_update_union_loyalty` | Historically right as pressure (Aquitaine; Navarre and Évreux), but it feeds straight into `is_disloyal_subject` and so unlocks the current instant defection | Keep, but read it through the treaty and claim inputs once Pull exists |
| Vanilla `hyw_defect_action` / `hundred_years_war.230` left unchanged | [M]`common/generic_actions/hundred_years_war.txt:1479–1645` | No negotiation, no liege response, allowed in a truce, accepted almost automatically | Do not disable it. **Point its effect at the new mod chain.** This avoids copying the vanilla events file |
| Fixed 65%/35% partner roll in the revenge chain | docs/BEHAVIOUR.md | A scripted defection | Replace the roll with Pull for Brittany or Flanders |
| Aquitaine homage ends at war | [M]`fao_effects.txt:421` | Matches the 1337 confiscation | Keep |

---

## 10. Smallest first slice and phasing

**Slice 1: "The liege answers"** (fixes the truce-defection bug; England and France only, but built to be generic).
1. Add the script value `fao_allegiance_pull`, with `$liege$` and `$patron$` parameters. Use only the inputs that are certain: liege weakness, opinion difference, distance, claim (situation active plus casus belli), dynasty, and treaty variables.
2. Change the effect of `hyw_defect_action` in the existing copy: fire a mod event to the patron. The AI decides using Pull and its own protection capacity. Change its AI weight to use Pull.
3. Add a new liege event with three options: accept, contest (opinion and trust penalties for the patron, plus a forfeiture casus belli), or enforce (`cb_subjugation` against the defector). If the patron received the vassal during a truce, the liege may end the truce with the patron without penalty.
4. The war 1 and war 2 treaty effects set `fao_treaty_allegiance` on named fiefs for the length of the truce.

Slice 1 adds no new subject type, no Europe-wide yearly pulse and no conspiracy stage.

**Phasing against the roadmap.**
- **0.1 (relationship tiers):** Pull becomes an attribute of each tier; add a frontier input.
- **0.2 (revenue):** grievances from taxation, such as the Gascon appeal model.
- **0.3 (appanages and fiefs):** forfeiture and restoration of fiefs (`change_location_owner`), and homage-renewal events.
- **0.4 (centralization and resistance):** the yearly Europe-wide evaluation, the secret-talks and discovery stage, and a generic "Seek a new lord" action for any subject. Scotland (SCO/SBL claimants), Granada (Castile/Morocco), Majorca, Silesia and Bohemia.
- **0.5 (English claims and Aquitaine):** union and homage repudiation events, and the Brittany succession of 1341.
- **0.6 (Hundred Years' War events and treaties):** the full treaty clauses (including a Brétigny-style vassal release) and Malestroit-style truces that extend to allies.
- **0.7 (Burgundy, Armagnacs and civil war):** factions inside France modelled on the Guelph/Ghibelline organisation pattern.
- **1.0:** Empire and Italy patronage (subsidies, vicariates, leagues).

---

## 11. Five-question test for Slice 1

1. **Did something like this happen?** Yes. Montfort, Harcourt and the Gascon lords defected, and the liege answered with forfeiture judgments and war.
2. **Does the mechanic represent the historical reason?** Mostly. Pull carries the claim, weakness and protection. Secret talks, the main missing piece, arrive in 0.4.
3. **Are there interesting player decisions?** Yes. The patron can accept, refuse or breach a treaty. The liege can let go, contest or enforce. The defector risks a forfeiture war.
4. **Can the AI use it intelligently?** Yes, with simple thresholds on Pull and relative strength. No heavy loops: it only runs when the action is used.
5. **Are alternative outcomes plausible?** Yes. Brittany may stay French, the patron may refuse, the liege may recover the fief, or the defector may be pardoned later.

---

## 12. Decisions for you

1. **Independence block.** Narrow it to direct subjects of England and France, and only while the crowns are at war. *Recommended: yes.*
2. **160% rule.** Replace it with Pull plus committed patron strength, and let the veteran flag expire. *Recommended: yes, in Slice 1 or straight after it.*
3. **Receiving a vassal during a truce.** Let the wronged liege end the truce with the receiving crown without penalty. *Recommended: yes, but only within 24 months of the defection and only against that crown.*
4. **Visibility.** Keep the number hidden, but show a label ("loyal", "wavering", "in talks") to the liege once its spy network is high enough, and always to the subject. *Recommended: yes.*
5. **Editing the vanilla copy.** Slice 1 edits the `hyw_defect_action` block in the already-copied `generic_actions/hundred_years_war.txt`. Under CLAUDE.md this is high-risk and needs your approval. *Recommended: approve, limited to that block's `effect` and `ai_will_do`.*

Also note: NOTES.md describes the mod as v0.5.0, while the roadmap starts at 0.1. Please confirm whether Slice 1 should be counted under roadmap 0.1 or 0.6.
