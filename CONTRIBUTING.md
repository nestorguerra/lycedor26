# Contribuir a RehabTrack

¡Gracias por tu interés en contribuir! Aquí tienes una guía rápida.

## 🚀 Cómo contribuir

### Reportar bugs

1. Abre un [Issue](../../issues) describiendo el problema
2. Incluye: navegador, dispositivo, pasos para reproducir, resultado esperado vs real
3. Si puedes, adjunta una captura de pantalla

### Proponer mejoras

1. Abre un [Issue](../../issues) con la etiqueta `enhancement`
2. Describe la funcionalidad y por qué sería útil
3. Si tienes mockups o wireframes, mejor

### Pull Requests

1. Haz fork del repositorio
2. Crea una rama descriptiva: `git checkout -b feature/nombre-funcionalidad`
3. Haz tus cambios
4. Asegúrate de que funciona en móvil (Chrome DevTools → modo responsive)
5. Haz commit con mensajes claros: `git commit -m "feat: añadir exportación PDF"`
6. Push y abre un Pull Request

## 📋 Convenciones

### Commits

Usamos [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` Nueva funcionalidad
- `fix:` Corrección de bug
- `docs:` Cambios en documentación
- `style:` Cambios de formato (no afectan lógica)
- `refactor:` Refactorización de código
- `test:` Añadir o corregir tests
- `chore:` Mantenimiento general

### Código

- JavaScript ES6+
- CSS con Custom Properties (variables)
- HTML5 semántico
- Mobile-first siempre
- Comentarios en español

## 🧪 Testing

Actualmente el testing es manual:

1. Abrir `index.html` en navegador móvil o DevTools responsive
2. Probar flujo completo de paciente
3. Probar flujo completo de médico
4. Verificar cambio de rol
5. Comprobar todas las interacciones (slider, zonas, medicación, etc.)

## 📬 Contacto

Si tienes dudas, escribe a nestor@ncompany.es
