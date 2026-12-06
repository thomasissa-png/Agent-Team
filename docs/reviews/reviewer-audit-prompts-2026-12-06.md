# Audit @reviewer | Bibliothèque de prompts (index.html, 95 prompts) | 2026-12-06

Périmètre : `const PROMPTS` de `index.html` (l.526-3770, 11 catégories, 95 prompts lus en entier). index.html n'est PAS modifié : corrections EXACTES à appliquer par un autre agent.
Sources de vérité : CLAUDE.md, `.claude/agents/_orchestration-protocol.md`, `_gates.md`, `docs/founder-preferences.md` (§ Test du lecteur l.123-132, anti-pattern n°10), `.claude/workflows/` (revue-hebdo-organique, brief-grok, relais-session), CHANGELOG 2026-12-06, § Livrables des 19 agents.

## Résumé exécutif

La bibliothèque est juste sur le fond technique (Phase 2, sécurité, QA) et les 4 nouveaux prompts sont fonctionnels. Trois défauts systémiques bloquent le contrat de Thomas : (1) le « Test du lecteur » n'apparaît dans AUCUN des 95 prompts (Grep `Test du lecteur` sur index.html = 0) ; (2) quatre consignes poussent activement à l'autopromotion (CTA dans les articles et les posts, hashtags, formules d'accroche virales) ; (3) huit prompts des Phases 0-4 font écrire @legal dans les livrables complets, ce qui contredit le juridique minimal. Une fois les corrections appliquées, la bibliothèque est cohérente avec le protocole.

## Synthèse

- **75 corrections** : **4 P0**, **45 P1**, **26 P2** (ordre de traitement, aucune n'est optionnelle).
- Par exigence : E1 cohérence avec le protocole = 24 | E2 bruit, doublons, contradictions = 5 | E3 autonomie = 8 | E4 ton du projet = 10 | E5 zéro autopromotion, Test du lecteur = 28. E6 (attention) : 5 corrections sur les 4 prompts nouveaux, 17 sur les prompts ajustés aujourd'hui.
- **44 prompts corrigés, 51 sains** (liste des sains dans § Verdict).
- Top 3 : C29 + C55 (CTA imposés dans les articles et les posts), C38 (formules d'accroche virales), C13-C20 (@legal hors mode minimal dans 8 prompts).

## Conventions d'application

- `old` = sous-chaîne exacte et unique dans index.html (numéros de ligne actuels) ; `new` = texte de remplacement. `↵` dans un `new` = saut de ligne. Aucun backtick ni tiret cadratin dans les `new`.
- **[TDL]** = ligne standard, à insérer telle quelle partout où elle est citée :
  `Test du lecteur (founder-preferences.md § Test du lecteur) sur chaque contenu avant livraison : intéressant ? pas lourd ? zéro auto-promotion ? ton de docs/copy/brand-voice.md (exemples à imiter et à éviter) ? naturel ? Une seule réponse non = réécrire.`
- **[JUR]** = `Mode minimal tant que le produit n'est pas en production (3 points max dans le handoff, le reste dans docs/legal/backlog-validation-finale.md) ; en production :`

## Corrections (old / new)

### Démarrage
- **C01** P2 E3 | Définir mon projet (l.549) | old: `Ton de marque : [Ex : expert et bienveillant / décalé et direct / premium et sobre]` | new: old + `↵Mode du site : [Vitrine (identité, crédibilité, CTAs discrets) / Funnel (conversion) / à trancher en Phase 0]` (les prompts Landing, Parcours, Audit UX lisent ce mode « tranché en Phase 0 » sans source s'ils sont lancés seuls)

### Tout-en-un
- **C02** P1 E5 | Lancer de A à Z (l.683) | old: `- Écriture client-facing : accents, zéro tiret cadratin, zéro tic d'écriture IA (_base-agent-protocol.md).` | new: old + ` Contenu éditorial (articles, posts, emails, newsletters) : ton de docs/copy/brand-voice.md, zéro auto-promotion, Test du lecteur (founder-preferences.md) sur chaque contenu.`
- **C03** P2 E1 | Lancer de A à Z (l.656) | old: `puis checklist jour de lancement (GO/NO-GO) + monitoring post-launch.` | new: `puis checklist jour de lancement (GO/NO-GO) + monitoring post-launch ; site en ligne : prompt « Mettre en place la revue hebdo organique (Claude × Grok) ».`
- **C04** P1 E5 | Check-up complet (l.731) | old: `(section « Écriture client-facing » de _base-agent-protocol.md).` | new: `(section « Écriture client-facing » de _base-agent-protocol.md). Contenus éditoriaux publiés (blog, posts, emails, newsletters) : Test du lecteur (founder-preferences.md), zéro auto-promotion, ton de docs/copy/brand-voice.md.`
- **C05** P2 E1 | Check-up complet (l.722) | old: `+ @data-analyst "Monitoring UX"` | new: `+ @data-analyst "Monitoring UX" ; project-context.md § Post-lancement vide : recommander « Mettre en place la revue hebdo organique (Claude × Grok) »`
- **C06** P2 E3 | Pivoter (l.849) | old: `utilise ton protocole "Gestion du changement de périmètre" au lieu du mode pivot complet.` | new: `applique la section « Changement de périmètre en cours de route » de ton protocole au lieu du mode pivot complet.` (la section citée n'existe pas sous ce nom)
- **C07** P1 E1 | Pivoter (l.873) | old: `bugs corrigés immédiatement, agents testeurs calibrés VALEUR.` | new: `bugs corrigés immédiatement, agents testeurs calibrés VALEUR.↵11. CCS et juridique minimal comme « Lancer de A à Z » (points 10b et 10c) : CCS des phases relancées revus et validés par moi, @legal en mode minimal à chaque fin de phase.↵12. Revue hebdo organique en place (project-context.md § Post-lancement) : mettre à jour la fiche de ton et la stratégie du dossier Drive ORGA, puis régénérer le brief Grok (prompt « Générer ou mettre à jour le brief Grok »).` (le prompt se dit « identique à Lancer de A à Z » mais omet CCS et juridique minimal ; un pivot laisse Grok publier avec l'ancien positionnement)

### Phase 0
- **C08** P1 E2 | Specs fonctionnelles (l.1085) | old: `AVANT de rédiger les specs, produire le Discovery Protocol : docs/product/discovery-map.md` | new: `AVANT de rédiger les specs, relire docs/product/discovery-map.md et docs/product/assumption-map.md (produits par « Vision produit & roadmap ») et les compléter ; s'ils sont absents, produire le Discovery Protocol : docs/product/discovery-map.md` (doublon : les deux prompts produisent les mêmes fichiers)
- **C09** P2 E3 | Specs fonctionnelles (l.1106) | old: `Puis @qa : lis docs/product/functional-specs.md et docs/ux/user-flows.md.` | new: `Puis @qa : lis docs/product/functional-specs.md et docs/ux/user-flows.md s'il existe.` (user-flows.md est produit en Phase 1)
- **C10** P1 E5 | Messaging matrix (l.1143) | old: `- CTA recommandé (verbe d'action spécifique, pas "En savoir plus")` | new: `- CTA recommandé (verbe d'action spécifique, pas "En savoir plus") sur les pages de conversion, emails transactionnels, in-app et paid ; réseaux sociaux et contenus de découverte : aucun appel commercial, au plus un lien discret vers une ressource utile`
- **C11** P1 E4 | Messaging matrix (l.1152) | old: `Assure-toi que chaque variante respecte le ton de docs/copy/brand-voice.md.` | new: `Chaque variante part de docs/copy/brand-voice.md (exemples à imiter et à éviter) ; accroches social : Test du lecteur (founder-preferences.md).`
- **C12** P2 E3 | Audit juridique & conformité (l.1075) | old: `Puis @infrastructure : lis docs/legal/legal-audit.md` | new: `Puis @infrastructure (validation finale uniquement) : lis docs/legal/legal-audit.md` (en mode minimal, legal-audit.md n'existe pas)

### @legal hors mode minimal (protocole : « aucun livrable complet avant la Phase 5 »)
- **C13** P1 E1 | Stratégie de pricing (l.1182) | old: `affichage TVA). Note dans docs/legal/legal-audit.md.` | new: `affichage TVA). [JUR] note dans docs/legal/legal-audit.md.`
- **C14** P1 E1 | Intégrer le paiement Stripe (l.1590) | old: `(TVA incluse/exclue). Mets à jour docs/legal/cgu-draft.md.` | new: `(TVA incluse/exclue). [JUR] mets à jour docs/legal/cgu-draft.md.`
- **C15** P1 E1 | Ajouter une feature IA (l.1620) | old: `EU AI Act si applicable. Note dans docs/legal/legal-audit.md.` | new: `EU AI Act si applicable. [JUR] note dans docs/legal/legal-audit.md.`
- **C16** P1 E1 | Choisir & optimiser les modèles IA (l.1683) | old: `opt-out training). Note dans docs/legal/legal-audit.md.` | new: `opt-out training). [JUR] note dans docs/legal/legal-audit.md.`
- **C17** P1 E1 | Setup initial (l.1724) | old: `durées de conservation). Mets à jour docs/legal/rgpd-checklist.md.` | new: `durées de conservation). [JUR] mets à jour docs/legal/rgpd-checklist.md.`
- **C18** P1 E1 | Authentification & autorisation (l.2014) | old: `politique de mots de passe. Mets à jour docs/legal/rgpd-checklist.md.` | new: `politique de mots de passe. [JUR] mets à jour docs/legal/rgpd-checklist.md.`
- **C19** P1 E1 | Stratégie social media (l.2257) | old: `consentement pour le retargeting. Note dans docs/legal/legal-audit.md.` | new: `consentement pour le retargeting. [JUR] note dans docs/legal/legal-audit.md.`
- **C20** P1 E1 | Emailing (l.2420) | old: `gestion des préférences). Note dans docs/legal/legal-audit.md.` | new: `gestion des préférences). [JUR] note dans docs/legal/legal-audit.md.`
- Non modifiés à dessein : Gestion cookies (bloque le lancement, critère (a)), prompts Phase 5 et prompts « produit en production » (Refonte, v2, A/B, i18n, cohérence visuelle).

### Phase 1
- **C21** P1 E3 | Design system complet (l.1302) | old: `Livrable (un fichier à la fois) : docs/design/design-system.md + docs/design/design-tokens.json.` | new: `10. Compositions de page : docs/design/page-compositions.md (chaque page client-facing, par section : layout, comportement par breakpoint, image spécifiée, animation ; 2 à 3 variantes pour hero et pricing). C'est la référence de la boucle visuelle de @fullstack.↵↵Livrable (un fichier à la fois) : docs/design/design-system.md + docs/design/design-tokens.json + docs/design/page-compositions.md.` (4 prompts comparent à page-compositions.md, aucun ne le produit ; livrable réel de design.md l.52)
- **C22** P1 E4 | Brand voice & identité verbale (l.1320) | old: `in-app (messages de succès, erreurs, empty states), social media (LinkedIn, X).` | new: `in-app (messages de succès, erreurs, empty states). Fiche de ton éditoriale par plateforme du projet (posts, commentaires, articles, newsletter, email de partenariat) : 2 exemples réels à imiter et 2 à éviter par format ; c'est la source de la fiche de ton de la revue hebdo organique.`
- **C23** P1 E5 | Brand voice & identité verbale (l.1326) | old: `figure dans le guide avec des exemples avant/après propres à la marque.` | new: `figure dans le guide avec des exemples avant/après propres à la marque.↵   - Test du lecteur (founder-preferences.md) recopié dans le guide : tout contenu éditorial le passe avant publication (intéressant, pas lourd, zéro auto-promotion, ton du projet, naturel).`
- **C24** P2 E5 | Landing page complète (l.1376) | old: `Critères de validation : le hero est compréhensible en < 5 secondes` | new: `Avant livraison, questions 2 à 5 du Test du lecteur (founder-preferences.md) : rien de lourd, chaque affirmation sert le visiteur, ton de docs/copy/brand-voice.md, naturel.↵↵Critères de validation : le hero est compréhensible en < 5 secondes`
- **C25** P2 E5 | Concevoir ou optimiser l'onboarding (l.1494) | old: `Chaque texte réduit la friction, pas l'augmente.` | new: `Chaque texte réduit la friction au lieu de l'augmenter ; emails : Test du lecteur (founder-preferences.md), un seul appel à l'action.`

### Phase 3
- **C26** P2 E2 | Stratégie SEO (l.2100) | old: `Plan de contenu avec calendrier de publication aligné sur les clusters de mots-clés.` | new: `Priorités de contenu par cluster (le calendrier éditorial relève du prompt « Stratégie de contenu & calendrier éditorial » : pas de second calendrier ici).`
- **C27** P2 E1 | Stratégie SEO (l.2109) | old: `Les deux sont complémentaires et doivent être lancés ensemble en Phase 3.` | new: old + ` Après le lancement, le suivi SEO (Search Console, Bing, Umami, indexation) passe par la revue hebdo organique (catégorie Post-lancement).`
- **C28** P2 E5 | Visibilité IA (GEO) (l.2130) | old: `Intègre dans docs/copy/landing-page-copy.md et docs/copy/content-strategy.md si existants.` | new: old + ` Ton de docs/copy/brand-voice.md ; chaque claim reste utile au lecteur sans la marque (Test du lecteur, founder-preferences.md).`
- **C29** P0 E5 | Stratégie de contenu & calendrier (l.2150) | old: `points clés par section, CTA, meta description` | new: `points clés par section, au plus un lien discret vers une ressource utile (aucun appel commercial), meta description` (CTA imposé dans chaque article pilier = contraire à founder-preferences l.125)
- **C30** P1 E5 | Stratégie de contenu & calendrier (l.2148) | old: `6. Distribution : où et comment promouvoir chaque contenu (newsletter, social, communities, syndication, Product Hunt Blog si pertinent).` | new: `6. Distribution : où chaque contenu est utile au lecteur (newsletter, réseaux, communautés, syndication), au format natif du lieu ; en communauté, partager seulement en réponse à une question réelle et selon ses règles, jamais de dépôt de lien promotionnel.`
- **C31** P1 E5 | Stratégie de contenu & calendrier (l.2150) | old: `Écriture sans signature IA (« Écriture client-facing », _base-agent-protocol.md).` | new: old + ` [TDL]`

### Phase 4
- **C32** P0 E5 | Stratégie d'acquisition (l.2185) | old: `heures de publication optimales, hashtags.` | new: `heures de publication optimales, hashtags seulement s'ils apportent une vraie découvrabilité sur la plateforme (2 maximum, jamais en rafale), cadence alignée sur docs/social/social-strategy.md si elle existe.`
- **C33** P1 E4 | Stratégie d'acquisition (l.2187) | old: `Adapte le ton au canal (LinkedIn ≠ X ≠ Reddit).` | new: `Ton de docs/copy/brand-voice.md (exemples à imiter et à éviter), décliné au format natif de chaque canal. [TDL]`
- **C34** P1 E4 | Outils de vente (l.2195) | old: `docs/product/pricing-strategy.md (prix) et docs/growth/growth-strategy.md (funnel).` | new: old + ` Lis docs/copy/brand-voice.md (ton, exemples à imiter et à éviter) : propositions, deck, réponses aux objections et scripts partent de ce ton, sans superlatif ni promesse non livrée.`
- **C35** P2 E1 | Earned media, champ quand (l.2213) | old: `Budget : 100-300€/mois pour les communiqués.` | new: `Budget des communiqués vérifié par WebSearch à la date du jour.` (chiffre sans source, G13 ; le prompt exige lui-même la vérification)
- **C36** P1 E5 | Earned media (l.2226) | old: `faits marquants, liens).` | new: `faits marquants, liens).↵Ton de docs/copy/brand-voice.md ; communiqués, kit presse et emails de partenariat passent le Test du lecteur (founder-preferences.md) : l'information sert le journaliste ou le partenaire, pas la marque.`
- **C37** P1 E5 | Stratégie social media (l.2243) | old: `Répartition cible (ex: 40% éducation, 25% preuves sociales, 20% engagement, 15% produit).` | new: `Répartition propre au projet, très majoritairement utile au lecteur (savoir-faire, retours d'expérience, coulisses du métier) ; posts sur le produit rares, factuels et utiles en eux-mêmes.` (l'exemple actuel = 40 % de contenu centré sur la marque)
- **C38** P0 E5 | Stratégie social media (l.2245) | old: `4. Hooks & Copywriting : formules (pattern interrupt, question provocante, stat choc sourcée, storytelling open loop, how-to avec chiffre), sans tics d'écriture IA.` | new: `4. Accroches et écriture : partir d'une observation concrète ou du problème du lecteur, dans le ton de docs/copy/brand-voice.md (exemples à imiter et à éviter) ; pas de formules virales (pattern interrupt, question provocante, stat choc, open loop), pas de tics d'écriture IA.`
- **C39** P1 E5 | Stratégie social media (l.2246-2247) | old 1: `construction communauté (hashtag brandé)` | new 1: `construction communauté` ; old 2: `6. Stratégie UGC : hashtag brandé, protocole de re-share` | new 2: `6. Stratégie UGC (si le persona publie déjà sur le sujet) : protocole de re-share`
- **C40** P1 E2 | Stratégie social media (l.2251) | old: `Un fondateur solo ne crée pas 15 posts/semaine manuellement.` | new: `L'automatisation sert la régularité du rythme défini au point 8, jamais le volume.` (contredit le point 8 : « 3 posts/semaine > 7 bâclés »)
- **C41** P1 E5 | Stratégie social media (l.2255) | old: `rédige 3 templates de posts par plateforme + accroches type + 5 hooks d'accroche réutilisables.` | new: `rédige 3 posts exemples par plateforme depuis docs/copy/brand-voice.md (exemples à imiter et à éviter), sans formule d'accroche réutilisable. [TDL]`
- **C42** P1 E4 | Plan de lancement (l.2299) | old: `Ton : authentique, pas corporate.` | new: `Ton de docs/copy/brand-voice.md (exemples à imiter et à éviter). [TDL]`
- **C43** P1 E5 | Plan de lancement (l.2301) | old: `planifie les posts sociaux J-3 à J+7 pour amplifier le lancement.` | new: `planifie les posts sociaux J-3 à J+7 : une seule annonce factuelle par plateforme, les autres posts utiles au lecteur même sans le lancement (problème résolu, coulisses, retours réels des premiers utilisateurs), Test du lecteur sur chacun ; agents Grok en place : ils publient (un seul canal de publication par compte).`
- **C44** P2 E5 | Plan de lancement (l.2289) | old: `Reddit (subreddits cibles), IndieHackers` | new: `Reddit (subreddits cibles, règles d'autopromotion de chacun respectées), IndieHackers`
- **C45** P1 E4 | Réduire le churn (l.2349) | old 1: `Puis @copywriter : lis docs/growth/retention-playbook.md et rédige` | new 1: `Puis @copywriter : lis docs/growth/retention-playbook.md et docs/copy/brand-voice.md (exemples à imiter et à éviter), puis rédige` ; old 2: `+ CTA unique par email. Livrable : docs/copy/retention-emails.md.` | new 2: `+ CTA unique par email. [TDL] Livrable : docs/copy/retention-emails.md.`
- **C46** P1 E5 | Emailing (l.2416) | old: `Ton : humain, utile, pas vendeur, sans signature IA.` | new: old + ` [TDL] Newsletter : contenu éditorial, aucun appel commercial (au plus un lien discret vers une ressource utile).`
- **C47** P1 E5 | Automatisation marketing, champ quand (l.2427) | old: `Un fondateur solo ne peut pas produire 20 posts/semaine — l'IA si.` | new: `L'IA tient la régularité ; la cadence reste celle de la stratégie sociale, jamais le volume pour le volume.`
- **C48** P1 E5 | Automatisation marketing (l.2436) | old: `repurposing automatique d'un article en 3-5 posts (LinkedIn, X, thread).` | new: `déclinaison d'un article en posts natifs (LinkedIn, X, thread) seulement quand une idée tient seule, dans la cadence de docs/social/social-strategy.md.`
- **C49** P1 E5 | Automatisation marketing (l.2439) | old: `X articles/semaine, Y posts sociaux/jour, Z newsletters/mois.` | new: `X articles/semaine, Y posts sociaux/semaine, Z newsletters/mois (cadence de docs/social/social-strategy.md, qualité avant volume).`
- **C50** P1 E1 | Automatisation marketing (l.2439 et l.2454) | old 1: `choix de l'outil (Buffer, Typefully, Resend, ou API directe).` | new 1: `choix de l'outil (Buffer, Typefully, Resend, ou API directe) ; agents Grok en post-lancement (.claude/workflows/revue-hebdo-organique.md) : posts publiés par Grok, aucun scheduler social en parallèle (un seul canal de publication par compte).` ; old 2: `5. Intégration APIs de publication (Buffer, Resend, ou API social directe)` | new 2: `5. Intégration APIs de publication (Buffer, Resend, ou API social directe ; réseaux sociaux exclus si Grok publie)` (Contenu et Social portent déjà cette règle, pas ce prompt)
- **C51** P1 E1 | Automatisation marketing (l.2442) | old: `(objectif : ≥ 80% de la performance manuelle)` | new: `(objectif : au moins la performance du contenu manuel ; l'autopilot ne produit jamais moins bien, anti-pattern n°10 de founder-preferences.md)`
- **C52** P1 E5 | Automatisation marketing (l.2443 et l.2459) | old 1: `claims GEO présents — bloque si score < 7/10 ;` | new 1: `claims GEO présents, Test du lecteur (founder-preferences.md) ; bloque si un critère de la grille de .claude/workflows/revue-hebdo-organique.md § 5 est sous 9/10 ou si le Test du lecteur échoue ;` ; old 2: `(scorés ≥ 7/10 par LLM-as-judge)` | new 2: `(chaque critère ≥ 9/10 par LLM-as-judge, Test du lecteur passé)`
- **C53** P1 E3 | Automatisation marketing (l.2447) | old: `Few-shot examples tirés de docs/copy/content-templates.md.` | new: `Few-shot examples tirés de docs/copy/content-templates.md (produit par @copywriter : le lancer avant @ia si le fichier est absent).` (@ia lit un fichier que la chaîne produit après lui)
- **C54** P1 E4 | Automatisation marketing (l.2447) | old 1: `(b) les 3 mots-clés du ton de marque de brand-voice.md,` | new 1: `(b) le ton de brand-voice.md (traits, exemples à imiter et à éviter),` ; old 2: `(d) claims GEO et entités nommées à intégrer.` | new 2: `(d) claims GEO et entités nommées à intégrer, (e) les 5 questions du Test du lecteur (founder-preferences.md) en contrôle de fin de génération.`
- **C55** P0 E5 | Automatisation marketing (l.2457) | old 1: `structure d'article type (intro hook, sections, CTA), format de post LinkedIn (hook → insight → CTA)` | new 1: `structure d'article type (intro, sections, au plus un lien discret vers une ressource utile), format de post LinkedIn (observation concrète, idée utile, sans appel commercial)` ; old 2: `Ces templates servent de few-shot pour les prompts IA.` | new 2: `Ces templates servent de few-shot pour les prompts IA : chacun passe le Test du lecteur (founder-preferences.md).` (ces templates deviennent les few-shot de tout le contenu généré : un CTA ici se propage à chaque post)

### Phase 5
- **C56** P1 E5 | Revue croisée GO/NO-GO (l.2510) | old: `zéro témoignage inventé dans le client-facing ;` | new: `zéro témoignage inventé dans le client-facing, contenus éditoriaux (blog, posts, emails, newsletters) conformes au Test du lecteur (founder-preferences.md : zéro auto-promotion, ton de brand-voice.md) ;`
- **C57** P2 E1 | Revue croisée GO/NO-GO (l.2516) | old: `Ajoute les blockers légaux manquants si nécessaire. Mets à jour docs/legal/legal-audit.md.` | new: `Ajoute les blockers légaux manquants si nécessaire et vérifie que docs/legal/backlog-validation-finale.md est entièrement traité. Mets à jour docs/legal/legal-audit.md.`
- **C58** P2 E5 | Revue intermédiaire (l.2538) | old: `10. Écriture client-facing : accents, zéro tiret cadratin ni tic d'écriture IA, zéro témoignage inventé.` | new: old + ` Contenus éditoriaux : Test du lecteur (founder-preferences.md).`
- **C59** P1 E1 | Revue finale page par page (l.2721) | old: `Seuil : maxDiffPixelRatio 0.01.` | new: `Seuil : maxDiffPixelRatio 0.005 (< 0,5 %, seuil du protocole et de « Audit qualité & tests complets »).` (1 % contredit le protocole l.138 et le prompt QA)
- **C60** P2 E2 | Revue finale page par page (l.2718) | old: `Score final du site = moyenne des scores de toutes les pages. Objectif : >= 9/10.` | new: `Score du site = score de la page la plus faible (aucune moyenne ne compense). Objectif : >= 9/10.`
- **C61** P1 E1 | Audit exhaustif (stress test) (l.2965) | old: `audit exhaustif >= 8/10` | new: `audit exhaustif >= 9/10` (seuil 9/10 partout ailleurs)
- **C62** P2 E5 | Checklist jour de lancement (l.3010) | old: `□ Annonce de lancement préparée (email, social, communautés)` | new: `□ Annonce de lancement préparée (email, social, communautés), Test du lecteur passé (founder-preferences.md), règles d'autopromotion de chaque communauté respectées↵□ Revue hebdo organique prévue après le lancement (prompt « Mettre en place la revue hebdo organique »)`
- **C63** P2 E1 | Checklist jour de lancement (l.3005) | old: `□ Politique de confidentialité à jour` | new: old + `↵□ docs/legal/backlog-validation-finale.md entièrement traité (Phase 5)`
- **C64** P2 E4 | Monitoring post-launch (l.3043) | old: `Ton : transparent, rassurant, factuel.` | new: `Ton de docs/copy/brand-voice.md, registre incident : transparent, factuel.`
- **C65** P2 E1 | Audit accessibilité (l.3055) | old: `Audit accessibilité complet RGAA/WCAG 2.1 AA :` | new: `Audit accessibilité complet RGAA en vigueur (4.1.2, ou RGAA 5 s'il est publié : vérifier par WebSearch à la date du jour) et WCAG 2.2 AA :` (les autres prompts visent WCAG 2.2 AA ; RGAA 5, qui intègre WCAG 2.2, annoncé pour fin 2026)

### Post-lancement (nouveaux)
- **C66** P1 E4 | Mettre en place la revue hebdo (l.3163 et l.3170) | old 1: `2. Accès et référence : inventaire des accès réels` | new 1: `2. Fiche de ton, Test du lecteur, accès et référence : fiche de ton dans 01-Referentiel tirée de docs/copy/brand-voice.md (traits, exemples à imiter et à éviter, par plateforme ; absente ou trop vague : @copywriter la produit avant tout post), Test du lecteur de founder-preferences.md recopié mot pour mot (Grok ne lit pas le repo) ; inventaire des accès réels` ; old 2: `référence initiale datée avec sources,` | new 2: `fiche de ton (exemples à imiter et à éviter) et Test du lecteur dans 01-Referentiel, référence initiale datée avec sources,` (le workflow § 7.2 les exige ; le prompt et ses critères les omettent)
- **C67** P2 E3 | Mettre en place la revue hebdo, champ quand (l.3159) | old: `Session cloud recommandée (connecteur Google Drive, tâches planifiées).` | new: `Session cloud requise (connecteur Google Drive, get_session, create_trigger).`
- **C68** P2 E5 | Lancer la revue hebdo maintenant (l.3178) | old: `contrôler avec la grille du § 5,` | new: `contrôler avec la grille du § 5 (Test du lecteur bloquant),`
- **C69** P1 E4 | Générer ou mettre à jour le brief Grok (l.3189-3192) | old 1: `des livrables docs/social et docs/seo, et du dossier Drive ORGA-<projet>.` | new 1: `de la fiche de ton du dossier Drive ORGA-<projet> (01-Referentiel, sinon docs/copy/brand-voice.md) et des livrables docs/social et docs/seo.` ; old 2: `langues, URL du dossier Drive)` | new 2: `langues, ton du projet avec 2 exemples réels à imiter et 2 à éviter, URL du dossier Drive)` ; old 3: `le format des fichiers hebdo et les règles non négociables du modèle.` | new 3: `le format des fichiers hebdo, le Test du lecteur et les règles non négociables du modèle.` (le champ « Ton du projet » du brief n'avait aucune source)

### Workflows avancés
- **C70** P1 E1 | Veille concurrentielle (l.3466) | old: `Faire exécuter par l'utilisateur (ou un outil de suivi de citations) les prompts de test du secteur ; l'agent ne peut pas interroger les LLM lui-même.` | new: `Prompts de test du secteur exécutés via API quand une clé existe (OpenAI, Anthropic, Gemini, Perplexity), par les agents Grok pour Grok, sinon par l'utilisateur qui colle les réponses ; jamais déduits. Revue hebdo organique en place : réutiliser son jeu de requêtes IA (pas de double mesure).` (contredit le prompt GEO ajusté et le workflow § 2)
- **C71** P2 E1 | Veille concurrentielle (l.3464) | old: `(audiences lookalike, comparatif content)` | new: `(audiences lookalike ; contenus comparatifs par catégorie, sans nommer de concurrent : règle commune n°9)`
- **C72** P2 E2 | Post-mortem incident (l.3369) | old: `rédige les templates de communication incident :` | new: `complète pour cet incident la section « Communication incident » de docs/copy/ux-writing-guide.md (créée par « Monitoring post-launch »), dans le ton de docs/copy/brand-voice.md :`

### Sessions
- **C73** P1 E1 | Clôturer ma session (l.3622) | old: `(délégué à @reviewer ou @elon selon ampleur de la dérive)` | new: `(délégué à @reviewer ; @elon uniquement si Thomas le demande)` (protocole l.51 : @elon jamais proactif, P0 de la relecture du jour)
- **C74** P2 E1 | Démarrer une nouvelle session (l.3713) | old: `sans orchestration formelle.` | new: `sans orchestration formelle.↵Si project-context.md § Post-lancement est renseigné (session cloud avec connecteur Drive) : lire « Prochaine revue » dans 00-LISEZMOI.md du dossier ORGA et signaler une revue manquée (prompt « Lancer la revue hebdo maintenant »).`
- **C75** P2 E3 | Passer le relais (l.3763) | old: `vérifie qu'elle a démarré,` | new: `vérifie qu'elle a démarré (échec : une nouvelle tentative, sinon donne-moi le message d'ouverture),` (fallback du workflow § 3.3 absent)

## Verdict par catégorie

| Catégorie | Verdict | Corrigés / total | Prompts sains |
|---|---|---|---|
| Démarrage | GO après C01 | 1/2 | Quel prompt utiliser |
| Tout-en-un | NO-GO (P1) | 3/6 | Audit ciblé, Intégrer des learnings, Migrer vers le nouveau framework |
| Phase 0 | NO-GO (P1) | 4/10 | Positionnement, Vision produit, KPIs, Valider la demande, Scope V1, Moat |
| Phase 1 | NO-GO (P1) | 4/9 | Parcours & wireframes, Direction artistique, Interactions & états, Responsive, Notifications |
| Phase 2 | NO-GO (P1, @legal) | 5/20 | Développer une feature, CI/CD, Handoff design, Cookies, RAG, Disaster recovery, Erreurs, Performance budget, Scalabilité, ETL, Fine-tuning, BDD, API, Migration de données, Debug |
| Phase 3 | NO-GO (P0) | 3/3 | aucun |
| Phase 4 | NO-GO (P0) | 8/13 | Auditer le funnel, Referral, PLG, PMF, Feedbacks automatisés |
| Phase 5 | NO-GO (P1) | 8/14 | Audit qualité, Audit UX, First principles, Crash test, Sécurité, Monitoring UX, Evals |
| Post-lancement | NO-GO (P1) | 3/3 | aucun (fonctionnels, mais fiche de ton et Test du lecteur absents des étapes) |
| Workflows avancés | NO-GO (P1) | 2/11 | Refonte, Diagnostic perf, Cohérence visuelle, Créer un agent, Migrer la stack, i18n, Feedback v2, A/B tests, Reporting investisseurs |
| Sessions | NO-GO (P1) | 3/4 | Auditer project-context (TTL) |

Vérifiés sains sur les points sensibles : phases, ordre et checkpoints de « Lancer de A à Z » (points 9, 10b, 10c conformes au protocole) ; stack par défaut (Cloudflare, D1/Neon, Umami, Better Auth, VPS en renfort) cohérente dans les 20 prompts Phase 2 ; modèles 5.5 (pas de tool forcé, pas de prefill, effort explicite) ; seuil de relais 70 % sur la fenêtre réelle identique dans Clôture, Reprise et Relais ; emails : brouillons Claude, envoi des emails de partenariat validés par Grok (Earned media conforme au workflow).

## Hors périmètre index.html (à transmettre)

1. `product-manager.md:94` liste `pricing-model.md`, les 7 prompts utilisent `docs/product/pricing-strategy.md`, et `growth.md:71` revendique `pricing-strategy.md` dans `docs/growth/` : aligner les fichiers d'agents sur `docs/product/pricing-strategy.md` (@agent-factory).
2. `social.md:66` impose une colonne « CTA » au calendrier éditorial, `social.md:35` le « hashtag brandé », `social.md:45` « hook + structure + CTA » : même défaut E5 que C38-C41, à corriger dans l'agent sinon il réintroduit ce que les prompts retirent.
3. Les en-têtes de catégorie visibles sur le site (« Phase 0 — Stratégie & Fondations », etc.) et de nombreux champs `quand` contiennent des tirets cadratins (règle commune n°12, marque) et quelques chiffres sans source (`quand` de Churn « 25-95 % », Responsive « 60 %+ », Accessibilité « ~30 % ») : passe dédiée recommandée, hors contrat de cet audit.
4. Le Test du lecteur figure dans copywriter, geo, seo et social mais pas dans `growth.md`, `sales-enablement.md` ni `ia.md` (qui conçoit les prompts de génération de contenu).

## Vérifié :

- Grep `title:` sur index.html : 95 titres, 11 catégories (comptage par catégorie = 95). Read intégral l.526-3770.
- Grep `Test du lecteur|hashtag|viral|emoji|page-compositions|pricing-strategy|pricing-model` sur index.html : 0 occurrence de « Test du lecteur » ; page-compositions.md cité l.655, 1559, 1743, 2575, 2748, jamais produit ; pricing-strategy.md cité 7 fois.
- Grep `^## Livrables` sur `.claude/agents/` (chemins réels des 19 agents) et `Test du lecteur` (présent dans copywriter.md:55, geo.md:54, seo.md:58, social.md:57).
- Read complet de `_orchestration-protocol.md`, des 3 workflows, de `founder-preferences.md` l.1-143, CHANGELOG 2026-12-06 ; Grep des gates de `_gates.md`.
- Chaque `old` a été recopié depuis le Read des lignes citées ; unicité contrôlée à la lecture (ancres allongées quand une formule se répète, ex. C13-C20).
- WebSearch RGAA : RGAA 4.1 reste la référence, RGAA 5 (intégrant WCAG 2.2) annoncé pour fin 2026 ([Blog du Modérateur](https://www.blogdumoderateur.com/accessibilite-numerique-version-5-rgaa/), [DILA, plan annuel 2026](https://dila.gouv.fr/IMG/pdf/dila-accessibilite-plan-annuel-2026.pdf)).
- Non vérifié : rendu du site après application (à faire par l'agent applicateur : ouvrir index.html, bibliothèque affichée, bouton Copier fonctionnel, Grep backtick nu = 0).

---
**Handoff → @orchestrator**
- Fichier produit : `docs/reviews/reviewer-audit-prompts-2026-12-06.md`
- Décision : NO-GO bibliothèque (4 P0, 45 P1, 26 P2) ; GO attendu après application de C01-C75 puis re-vérification des seules lignes corrigées.
- Agent à relancer : un applicateur sur index.html (sérialisé, fichier à risque), puis @agent-factory pour les points hors périmètre 1, 2 et 4.
- Points d'attention : insérer [TDL] et [JUR] mot pour mot ; après application, Grep `Test du lecteur` sur index.html doit renvoyer au moins 25 occurrences et Grep `CTA)` dans les prompts Contenu et Automatisation, 0.
---

## Contre-revue (commit 476e2ce) | 2026-12-06

1. **C01-C75 présentes et lisibles.** Les 75 textes `new` sont retrouvés par Grep à leur place. Il reste 0 marqueur `[TDL]`, `[JUR]` ou `↵` non résolu, et 0 ancien texte : hashtag brandé, Hooks & Copywriting, 15/20 posts, 0.01, 8/10, 7/10, 80 %, intro hook, amplifier le lancement, pricing-model, @reviewer ou @elon. « Test du lecteur » apparaît sur 26 lignes, [JUR] sur 8 lignes. J'ai lu les zones d'insertion : C01 l.550, C07 (points 11 et 12, numérotation continue), C08, C21 (point 10 puis Livrable), C23, C24, C36, C62-C63, C74. Aucun doublon avec la phrase voisine.
2. **Les 95 champs `quand` ont été relus (et non un échantillon de 20).** Aucune régression de sens. La reformulation « ou directement, l'agent créera » (l.1017, 1248, 1288, 1317) est un peu raide mais garde le sens. Ce n'est pas corrigé, ce serait cosmétique. Trois chiffres sans source subsistent (R7).
3. **Les 5 « CTA) » restants :**
   - Brand voice l.1324 (landing) : acceptable, page de conversion.
   - Outils de vente l.2210 (deck) : acceptable, document de vente.
   - PLG l.2379 (upgrade in-app) : acceptable, conversion.
   - Revue finale l.2746 (hiérarchie d'une page produit) : acceptable.
   - SEO l.2098 (« meta description avec CTA ») : **non acceptable en l'état**. La consigne vaut aussi pour les articles éditoriaux (R1).
4. **Les 4 agents sont cohérents avec les prompts :**
   - Chemin pricing unique (product-manager.md:94, growth.md:23 et 72, sales-enablement.md:23 ; 0 « growth/pricing » ou « pricing-model »).
   - Test du lecteur présent dans growth.md:68, sales-enablement.md:66 (questions 2 à 5 + zéro autopromotion) et ia.md:99 (critère d'éval), ce qui s'accorde avec C34 et C54.
   - social.md : calendrier sans colonne CTA, Grok seul canal de publication, accroches compatibles avec C38.
   - Deux écarts mineurs restent (R3, R4).

**Corrections résiduelles (toutes P2, pas de nouvelle revue nécessaire, contrôle par Grep) :**
- **R1** E5 | index.html l.2098 SEO | old: `(< 60 / < 155 chars, avec CTA)` | new: `(< 60 / < 155 chars ; pages de conversion : appel à l'action clair ; articles : ce que le lecteur va apprendre, sans appel commercial)`
- **R2** E2 | index.html l.2259 Social media | old: `workflow de génération et scheduling des posts via IA, repurposing automatique.` | new: `workflow de génération et scheduling des posts via IA ; déclinaison d'un article seulement quand une idée tient seule.` (aligné sur C48)
- **R3** E2 | social.md:36 | old: `quelques-uns ciblés, jamais en rafale` | new: `2 maximum, ciblés, jamais en rafale` (aligné sur C32)
- **R4** E5 | social.md:40 | old: `budget ads 0 → 100% organique + boucles virales` | new: `budget ads 0 → 100% organique + partage par les lecteurs (jamais d'engagement artificiel)`
- **R5** E3 | index.html l.1312 Design system | old: `le design est compatible avec un LCP < 2.5s.` | new: `le design est compatible avec un LCP < 2.5s, docs/design/page-compositions.md couvre chaque page client-facing.` (le livrable ajouté par C21 n'a pas de critère de validation)
- **R6** E2 | index.html l.1090 Specs | old: `Produire l'Assumption Mapping : docs/product/assumption-map.md.` | new: `Assumption Mapping (compléter l'existant ou produire) : docs/product/assumption-map.md.` (cohérent avec C08)
- **R7** E1 (G13, texte visible) | index.html :
  - l.2342 : supprimer ` Réduire le churn de 5% augmente les profits de 25-95%.`
  - l.1448 : old `60%+ du trafic est mobile` | new `Une grande part du trafic est mobile`
  - l.3062 : old `15% de la population mondiale a un handicap` | new `16 % de la population mondiale vit avec un handicap important (OMS)`
  - l.2220 : old `Automatisable par IA à 80-100%.` | new `Largement automatisable par IA.`

**Verdict : GO.** Les 75 corrections sont conformes, sans régression, et le contrat 1-6 est tenu. R1-R7 sont des finitions P2 à appliquer dans la foulée, sans nouvelle contre-revue. Vérifié : Grep des 75 textes `new` et des anciens textes, lecture des 95 champs `quand` (l.534-3769), Grep `CTA\)`, Grep des 5 agents. Le rendu navigateur n'a pas été testé (bouton Copier) : c'est à faire par l'applicateur.
