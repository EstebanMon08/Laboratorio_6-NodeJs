# Tecnologias Web
# Correctiones - Laboratorio 6


## Parte 1
## Error 1
**Línea:** 14
**Problema:** El Content-Type utilizaba un guion enves de un slash.
**Solución:** Se cambió el guion (-) a un slash (/) en application/json.

## Error 2
**Línea:** 21
**Problema:** La función readFile es asíncrona pero no tenía await.  
**Solución:** Se agregó await antes de fs.readFile.

## Error 3
**Línea:** 29
**Problema:** El callback de createServer no se cerraba correctamente.  
**Solución:** Se agregó un parentesis para cerrar createServer.

## Error 4
**Línea:** 38
**Problema:** Server.listen no se cerraba correctamente.
**Solución:** Se agregó un parentesis para cerrar Server.listen.

## Error 5
**Línea:** 28
**Problema:** El mensaje de ruta inexistente era 200 (éxito) envez de 404 (error).
**Solución:** Se cambió writeHead(200) a writeHead(404).


## Parte 2
### Cambio 1 - Ruta /info ahora responde JSON
**Problema:** La ruta /info solo respondía texto plano fijo.  
**Solución:** Se cambió res.end() para devolver un JSON con las propiedades mensaje, curso y tecnologia.

### Cambio 2 - Nueva ruta /saludo
**Descripción:** Se creó una nueva ruta que responde con un mensaje de bienvenida en texto plano.

### Cambio 3 - Nueva ruta /api/status
**Descripción:** Se creó una nueva ruta que responde un JSON con las propiedades ok, status y puerto.

### Cambio 4 - Ruta 404 muestra la ruta visitada
**Problema:** El mensaje de error 404 era genérico y no indicaba qué ruta intentó visitar el usuario.  
**Solución:** Se usó req.url para mostrar la ruta específica en el mensaje de error.