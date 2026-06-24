# 📱 MTTO Preventivo — Guía de despliegue en Netlify

## Archivos incluidos
- `index.html` → App completa (formulario + fotos + PDF)
- `manifest.json` → Configuración PWA (instalar como app en celular)

---

## ✅ Pasos para publicar en Netlify (5 minutos)

### Opción A: Arrastra y suelta (más fácil)

1. Ve a **https://app.netlify.com**
2. Crea una cuenta gratuita (con Gmail o GitHub)
3. En el dashboard, busca la sección **"Deploy manually"**
4. **Arrastra la carpeta `reporte-mtto`** completa al área indicada
5. Netlify te dará un link como: `https://nombre-aleatorio.netlify.app`
6. Puedes renombrarlo a algo como `mtto-innovasport.netlify.app`

### Opción B: Desde el celular

1. Sube la carpeta a Google Drive
2. Accede desde una computadora y sigue los pasos de la Opción A

---

## 📲 Cómo instalar en el celular del técnico

### Android (Chrome):
1. El técnico abre el link en Chrome
2. Aparece un banner "Agregar a pantalla de inicio"
3. Acepta → queda como app con icono propio

### iPhone (Safari):
1. Abrir el link en Safari
2. Tocar el botón de compartir (cuadro con flecha)
3. Seleccionar "Agregar a pantalla de inicio"

---

## 🔁 Para actualizar el formulario en el futuro

1. Modifica el archivo `index.html`
2. Vuelve a Netlify → Deploys → arrastra la carpeta actualizada
3. El link permanece igual, el técnico ya tiene el ícono guardado

---

## 💡 Funciones de la app

| Función | Descripción |
|---|---|
| 7 secciones con tabs | General, 3 condensadores, manejadora, fotos, PDF |
| Auto-guardado | Los datos se guardan automáticamente en el celular |
| Cámara integrada | Toca el slot de foto → abre cámara directamente |
| 12 fotos | Igual que el formato original |
| Genera PDF | Con todos los datos + fotos, listo para enviar |
| Comparte por WhatsApp | Resumen rápido del reporte |
| Funciona offline | Una vez cargada, no necesita internet |

---

## 🆘 Soporte
El formulario guarda los datos localmente en el celular.
Si el técnico cierra y vuelve a abrir, los datos siguen ahí.
Solo se borran al usar el botón "Limpiar Formulario".
