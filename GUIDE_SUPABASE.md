# Guide Supabase — UrbanThreads
# (5 minutes, gratuit, aucune compétence technique requise)

## Pourquoi Supabase ?
Supabase est une base de données en ligne GRATUITE.
Quand un client passe commande sur ton site, elle est enregistrée là-bas.
Toi tu peux voir toutes tes commandes depuis ton téléphone ou ton ordi,
peu importe l'appareil utilisé par le client.

---

## ÉTAPE 1 — Créer un compte Supabase

1. Va sur https://supabase.com
2. Clique "Start your project" (en haut à droite)
3. Connecte-toi avec ton compte Google ou crée un compte email
4. Clique "New project"
5. Donne un nom au projet : "urbanthreads"
6. Choisis un mot de passe pour la base (note-le quelque part)
7. Région : choisis "West EU (Ireland)" ou la plus proche
8. Clique "Create new project" — attends 1-2 minutes

---

## ÉTAPE 2 — Créer la table des commandes

1. Dans ton projet Supabase, clique sur "SQL Editor" dans le menu gauche
2. Clique "New query"
3. Copie-colle exactement ce texte dans la zone blanche :

```sql
create table orders (
  id text primary key,
  created_at timestamptz default now(),
  name text not null,
  phone text not null,
  address text not null,
  items jsonb,
  total numeric default 0,
  status text default 'En attente'
);

alter table orders enable row level security;

create policy "Lecture publique" on orders for select using (true);
create policy "Insertion publique" on orders for insert with check (true);
create policy "Mise à jour publique" on orders for update using (true);
create policy "Suppression publique" on orders for delete using (true);
```

4. Clique "Run" (bouton vert en bas à droite)
5. Tu dois voir "Success. No rows returned" — c'est normal, c'est bon !

---

## ÉTAPE 3 — Récupérer tes clés

1. Dans le menu gauche, clique "Project Settings" (icône engrenage)
2. Clique "API"
3. Tu vois deux informations importantes :
   - "Project URL" → ressemble à https://xxxxxxxxxxxx.supabase.co
   - "anon public" (sous "Project API keys") → une longue suite de lettres

Garde ces deux informations sous la main.

---

## ÉTAPE 4 — Connecter ton site

1. Ouvre le fichier index.html avec un éditeur de texte
   (clic droit → "Ouvrir avec" → Notepad ou TextEdit)
2. Cherche ces deux lignes (Ctrl+F pour chercher) :
   ```
   const SUPABASE_URL      = 'VOTRE_URL_SUPABASE';
   const SUPABASE_ANON_KEY = 'VOTRE_CLE_SUPABASE';
   ```
3. Remplace VOTRE_URL_SUPABASE par ton Project URL
4. Remplace VOTRE_CLE_SUPABASE par ta clé anon public
5. Sauvegarde le fichier

Exemple après modification :
```
const SUPABASE_URL      = 'https://abcdefgh.supabase.co';
const SUPABASE_ANON_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...';
```

---

## ÉTAPE 5 — Tester

1. Mets ton site en ligne (GitHub Pages, ou ton hébergeur)
2. Passe une fausse commande test sur le site
3. Va sur tonsite.com#admin
4. Entre ton mot de passe : 87009924
5. Ta commande test doit apparaître dans le tableau de bord !

---

## En cas de problème

- Vérifie que tu as bien copié l'URL et la clé SANS espaces avant ou après
- Vérifie que le SQL de l'étape 2 a bien été exécuté (les 4 politiques créées)
- Si le tableau de bord reste vide après une commande, relis l'étape 2

---

## Résumé de ce que tu as

- Clients commandent → données sauvegardées dans Supabase
- Message WhatsApp envoyé automatiquement en même temps
- Toi tu vas sur #admin → tu vois toutes les commandes
- Tu changes le statut (En attente / Expédiée / Livrée / Annulée)
- Tu cliques "Valider la vente" → événement Achat envoyé à Meta
