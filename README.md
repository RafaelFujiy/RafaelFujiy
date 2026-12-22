<img src="assets/cabecalho.svg" width="100%" alt="Rafael Fujiy, Desenvolvedor Full Stack com foco em back-end, Ribeirão Preto, SP. Leva o sistema do problema ao deploy em TypeScript; mantém a loja no ar quando o backoffice cai; não deixa evento atrasado apagar dado mais novo; registra a decisão antes de escrever o código; dá a cada teste o nome da regra que ele protege."/>

Desenvolvedor Full Stack com foco em **back-end e arquitetura**. Construo APIs REST, sistemas integrados por eventos e interfaces em React e Next.js, do levantamento do problema ao deploy. Antes de programar, trabalhei com licitações e na área comercial, e é daí que vem a facilidade para transformar regra de negócio em software.

## Projetos em destaque

### FATO Instrumentos Cirúrgicos · backoffice e e-commerce
<sub>código privado</sub>

<img src="assets/fato-arquitetura.svg" width="100%" alt="Backoffice em Next.js e API da loja em NestJS trocam eventos pelo RabbitMQ; a API atende a loja em Astro e React; um PostgreSQL com um schema por serviço; Docker em VPS com Nginx e CI/CD."/>

- **Backoffice:** reúne preços de cerca de 4.300 produtos, orçamentos, clientes e separação de pedidos. Montar um orçamento passou de cerca de 1 hora para menos de 10 minutos.
- **E-commerce:** API em NestJS organizada por domínios e loja em Astro e React, com os dados de cada cliente isolados por Row Level Security.
- **Integração por eventos:** RabbitMQ com transactional outbox/inbox. Se um sistema cair, o evento espera na fila e não é processado duas vezes.
- **Pagamentos:** Pix e cartão com 3DS pelo Mercado Pago, com webhook assinado e conciliação.

`TypeScript` `NestJS` `Next.js` `Astro` `PostgreSQL` `Prisma` `RabbitMQ` `Redis` `Docker`

### SaaS para licitantes com IA
<sub>projeto próprio · código privado</sub>

Empresas que vendem ao governo perdem horas lendo editais para descobrir se vale a pena participar. A plataforma reúne os editais publicados no PNCP, lê os documentos com IA e responde às perguntas do licitante sobre prazos, itens e exigências.

### Código aberto

| Projeto | O que é | Tecnologias |
|---|---|---|
| [SIGPR](https://github.com/RafaelFujiy/pim4-fujiy-sigpr) | Apontamento de produção e rastreabilidade de lotes | C, SQL Server, MongoDB, Docker |
| [E-Logística](https://github.com/RafaelFujiy/elogistica-system) | API e painel para rastreamento de entregas | TypeScript, Node.js, React, Docker |
| [Painel de Encomendas](https://github.com/RafaelFujiy/painel-encomendas) | Cadastro e acompanhamento de encomendas | TypeScript, Express, React, PostgreSQL |

## Tecnologias

<img src="https://skillicons.dev/icons?i=ts,js,python,c,nodejs,nestjs,express,prisma,react,nextjs,astro,tailwind,postgres,redis,rabbitmq,mongodb,docker,nginx,linux,githubactions,cloudflare,vitest&perline=11" alt="TypeScript, JavaScript, Python, C, Node.js, NestJS, Express, Prisma, React, Next.js, Astro, Tailwind CSS, PostgreSQL, Redis, RabbitMQ, MongoDB, Docker, Nginx, Linux, GitHub Actions, Cloudflare, Vitest"/>

## Contato

[LinkedIn](https://www.linkedin.com/in/rafael-fujiy-106a65358) · [rafaelfujiysp@gmail.com](mailto:rafaelfujiysp@gmail.com) · Ribeirão Preto, SP
