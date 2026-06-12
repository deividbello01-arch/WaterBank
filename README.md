# 🏦 Bobank - Banco Digital Universitario

Este es un proyecto simulado de banca digital de alta fidelidad estética, diseñado con una interfaz premium inspirada en el **Banco Popular Dominicano** y **Banreservas**. Cuenta con un sistema completo de inicio de sesión seguro, panel de cliente, transferencias del mismo banco y a terceros (ACH), e interactividad para cálculo de amortización mediante el sistema francés.

---

## 🛠️ Stack Tecnológico

*   **Servidor**: Node.js & Express.js
*   **Vistas**: EJS (Embedded JavaScript)
*   **Diseño**: Tailwind CSS (vía CDN) & CSS personalizado
*   **Base de datos simulada**: JSON local (`data/database.json`)
*   **Manejo de Sesiones**: `express-session` en memoria

---

## 🚀 Instrucciones para Ejecución Local

Sigue los siguientes pasos en la terminal de tu computadora:

### 1. Instalar dependencias
Desde la carpeta raíz del proyecto, ejecuta:
```bash
npm install
```

### 2. Iniciar el Servidor
Ejecuta el comando para encender el servidor:
```bash
npm start
```
O si tienes `nodemon` instalado de manera global:
```bash
npm run dev
```

### 3. Acceder al navegador
Ingresa a la siguiente dirección en tu navegador preferido:
👉 [http://localhost:3000](http://localhost:3000)

---

## 🔐 Datos de Acceso de Prueba

Puedes probar el flujo completo utilizando los siguientes clientes del archivo `data/database.json`:

### Cliente 1 (Juan Pérez)
*   **Código de Cliente**: `123456`
*   **PIN de Seguridad**: `1234`
*   *(Posee tarjetas Visa Gold y Mastercard Platinum)*

### Cliente 2 (María Rodríguez)
*   **Código de Cliente**: `654321`
*   **PIN de Seguridad**: `4321`
*   *(Posee una tarjeta Visa Clásica)*

---

## 💡 Flujos Principales para Probar

1.  **Simulador de Préstamos**: Puedes ir a la pestaña "Simulador" desde la landing page o el panel. Rellena los datos (ej. RD$500,000, tasa del 12% y plazo a 60 meses) y observa el cálculo del sistema francés con su tabla detallada.
2.  **Login Virtual**: Accede a la banca en línea. Utiliza el teclado numérico en pantalla para digitar tu PIN.
3.  **Módulo de Transferencias**: Inicia sesión con el cliente 1 y realiza una transferencia del *mismo banco* a la cuenta de la cliente 2 (`1002003003`). Ingresa un monto (ej. RD$5,000) y verás cómo se descuenta de tu balance y se genera un comprobante de pago digital listo para imprimir.
