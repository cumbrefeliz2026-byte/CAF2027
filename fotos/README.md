# Galería · 76 días + el CAF

Una foto por día, del 7 de diciembre de 2026 al 20 de febrero de 2027, y 4 fotos del día del maratón.

## Cómo agregar una foto

1. Sube la foto a esta carpeta (`fotos`) en formato JPG con el nombre de la fecha:
   - Entrenamientos: `AAAA-MM-DD.jpg`, por ejemplo `2026-12-08.jpg`.
   - Día del CAF: `2027-02-21-1.jpg`, `2027-02-21-2.jpg`, `2027-02-21-3.jpg` y `2027-02-21-4.jpg`.
2. Escribe la palabra en `galeria.json`, dentro de la lista `fotos`:

```json
{
  "fotos": [
    { "fecha": "2026-12-08", "palabra": "Amanecer" },
    { "fecha": "2027-02-21", "n": 1, "palabra": "Salida" }
  ]
}
```

Si la foto tiene otro nombre, agrega `"archivo": "nombre-de-la-foto.jpg"` en esa misma línea.
