# TeeLab API REST

API REST per gestionar el catàleg de camisetes i les comandas (pedidos) de la botiga TeeLab.

## Cómo arrancar el proyecto
__Instalar dependencias__:
npm install

__Ejecutar el servidor__:
npm run dev

El servidor estará disponible en:
http://localhost:3001/

## Endpoints

### Camisetas
- ### GET /api/camisetas

    Obtiene todas las camisetas.

    __Filtros disponibles__ (query params):

    talla=S

    color=negro

    tag=nuevo

    q=texto (busca en nombre)





    __Ordenación__:

    sort=precio_asc

    sort=precio_desc

    sort=nombre_asc

    sort=nombre_desc


- ### GET /api/camisetas/

    Obtiene el detalle de una camiseta por ID.


    __Respuestas__:

    200 OK → camiseta encontrada
    404 Not Found → no existe



### Comandas
- ### POST /api/comandas

    Crea una nueva comanda.

    __Respuestas__:

    201 Created → comanda creada
    400 Bad Request → error de validación

- ### GET /api/comandas

    Obtiene todas las comandas.

    __Respuestas__:

    200 OK
    404 Not Found → si no hay comandas


- ### GET /api/comandas/:id

    Obtiene el detalle de una comanda.

    Respuestas:

    200 OK
    404 Not Found → no existe


## Tests

Para ejecutar los tests:

npm test

Incluye tests para:

- Crear comanda correctamente

- Error con camisetaId inválido

- Obtener comanda inexistente

