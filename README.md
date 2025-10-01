# API de Productos
## Ejecución
### 1. Clonar el repositorio

```bash
git clone ****
```

### 2. Compilar el proyecto

```bash
./mvnw clean install
```

### 3. Ejecutar la aplicación

```bash
./mvnw spring-boot:run
```

La aplicación estará disponible en: **http://localhost:8080/api**

## Endpoints Disponibles

## Obtener todos los productos

### Request
```http
GET /api/products
```
Este es un ejemplo de respuesta con dos productos:
```json
[
  {
    "id": 1,
    "name": "Laptop Dell XPS 15",
    "price": 1299.99,
    "stock": 25
  },
  {
    "id": 2,
    "name": "Mouse Logitech MX Master",
    "price": 99.99,
    "stock": 150
  }
]
```
## Obtener los productos con stock menor a 5

### Request
```http
GET /api/products/getWithLowFiveStock
```
Este es un ejemplo de respuesta con dos productos con stock menor a 5
```json

[
  {
    "id": 1,
    "name": "Laptop Dell XPS 15",
    "price": 1299.99,
    "stock": 4
  },
  {
    "id": 2,
    "name": "Mouse Logitech MX Master",
    "price": 99.99,
    "stock": 3
  }
]
```

## Crear nuevo producto

### Request
```http
POST /api/products
Content-Type: application/json
```

### Body
```json
{
  "name": "Teclado Mecánico",
  "price": 149.99,
  "stock": 50
}
```

### Response (201 Created)
```json
{
  "id": 3,
  "name": "Teclado Mecánico",
  "price": 149.99,
  "category": "electronics",
  "stock": 50
}
```

## Actualizar producto

### Request
```http
PUT /api/products/{id}
Content-Type: application/json
```

### Body
```json
{
  "name": "Laptop Dell XPS 15 (Update)",
  "price": 1199.99,
  "stock": 30
}
```

### Response (200 OK)
```json
{
  "id": 1,
  "name": "Laptop Dell XPS 15 (Actualizado)",
  "price": 1199.99,
  "stock": 30
}
```

## Eliminar producto

### Request
```http
DELETE /api/products/{id}
```

### Response (204 No Content)
```
(Sin contenido)
```


## Obtener una conversion con una API externa

### Request
Para el parametro from y to, solo se debe usar: USD, EUR, JPY, BRL, MXN

```http
GET /api/products/convert?from=USD&to=EUR&amount=1

```

Este es un ejemplo de respuesta con la conversion de 1 USD a EUR
```json
{
  "from": "USD",
  "to": "EUR",
  "amount": 1
}
```
Y se obtiene una respuesta como esta:
```text
La conversion de 1 USD a EUR es: 0.85172
```

