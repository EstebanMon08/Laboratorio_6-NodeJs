# Tecnologias Web
# Correctiones - Laboratorio 6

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