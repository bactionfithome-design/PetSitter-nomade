# Petsitter Nomade — Landing Page + Agent IA (open‑source)

Site vitrine **gratuit** à publier sur **GitHub Pages** + emplacement pour un **agent IA** (Flowise + Ollama) 100% open‑source.

## 1) Publier la page (GitHub Pages)

1. Crée un compte GitHub (si pas fait).
2. Crée un nouveau dépôt **public** : `petsitter-nomade`.
3. Ajoute le fichier **`index.html`** de ce dossier (Drag & Drop ou via *Add file*).
4. Va dans *Settings → Pages* : Source = **Deploy from a branch** → `main` / `/root`.
5. Ton site sera visible sur `https://TONPSEUDO.github.io/petsitter-nomade/`.

**À personnaliser dans `index.html` :**
- Zones desservies (actuellement : *Ballan‑Miré, Savonnières, Tours et alentours*).
- Tarifs (15/20/45€ à adapter).
- Email : `nlt.cartier@gmail.com`.
- Numéro WhatsApp (déjà paramétré) : `+33 7 67 18 31 68` → format API `33767183168`.

## 2) Activer l’agent IA (Flowise + Ollama)

### Installer Ollama
- Télécharge depuis https://ollama.com/ (Windows/Mac/Linux)
- Lancer un petit modèle local :  
  ```bash
  ollama run llama3.2:3b
  ```

### Installer Flowise
- Méthode rapide (Node.js requis) :
  ```bash
  npx flowise start
  ```
  Flowise démarre (par défaut) sur `http://localhost:3000`.

### Créer un Chatflow “FAQ Petsitter”
- Noeuds recommandés : **Prompt Template** → **Local LLM (Ollama)** → **Text Output**.
- (Option) Ajoute un noeud **Documents** et inclus un fichier `faq.txt` (tes tarifs, zones, horaires, paiement, sécurité) pour des réponses fiables.
- Clique **Deploy** et récupère **`chatflowid`** et **`apiHost`**.

### Intégrer à la page
- Dans `index.html`, décommente le bloc « Flowise embed » puis remplace `VOTRE_CHATFLOW_ID` et `VOTRE-HOTE-FLOWISE` (ex: `http://localhost:3000`).  
- Publie les changements sur GitHub → la page affichera le widget.

## 3) Prompt conseillé (Flowise → Prompt Template)

```
Rôle : Tu es “Lumi”, l’assistante du service Petsitter Nomade.
Style : chaleureux, clair, rassurant, phrases courtes.
Connaissances : tarifs, zones, disponibilités, réservation WhatsApp, sécurité, paiements.
Toujours faire :
1) Reformuler la demande,
2) Répondre à partir des infos fournies,
3) Proposer l’action : “Réservez via WhatsApp” + lien https://wa.me/33767183168?text=Bonjour…,
4) Si la question manque d’infos, demander poliment les détails (dates, ville, profil du chien).
Ne jamais inventer d’adresse ni de prix non fournis.
Format : 3–5 lignes max + rappel WhatsApp.
```

## 4) Licence
MIT — libre d’utiliser et modifier pour ton activité.

---

Dernière MAJ : 2025-10-25