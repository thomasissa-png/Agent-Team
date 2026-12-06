# Revue croisée : CCS par phase, revue hebdo Claude × Grok, relais de session (2026-12-06)

## Résumé exécutif
Les trois chantiers suivent fidèlement les décisions de Thomas et sont bien écrits. Deux sont quasi prêts : les CCS par phase (une contradiction à lever en une ligne) et le relais de session (à préciser : réservé à la session principale, aucun secret dans le relais). La revue hebdo n'est pas exécutable en l'état. Trois trous de logique : (1) les sous-agents n'ont ni Drive ni Bash, donc ne lisent pas les données ; (2) les posts des deux premiers jours restent bloqués jusqu'à la passe J+2 ; (3) le diagnostic de Grok est lu avant celui de Claude, ce qui casse l'indépendance. Tout se corrige rapidement, rien n'est à repenser.

## Résumé technique
Fidélité aux décisions : OK, avec 3 écarts (fin de boucle CCS, « ou arbitrés », offset +30 min et autorisations par défaut à faire confirmer). Contradictions avec le reste du framework : @elon proactif, procédure GEO manuelle, scheduler social. Zéro tiret cadratin dans `.claude/workflows/`. Verdict : C1 NO-GO levable en 1 édition, C2 NO-GO, C3 GO avec P1.

