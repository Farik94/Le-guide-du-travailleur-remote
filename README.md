# Remote Mastery — Pack Remote Premium
**Farik SANOGO · fariksanogo@gmail.com · wa.me/2250748548085**

---

## Structure du projet

```
remote-mastery/
├── index.html              ← Simulateur Remote (page d'entrée)
├── paiement.html           ← Page paiement Wave
├── confirmation.html       ← Confirmation de commande
├── acces.html              ← Page de livraison (PDFs + outils)
├── netlify.toml            ← Config Netlify (headers, redirects, cache)
├── _redirects              ← Redirections URL
│
├── outils/
│   ├── checklist.html      ← Checklist Remote-Ready interactive
│   ├── tracker.html        ← Tracker de missions
│   ├── calculateur.html    ← Calculateur de tarif
│   └── templates.html      ← Kit templates (LinkedIn, emails, contrats)
│
└── guides/                 ← ⚠️  DOSSIER À REMPLIR MANUELLEMENT
    ├── 01_Remote_Mastery_Guide.pdf
    ├── 02_LinkedIn_Prospection_Playbook.pdf
    ├── 03_Plan_Action_30_Jours.pdf
    ├── 04_Tarification_Contrats_Freelance.pdf
    └── 05_50_Clients_Internationaux.pdf
```

---

## Déploiement sur Netlify (5 min)

### Méthode 1 — Glisser-déposer (plus simple)
1. Va sur **app.netlify.com** → "Add new site" → "Deploy manually"
2. Fais glisser tout le dossier `remote-mastery/` dans la zone de dépôt
3. Netlify détecte automatiquement `netlify.toml` et configure tout

### Méthode 2 — Git (recommandé pour les mises à jour)
```bash
git init
git add .
git commit -m "first deploy"
# Connecte le repo à Netlify via l'interface
```

---

## Configuration après déploiement

### 1. Notifications de formulaire (OBLIGATOIRE)
Après le premier déploiement :
1. Netlify Dashboard → ton site → **Forms**
2. Clique sur `paiement-remote`
3. **Notifications** → Add notification → Email
4. Email destinataire : `fariksanogo@gmail.com`
5. Sauvegarde

### 2. Domaine personnalisé (optionnel)
- Netlify Dashboard → Domain settings → Add custom domain
- Ex: `remotemastery.fariksanogo.com`

### 3. Ajouter les PDFs
- Place tes 5 PDFs dans le dossier `/guides/` avec les noms exacts ci-dessus
- Redéploie (glisser-déposer à nouveau ou `git push`)

---

## User Flow

```
/ (index.html)
  Simulateur 7 étapes → score /100 → paywall
        ↓
/paiement.html?score=XX&prenom=YY
  Wave instructions → formulaire Netlify → submit
        ↓
/confirmation.html
  Commande reçue → lien d'accès direct
        ↓
/acces.html
  5 PDFs + 4 outils HTML
```

---

## Paiement Wave — Flow manuel

1. Client paie sur Wave (+225 07 48 54 80 85)
2. Remplit le formulaire avec sa référence Wave
3. Netlify envoie une notification email à Farik
4. Farik valide et envoie le lien `/acces.html` si pas déjà accessible

> **Note :** Le bouton Wave sera remplacé par **Chariow** pour une validation automatique.
> Remplacer dans `paiement.html` le formulaire par le widget Chariow quand disponible.

---

## EmailJS (Simulateur)

Le simulateur utilise EmailJS pour envoyer le score par email.
Clés configurées : `service_qsy6srg` / templates `template_ku0vfyi` + `template_1kpez2b`
Si les templates sont désactivés, le simulateur fonctionne quand même (email envoi = silencieux).

---

## Mises à jour

Pour modifier un fichier :
1. Édite le fichier localement
2. Redéploie via Netlify (drag & drop ou git push)
3. Cache invalidé automatiquement (TTL = 5 min pour HTML)
