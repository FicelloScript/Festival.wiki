TP de groupe – Site vitrine Festival

1. Dépôt et organisation

Lien du dépôt : https://github.com/FicelloScript/Festival
📸 Capture du tableau GitHub Projects (Kanban)
Organisation : main protégée (1 approbation obligatoire, aucun push direct), branches Dev (intégration) et Preprod (préproduction). Chaque tâche a une issue assignée et étiquetée, une branche type/numero-description et une Pull Request liée par Closes #n. Règles détaillées dans le README et le CONTRIBUTING.

2. Le conflit

Où : style.css (variable --accent) et menu de index.html (entrée Activités).
Pourquoi : suite à la demande du client, deux membres ont modifié la palette et le menu en parallèle, sur les mêmes lignes, chacun sur sa branche.
Comment : après le merge de la première PR dans Dev, le second membre a fait git merge Dev dans sa branche, Git a signalé le conflit, résolu dans VS Code. Nous avons gardé la nouvelle couleur de la première PR et le libellé « Activités », pour rester cohérents avec le menu des autres pages. Le conflit est documenté dans la PR.
<img width="1080" height="325" alt="WhatsApp Image 2026-10-14 at 16 22 31" src="https://github.com/user-attachments/assets/47133180-2ae4-4c65-bc24-8d6161fa369d" />

3. Une PR et ce que la revue a fait changer

PR de la page Activités : la revue a demandé (Request changes) de sortir le CSS du fichier HTML pour le placer dans style.css. L’auteur a corrigé dans un nouveau commit sur sa branche, puis la PR a été approuvée.
📸 Capture de la PR avec la revue et le commit de correction

4. Hotfix et membre absent

Hotfix : lien « Infos pratiques » cassé en production, corrigé via une branche hotfix/... créée depuis main, PR prioritaire vers main, puis report dans Dev.
Membre absent : sa tâche (correction de l’email de contact) a été réassignée, un autre membre a repris sa branche distante (git fetch + git switch), l’a terminée et a ouvert la PR.

5. Bilan

Ce qui a bloqué : configuration des clés SSH (noms de clés personnalisés, réseau), une PR mergée dans main au lieu de Dev (PR #14), corrigée par un Revert (#15) puis réintégrée dans Dev (#16) ; une branche créée depuis une autre branche au lieu de Dev.
Ce que nous referions autrement : passer Dev en branche par défaut dès le début, toujours vérifier la base avant de créer et de merger une PR, repartir systématiquement de Dev à jour, et fixer l’en-tête, le pied de page et le style commun avant de commencer les pages.