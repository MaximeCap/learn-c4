# LikeC4 / C4: system, container, component

## Idee generale

Dans C4, les niveaux servent a choisir le bon niveau de detail.

- `system`: un domaine ou produit coherent.
- `container`: une application, un service, une base de donnees, ou une unite deployable.
- `component`: une partie interne d'un container.

## Container ou component ?

La question principale:

> Est-ce que cet element tourne ou se deploie independamment ?

Si oui, c'est probablement un `container`.

Exemples de containers:

- frontend React
- API backend
- service d'authentification
- service de permissions
- base PostgreSQL
- worker asynchrone
- cache Redis

Si non, et que l'element est juste une partie du code a l'interieur d'un service, c'est probablement un `component`.

Exemples de components:

- `AuthController`
- `PermissionService`
- `CatalogService`
- repository DB
- adapter vers une API externe

## Exemple: security

Si `Auth` et `Permissions` sont deux services separes, deployes independamment:

```c4
security = system 'Systeme security' {
  auth = container 'Service auth'
  permissions = container 'Service permissions'
}
```

Si `Auth` et `Permissions` sont deux modules internes dans une API backend:

```c4
api = container 'API backend' {
  auth = component 'Auth'
  permissions = component 'Permissions'
  catalog = component 'Catalogue'
}
```

Si tu as un seul service security separe, avec deux modules internes:

```c4
security = container 'Service security' {
  auth = component 'Auth'
  permissions = component 'Permissions'
}
```

## Quand utiliser un system imbrique ?

Un `system` imbrique a du sens quand tu veux modeliser un gros sous-domaine autonome, pas juste un service technique.

Exemple: une plateforme e-commerce.

```c4
shop = system 'Plateforme e-commerce' {
  storefront = container 'Site web'
  mobile = container 'App mobile'

  payments = system 'Systeme de paiement' {
    checkout = container 'Checkout API'
    fraud = container 'Fraud detection'
    ledger = container 'Payment ledger DB'
  }

  shipping = system 'Systeme de livraison' {
    rates = container 'Shipping rates API'
    tracking = container 'Tracking service'
  }
}
```

Ici `payments` peut etre un `system` parce que:

- il contient plusieurs containers;
- il porte une responsabilite metier complete;
- une equipe pourrait en etre proprietaire;
- il pourrait etre documente separement;
- il pourrait etre remplace par Stripe, Adyen ou PayPal;
- il peut meriter ses propres vues LikeC4.

## Regle pratique

Pour apprendre simplement:

- commence par un seul `system` principal;
- mets les applications, services et bases de donnees en `container`;
- mets les modules internes en `component`;
- utilise un `system` imbrique seulement si le sous-ensemble ressemble a un vrai domaine autonome.

Test mental:

> Si je supprimais le systeme parent, est-ce que ce sous-systeme pourrait encore etre decrit comme un produit ou domaine coherent avec ses propres services ?

Si oui, il peut etre un `system`.

Si non, c'est probablement un `container` ou un `component`.
