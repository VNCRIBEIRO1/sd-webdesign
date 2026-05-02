# sd-webdesign — VS Code Copilot Skill

Skill (prompt file) para o GitHub Copilot Chat no VS Code que gera **assets PNG para webdesign** usando uma instância local de Stable Diffusion (Forge) coerentes com o projeto aberto.

## Como funciona

A skill instrui o agente do Copilot a, ao ser invocada:

1. **Analisar o contexto do projeto** — paleta de cores, estilo (flat/glass/neumorphic/dark), tipo de site (SaaS/landing/e-commerce…), tipografia, tom — lendo `tailwind.config`, CSS de tokens, `package.json` e componentes.
2. **Identificar o tipo de asset** entre: `banner`, `hero`, `card`, `mockup`, `dashboard`, `background`, `avatar`, `produto`, `icon`.
3. **Montar prompt otimizado** combinando o preset do tipo + paleta detectada + estilo + contexto + qualificadores de qualidade.
4. **Aplicar negative prompt padrão** anti-SVG/anti-baixa-qualidade.
5. **Chamar a API local** (`POST http://localhost:3000/generate/{type}`) com dimensões seguras para 6 GB de VRAM.
6. **Salvar o PNG** em `assets/generated/` do workspace.
7. **Reportar** prompt usado, seed e caminho — para reproduzir/ajustar.

## Pré-requisitos

A skill assume o stack instalado em `D:\desktop1\`:

- **Stable Diffusion WebUI Forge** rodando em `http://127.0.0.1:7860` (com `--api`).
- **API Node intermediária** rodando em `http://localhost:3000` (`D:\desktop1\sd-api\server.js`).
- **GPU**: NVIDIA RTX 2060 6 GB (ou compatível).

Iniciar tudo:
```cmd
D:\desktop1\start-all.bat
```

## Instalação

Copie `sd-webdesign.prompt.md` para a pasta de prompts do VS Code:

```powershell
Copy-Item .\sd-webdesign.prompt.md "$env:APPDATA\Code\User\prompts\sd-webdesign.prompt.md"
```

Reinicie o VS Code. No Copilot Chat, invoque:

```
/sd-webdesign gere um banner para a home
```

Ou simplesmente:

```
/sd-webdesign card de plano premium
```

## Limites (RTX 2060 6 GB)

| Tipo | Resolução |
|---|---|
| `card`, `icon`, `avatar`, `produto` | 512 × 512 |
| `banner`, `hero`, `background` | 640 × 384 |
| `mockup`, `dashboard` | 640 × 480 |
| Máximo absoluto | 768 × 768 |

## Sem SVG

Por design, a skill aplica negative prompt incluindo `(svg), vector, flat illustration outlines` — saída sempre é PNG fotográfico/render.

## Licença

MIT.
