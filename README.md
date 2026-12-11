# Marea Le Havre

Página web (un solo archivo, `index.html`) que muestra la marea en tiempo real en el puerto de Le Havre:

- Altura del agua actual, medida por el mareógrafo.
- Si la marea sube o baja, y a qué velocidad (cm/h).
- Próximas pleamares y bajamares con hora y altura.
- Curva de marea del día.
- Se actualiza sola cada 5 minutos. Tema oscuro y botón «Rojo noche».

## Fuentes de datos

- **Altura medida:** mareógrafo LE_HAVRE_HAROPA_RO (red REFMAR) del SHOM, vía data.shom.fr (estación 6194; respaldo: estación 4).
- **Previsión:** nivel del mar del modelo Open-Meteo Marine, recalibrado con las últimas 72 h medidas.

Orientativo: para navegación y maniobras, usa las predicciones oficiales del SHOM (maree.shom.fr).

## Publicarla con GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `marea-le-havre`).
2. Sube `index.html` y este `README.md` («Add file» → «Upload files»).
3. Ve a «Settings» → «Pages», elige la rama `main` y la carpeta `/ (root)` y guarda.
4. Al cabo de un minuto la app estará en `https://TU-USUARIO.github.io/marea-le-havre/`, y se podrá abrir también en el móvil.
