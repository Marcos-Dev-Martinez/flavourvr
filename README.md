# FlavourVR

Maqueta de una plataforma de tours virtuales de cocina. **Es un proyecto de demostración**: no vende nada, no procesa pagos y los testimonios y las cifras son contenido ficticio para ilustrar el diseño.

**En vivo:** https://sinfiltro-c6b94.web.app

## Tecnologías

- HTML5
- CSS3
- JavaScript
- Firebase Hosting

## Qué tiene de particular

- Carrusel de destinos, acordeón de preguntas frecuentes y una pasarela de reserva simulada, todo hecho a mano sin librerías.
- La pasarela avisa de que es una demostración **antes** de pedir datos, y todos sus campos llevan `autocomplete="off"` para que el navegador no ofrezca autorrellenar una tarjeta real.
- Páginas legales que declaran abiertamente su naturaleza de demostración.

## Estructura

```
firebase.json     Configuración de Firebase Hosting y cabeceras de caché
.firebaserc       A qué proyecto de Firebase se despliega
public/           Todo lo que se publica
```

## Cómo desplegarlo

```bash
firebase deploy
```

---

Hecho por **Marcos Martínez** — desarrollador web en Valencia.
