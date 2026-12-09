---
name: locatairecloud-loyers
description: Traiter les loyers LocataireCloud via MCP — repérer les retards, relancer, marquer payé, générer une quittance. À utiliser quand l’utilisateur parle d’impayés, d’échéances ou de quittances.
---

1. Si le serveur LocataireCloud n’est pas connecté, demander à l’utilisateur de faire **Sign in** dans Integrations.
2. Appeler `get_me` pour confirmer l’organisation et les scopes.
3. Pour les retards : `list_overdue_payments` (compléter avec `list_payments` si besoin de contexte).
4. Relance : `send_payment_reminder` sur l’échéance choisie (scope `payments:write`).
5. Encaissement : `mark_payment_paid` uniquement quand l’utilisateur confirme que le loyer est reçu.
6. Quittance PDF : `generate_receipt` sur une échéance déjà payée.
7. Ne pas inventer d’IDs ; relire les listes MCP avant d’écrire.
