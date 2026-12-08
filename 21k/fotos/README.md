# Galería · 77 fotos rumbo al 21K

73 fotos de entrenamiento y 4 del día del CAF, una por cada día de la temporada de Zinnia. Se llenan en orden desde la n.º 1 y no dependen de la fecha.

## Desde la página (lo normal)

Toca la casilla naranja o el botón «Agregar la foto n.º …», elige o toma la foto y escribe la palabra que la describe. La foto se guarda solo en ese teléfono y en ese navegador: nadie más la ve. Con «Armar mi historia» se crea la imagen para Instagram y con «Armar mi mosaico» la imagen de las 77.

## Fotos publicadas para todos (opcional)

Si una foto debe verse en cualquier teléfono, súbela a esta carpeta y anótala en `galeria.json` con su número:

```json
{
  "fotos": [
    { "n": 1, "archivo": "001.jpg", "palabra": "Amanecer", "fecha": "2026-12-08" },
    { "n": 74, "archivo": "caf-1.jpg", "palabra": "Salida", "fecha": "2027-02-21" }
  ]
}
```

Los números 74 a 77 son las 4 fotos del CAF. Si en el teléfono hay una foto propia con el mismo número, se muestra la del teléfono.
