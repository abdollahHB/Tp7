# TP7 - Application Bancaire REST API

## Description

Application Spring Boot qui expose une API REST pour la gestion de comptes bancaires utilisant JAX-RS (Jersey).

## Technologies

- **Spring Boot 3.4.11**
- **JAX-RS (Jersey)**
- **H2 Database** (in-memory)
- **JPA / Spring Data JPA**
- **Lombok**

## Configuration

- **Port:** 8082
- **Base de données:** H2 in-memory (`jdbc:h2:mem:banque`)
- **H2 Console:** `http://localhost:8082/h2-console`




## Tests de l'API

### 1. H2 Console
![H2 Console](images/h2-console.png)
Consultation de la base de données H2 via la console web pour visualiser les données de la table `COMPTE`.

### 2. Test avec cURL
![cURL Test](images/curl-test.png)
Test de l'endpoint `/banque/comptes` avec cURL pour récupérer la liste des comptes au format JSON.

### 3. Test avec SoapUI
![SoapUI Test](images/soapui-test.png)
Test de l'API REST avec SoapUI pour valider le fonctionnement de l'endpoint GET.

## Format de réponse

L'API retourne les données au format **JSON** ou **XML** selon l'en-tête `Accept`.

Exemple de réponse JSON :
```json
[
  {
    "id": 1,
    "solde": 6593.99,
    "dateCreation": "2025-11-03",
    "type": "EPARGNE"
  }
]
```

