# LocataireCloud — plugin Rakazo (MCP)

Connecteur MCP hébergé pour piloter une organisation LocataireCloud depuis un bot Rakazo.

**Dépôt public (install Rakazo) :** [github.com/michaFry/locatairecloud-rakazo-plugin](https://github.com/michaFry/locatairecloud-rakazo-plugin).  
**Source de vérité éditoriale :** le dossier `rakazo-plugin/` du monorepo Locataire.live (privé) — recopier ici après chaque changement de manifest / skills.

## Serveur

- URL (exacte) : `https://www.locataire.live/api/v1/mcp`
- Transport : Streamable HTTP
- Documentation : [https://www.locataire.live/developers](https://www.locataire.live/developers)

**Ne pas utiliser** l’URL apex `https://locataire.live/...` : la redirection casse l’indicateur OAuth `resource`. Toujours coller l’hôte **www**.

## Authentification

Le serveur exige une authentification. Aucun secret n’est publié dans `mcp.json`.

1. Installez le plugin (ou connectez le serveur MCP) dans Rakazo.
2. Choisissez **Sign in** sur le serveur installé.
3. Autorisez dans le navigateur avec un compte LocataireCloud **propriétaire / gestionnaire** (pas l’espace locataire).
4. Les plans éligibles API Agents / MCP sont ceux documentés sur `/developers` (ex. Parc / Domaine / Pilote selon l’offre en vigueur).

OAuth est découvert automatiquement par Rakazo (pas de Client ID à coller dans le manifest). Une clé API Bearer peut aussi être fournie manuellement dans **Manage MCP servers → Advanced**, mais le parcours recommandé est OAuth.

## Outils (catalogue MCP)

Lecture : `get_me`, `list_properties`, `get_property`, `list_leases`, `get_lease`, `list_tenants`, `get_tenant`, `list_payments`, `list_overdue_payments`, `list_incidents`, `get_incident`, `list_applications`, `get_application`, `list_visits`, `get_visit`, `list_artisans`, `get_artisan`, `list_move_in_outs`, `get_move_in_out`.

Écriture : `mark_payment_paid`, `send_payment_reminder`, `generate_receipt`, `create_incident`, `assign_artisan_to_incident`, `update_application_status`, `schedule_visit`, `create_lease_draft`, `send_lease_for_signing`, `create_move_in_out`, `invite_move_in_out_tenant`.

Les skills du dossier `skills/` décrivent les parcours loyers, relocation et états des lieux.

## Skills

| Skill | Rôle |
| --- | --- |
| `locatairecloud-loyers` | Impayés, relances, marquage payé, quittances |
| `locatairecloud-relocation` | Candidatures, visites, brouillon / envoi de bail |
| `locatairecloud-etats-des-lieux` | Création et invitation aux états des lieux |

## Support

- Site : [https://www.locataire.live](https://www.locataire.live)
- Support : [https://www.locataire.live/support](https://www.locataire.live/support) · `contact@locataire.live`
- Éditeur : Pixel Estate Partners LLC
