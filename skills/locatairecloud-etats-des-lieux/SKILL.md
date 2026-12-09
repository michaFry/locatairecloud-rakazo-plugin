---
name: locatairecloud-etats-des-lieux
description: Lancer et suivre des états des lieux LocataireCloud via MCP (entrée ou sortie). À utiliser quand l’utilisateur parle d’état des lieux, d’entrée, de sortie ou d’invitation locataire à signer.
---

1. Confirmer la session avec `get_me`.
2. Inventaire : `list_move_in_outs` ; détail : `get_move_in_out`.
3. Création : `create_move_in_out` (entrée ou sortie) rattaché au bail / bien concernés — récupérer les IDs via `list_leases` / `get_lease` si besoin.
4. Invitation locataire : `invite_move_in_out_tenant` après création (ou sur un workflow existant).
5. En cas d’incident lié au logement : `list_incidents` / `create_incident` / `assign_artisan_to_incident` avec `list_artisans` / `get_artisan`.
6. Toujours écrire « état des lieux » / « états des lieux » — jamais l’acronyme EDL dans les réponses utilisateur.
