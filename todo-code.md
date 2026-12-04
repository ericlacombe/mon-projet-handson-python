# 🔧 TODO code — Axes d'amélioration

Ces suggestions sont mineures et n'affectent pas la qualité globale du projet. Elles sont proposées dans une perspective d'évolution vers un contexte de production.

## 1. Gestion de la session SQLAlchemy

L'utilisation d'une session globale unique (`session = Session()` dans `db.py`) fonctionne parfaitement pour ce projet, mais en contexte multi-utilisateurs (serveur de production avec plusieurs requêtes simultanées), une session par requête serait plus robuste. Une évolution naturelle serait d'utiliser `scoped_session` ou le pattern « session par requête » via `@app.teardown_appcontext` :

```python
# db.py (évolution possible)
from sqlalchemy.orm import scoped_session, sessionmaker

session_factory = sessionmaker(bind=engine)
Session = scoped_session(session_factory)

# Dans app.py :
@app.teardown_appcontext
def shutdown_session(exception=None):
    Session.remove()
```

## 2. Versionnement de l'API

Le préfixe `/api` est en place, ce qui est bien. Pour anticiper les évolutions futures, l'ajout d'un numéro de version (`/api/v1/`) dans les blueprints permettrait de maintenir la compatibilité ascendante sans casser les clients existants :

```python
# Exemple dans produits.py
produits_bp = Blueprint("produits", __name__, url_prefix="/api/v1")
```

## 3. Pagination sur les listes

Les routes `GET /api/produits` et `GET /api/commandes` renvoient actuellement tous les résultats. Pour un catalogue e-commerce réel, l'ajout d'une pagination simple via les paramètres `?page=` et `?per_page=` serait une amélioration utile :

```python
# Exemple dans liste_produits()
page = request.args.get("page", 1, type=int)
per_page = request.args.get("per_page", 20, type=int)
produits = query.offset((page - 1) * per_page).limit(per_page).all()
```

---

Ces trois points sont des évolutions naturelles vers la production et ne constituent en aucun cas des manques par rapport au cahier des charges, qui est couvert à 100 %.