## Notes par fichier
| Fichier | Note | Motif principal |
|---|---|---|
| `_orchestration-protocol.md` § CCS + Juridique minimal | 7/10 | @elon évaluateur alors que l.51 l'interdit ; timing des CCS de la Phase 0 ; infra à la fois producteur et évaluateur |
| `legal.md` | 8.5/10 | Deux modes clairs ; la calibration (l.23) reste exhaustive même en mode minimal |
| `revue-hebdo-organique.md` | 6.5/10 | Pas de pont Drive vers les agents, posts J+1/J+2 bloqués, diagnostic contaminé, semaine ISO ambiguë |
| `brief-grok.md` | 7.5/10 | Autonome et net ; heure de revue figée, nom de semaine ambigu, statut « validé » non localisé |
| `relais-session.md` | 8/10 | Solide ; ni portée sous-agent ni interdiction des secrets |
| `CLAUDE.md` (l.26, l.99) | 8/10 | 114 lignes (cap 125 respecté) ; l.26 est lue par les sous-agents, aucun périmètre n'y est précisé |
| `templates/project-context.md` § Post-lancement | 9/10 | Juste ; ajouter « prochaine revue » si la dérive est gérée |
| `geo.md` (l.46) | 6/10 | Contredit l.23 du même fichier (l'utilisateur exécute les tests ; 10-20 contre 20-30 requêtes) |
| `social.md` (l.39) | 7/10 | l.48 (scheduling Buffer/API) entre en conflit avec la publication par Grok : risque de double publication |

## Top 3 corrections prioritaires
1. **Pont Drive ↔ agents (C2, P0).** Les fichiers `data-analyst.md`, `social.md`, `design.md` et `geo.md` (frontmatter `tools`) n'ont ni Bash ni accès Drive. Pourtant `revue-hebdo-organique.md:73` (« @data-analyst + @seo : GSC, Bing, Umami ») et `:80` supposent qu'ils lisent les API et le Drive.
2. **Posts J+1/J+2 bloqués (C2, P0).** Après la revue, les posts passent « à valider Grok » (`:84`). Grok ne publie que du « validé » (`brief-grok.md:46`) et ne peut pas écrire dans `03-Production` (`:16`). La revalidation n'a lieu qu'à J+2 (`:64`). Les deux premiers jours des « 7 prochains jours produits » ne sont donc jamais publiés.
3. **@elon évaluateur de la Phase 0 (C1, P0).** `_orchestration-protocol.md:150` le désigne comme évaluateur. Or `:51` dit « @elon (invoqué par l'utilisateur uniquement — jamais proactivement) ».

## Contradictions
| A | B | Contradiction | Crit. | Résolution (responsable : session principale) |
|---|---|---|---|---|
| orch:150 | orch:51 | @elon noté d'office contre @elon jamais proactif | P0 | Remplacer par « reviewer (first principles) » en Phase 0 |
| geo.md:46 | geo.md:23, index.html:2111 | « plus de procédure manuelle » face à « l'utilisateur exécute les tests » ; 20-30 contre 10-20 requêtes | P1 | Voir P1-4, harmoniser à un seul volume |
| social.md:48 | brief-grok.md:22, social.md:39 | Pipeline de scheduling API contre publication par Grok | P1 | l.48 : « si Grok opère (post-lancement), aucun scheduler parallèle » |
| revue:71 | revue:75 | L'étape 1 lit tout le relais Grok, l'étape 3 exige un diagnostic écrit avant de lire celui de Grok | P1 | Voir P1-1 |
| brief:24 | revue:128 | Heure de revue figée dans les instructions Grok, alors que `update_trigger` peut la décaler | P1 | Voir P1-3 |
| index.html:402 | orch:162 | « en parallèle de toutes les phases » contre « minimal en fin de phase » | P2 | Mettre à jour la carte @legal |

## Corrections
**P0**
- P0-1 orch:150 : remplacer « elon (first principles) » par « reviewer (first principles) ». Autre option : autoriser explicitement @elon à la l.51 s'il figure dans la liste CCS validée par Thomas, mais la Phase 0 est notée avant le checkpoint.
- P0-2 revue § 2 : ajouter « Flux de données ». La session principale fait seule les appels API (Bash) et les lectures/écritures Drive. Elle dépose les extraits dans un dossier de travail local hors repo, jamais commité. Les agents reçoivent des chemins locaux. La session reverse ensuite les livrables dans le Drive. Pour les visuels : @design produit du SVG/HTML, la session principale le rend en PNG (Playwright) puis l'envoie. Préciser aussi que le connecteur Drive ne modifie que les fichiers qu'il a créés : Claude crée lui-même tous les fichiers de ses zones.
- P0-3 revue:64/84 et brief:23/46 : « Un accord de Grok écrit dans son relais vaut validation : Grok publie. Un refus motivé est corrigé à J+2 et le post repasse à valider. » À défaut, faire commencer les 7 jours à J+3.

**P1**
- P1-1 revue:71/75 et brief:36 : Grok dépose son diagnostic dans un fichier séparé, `grok-vers-claude/AAAA-Wss-diagnostic.md`. Claude ne l'ouvre qu'après avoir écrit son propre diagnostic dans le Drive.
- P1-2 revue:44 et brief:16 : « AAAA-Wss = semaine ISO de la revue Claude ». Sinon un dépôt à J-1 un dimanche tombe dans la semaine ISO précédente et le fichier n'est pas trouvé.
- P1-3 brief:24 : remplacer l'heure figée par « heure de revue en vigueur : champ "Prochaine revue" de `00-LISEZMOI.md`, mis à jour par Claude ».
- P1-4 revue:54 et geo.md:46 : tests IA. Moteur par moteur, utiliser l'API si une clé existe dans `_Cles-API.md` (noter « API, sans navigation »). Grok exécute le jeu de requêtes sur Grok et le rapporte dans § Données (à ajouter au brief). Le reste est marqué « indisponible ». Ne pas annoncer « plus de procédure manuelle » sans ces accès.
- P1-5 orch:158 (fidélité) : « 3 itérations sous 9 → remontée à Thomas, avec une recommandation (revoir le concept, remplacer) ». Et « ou arbitrés » devient « ou arbitrés par Thomas » : @reviewer arbitre les écarts de notes, pas le seuil.
- P1-6 orch:144 : les CCS de la Phase 0 sont proposés à l'ouverture (depuis project-context) et notés avant le checkpoint. Thomas y valide les notes de la Phase 0 et la liste des CCS des Phases 1 à 4.
- P1-7 orch:152 : « infrastructure note fullstack/ia (perf, sécu) ; qa note infrastructure » (sinon infra se note elle-même).
- P1-8 CLAUDE.md:26 : ajouter « (session principale uniquement ; un sous-agent n'appelle jamais `create_session`) ». `get_session` mesure le contexte de la session principale, pas celui d'un sous-agent.
- P1-9 relais:17 et revue:56 : « Aucune valeur de secret dans le relais (repo public possible). Le `.json` GSC est lu dans un fichier temporaire hors repo, supprimé en fin de session. »
- P1-10 revue:81 : préciser la branche cible des sessions planifiées (push direct sur la branche de déploiement selon l'autorisation, ou PR) et rappeler le build check (CLAUDE.md n°6).

**P2**
- orch:162 : les libellés « P0…P4 » de phase se confondent avec les sévérités P0-P2. Écrire « Ph0…Ph4 ».
- legal.md:23 : « En mode minimal, lire seulement les livrables de la phase écoulée ; WebSearch seulement pour un point (a) ». C'est le levier contre les « 50 sujets ».
- Statuts : revue:21 (actions) et revue:84/brief:46 (posts) emploient deux vocabulaires. Fixer pour les posts « brouillon / à valider Grok / validé / publié / refusé », dans un champ `Statut :` en tête de fichier.
- revue:33 : ajouter « méthode de commentaires (version active) » dans l'arborescence de `01-Referentiel`, déjà citée en brief:15 et :22.
- Bruit dans revue : réduire les « Questions clés » (`:75`) de 5 à 2 ; supprimer la règle d'or 6 (`:23`), redite du § 6 ; réduire « Tendance » (`:119`) à une ligne. Environ 12 lignes en moins, sans perte.
- brief:32 : définir « interactions significatives » (réponses, partages, enregistrements ; hors likes).
- relais § 3 : prévenir Thomas dès `depth = limit - 1`.
- À confirmer par Thomas : offset « resetsAt + 30 min » (`revue:63`) et autorisations par défaut (`revue:132`). Ce sont des choix de la session, pas des décisions de Thomas.
- CHANGELOG : aucune entrée pour ces 3 chantiers. Versions legal/geo/social : 5.2, alignées avec index.html. Si le fichier a été modifié, bumper l'agent et sa carte.

## Points demandés
(a) Fidélité : conforme, hors P1-5 et les deux choix à confirmer. (b) Contradictions : voir le tableau. Aucune autre mention de @legal en parallèle dans les agents ; seule index.html:402 reste à corriger. (c) Faisabilité : P0-2, P0-3, P1-1, P1-2, P1-9. Plafond de lineage : bien géré (relais:36). (d) Bruit : voir P2. (e) Brief Grok : autonome et compréhensible sans connaître le framework, à 3 ambiguïtés près (semaine, heure, emplacement du statut). (f) Tirets cadratins : 0.

## Recommandation
- **Chantier 1 (CCS + juridique minimal) : NO-GO** jusqu'à P0-1 (1 ligne), puis GO après P1-5 à P1-7.
- **Chantier 2 (revue hebdo + brief Grok) : NO-GO.** Corriger P0-2, P0-3, P1-1 à P1-4, P1-10, puis contre-revue des seules zones modifiées.
- **Chantier 3 (relais de session) : GO**, à condition d'appliquer P1-8 et P1-9 avant commit.

Vérifié :
`Grep "—" .claude/workflows/ (count)` → `Found 0 total occurrences across 0 files.`
`Grep "invoqué par" .claude/agents/` → `_orchestration-protocol.md:51: ... @elon (invoqué par l'utilisateur uniquement — jamais proactivement ...`
`Grep "^  - " data-analyst.md social.md design.md geo.md` → `Read, Write, Edit, Glob, Grep, WebSearch` (aucun Bash, aucun outil Drive)

## Contre-revue (2026-12-06)
| Défaut | Levé | Preuve |
|---|---|---|
| P0-1 @elon évaluateur | oui | orch:150 « reviewer (first principles, cohérence) » ; orch:51 inchangée |
| P0-2 Pont Drive ↔ agents | oui | revue:59 (scratchpad hors repo, chemins locaux, rendu PNG par la session). Reste : la consigne « le connecteur ne modifie que ses propres fichiers » manque (N5) |
| P0-3 Posts J+1/J+2 bloqués | oui, mais incohérence en l.135 (N1) | revue:67, :68, :87 ; brief:22, :23, :47 |
| P1-1 Diagnostic indépendant | oui | revue:41, :65, :74, :78 ; brief:16, :39 |
| P1-2 Semaine ISO | oui | revue:45 ; brief:16 |
| P1-3 Heure figée | oui, mais dépend de N2 | brief:24 |
| P1-4 Tests IA | oui | revue:55 ; geo.md:23 et :46 (20-30 partout, plus de « procédure manuelle ») ; brief:37 |
| P1-5 Fin de boucle CCS | oui | orch:158 (remontée à Thomas ; écart « accepté par Thomas ») |
| P1-6 Timing des CCS de la Phase 0 | oui | orch:144 |
| P1-7 Infra s'évalue elle-même | oui (variante) | orch:152 : infra n'évalue plus, reviewer note le code infra |
| P1-8 Portée du relais | oui | CLAUDE.md:26 ; relais:3 |
| P1-9 Secrets | oui | relais:32 ; revue:57 |
| P1-10 Branche cible | oui | revue:131 (build check : déjà couvert par CLAUDE.md n°6) |
| P2 carte @legal | oui | index.html:402 |

**Nouveaux défauts**
- N1 (P1) : revue:135 dit « Grok publie uniquement les posts au statut validé », ce qui contredit revue:68/87 et brief:47 (l'accord écrit de Grok vaut validation). Corriger en : « validés, ou acceptés par écrit dans son relais ».
- N2 (P1) : aucune étape ne fait avancer « Prochaine revue » chaque semaine (revue:131 ne la met à jour qu'en cas de dérive de plus d'1 h ; l'étape 7 en revue:89 n'en parle pas). Or brief:16 et :24 en dépendent : dès la 2e semaine, Grok nomme ses fichiers avec une semaine passée et vise une échéance passée. Ajouter à l'étape 7 : « mettre à jour Prochaine revue (date, heure UTC, semaine) ». La passe J+2 (revue:67) doit aussi lire le § Critiques du fichier `-donnees.md` de la semaine suivante.
- N3 (P2) : orch:120 (checkpoint) ne mentionne pas les « CCS de la Phase 0 notés » cités en orch:144.
- N4 (P2) : index.html:2111 ne prévoit encore que l'exécution par l'utilisateur, alors que geo.md:23 passe d'abord par API puis par Grok. brief:37 range les tests IA de Grok dans « Demandes et blocages » plutôt que dans « Données ».
- N5 (P2) : revue:59 ne dit pas que le connecteur Drive ne peut modifier que les fichiers qu'il a créés. Un fichier « exigences » créé par Thomas dans 01 ne serait donc pas consolidable.

**Notes révisées** : orch § CCS 9/10, revue 8.5/10, brief 8.5/10, relais 9/10, geo 8.5/10, social 9/10. Aucun tiret cadratin dans les workflows. CLAUDE.md : 114 lignes.

**Verdict** : C1 **GO**. C2 **GO à condition de corriger N1 et N2 avant le commit** (2 éditions, sans nouvelle revue). C3 **GO**.

Vérifié :
`Grep "—" .claude/workflows/ (count)` → `Found 0 total occurrences across 0 files.`
`Grep "Prochaine revue"` → brief:16, brief:24, revue:31, revue:45, revue:131 (aucune avance hebdomadaire)
`Grep "procédure manuelle|10-20 (prompts|requêtes)"` → `No matches found`
