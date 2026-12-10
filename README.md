# 📊 Tableau de Bord des Ventes — Streamlit

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-app-FF4B4B?logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-charts-3F4F75?logo=plotly&logoColor=white)

> Application web interactive pour suivre en un coup d'œil les performances commerciales : chiffre d'affaires, articles vendus, panier moyen, évolution dans le temps et comparaison par ville.

## ✨ Fonctionnalités

| Fonctionnalité | Détail |
|---|---|
| **Import de données** | Téléversez votre propre fichier CSV depuis la barre latérale |
| **Mode démo** | Sans fichier, l'app génère des ventes fictives (Douala, Yaoundé, Bafoussam, Garoua) |
| **Filtres dynamiques** | Sélection d'une ou plusieurs villes |
| **KPIs** | Chiffre d'affaires total (FCFA), articles vendus, panier moyen |
| **Graphiques interactifs** | Évolution des ventes dans le temps (courbe) et CA par ville (barres) |
| **Données brutes** | Tableau consultable dans un panneau dépliable |

## 📄 Format du fichier CSV attendu

| Colonne | Type | Exemple |
|---|---|---|
| `Date` | date (AAAA-MM-JJ) | 2026-01-15 |
| `Ville` | texte | Douala |
| `Produit` | texte | Produit A |
| `Ventes_FCFA` | nombre | 25000 |
| `Quantite` | entier | 3 |

👉 Un fichier d'exemple est fourni : [`data/exemple_ventes.csv`](data/exemple_ventes.csv)

## ▶️ Lancer l'application en local

```bash
git clone https://github.com/knp42/Tableau-de-Bord-des-Ventes.git
cd Tableau-de-Bord-des-Ventes
pip install -r requirements.txt
streamlit run app.py
```

L'application s'ouvre dans le navigateur à l'adresse `http://localhost:8501`.

## ☁️ Déploiement

L'application peut être déployée gratuitement sur [Streamlit Community Cloud](https://streamlit.io/cloud) : choisir ce dépôt, la branche `main` et le fichier `app.py`.

## 🗂️ Structure

```
Tableau-de-Bord-des-Ventes/
├── app.py                  # Application Streamlit
├── data/
│   └── exemple_ventes.csv  # Données d'exemple
├── requirements.txt
└── README.md
```

## 🚀 Pistes d'amélioration

- [ ] Filtres par produit et par période
- [ ] Graphique de répartition des ventes par produit
- [ ] Export des données filtrées en CSV / Excel
- [ ] Comparaison avec la période précédente (évolution en %)

## 🔗 Autres projets

- [supervised-ml-projects](https://github.com/knp42/supervised-ml-projects) : classification supervisée
- [unsupervised-ml-projects](https://github.com/knp42/unsupervised-ml-projects) : clustering, détection d'anomalies, NLP

## 👤 Auteure

**Paulareine Kenfack**, Skills Improv (formation aux métiers de la data)
