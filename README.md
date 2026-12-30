# Job-Hunter

Robô em Python que busca vagas de tecnologia, usa IA para comparar cada anúncio com o meu currículo e me avisa no Telegram quando aparece uma que vale a pena.

> **Status:** em desenvolvimento. Nada disponível para uso ainda; veja o [roteiro](#roteiro).

## O problema

Procurar a primeira vaga em tecnologia toma horas por dia. Muitos anúncios se dizem "júnior" e pedem anos de experiência, ou se dizem "remotos" e são híbridos. Fiz essa triagem na mão e decidi automatizar.

## Como vai funcionar

```mermaid
flowchart LR
    A[Sites de vagas] --> B[Coleta]
    B --> C[Filtro por regras]
    C --> D[Análise com IA]
    D --> E[(Banco de dados)]
    E --> F[Alerta no Telegram]
    E --> G[Painel web]
```

1. **Coleta:** busca anúncios novos em sites públicos de vagas.
2. **Filtro por regras:** descarta repetidas, encerradas e fora do perfil, sem gastar com IA.
3. **Análise com IA:** lê o anúncio e devolve nota, requisitos atendidos, o que falta e pontos de atenção.
4. **Alerta:** envia as melhores vagas do dia pelo Telegram.
5. **Painel:** acompanha candidaturas e mostra as tecnologias mais pedidas.

## Exemplo de análise

Exemplo ilustrativo do formato planejado:

```json
{
  "cargo": "Estágio em Desenvolvimento de Software",
  "nota": 93,
  "remoto": true,
  "atende": ["Python", "SQL", "Git"],
  "falta": ["Playwright"],
  "atencao": ["Pede disponibilidade fora do horário comercial"]
}
```

## Tecnologias previstas

| Parte | Tecnologia |
|---|---|
| Coleta | Python, HTTPX, Playwright |
| Análise | API do Claude, Pydantic |
| Banco de dados | SQLite no início, PostgreSQL depois |
| API | FastAPI |
| Painel | React, TypeScript |
| Testes e deploy | pytest, Docker, GitHub Actions |

## Roteiro

- [ ] **Etapa 1:** coleta em 2 sites, banco de dados e nota da IA no terminal
- [ ] **Etapa 2:** alerta diário no Telegram
- [ ] **Etapa 3:** API e painel web
- [ ] **Etapa 4:** Docker, integração contínua e deploy

Os testes automatizados acompanham todas as etapas.

## Princípios

- **Não se candidata sozinho.** A decisão e o envio são sempre da pessoa.
- **Respeita os sites.** Usa só páginas públicas, com intervalo entre as buscas e respeito às regras de cada site.
- **Protege dados pessoais.** Currículo e chaves de API ficam fora do repositório.
- **A IA pode errar.** A nota ajuda na triagem, mas não substitui a leitura do anúncio.

## Autor

**Thierry Henry** · [GitHub](https://github.com/ThierryHenrymps) · [LinkedIn](https://www.linkedin.com/in/thierry-henry-moreira-pimenta-silva-5a1802433) · [Portfólio](https://henry-portfolio-beryl-psi.vercel.app)
