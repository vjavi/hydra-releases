# Hydra para Mac

Un equipo de agentes de IA trabajando en tu proyecto.

## Descargar

**[Descargar Hydra para Mac](https://github.com/vjavi/hydra-releases/releases/latest/download/Hydra.dmg)**, para Mac con Apple Silicon (M1 o más nuevo) y macOS 13 o posterior.

## Instalar

1. Abre **Hydra.dmg** y arrastra **Hydra** a la carpeta **Aplicaciones**.
2. Abre Hydra desde Aplicaciones.
3. La primera vez, macOS dice que no puede comprobar que la app es segura, porque no está firmada por Apple. Es normal. Para abrirla:
   - Cierra ese aviso con **OK** (o **Listo**).
   - Ve a **Ajustes del Sistema → Privacidad y seguridad**, baja hasta la sección **Seguridad** y pulsa **Abrir igualmente**, junto a «Se bloqueó el uso de "Hydra"».
   - Confirma con **Abrir igualmente** y tu contraseña (o Touch ID).

Es una sola vez: después Hydra se abre normal y **se actualiza sola** cada vez que sale una versión nueva.

## Qué necesitas

Hydra coordina a los agentes que ya tienes en tu Mac: [Claude Code](https://docs.claude.com/en/docs/claude-code), [Kiro CLI](https://kiro.dev) o [Codex](https://github.com/openai/codex). Instala al menos uno e inicia sesión; Hydra los encuentra solo.

## Preguntas

- **¿Dónde quedan mis datos?** En tu Mac: cada proyecto guarda lo suyo en una carpeta oculta `.hydra/` dentro del proyecto.
- **¿Si cierro la ventana se detienen los agentes?** No: siguen trabajando en segundo plano. Hydra queda en la barra de menú (arriba a la derecha).
