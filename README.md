

##  Ejecución
En la terminal del proyecto
```bash
docker compose --profile app up
````

Base URL:

```
http://localhost:8080/api/v1/usuario-service
```

---

##  Ejemplos con `curl`

###  Crear usuario

```bash
curl -X POST http://localhost:8080/api/v1/usuario-service/usuarios \
-H "Content-Type: application/json" \
-d '{
  "cedula": 1234567890,
  "contrasena": "claveSegura123",
  "correo": "nuevo@ejemplo.com",
  "nombreCompleto": "Juan Perez",
  "rol": "ADMIN",
  "telefono": 3001234567
}'
```

###  Listar usuarios

```bash
curl -X GET http://localhost:8080/api/v1/usuario-service/usuarios
```

###  Buscar por ID

```bash
curl -X GET http://localhost:8080/api/v1/usuario-service/usuarios/1
```

### ️ Actualizar usuario

```bash
curl -X PUT http://localhost:8080/api/v1/usuario-service/usuarios \
-H "Content-Type: application/json" \
-d '{
  "id": 1,
  "cedula": 9876543210,
  "contrasena": "nueva123",
  "correo": "nuevo@example.com",
  "nombreCompleto": "Juan Actualizado",
  "rol": "USER",
  "telefono": 3117654321
}'
```

###  Eliminar usuario

```bash
curl -X DELETE http://localhost:8080/api/v1/usuario-service/usuarios \
-H "Content-Type: application/json" \
-d '{"id":1}'
```

---

 **Nota:** Si usas Windows + Git Bash, evita acentos (usa `Perez` en lugar de `Pérez`).