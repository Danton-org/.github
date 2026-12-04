# Danton.org

**Organização de engenharia de software voltada ao desenvolvimento de aplicações com Inteligência Artificial, plataformas web modernas e jogos digitais.**

Nossos projetos combinam arquitetura limpa, testes automatizados e entrega contínua para transformar ideias acadêmicas e de produto em software confiável.

> [!IMPORTANT]
> **Foco Técnico:**
> - **IA Aplicada & HealthTech:** agentes multimodais, RAG híbrido, automação conversacional e sistemas baseados em dados.
> - **Desenvolvimento de Jogos:** prototipagem rápida para Game Jams, sistemas de combate, geração procedural e gameplay.
> - **Qualidade de Software:** arquitetura modular, CI/CD obrigatório, revisão de código e documentação padronizada.

---

## Projetos Oficiais

| Repositório | Escopo | Stack Principal | Status |
| :--- | :--- | :--- | :---: |
| [**Danton-org/DietIA**](https://github.com/Danton-org/DietIA) | Plataforma de nutrição personalizada movida por IA multimodal (texto, áudio e foto), assistente **Chiqo** via WhatsApp e Plataforma Web do Paciente/Nutricionista. | `Python` `FastAPI` `PostgreSQL` `Valkey` `HTMX` `Docker` | Em desenvolvimento ativo |
| [**Danton-org/CuiaHeads-Overpowered-Game**](https://github.com/Danton-org/CuiaHeads-Overpowered-Game) | Jogo 2D de ação e combate em arena com sistema de buffs, animações customizadas e efeitos sonoros, criado para a Game Jam Construct x CrazyGames. | `Construct 2` `Event Sheets` `Pixel/2D Art` | Protótipo / Game Jam |
| [**Danton-org/.github**](https://github.com/Danton-org/.github) | Perfil institucional, governança de engenharia, templates e workflows compartilhados da organização. | `Markdown` `GitHub Actions` `Pytest` | Ativo |

---

## Contribuidores

| Integrante | Usuário GitHub | Frentes Principais |
| :--- | :--- | :--- |
| **Bruno Danton** | `@BrunoDanton` | Fundador, Arquitetura de Software, Backend Python/C#, IA Aplicada & Game Dev |
| **Gabriel Santos** | `@gbr-ufs` | Segurança, Backend, DevOps, CI/CD & Infraestrutura |
| **Eduardo Souza** | `@EdmSouza` | Painel Clínico B2B & Base de Conhecimento |
| **Everton Carlos** | `@everto-API` | Game Design, Sistemas de Combate & Lógica de Jogos |
| **Dávisson Cavalcante** | `@DavissonC` | Colaborador — Engenharia de Software & Integrações |

---

## Stack Tecnológica

- **Backend & IA:** **Python 3.12+**, **FastAPI**, **Pydantic / Pydantic-AI**, **SQLAlchemy Async**, **C# / .NET**
- **Dados & Mensageria:** **PostgreSQL (`pgvector` / `pg_trgm`)**, **Valkey**, **Evolution API (WhatsApp)**
- **Frontend Web:** **HTML5**, **CSS3**, **JavaScript**, **HTMX**, **Beer CSS**, **Tailwind CSS**
- **Jogos & Gráficos:** **Unity (C# / HLSL / URP)**, **Construct 2**
- **DevOps & Qualidade:** **Docker & Docker Compose**, **GitHub Actions**, **Pytest**, **Ruff**, **Conventional Commits**

---

## Padrões de Engenharia & Como Contribuir

1. **Testes e CI obrigatórios:** valide lint, tipagem e testes automatizados localmente antes de abrir um Pull Request.
2. **Arquitetura limpa e modular:** mantenha regras de domínio isoladas de frameworks e adaptadores externos.
3. **Conventional Commits:** utilize prefixos semânticos (`feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`).
4. **Fluxo de contribuição:** crie uma branch a partir da principal (`git checkout -b feat/sua-melhoria`), valide o CI e abra um Pull Request com contexto claro.

```bash
git checkout -b feat/nova-funcionalidade
pytest
git commit -m "feat: descreva a melhoria"
```

---

## Contato

- **Organização:** [github.com/Danton-org](https://github.com/Danton-org)
- **Responsável:** [@BrunoDanton](https://github.com/BrunoDanton)
