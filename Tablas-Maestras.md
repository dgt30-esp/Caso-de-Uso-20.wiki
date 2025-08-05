Estos endpoints devuelven la información sobre los tipos de datos que pueden conformar el evento.

#### Tipos de Evento

- Method: GET

- URL: {baseUrl}/masterTables/v1/**eventTypes**

- Devuelve lista de elementos (id, name)
  
  ```json
  [
      {
          "id": 2,
          "name": "Activo"
      },
      {
          "id": 3,
          "name": "Finalizado"
      }
  ]
  ```

#### Tipos de Vehículo

- Method: GET

- URL: {baseUrl}/masterTables/v1/**vehicleTypes**

- Devuelve lista de elementos (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "Vehículos emergencia"
      },
      {
          "id": 2,
          "name": "Quitanieves"
      }
  ]
  ```

#### Estados de Vehículo (solo para quitanieves)

- Method: GET

- URL: {baseUrl}/masterTables/v1/**vehicleStates**

- Devuelve lista de elementos (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "Esparciendo sal"
      },
      {
          "id": 2,
          "name": "Pala bajada quitando nieve"
      }
  ]
  ```