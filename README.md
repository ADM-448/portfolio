# Portfólio Técnico — Ademar de Araújo Teisen

Site estático do portfólio profissional de **Ademar de Araújo Teisen** (Desenvolvedor Full Stack PHP / Laravel), publicado via **GitHub Pages**.

## Problema Resolvido

Centralizar apresentação profissional, currículo atualizado, projetos em produção e canais de contato em uma página leve, responsiva e com histórico Git limpo, desacoplada do antigo repositório monorepo.

---

## Arquitetura

```mermaid
flowchart LR
    DEV[Push na branch main] --> GH[GitHub: ADM-448/portfolio]
    GH --> PAGES[GitHub Pages CDN]
    PAGES --> USER[Visitante / Recrutador]
```

---

## Stack Utilizada

- **Front-end:** HTML5, CSS3, JavaScript (ES6+)
- **Hospedagem:** GitHub Pages

---

## Funcionalidades-Chave

- Apresentação de projetos Full Stack PHP/Laravel e showcases de arquitetura.
- Download direto do currículo em PDF (`Curriculo_Ademar_Teisen_Desenvolvedor_Laravel.pdf`).
- Links diretos para GitHub, LinkedIn e e-mail.

---

## Link de Produção

- **GitHub Pages:** [https://adm-448.github.io/portfolio/](https://adm-448.github.io/portfolio/)
