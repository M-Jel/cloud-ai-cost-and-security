# Erreurs relevées dans la V2 (slides, script, rapport)

Fichier temporaire, à supprimer une fois les corrections faites.
Tous les chiffres ont été vérifiés avec `results/benchmark/` et `conf/`. Le reste de la V2 est juste.

## À corriger en priorité

1. **Des p95 sont moyennés, alors que la V2 dit qu'on ne le fait jamais** (slide 10, rapport §2.7).
   - Slide 11 et rapport §4.1, « p95 ≈ 1.2 s » : c'est la moyenne des 3 runs (0,98 / 1,07 / 1,53 s).
   - Slide 11 et rapport §4.1, « p95 24.8 s » : c'est aussi une moyenne (23,5 / 26,2 / 24,7 s).
   - Sur la slide 11, le graphique montre 1,5 s, le titre dit 1,2 s et l'oral dit « about 1 second ».
   - Correction : « p95 ≤ 1.5 s » et « p95 ≤ 26.2 s » (le pire run), partout, oral compris.
2. **« A pod steals the credentials → IMDSv2 only »** (slide 21 ; rapport §5.2 : « A container steals… »). C'est faux :
   `infra/aws/compute.tf` met un hop limit à 2 justement « so that pods can reach the instance role ».
   IMDSv2 protège contre une requête falsifiée (SSRF), pas contre un pod.
   - Correction : « A forged request (SSRF) reads the credentials → IMDSv2: a token is required ».
   - La même erreur est dans `docs/report.md` (ligne 354).

## À corriger aussi

3. **Slide 10** : dans les enregistrements, le run à 4,8 s / 7,8 s est le 3e, pas le 2e (la figure 1 du rapport les met dans le bon ordre).
   Renuméroter les barres, ou dire « in one run » à l'oral (le script dit « In the second run »).
4. **Rapport, annexe A** : « over 4 years, about 20 % lower » → c'est en fait **about 15 % lower** (0,235 → 0,198 € ; 0,0117 → 0,0099 €).
5. **Slide 18** : le point « measured: 2B » est dessiné vers 0,75 €, sous la courbe. Il doit être sur la courbe, à 0,99 €.

## Mineurs

6. **Rapport §2.7** : « 120 values for an audio step » n'est vrai qu'à 2 req/s (entre 30 et 178 selon le palier).
7. **Slide 21 et rapport §5.2** : « can only list, read and write the results bucket ». Le rôle a aussi la politique SSM (`iam.tf`, ligne 40).
   Écrire plutôt « its only S3 rights are list, read and write on the results bucket ».
8. **Slide 20 et oral** : « Free tiers, like the ones we used, often allow it » laisse croire que Groq aussi entraîne ses modèles sur nos données.
   Seul le cas de Gemini est documenté : « Gemini's free tier, which we used, allows it ».
9. **Script** :
   - Dans le tableau de minutage, le titre de la slide 5 n'est pas le bon : son vrai titre est « Same job, same quality, then compare prices ».
   - « Ouvrir slides.pdf » → le fichier s'appelle `V2_slides_project_cloudllm.pdf`.
