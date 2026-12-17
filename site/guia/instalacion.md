# Instalación

## Requisitos

- Python 3.11 o 3.12
- uv

## Instalación de la suite rápida

Con uv y Python 3.11 o 3.12 puedes instalar las dependencias de CI.

```bash
git clone https://github.com/gonzaloMorenoc/ai-testing-lab.git
cd ai-testing-lab
uv sync --extra ci --no-install-project
```

## Verificar que funciona

```bash
uv run --no-project pytest modules/01-primer-eval/tests/ -m "not slow" -q
```

Resultado esperado:

```
49 passed, 1 deselected
```

## Ejecutar la suite rápida

```bash
uv run --no-project pytest modules/ -m "not slow and not redteam" -q
```

```
771 passed, 1 skipped, 12 deselected
```

El filtro excluye los casos slow y redteam. El módulo 11 requiere Playwright y se omite en el entorno de CI.

## Tests con llamadas LLM reales

Los tests marcados con `@pytest.mark.slow` usan un modelo real. Se recomienda Groq (free tier):

```bash
export GROQ_API_KEY=tu_clave_aqui
uv run --no-project pytest modules/ -m "slow" -q
```

Consigue tu API key gratuita en [console.groq.com](https://console.groq.com).

## Dev Container

Si usas VS Code, el repositorio incluye un Dev Container preconfigurado. Haz clic en el badge del README o abre la paleta de comandos y selecciona **Dev Containers: Reopen in Container**.

Incluye Python 3.12, todas las dependencias de desarrollo y los hooks de pre-commit ya instalados.

## Instalación completa (desarrollo)

Para contribuir al proyecto o ejecutar el linter:

```bash
uv sync --extra ci --extra dev --no-install-project
uv run --no-project pre-commit install
```

Esto instala `ruff`, `mypy`, `pytest` y configura los hooks automáticos de lint y formato.
