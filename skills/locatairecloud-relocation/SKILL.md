---
name: locatairecloud-relocation
description: Avancer une relocation LocataireCloud via MCP — candidatures, visites, brouillon de bail et envoi en signature. À utiliser pour présélectionner, planifier une visite ou préparer un bail.
---

1. Vérifier la connexion OAuth (`get_me`) avant toute écriture.
2. Candidatures : `list_applications` / `get_application`, puis `update_application_status` (présélection, acceptation ou refus) avec le statut demandé par l’utilisateur.
3. Visites : `list_visits` / `get_visit`, puis `schedule_visit` avec le créneau convenu.
4. Bail : `create_lease_draft` pour un brouillon, puis `send_lease_for_signing` seulement après confirmation explicite.
5. Pour le contexte parc : `list_properties`, `get_property`, `list_leases`, `get_lease`, `list_tenants`, `get_tenant`.
6. Rester sur les outils listés ; pas de suppression de parc via MCP.
